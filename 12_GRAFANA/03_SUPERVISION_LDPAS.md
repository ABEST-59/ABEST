# Supervision des certificats TLS LDAPS avec Grafana Alloy et Grafana Cloud

Ce document décrit la procédure complète de mise en place, de vérification et d'exploitation de la supervision des certificats TLS sur le port **636** (`LDAPS`) pour les serveurs **plad1** (`plad1.ldap.abest.ovh:636`) et **plad2** (`plad2.ldap.abest.ovh:636`) à l'aide de **Grafana Alloy** (`prometheus.exporter.blackbox`) et **Grafana Cloud**.

## 1. Architecture de collecte

Le flux de collecte utilise le même modèle que les sondes HTTPS (`discovery.relabel` en amont du scrape avec conservation des étiquettes) :

1. **`prometheus.exporter.blackbox "ldaps"`** : génère les cibles de sonde TCP avec handshake TLS sur le port `636` en s'appuyant sur `/etc/alloy/blackbox.yml`.
2. **`discovery.relabel "blackbox_ldaps"`** : lit l'étiquette `__param_target` (`<fqdn>:636`) avant le scrape et réécrit le label `instance` au format explicite `ldaps://<fqdn>:636`.
3. **`prometheus.scrape "blackbox_ldaps"`** : collecte les métriques (`probe_success`, `probe_ssl_earliest_cert_expiry`, etc.) avec `honor_labels = true` afin de conserver le label `instance` personnalisé.
4. **`prometheus.remote_write.metrics_service`** : transmet les séries temporelles vers Grafana Cloud.

## 2. Prérequis et points de vigilance

* **`honor_labels = true`** : indispensable sur `prometheus.scrape` pour éviter que le scraper n'écrase le label `instance` personnalisé (`ldaps://<fqdn>:636`) par le nom interne de la cible (`samba-ad-ldaps-ad1` / `ad2`).
* **Nom du composant `remote_write`** : vérifier le nom exact du bloc `prometheus.remote_write` existant dans `/etc/alloy/config.alloy` (`prometheus.remote_write.metrics_service.receiver`).
* **Correspondance du module Blackbox** : le nom déclaré sous `modules:` dans `/etc/alloy/blackbox.yml` (`ldaps`) doit correspondre exactement à l'attribut `module = "ldaps"` dans `/etc/alloy/config.alloy`.
* **Permissions des fichiers de logs (`/var/log/...`)** : le service `alloy` s'exécute sous un compte non-root (`alloy`). Les journaux restreints (`/var/log/sudo.log`, `/var/log/boot.log`, `/var/log/fail2ban.log`, `/var/log/waptservice.log`) doivent être lisibles par le groupe concerné (géré via Rudder) afin d'éviter les erreurs `permission denied`.

## 3. Configuration Blackbox (`/etc/alloy/blackbox.yml`)

Créer ou vérifier le fichier `/etc/alloy/blackbox.yml` sur les serveurs concernés :

```yaml
modules:
  ldaps:
    prober: tcp
    timeout: 5s
    tcp:
      tls: true
      tls_config:
        insecure_skip_verify: false
```

Appliquer les propriétaires et permissions adaptés au service Alloy :

```bash
sudo chown root:alloy /etc/alloy/blackbox.yml
sudo chmod 640 /etc/alloy/blackbox.yml
```

## 4. Configuration Grafana Alloy (`/etc/alloy/config.alloy`)

### 4.1 Option A : Configuration centralisée (depuis un serveur sonde pour `plad1` et `plad2`)

```alloy
prometheus.exporter.blackbox "ldaps" {
  config_file = "/etc/alloy/blackbox.yml"

  target {
    name    = "samba-ad-ldaps-ad1"
    address = "plad1.ldap.abest.ovh:636"
    module  = "ldaps"
  }

  target {
    name    = "samba-ad-ldaps-ad2"
    address = "plad2.ldap.abest.ovh:636"
    module  = "ldaps"
  }
}

discovery.relabel "blackbox_ldaps" {
  targets = prometheus.exporter.blackbox.ldaps.targets

  rule {
    source_labels = ["__param_target"]
    regex         = "(.+)"
    replacement   = "ldaps://$1"
    target_label  = "instance"
  }
}

prometheus.scrape "blackbox_ldaps" {
  targets      = discovery.relabel.blackbox_ldaps.output
  honor_labels = true
  forward_to   = [prometheus.remote_write.metrics_service.receiver]
}
```

### 4.2 Option B : Configuration locale par serveur

* **Sur `plad1`** : conserver uniquement le bloc `target` de `plad1.ldap.abest.ovh:636` dans `prometheus.exporter.blackbox "ldaps"`, tout en gardant `discovery.relabel "blackbox_ldaps"` et `prometheus.scrape "blackbox_ldaps"` identiques.
* **Sur `plad2`** : conserver uniquement le bloc `target` de `plad2.ldap.abest.ovh:636` dans `prometheus.exporter.blackbox "ldaps"`, tout en gardant `discovery.relabel "blackbox_ldaps"` et `prometheus.scrape "blackbox_ldaps"` identiques.

## 5. Gestion des droits sur les journaux système (Rudder)

Pour éviter les erreurs `open /var/log/...: permission denied` sur les fichiers sensibles collectés par l'intégration système :

1. Ouvrir la politique **File permissions** dans Rudder.
2. Cibler les fichiers restreints (`/var/log/sudo.log`, `/var/log/boot.log`, `/var/log/fail2ban.log`, `/var/log/waptservice.log`).
3. Cocher **Set file group** (groupe lu par `alloy`, ex. `adm`) et **Set file mode** avec **Read** activé pour **Group** (`0640`).

## 6. Rechargement et vérifications locales

Recharger la configuration d'Alloy et vérifier l'évaluation des composants dans les journaux :

```bash
sudo systemctl reload alloy
sudo journalctl -u alloy -n 50 --no-pager | grep -i -E "ldaps|blackbox|error|warn"
```

Contrôler directement la validité et les dates d'expiration des certificats TLS exposés sur le port `636` :

```bash
# Contrôle de plad1
openssl s_client -connect plad1.ldap.abest.ovh:636 -servername plad1.ldap.abest.ovh </dev/null | openssl x509 -noout -dates

# Contrôle de plad2
openssl s_client -connect plad2.ldap.abest.ovh:636 -servername plad2.ldap.abest.ovh </dev/null | openssl x509 -noout -dates
```

## 7. Exploitation et alertes dans Grafana Cloud

### 7.1 Requêtes PromQL (Explore / Dashboards)

* **Disponibilité TLS des sondes (`1` = OK, `0` = échec)** :

  ```promql
  probe_success{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"}
  ```

* **Nombre de jours restants avant expiration du certificat** :

  ```promql
  (probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400
  ```

### 7.2 Seuils d'alerte recommandés

Dans **Alerting > Alert rules > New alert rule**, configurer les conditions suivantes :

* **Alerte Warning (renouvellement proche)** :

  ```promql
  (probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400 < 30
  ```

* **Alerte Critique (expiration imminente ou service inaccessible)** :

  ```promql
  (probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400 < 7
  ```
  ou
  ```promql
  probe_success{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} == 0
  ```
