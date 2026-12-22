# Procédure de déploiement Wazuh Indexer 5.0.0 sur Proxmox LXC (Cluster 5 nœuds)

Documentation unique et reproductible consolidant le déploiement sur conteneur **LXC Proxmox** (**Rocky Linux**), les commandes exécutées sur les nœuds (dont `plwazuh3`), les contournements liés aux contraintes LXC (`noexec` sur `/tmp` et `/var/tmp`, droits stricts de `resolve-credentials.sh`, drop-in `systemd`) et l'intégration CI/CD pour industrialiser le cluster à 5 nœuds.

---

## 1. Synthèse des contraintes et solutions retenues

| Problème rencontré | Cause racine | Solution appliquée |
| :--- | :--- | :--- |
| Erreurs d'isolation `systemd` (`226/NAMESPACE`) | Paramètres LXC ou montages restreints | `features: nesting=1,keyctl=1` et `lxc.apparmor.profile: unconfined` sur Proxmox + drop-in `override.conf` |
| `UnsatisfiedLinkError` (`libbc-probe.so`) | `/tmp` et `/var/tmp` montés avec `noexec` | Redirection du répertoire temporaire JVM vers `/var/lib/wazuh-indexer/tmp` |
| `AccessDeniedException` sur `opensearch.keystore.tmp` vs `UNSAFE ... mode 770` | `resolve-credentials.sh` exige `0750` sur `/etc/wazuh-indexer`, mais la création du keystore écrit un fichier temporaire | `0770` temporaire uniquement pendant `opensearch-keystore create`, puis retour immédiat en `0750` (`root:wazuh-indexer`) et `0660` (`wazuh-indexer:wazuh-indexer`) sur le keystore |
| Échec de lancement manuel (`nologin` / `HOME` root) | Compte `wazuh-indexer` sans shell interactif par défaut | Exécution via `su -s /bin/bash wazuh-indexer -c 'HOME=/var/lib/wazuh-indexer ...'` |
| `root-ca.key does not match root-ca.pem` | Clé privée CA et certificat CA issus de paires différentes | Vérification des empreintes SHA-256 des clés publiques et copie de la paire concordante depuis la source CA |

---

## 2. Prérequis sur l'hôte Proxmox (`plpve`)

Sur l'hôte Proxmox, vérifier et ajuster la configuration du conteneur (`<CTID>`) dans `/etc/pve/lxc/<CTID>.conf` :

- `features: nesting=1,keyctl=1`
- `lxc.apparmor.profile: unconfined`
- Mémoire et swap dimensionnés en cohérence avec la taille du *heap* JVM (`1g` de *heap* recommandé pour `2048` à `4096` Mo de RAM).
- S'assurer que `/var/lib/wazuh-indexer` n'est pas monté avec `noexec`.

```bash
sed -i 's/^features: nesting=1$/features: nesting=1,keyctl=1/' /etc/pve/lxc/<CTID>.conf
grep -q '^lxc.apparmor.profile:' /etc/pve/lxc/<CTID>.conf || echo 'lxc.apparmor.profile: unconfined' >> /etc/pve/lxc/<CTID>.conf
pct reboot <CTID>
pct status <CTID>
grep -E '^(features|lxc\.apparmor\.profile):' /etc/pve/lxc/<CTID>.conf
```

---

## 3. Déploiement pas à pas sur un nœud LXC (référence `plwazuh3`)

### 3.1. Dépôt Wazuh 5.x, installation et désactivation du dépôt après installation

```bash
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH
cat > /etc/yum.repos.d/wazuh.repo <<'EOF'
[wazuh]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=EL-$releasever - Wazuh
baseurl=https://packages.wazuh.com/production/5.x/yum/
priority=1
EOF

dnf -y install wazuh-indexer
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo
```

### 3.2. Déploiement des certificats, `root-ca`, `local.env` et vérification du certificat

Adapter `NODE_NAME` (ex. `plwazuh3`) et disposer de `wazuh-certificates.tar` dans le répertoire courant :

