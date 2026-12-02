# Synthèse des Configurations `firewalld`

> **Rappel technique :** La commande `sudo firewall-cmd --list` n'existe pas dans `firewalld`. Utilisez `--list-all`, `--list-ports` ou `--list-rich-rules`.
>
> **Méthodologie appliquée :**
>
> 1. **Suppression préalable (`remove`) :** retrait des anciennes `rich rules` ciblées et des ouvertures globales de ports (runtime + permanent).
>
> 2. **Injection :** ajout des nouvelles `rich rules` restreintes par IP source ou par sous-réseau VLAN.
>
> 3. **Persistance et contrôle :** `--runtime-to-permanent`, `--reload` et vérification via `--list-all` et `--permanent --list-all`.

## Table de correspondance des hôtes

| Nom d'hôte | Adresse IP | Rôle / Périmètre | 
| ----- | ----- | ----- | 
| **`pmadm`** | `10.10.30.50` | Administration | 
| **`plrudder`** | `10.10.40.10` | Gestion de configuration / Automatisation (Rudder) | 
| **`plbastion`** | `10.10.40.12` | Bastion / Teleport | 
| **`plartex`** | `10.10.40.14` | Serveur applicatif (`artex` sur `8787/tcp`) | 
| **`plwmanager`** | `10.10.40.30` | Manager Wazuh (`1514/tcp`, `1515/tcp`, `55000/tcp`) | 
| **`plwdashboard`** | `10.10.40.40` | Dashboard Web Wazuh (`443/tcp`) | 
| **`plbdd0`** | `10.10.50.10` | Base de données PostgreSQL | 
| **`plbdd2`** | `10.10.50.12` | Base de données PostgreSQL | 
| **`plbdd4`** | `10.10.50.14` | Base de données PostgreSQL | 
| **`plbdd6`** | `10.10.50.16` | Base de données PostgreSQL | 
| **`pliam`** | `10.10.60.10` | Gestion des identités (IAM) | 
| **`plad1` / `plad2`** | `10.10.30.10` / `10.10.30.12` | Contrôleurs de domaine Active Directory | 
| **`plmistral`** | `10.10.30.14` | Serveur LLM / API (`11434/tcp`) | 

## Matrice récapitulative des flux autorisés

| Machine cible | IP cible | Port(s) / Protocole(s) | Source(s) autorisée(s) | État / Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| **`plbdd0`** | `10.10.50.10` | `5432/tcp` | `plrudder` (`10.10.40.10`) | Validé (`rich` rule active, `ports:` vide) | 
| **`plbdd2`** | `10.10.50.12` | `5432/tcp` | `plbastion` (`10.10.40.12`) | Validé (`rich rule` active, `ports:` vide) | 
| **`plbdd4`** | `10.10.50.14` | `5432/tcp` | `plartex` (`10.10.40.14`) | Validé (`rich rule` active, `ports:` vide) | 
| **`plbdd6`** | `10.10.50.16` | `5432/tcp` | `pliam` (`10.10.60.10`) | Validé (`rich rule` active, `ports:` vide) | 
| **`plad1` / `plad2`** | `10.10.30.10` / `10.10.30.12` | `53`, `88`, `135`, `389`, `445`, `464`, `636`, `3268`, `3269`, `50000-55000` | VLAN `10.10.20.0/24` à `10.10.70.0/24` | Validé sur `plad1` (`84 rich rules`, `ports:` vide). À vérifier/aligner sur `plad2`. | 
| **`plmistral`** | `10.10.30.14` | `11434/tcp` | `plartex` (`10.10.40.14`) | Validé (`rich rule` active, `ports:` vide) | 
| **`plartex`** | `10.10.40.14` | `8787/tcp` | `pmadm` (`10.10.30.50`), `plbastion` (`10.10.40.12`) | Validé (`2 rich rules` actives, exposé via Teleport `artex.bastion.abest.ovh`, `env: PRD`) | 
| **`plwmanager`** | `10.10.40.30` | `1514/tcp`, `1515/tcp` ; `55000/tcp` | VLAN `10.10.20.0/24` à `10.10.70.0/24` (agents) ; `plwdashboard` (`10.10.40.40`) (API) | **À durcir :** `1514/tcp`, `1515/tcp`, `55000/tcp` ouverts globalement (`13 rich rules` attendues, `ports:` vide) | 
| **`plwdashboard`** | `10.10.40.40` | `443/tcp` | `pmadm` (`10.10.30.50`), `plbastion` (`10.10.40.12`) | **À corriger :** `2 rich rules` actives, mais `ports: 443/tcp` global encore présent | 

## Détail des commandes par machine

### 1. `plbdd0` (`10.10.50.10`)

* **Flux :** `plrudder` (`10.10.40.10`) $\rightarrow$ `5432/tcp` (PostgreSQL)

* **État :** Validé (`rich rule` active, `ports:` vide).

```bash
# Contrôle de cohérence runtime / permanent
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --list-all
```

### 2. `plbdd2` (`10.10.50.12`)

