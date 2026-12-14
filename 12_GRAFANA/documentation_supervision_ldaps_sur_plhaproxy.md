# Supervision des certificats LDAPS depuis plhaproxy

Ce document décrit l'ajout de la sonde **LDAPS** (port **636**) sur **plhaproxy** pour surveiller les certificats TLS de **plad1** (`plad1.ldap.abest.ovh:636`) et **plad2** (`plad2.ldap.abest.ovh:636`) via **Grafana Alloy** et **Grafana Cloud**, en conservant les modules HTTP existants dans `/etc/alloy/blackbox.yml`.

## 1. Point clé sur `/etc/alloy/blackbox.yml` de `plhaproxy`

Actuellement, `/etc/alloy/blackbox.yml` sur `plhaproxy` déclare uniquement les modules HTTP `http_2xx` et `http_rudder`. Comme le bloc `prometheus.exporter.blackbox "ldaps"` référence `module = "ldaps"`, il **faut** ajouter le module `ldaps` (`prober: tcp` avec `tls: true`) dans `/etc/alloy/blackbox.yml`, sinon Blackbox ne trouvera pas le module.

---

## 2. Mise à jour de `/etc/alloy/blackbox.yml` sur `plhaproxy`

Ajouter le module `ldaps` sous `modules:` tout en conservant `http_2xx` et `http_rudder` :

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      method: GET
      preferred_ip_protocol: ip4
      valid_status_codes: []
      tls_config:
        insecure_skip_verify: false

  http_rudder:
    prober: http
    timeout: 10s
    http:
      method: GET
      preferred_ip_protocol: ip4
      enable_http2: false
      valid_status_codes: [200, 302]
      follow_redirects: false
      tls_config:
        server_name: rudder.abest.ovh
        insecure_skip_verify: true

  ldaps:
    prober: tcp
    timeout: 5s
    tcp:
      tls: true
      tls_config:
        insecure_skip_verify: false
```

Vérifier les permissions de lecture pour le service Alloy :

```bash
sudo chown root:alloy /etc/alloy/blackbox.yml
sudo chmod 640 /etc/alloy/blackbox.yml
```

---

## 3. Configuration Alloy sur `plhaproxy` (`/etc/alloy/config.alloy`)

Ajouter les blocs suivants dans `/etc/alloy/config.alloy` sur `plhaproxy` (en vérifiant que le composant `prometheus.remote_write.metrics_service.receiver` existe bien dans votre configuration) :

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

---

## 4. Rechargement et vérifications sur `plhaproxy`

Recharger Alloy et vérifier qu'aucune erreur n'apparaît sur les composants `ldaps` ou `blackbox` :

```bash
sudo systemctl reload alloy
sudo journalctl -u alloy -n 50 --no-pager | grep -i -E "ldaps|blackbox|error|warn"
```

Tester la connectivité TLS et la validité des certificats sur le port `636` depuis `plhaproxy` :

```bash
openssl s_client -connect plad1.ldap.abest.ovh:636 -servername plad1.ldap.abest.ovh </dev/null | openssl x509 -noout -dates
openssl s_client -connect plad2.ldap.abest.ovh:636 -servername plad2.ldap.abest.ovh </dev/null | openssl x509 -noout -dates
```

---

## 5. Requêtes PromQL dans Grafana Cloud

* **État des sondes LDAPS (`1` = OK)** :
  ```promql
  probe_success{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"}
  ```

* **Jours restants avant expiration des certificats** :
  ```promql
  (probe_ssl_earliest_cert_expiry{instance=~"ldaps://plad[12]\\.ldap\\.abest\\.ovh:636"} - time()) / 86400
  ```