# Supervision des certificats TLS LDAPS avec Grafana Alloy et Grafana Cloud

Ce document décrit la procédure complète de mise en place, de vérification et d'exploitation de la supervision des certificats TLS sur le port **636** (`LDAPS`) pour les serveurs **plad1** (`plad1.ldap.abest.ovh:636`) et **plad2** (`plad2.ldap.abest.ovh:636`) à l'aide de **Grafana Alloy** (`prometheus.exporter.blackbox`) et **Grafana Cloud**.

---

## 1. Architecture de collecte

Le flux de collecte sur chaque serveur suit le chaînage suivant :

1. **`prometheus.exporter.blackbox "ldaps"`** : exécute une sonde TCP avec handshake TLS sur le port `636` en s'appuyant sur `/etc/alloy/blackbox.yml`.
2. **`prometheus.scrape "ldaps_scrape"`** : collecte les métriques exposées par l'exporter Blackbox (`probe_success`, `probe_ssl_earliest_cert_expiry`, etc.).
3. **`prometheus.relabel "ldaps_instance"`** : réécrit le label `instance` pour afficher le format explicite `ldaps://<fqdn>:636`.
4. **`prometheus.remote_write.metrics_service`** : transmet les séries temporelles vers Grafana Cloud.

---

## 2. Prérequis et points de vigilance

* **Nom du composant `remote_write`** : vérifier le nom exact du bloc `prometheus.remote_write` existant dans `/etc/alloy/config.alloy` (dans notre environnement : `prometheus.remote_write.metrics_service.receiver`). Une référence inexistante empêche le rechargement d'Alloy.
* **Correspondance du module Blackbox** : le nom déclaré sous `modules:` dans `/etc/alloy/blackbox.yml` (`ldaps`) doit correspondre exactement à l'attribut `module = "ldaps"` dans `/etc/alloy/config.alloy`.
* **Chaînage `forward_to`** : `prometheus.scrape "ldaps_scrape"` doit pointer vers `prometheus.relabel.ldaps_instance.receiver`, et seul `prometheus.relabel "ldaps_instance"` doit pointer vers `prometheus.remote_write.metrics_service.receiver`.
* **Permissions des fichiers de logs (`/var/log/...`)** : le service `alloy` s'exécute avec un compte non-root (`alloy`). Les journaux restreints (`/var/log/sudo.log`, `/var/log/boot.log`, `/var/log/fail2ban.log`, `/var/log/waptservice.log`) doivent avoir la lecture autorisée pour le groupe concerné (géré via Rudder) afin d'éviter les erreurs `permission denied` dans les logs du service.

---

## 3. Configuration Blackbox (`/etc/alloy/blackbox.yml`)

Créer le fichier `/etc/alloy/blackbox.yml` sur **plad1** et **plad2** :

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

---

## 4. Configuration Grafana Alloy (`/etc/alloy/config.alloy`)

### 4.1 Configuration pour `plad1`

Ajouter ces blocs dans `/etc/alloy/config.alloy` :

```alloy
prometheus.exporter.blackbox "ldaps" {
  config_file = "/etc/alloy/blackbox.yml"

  target {
    name    = "samba-ad-ldaps-ad1"
    address = "plad1.ldap.abest.ovh:636"
    module  = "ldaps"
  }
}

prometheus.scrape "ldaps_scrape" {
  targets    = prometheus.exporter.blackbox.ldaps.targets
  forward_to = [prometheus.relabel.ldaps_instance.receiver]
}

prometheus.relabel "ldaps_instance" {
  forward_to = [prometheus.remote_write.metrics_service.receiver]

  rule {
    source_labels = ["instance"]
    regex         = "(.+)"
    replacement   = "ldaps://$1"
    target_label  = "instance"
  }
}
```

### 4.2 Configuration pour `plad2`

Ajouter ces blocs dans `/etc/alloy/config.alloy` sur `plad2` :

```alloy
prometheus.exporter.blackbox "ldaps" {
  config_file = "/etc/alloy/blackbox.yml"

  target {
    name    = "samba-ad-ldaps-ad2"
    address = "plad2.ldap.abest.ovh:636"
    module  = "ldaps"
  }
}

prometheus.scrape "ldaps_scrape" {
  targets    = prometheus.exporter.blackbox.ldaps.targets
  forward_to = [prometheus.relabel.ldaps_instance.receiver]
}

prometheus.relabel "ldaps_instance" {
  forward_to = [prometheus.remote_write.metrics_service.receiver]

  rule {
    source_labels = ["instance"]
    regex         = "(.+)"
    replacement   = "ldaps://$1"
    target_label  = "instance"
  }
}
```

---

## 5. Gestion des droits sur les journaux système (Rudder)

Pour éviter les erreurs `open /var/log/...: permission denied` sur les fichiers sensibles collectés par l'intégration système :

1. Ouvrir la politique **File permissions** dans Rudder.
2. Cibler les fichiers restreints (`/var/log/sudo.log`, `/var/log/boot.log`, `/var/log/fail2ban.log`, `/var/log/waptservice.log`).
3. Cocher **Set file group** (groupe lu par `alloy`, ex. `adm`) et **Set file mode** avec **Read** activé pour **Group** (`0640`).

---

## 6. Rechargement et vérifications locales

Sur chaque serveur (`plad1` et `plad2`), recharger la configuration d'Alloy et vérifier les journaux :

```bash
sudo systemctl reload alloy
sudo journalctl -u alloy -n 50 --no-pager | grep -i -E "ldaps|blackbox|error|warn"
```

Contrôler directement la validité et les dates du certificat TLS exposé sur le port `636` :

```bash
# Sur plad1
openssl s_client -connect plad1.ldap.abest.ovh:636 -servername plad1.ldap.abest.ovh </dev/null | openssl x509 -noout -dates

# Sur plad2
openssl s_client -connect plad2.ldap.abest.ovh:636 -servername plad2.ldap.abest.ovh </dev/null | openssl x509 -noout -dates
```

---

## 7. Exploitation et alertes dans Grafana Cloud

### 7.1 Requêtes PromQL (Explore / Dashboards)

* **Disponibilité TLS de la sonde (`1` = OK, `0` = échec)** :
  ```promql
  probe_success{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"}
  ```

* **Nombre de jours restants avant expiration du certificat** :
  ```promql
  (probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400
  ```

### 7.2 Seuils d'alerte recommandés

Dans **Alerting > Alert rules > New alert rule**, configurer les conditions suivantes sur les requêtes ci-dessus :

* **Alerte Warning (renouvellement proche)** : `(probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400 < 30`
* **Alerte Critique (expiration imminente ou service inaccessible)** : `(probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400 < 7` ou `probe_success{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} == 0`