* **Flux :** `plbastion` (`10.10.40.12`) $\rightarrow$ `5432/tcp` (PostgreSQL)

* **État :** Validé (`rich rule` active, `ports:` vide).

```bash
# 1. Remove (ancienne rich rule éventuelle + ouverture globale 5432/tcp)
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --remove-port=5432/tcp
sudo firewall-cmd --permanent --remove-port=5432/tcp

# 2. Injection (rich rule pour plbastion / 10.10.40.12)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="5432" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 3. `plbdd4` (`10.10.50.14`)

* **Flux :** `plartex` (`10.10.40.14`) $\rightarrow$ `5432/tcp` (PostgreSQL)

* **État :** Validé (`rich rule` active, `ports:` vide).

```bash
# 1. Remove (ancienne rich rule éventuelle + ouverture globale 5432/tcp)
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.40.14" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.40.14" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --remove-port=5432/tcp
sudo firewall-cmd --permanent --remove-port=5432/tcp

# 2. Injection (rich rule pour plartex / 10.10.40.14)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.40.14" port port="5432" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 4. `plbdd6` (`10.10.50.16`)

* **Flux :** `pliam` (`10.10.60.10`) $\rightarrow$ `5432/tcp` (PostgreSQL)

* **État :** Validé (`rich rule` active, `ports:` vide).

```bash
# 1. Remove (ancienne rich rule éventuelle + ouverture globale 5432/tcp)
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.60.10" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.60.10" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --remove-port=5432/tcp
sudo firewall-cmd --permanent --remove-port=5432/tcp

# 2. Injection (rich rule pour pliam / 10.10.60.10)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.60.10" port port="5432" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 5. `plad1` et `plad2` (`10.10.30.10` / `10.10.30.12`)

* **Flux :** Filtrage par VLAN (`10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24`, `10.10.50.0/24`, `10.10.60.0/24`, `10.10.70.0/24`)

* **Ports :** `53/tcp`, `53/udp`, `88/tcp`, `88/udp`, `135/tcp`, `389/tcp`, `389/udp`, `445/tcp`, `464/tcp`, `464/udp`, `636/tcp`, `3268/tcp`, `3269/tcp`, `50000-55000/tcp`

* **État :** Validé sur `plad1` (`ports:` vide, **84 `rich rules`** actives = $6 \text{ VLAN} \times 14 \text{ entrées}$). À vérifier ou appliquer à l'identique sur `plad2`.

```bash
PORTS="53/tcp 53/udp 88/tcp 88/udp 135/tcp 389/tcp 389/udp 445/tcp 464/tcp 464/udp 636/tcp 3268/tcp 3269/tcp 50000-55000/tcp"
VLANS="10.10.20.0/24 10.10.30.0/24 10.10.40.0/24 10.10.50.0/24 10.10.60.0/24 10.10.70.0/24"

# 1. Remove (anciennes rich rules VLAN + ouvertures globales des ports)
for net in $VLANS; do
  for p in $PORTS; do
    port_val="${p%/*}"
    proto_val="${p#*/}"
    sudo firewall-cmd --remove-rich-rule="rule family=\"ipv4\" source address=\"${net}\" port port=\"${port_val}\" protocol=\"${proto_val}\" accept"
    sudo firewall-cmd --permanent --remove-rich-rule="rule family=\"ipv4\" source address=\"${net}\" port port=\"${port_val}\" protocol=\"${proto_val}\" accept"
  done
done

for p in $PORTS; do
  sudo firewall-cmd --remove-port="$p"
  sudo firewall-cmd --permanent --remove-port="$p"
done

# 2. Injection (84 rich rules par VLAN)
for net in $VLANS; do
  for p in $PORTS; do
    port_val="${p%/*}"
    proto_val="${p#*/}"
    sudo firewall-cmd --add-rich-rule="rule family=\"ipv4\" source address=\"${net}\" port port=\"${port_val}\" protocol=\"${proto_val}\" accept"
  done
done

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
sudo firewall-cmd --list-rich-rules | wc -l
```

### 6. `plmistral` (`10.10.30.14`)

* **Flux :** `plartex` (`10.10.40.14`) $\rightarrow$ `11434/tcp`

* **État :** Validé (`rich rule` active, `ports:` vide).

```bash
# 1. Remove (ancienne rich rule éventuelle + ouverture globale 11434/tcp)
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.40.14" port port="11434" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.40.14" port port="11434" protocol="tcp" accept'
sudo firewall-cmd --remove-port=11434/tcp
sudo firewall-cmd --permanent --remove-port=11434/tcp

# 2. Injection (rich rule pour plartex / 10.10.40.14)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.40.14" port port="11434" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 7. `plartex` (`10.10.40.14`)

* **Flux :** `pmadm` (`10.10.30.50`) et `plbastion` (`10.10.40.12`) $\rightarrow$ `8787/tcp`

