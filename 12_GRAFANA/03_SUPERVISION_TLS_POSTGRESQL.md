# Supervision du certificat TLS PostgreSQL sur `plbastion` avec Grafana Alloy

Ce document décrit la configuration de la supervision du certificat TLS PostgreSQL depuis **plbastion** vers **Grafana Cloud** à l'aide de **Grafana Alloy** (`prometheus.exporter.blackbox`), avec réécriture du label `instance` au format `postgres://<hôte>:<port>`.

---

## 1. Point technique sur `blackbox.yml` (évite les erreurs YAML)

Dans la version de `blackbox_exporter` embarquée dans Grafana Alloy sur `plbastion`, les champs `starttls` et `expect_bytes` ne sont pas reconnus sous `tcp:` (`yaml: unmarshal errors`). Pour éviter tout blocage au rechargement de la configuration, utilisez un module `tcp` avec `tls: true` :

```yaml
modules:
  postgres_tls:
    prober: tcp
    timeout: 5s
    tcp:
      tls: true
      tls_config:
        insecure_skip_verify: false
        # Si le certificat est auto-signé ou signé par une CA privée non présente dans le magasin système :
        # insecure_skip_verify: true
```

> **Note :** Si PostgreSQL exige une négociation SSL applicative (`SSLRequest` / `S`) que le sondeur TCP direct n'aboutit pas (`probe_success = 0`), la solution alternative la plus fiable consiste à contrôler directement la date d'expiration de `server.crt` côté serveur PostgreSQL (`ssl_cert_file = 'server.crt'`).

---

## 2. Configuration Grafana Alloy (`/etc/alloy/config.alloy`) sur `plbastion`

Ajoutez ou mettez à jour les blocs suivants dans `/etc/alloy/config.alloy` (en adaptant `address` et `name` à votre cible PostgreSQL, et en vérifiant `prometheus.remote_write.metrics_service.receiver`) :

```alloy
prometheus.exporter.blackbox "postgres" {
  config_file = "/etc/alloy/blackbox.yml"

  target {
    name    = "pg-prod-01"
    address = "pg01.abest.ovh:5432"
    module  = "postgres_tls"
  }
}

discovery.relabel "blackbox_postgres" {
  targets = prometheus.exporter.blackbox.postgres.targets

  rule {
    source_labels = ["__param_target"]
    regex         = "(.+)"
    replacement   = "postgres://$1"
    target_label  = "instance"
  }
}

prometheus.scrape "blackbox_postgres" {
  targets      = discovery.relabel.blackbox_postgres.output
  honor_labels = true
  forward_to   = [prometheus.remote_write.metrics_service.receiver]
}
```

---

## 3. Droits et rechargement sur `plbastion`

Vérifiez que l'utilisateur `alloy` peut lire `/etc/alloy/blackbox.yml`, rechargez le service et contrôlez les journaux :

```bash
sudo chown root:alloy /etc/alloy/blackbox.yml
sudo chmod 640 /etc/alloy/blackbox.yml
sudo systemctl reload alloy
sudo journalctl -u alloy -n 30 --no-pager | grep -i -E "postgres|blackbox|error|warn"
```

---

## 4. Vérifications et requêtes PromQL dans Grafana Cloud

### Tester la négociation SSL côté serveur PostgreSQL
```bash
openssl s_client -starttls postgres -connect pg01.abest.ovh:5432 -servername pg01.abest.ovh </dev/null
```

### Requêtes dans Grafana Cloud (`Explore`)
* **État de la sonde (`1` = OK)** :
  ```promql
  probe_success{instance=~"postgres://.*"}
  ```

* **Nombre de jours restants avant expiration** :
  ```promql
  (probe_ssl_earliest_cert_expiry{instance=~"postgres://.*"} - time()) / 86400
  ```

* **Seuil d'alerte recommandé** : `< 30` jours (avertissement) et `< 7` jours (critique) ou `probe_success == 0`.