```bash
NODE_NAME=plwazuh3
umask 022

mkdir wazuh-certificates
tar -xf wazuh-certificates.tar -C wazuh-certificates

install -d -m 0750 /etc/wazuh-indexer /etc/wazuh-indexer/ca
install -m 0644 wazuh-certificates/root-ca.pem /etc/wazuh-indexer/ca/root-ca.pem

install -m 0600 /dev/null /etc/wazuh-indexer/local.env
grep '^WAZUH_INDEXER_' wazuh-certificates/credentials.env > /etc/wazuh-indexer/local.env

install -d -m 0750 /etc/wazuh-indexer
install -d -m 0750 /etc/wazuh-indexer/certs
install -m 0400 wazuh-certificates/$NODE_NAME.pem /etc/wazuh-indexer/certs/indexer.pem
install -m 0400 wazuh-certificates/$NODE_NAME-key.pem /etc/wazuh-indexer/certs/indexer-key.pem
install -m 0400 wazuh-certificates/admin.pem /etc/wazuh-indexer/certs/admin.pem
install -m 0400 wazuh-certificates/admin-key.pem /etc/wazuh-indexer/certs/admin-key.pem

rm -rf wazuh-certificates

chown root:wazuh-indexer /etc/wazuh-indexer/certs && chmod 0750 /etc/wazuh-indexer/certs
chown root:wazuh-indexer /etc/wazuh-indexer/certs/indexer.pem /etc/wazuh-indexer/certs/indexer-key.pem
chmod 0640 /etc/wazuh-indexer/certs/indexer.pem /etc/wazuh-indexer/certs/indexer-key.pem
chown root:root /etc/wazuh-indexer/certs/admin.pem /etc/wazuh-indexer/certs/admin-key.pem
chmod 0600 /etc/wazuh-indexer/certs/admin.pem /etc/wazuh-indexer/certs/admin-key.pem

openssl x509 -noout -subject -nameopt RFC2253 -in /etc/wazuh-indexer/certs/indexer.pem
rm -f ./wazuh-certificates.tar
```

### 3.3. Configuration de `opensearch.yml`

Adapter `/etc/wazuh-indexer/opensearch.yml` selon le nœud et la topologie du cluster à 5 nœuds :

```bash
vi /etc/wazuh-indexer/opensearch.yml
```

### 3.4. Répertoires de données/logs/tmp, `noexec` et configuration JVM (`1g`)

```bash
mkdir -p /var/lib/wazuh-indexer/tmp /var/lib/wazuh-indexer /var/log/wazuh-indexer
chown -R wazuh-indexer:wazuh-indexer /var/lib/wazuh-indexer /var/log/wazuh-indexer
chmod 0750 /var/lib/wazuh-indexer/tmp
findmnt -no OPTIONS -T /var/lib/wazuh-indexer/tmp

sed -i -E 's/^-Xm([sx]).*/-Xm\11g/' /etc/wazuh-indexer/jvm.options

cat > /etc/wazuh-indexer/jvm.options.d/lxc-tmpdir.options <<'EOF'
-Djava.io.tmpdir=/var/lib/wazuh-indexer/tmp
EOF

chown root:wazuh-indexer /etc/wazuh-indexer/jvm.options.d/lxc-tmpdir.options
chmod 0640 /etc/wazuh-indexer/jvm.options.d/lxc-tmpdir.options
```

### 3.5. Drop-in `systemd` (`override.conf`)

```bash
mkdir -p /etc/systemd/system/wazuh-indexer.service.d/
cat > /etc/systemd/system/wazuh-indexer.service.d/override.conf <<'EOF'
[Service]
ReadOnlyPaths=
ReadOnlyPaths=-/etc/os-release -/usr/lib/os-release -/etc/system-release /proc/self/mountinfo /proc/diskstats /proc/self/cgroup
EOF
```

### 3.6. Création de `opensearch.keystore`, verrouillage des droits et démarrage du service

```bash
chmod 0770 /etc/wazuh-indexer
su -s /bin/bash wazuh-indexer -c 'HOME=/var/lib/wazuh-indexer TMPDIR=/var/lib/wazuh-indexer/tmp OPENSEARCH_JAVA_OPTS="-Djava.io.tmpdir=/var/lib/wazuh-indexer/tmp" /usr/share/wazuh-indexer/bin/opensearch-keystore create'
chmod 0750 /etc/wazuh-indexer
chown wazuh-indexer:wazuh-indexer /etc/wazuh-indexer/opensearch.keystore
chmod 0660 /etc/wazuh-indexer/opensearch.keystore

systemctl daemon-reload
systemctl enable --now wazuh-indexer
systemctl status wazuh-indexer --no-pager
```