* **Configuration Teleport (`app_service`) :**

  * `name: artex`

  * `uri: "http://10.10.40.14:8787/"`

  * `public_addr: "artex.bastion.abest.ovh"`

  * `env: PRD`

* **État :** Validé (`2 rich rules` actives, `ports:` vide).

```bash
# 1. Remove (anciennes rich rules + ouverture globale 8787/tcp)
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.30.50" port port="8787" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.30.50" port port="8787" protocol="tcp" accept'
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="8787" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="8787" protocol="tcp" accept'
sudo firewall-cmd --remove-port=8787/tcp
sudo firewall-cmd --permanent --remove-port=8787/tcp

# 2. Injection (rich rules pour pmadm 10.10.30.50 et plbastion 10.10.40.12)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.30.50" port port="8787" protocol="tcp" accept'
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="8787" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 8. `plwmanager` (`10.10.40.30`)

* **Flux :**
  * Agents Wazuh (`1514/tcp`, `1515/tcp`) $\leftarrow$ VLAN `10.10.20.0/24` à `10.10.70.0/24`
  * API Wazuh (`55000/tcp`) $\leftarrow$ `plwdashboard` (`10.10.40.40`)

* **État :** `1514/tcp`, `1515/tcp` et `55000/tcp` actuellement ouverts globalement dans `ports:`. Attendu : `ports:` vide et **13 `rich rules`** actives (12 règles VLAN sur `1514/tcp` et `1515/tcp` + 1 règle `55000/tcp` pour `10.10.40.40`).

```bash
VLANS="10.10.20.0/24 10.10.30.0/24 10.10.40.0/24 10.10.50.0/24 10.10.60.0/24 10.10.70.0/24"
AGENT_PORTS="1514 1515"

# 1. Remove (ouvertures globales + éventuelles rich rules existantes)
for p in 1514/tcp 1515/tcp 55000/tcp; do
  sudo firewall-cmd --remove-port="$p"
  sudo firewall-cmd --permanent --remove-port="$p"
done

for net in $VLANS; do
  for p in $AGENT_PORTS; do
    sudo firewall-cmd --remove-rich-rule="rule family=\"ipv4\" source address=\"${net}\" port port=\"${p}\" protocol=\"tcp\" accept"
    sudo firewall-cmd --permanent --remove-rich-rule="rule family=\"ipv4\" source address=\"${net}\" port port=\"${p}\" protocol=\"tcp\" accept"
  done
done

sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.40.40" port port="55000" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.40.40" port port="55000" protocol="tcp" accept'

# 2. Injection :
# - Ports 1514/tcp et 1515/tcp pour les VLAN (agents Wazuh)
for net in $VLANS; do
  for p in $AGENT_PORTS; do
    sudo firewall-cmd --add-rich-rule="rule family=\"ipv4\" source address=\"${net}\" port port=\"${p}\" protocol=\"tcp\" accept"
  done
done

# - Port 55000/tcp (API Wazuh) uniquement pour plwdashboard (10.10.40.40)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.40.40" port port="55000" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
sudo firewall-cmd --list-rich-rules | wc -l
```

### 9. `plwdashboard` (`10.10.40.40`)

* **Flux :** `pmadm` (`10.10.30.50`) et `plbastion` (`10.10.40.12`) $\rightarrow$ `443/tcp` (HTTPS Dashboard Wazuh)

* **État :** Les 2 `rich rules` sont présentes, mais `443/tcp` figure encore dans `ports:` (ouverture globale à supprimer).

```bash
# 1. Remove (ouverture globale 443/tcp + anciennes rich rules éventuelles)
sudo firewall-cmd --remove-port=443/tcp
sudo firewall-cmd --permanent --remove-port=443/tcp
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.30.50" port port="443" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.30.50" port port="443" protocol="tcp" accept'
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="443" protocol="tcp" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="443" protocol="tcp" accept'

# 2. Injection (rich rules pour pmadm 10.10.30.50 et plbastion 10.10.40.12)
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.30.50" port port="443" protocol="tcp" accept'
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="10.10.40.12" port port="443" protocol="tcp" accept'

# 3. Persistance, reload et contrôle
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 10. `plrudder` (`10.10.40.10`) et hôtes sources (`pmadm`, `plbastion`, `pliam`)

* **`plrudder` (`10.10.40.10`) :** présent dans la sortie de contrôle, émet vers `plbdd0` (`10.10.50.10`) sur `5432/tcp`.

* **`pmadm` (`10.10.30.50`), `plbastion` (`10.10.40.12`), `pliam` (`10.10.60.10`) :** hôtes sources référencés dans la matrice ; modèle ci-dessous uniquement si une règle entrante spécifique est requise sur l'un d'eux.

```bash
# Modèle générique d'ajout d'une rich rule entrante sur un hôte source
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="<IP_SOURCE>" port port="<PORT>" protocol="<tcp|udp>" accept'
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="<IP_SOURCE>" port port="<PORT>" protocol="<tcp|udp>" accept'
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="<IP_SOURCE>" port port="<PORT>" protocol="<tcp|udp>" accept'
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```