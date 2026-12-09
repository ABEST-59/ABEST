# Supervision PostgreSQL (base Rudder) avec Grafana Alloy et `pg_stat_statements`

Ce document décrit la procédure complète de préparation et de mise en production pour superviser la base PostgreSQL **Rudder** (`postgres-rudder.abest.ovh:5432`) via **Grafana Alloy** et l'extension `pg_stat_statements`.

---

## 1. Préparation de l'instance PostgreSQL

### 1.1 Lister les bases et localiser la configuration
Connectez-vous sur le serveur PostgreSQL (`plbdd0` ou l'hôte cible) et vérifiez les bases existantes ainsi que l'emplacement des fichiers de configuration :

```bash
sudo -u postgres psql -c "\l"
sudo -u postgres psql -c "SHOW config_file;" -c "SHOW hba_file;"
```

### 1.2 Configurer `postgresql.conf` et redémarrer PostgreSQL
Ajoutez ou mettez à jour les paramètres suivants dans `postgresql.conf` (ex. `/var/lib/pgsql/data/postgresql.conf` ou `/etc/postgresql/<version>/main/postgresql.conf`) :

```ini
shared_preload_libraries = 'pg_stat_statements'
compute_query_id = on
pg_stat_statements.track = all
track_activity_query_size = 4096
```

Vérifiez qu'aucune surcharge (dans `postgresql.auto.conf` ou plus bas dans `postgresql.conf`) ou ligne commentée ne fausse ces valeurs, puis **redémarrez** le service PostgreSQL (`shared_preload_libraries` et `track_activity_query_size` nécessitent un redémarrage) :

```bash
systemctl restart postgresql
# ou selon l'OS / la version :
# systemctl restart postgresql-<version>
```

Contrôlez la prise en compte des paramètres :

```bash
sudo -u postgres psql -c "SELECT name, setting, source, sourcefile FROM pg_settings WHERE name IN ('shared_preload_libraries', 'compute_query_id', 'pg_stat_statements.track', 'track_activity_query_size');"
```

### 1.3 Configurer l'accès réseau dans `pg_hba.conf`
Autorisez l'utilisateur de supervision (`grafana`) depuis l'adresse IP ou le sous-réseau de la machine exécutant Grafana Alloy. Pour une connexion sans TLS (`sslmode=disable`), utilisez `host` (et non `hostssl`) :

```text
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    rudder          grafana         <ALLOY_IP_OR_CIDR>      scram-sha-256
```

Rechargez la configuration et vérifiez l'absence d'erreur de syntaxe ou de règle :

```bash
sudo -u postgres psql -c "SELECT pg_reload_conf();"
sudo -u postgres psql -c "SELECT line_number, type, database, user_name, address, auth_method, error FROM pg_hba_file_rules WHERE user_name = 'grafana';"
```

### 1.4 Créer l'extension, le rôle et valider les privilèges
Exécutez le bloc SQL sur la base `rudder` :

```bash
sudo -u postgres psql -d rudder <<'EOF'
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

CREATE USER grafana WITH PASSWORD '<PASSWORD>';
GRANT pg_monitor TO grafana;
GRANT pg_read_all_stats TO grafana;
GRANT pg_read_all_data TO grafana;

-- Évite que les requêtes de collecte du rôle polluent pg_stat_statements
ALTER ROLE grafana SET pg_stat_statements.track = 'none';

SHOW compute_query_id;
SHOW pg_stat_statements.track;
SHOW track_activity_query_size;

SELECT pg_has_role('grafana', 'pg_monitor', 'MEMBER') AS has_pg_monitor;
SELECT pg_has_role('grafana', 'pg_read_all_stats', 'MEMBER') AS has_pg_read_all_stats;
SELECT pg_has_role('grafana', 'pg_read_all_data', 'MEMBER') AS has_pg_read_all_data;

SELECT * FROM pg_stat_statements LIMIT 1;
EOF
```

---

## 2. Préparation du fichier secret DSN sur la machine Alloy

### 2.1 Écrire le DSN sans retour à la ligne (`\n`)
Un caractère de fin de ligne `\n` dans le fichier DSN provoque une erreur de parsing URL (`net/url: invalid control character in URL`) au démarrage d'Alloy. Écrivez `/etc/alloy/secrets/dsn` avec `printf '%s'` :

```bash
mkdir -p /etc/alloy/secrets
printf '%s' 'postgresql://grafana:<PASSWORD>@postgres-rudder.abest.ovh:5432/rudder?sslmode=disable' > /etc/alloy/secrets/dsn
```

> **Note de sécurité :** ne committez jamais un mot de passe en clair dans Git. Conservez `<PASSWORD>` comme espace réservé dans la documentation.

### 2.2 Appliquer les droits `alloy:alloy` et `0600`
Restreignez l'accès au répertoire et au fichier secret au seul utilisateur `alloy` (et `root`) :

```bash
chown -R alloy:alloy /etc/alloy/secrets
chmod 0700 /etc/alloy/secrets
chmod 0600 /etc/alloy/secrets/dsn
```

Vérifiez les permissions et l'absence de saut de ligne :

```bash
ls -la /etc/alloy/secrets/dsn
wc -l /etc/alloy/secrets/dsn
```

- `ls -la` doit afficher `-rw------- 1 alloy alloy`.
- `wc -l` doit afficher `0`.

---

## 3. Configuration Grafana Alloy (`/etc/alloy/config.alloy`)

Ajoutez ou adaptez le pipeline suivant dans `/etc/alloy/config.alloy` (en sécurisant l'URL avec `trimspace(...)`) :

```alloy
local.file "postgres_secret_rudder" {
        filename  = "/etc/alloy/secrets/dsn"
        is_secret = true
}

prometheus.exporter.postgres "postgres_rudder" {
        data_source_names  = [trimspace(local.file.postgres_secret_rudder.content)]
        enabled_collectors = ["database", "locks", "postmaster", "stat_bgwriter", "stat_statements", "stat_user_tables"]

        stat_statements {
                exclude_users = ["grafana"]
        }

        autodiscovery {
                enabled = false
        }
}

database_observability.postgres "postgres_rudder" {
        data_source_name  = trimspace(local.file.postgres_secret_rudder.content)
        forward_to        = [loki.relabel.database_observability_postgres_rudder.receiver]
        targets           = prometheus.exporter.postgres.postgres_rudder.targets
        enable_collectors = ["query_details", "query_samples", "schema_details", "explain_plans"]
        exclude_databases = ["postgres"]
}

loki.relabel "database_observability_postgres_rudder" {
        forward_to = [loki.write.grafana_cloud_loki.receiver]
}

discovery.relabel "database_observability_postgres_rudder" {
        targets = database_observability.postgres.postgres_rudder.targets

        rule {
                target_label = "job"
                replacement  = "integrations/grafana"
        }

        rule {
                source_labels = ["instance"]
                target_label  = "dsn"
        }
}

prometheus.scrape "database_observability_postgres_rudder" {
        targets    = discovery.relabel.database_observability_postgres_rudder.output
        forward_to = [prometheus.remote_write.metrics_service.receiver]
}
```

### Validation et démarrage du service
Le service systemd s'appelle `alloy` :

```bash
alloy fmt /etc/alloy/config.alloy
systemctl restart alloy
systemctl status alloy --no-pager
```

---

## 4. Points de contrôle et dépannage rapide

| Point de contrôle | Commande de vérification | Résultat attendu |
| :--- | :--- | :--- |
| Chargement `pg_stat_statements` | `sudo -u postgres psql -c "SHOW shared_preload_libraries;"` | `pg_stat_statements` (sans erreur `must be loaded via shared_preload_libraries`) |
| Rôles de supervision | `sudo -u postgres psql -c "SELECT pg_has_role('grafana', 'pg_monitor', 'MEMBER');"` | `t` |
| Droits fichier DSN | `ls -la /etc/alloy/secrets/dsn` | `-rw------- 1 alloy alloy` |
| Pas de `\n` dans le DSN | `wc -l /etc/alloy/secrets/dsn` | `0` |
| État du service Alloy | `systemctl status alloy --no-pager` | `active (running)` |

En cas d'échec au démarrage d'Alloy (`status=1/FAILURE`), consultez en priorité :

```bash
journalctl -u alloy -n 50 --no-pager
cat /etc/systemd/system/alloy.service.d/env.conf
```