---

## 4. Intégration CI/CD pour les 5 nœuds

Pour éviter toute saisie manuelle répétitive sur les 5 nœuds (`plwazuh1` à `plwazuh5`), structurez votre dépôt Git de manière à séparer :
- le code/templates de configuration (`opensearch.yml` paramétré par nœud, `override.conf`, `lxc-tmpdir.options`, script de provisionnement) ;
- les secrets et certificats (`wazuh-certificates.tar`, `root-ca.key` / `root-ca.pem`, `credentials.env`), injectés via le coffre CI/CD ou copiés au moment du job et nettoyés immédiatement après déploiement.

### 4.1. Structure recommandée dans le dépôt Git

```text
.
├── .gitlab-ci.yml
├── scripts/
│   └── provision-indexer-node.sh
└── templates/
    └── opensearch.yml.tpl
```

### 4.2. Script d'application sur un nœud (`scripts/provision-indexer-node.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

NODE_NAME="${1:?Usage: $0 <NODE_NAME> <CERT_TAR_PATH>}"
CERT_TAR="${2:?Usage: $0 <NODE_NAME> <CERT_TAR_PATH>}"
HEAP_SIZE="${HEAP_SIZE:-1g}"

umask 022

# 1. Installation Wazuh Indexer 5.x et désactivation du repo après installation
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH
cat > /etc/yum.repos.d/wazuh.repo <<'EOF'
[wazuh]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=EL-$releasever - Wazuh
baseurl=https://packages.wazuh.com/production/5.x/yum/
priority=1
EOF

dnf -y install wazuh-indexer
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo

# 2. Déploiement certificats et local.env
rm -rf /tmp/wazuh-certs-extract
mkdir -p /tmp/wazuh-certs-extract
tar -xf "$CERT_TAR" -C /tmp/wazuh-certs-extract

install -d -m 0750 /etc/wazuh-indexer /etc/wazuh-indexer/ca /etc/wazuh-indexer/certs
install -m 0644 /tmp/wazuh-certs-extract/root-ca.pem /etc/wazuh-indexer/ca/root-ca.pem

install -m 0600 /dev/null /etc/wazuh-indexer/local.env
grep '^WAZUH_INDEXER_' /tmp/wazuh-certs-extract/credentials.env > /etc/wazuh-indexer/local.env

install -m 0400 "/tmp/wazuh-certs-extract/${NODE_NAME}.pem" /etc/wazuh-indexer/certs/indexer.pem
install -m 0400 "/tmp/wazuh-certs-extract/${NODE_NAME}-key.pem" /etc/wazuh-indexer/certs/indexer-key.pem
install -m 0400 /tmp/wazuh-certs-extract/admin.pem /etc/wazuh-indexer/certs/admin.pem
install -m 0400 /tmp/wazuh-certs-extract/admin-key.pem /etc/wazuh-indexer/certs/admin-key.pem

rm -rf /tmp/wazuh-certs-extract

chown root:wazuh-indexer /etc/wazuh-indexer/certs
chmod 0750 /etc/wazuh-indexer/certs
chown root:wazuh-indexer /etc/wazuh-indexer/certs/indexer.pem /etc/wazuh-indexer/certs/indexer-key.pem
chmod 0640 /etc/wazuh-indexer/certs/indexer.pem /etc/wazuh-indexer/certs/indexer-key.pem
chown root:root /etc/wazuh-indexer/certs/admin.pem /etc/wazuh-indexer/certs/admin-key.pem
chmod 0600 /etc/wazuh-indexer/certs/admin.pem /etc/wazuh-indexer/certs/admin-key.pem

openssl x509 -noout -subject -nameopt RFC2253 -in /etc/wazuh-indexer/certs/indexer.pem

# 3. Répertoires tmp / data / log et configuration JVM
mkdir -p /var/lib/wazuh-indexer/tmp /var/lib/wazuh-indexer /var/log/wazuh-indexer
chown -R wazuh-indexer:wazuh-indexer /var/lib/wazuh-indexer /var/log/wazuh-indexer
chmod 0750 /var/lib/wazuh-indexer/tmp

sed -i -E "s/^-Xm([sx]).*/-Xm\1${HEAP_SIZE}/" /etc/wazuh-indexer/jvm.options

cat > /etc/wazuh-indexer/jvm.options.d/lxc-tmpdir.options <<'EOF'
-Djava.io.tmpdir=/var/lib/wazuh-indexer/tmp
EOF
chown root:wazuh-indexer /etc/wazuh-indexer/jvm.options.d/lxc-tmpdir.options
chmod 0640 /etc/wazuh-indexer/jvm.options.d/lxc-tmpdir.options

# 4. Drop-in systemd override.conf
mkdir -p /etc/systemd/system/wazuh-indexer.service.d/
cat > /etc/systemd/system/wazuh-indexer.service.d/override.conf <<'EOF'
[Service]
ReadOnlyPaths=
ReadOnlyPaths=-/etc/os-release -/usr/lib/os-release -/etc/system-release /proc/self/mountinfo /proc/diskstats /proc/self/cgroup
EOF

# 5. Création keystore avec gestion temporaire 0770 -> 0750 / 0660
chmod 0770 /etc/wazuh-indexer
su -s /bin/bash wazuh-indexer -c 'HOME=/var/lib/wazuh-indexer TMPDIR=/var/lib/wazuh-indexer/tmp OPENSEARCH_JAVA_OPTS="-Djava.io.tmpdir=/var/lib/wazuh-indexer/tmp" /usr/share/wazuh-indexer/bin/opensearch-keystore create'
chmod 0750 /etc/wazuh-indexer
chown wazuh-indexer:wazuh-indexer /etc/wazuh-indexer/opensearch.keystore
chmod 0660 /etc/wazuh-indexer/opensearch.keystore

# 6. Démarrage et vérification
systemctl daemon-reload
systemctl enable --now wazuh-indexer
systemctl status wazuh-indexer --no-pager
```

### 4.3. Exemple de pipeline CI/CD (`.gitlab-ci.yml`)

```yaml
stages:
  - deploy

variables:
  HEAP_SIZE: "1g"

.deploy_indexer_template:
  stage: deploy
  script:
    - chmod +x scripts/provision-indexer-node.sh
    - scp -o StrictHostKeyChecking=no scripts/provision-indexer-node.sh "root@${NODE_HOST}:/root/provision-indexer-node.sh"
    - scp -o StrictHostKeyChecking=no "$WAZUH_CERTS_TAR" "root@${NODE_HOST}:/root/wazuh-certificates.tar"
    - ssh -o StrictHostKeyChecking=no "root@${NODE_HOST}" "/root/provision-indexer-node.sh '${NODE_NAME}' /root/wazuh-certificates.tar && rm -f /root/wazuh-certificates.tar /root/provision-indexer-node.sh"

deploy_plwazuh1:
  extends: .deploy_indexer_template
  variables:
    NODE_NAME: "plwazuh1"
    NODE_HOST: "10.10.40.31"

deploy_plwazuh2:
  extends: .deploy_indexer_template
  variables:
    NODE_NAME: "plwazuh2"
    NODE_HOST: "10.10.40.32"

deploy_plwazuh3:
  extends: .deploy_indexer_template
  variables:
    NODE_NAME: "plwazuh3"
    NODE_HOST: "10.10.40.33"

deploy_plwazuh4:
  extends: .deploy_indexer_template
  variables:
    NODE_NAME: "plwazuh4"
    NODE_HOST: "10.10.40.34"

deploy_plwazuh5:
  extends: .deploy_indexer_template
  variables:
    NODE_NAME: "plwazuh5"
    NODE_HOST: "10.10.40.35"
```

---

## 5. Contrôles de validation et initialisation sécurité

```bash
systemctl is-active wazuh-indexer
journalctl -xeu wazuh-indexer.service -n 40 --no-pager
ls -ld /etc/wazuh-indexer /etc/wazuh-indexer/opensearch.keystore
ls -l /etc/wazuh-indexer/ca /etc/wazuh-indexer/certs

# Initialisation de la sécurité une fois le cluster manager élu
/usr/share/wazuh-indexer/bin/indexer-security-init.sh

# Vérification HTTPS (adapter l'adresse IP du nœud)
curl --cacert /etc/wazuh-indexer/export/ca.pem -u admin https://10.10.40.31:9200
```