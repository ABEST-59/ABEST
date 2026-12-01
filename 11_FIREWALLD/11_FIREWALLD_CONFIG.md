# Synthèse des Configurations `firewalld`

> **Rappel technique :** La commande `sudo firewall-cmd --list` n'existe pas dans `firewalld`. Utilisez `--list-all`, `--list-ports` ou `--list-rich-rules`.
>
> **Méthodologie appliquée :**
> 1. **Suppression préalable (`remove`) :** retrait des anciennes `rich rules` ciblées et des ouvertures globales de ports (runtime + permanent).
> 2. **Injection :** ajout des nouvelles `rich rules` restreintes par IP source ou par sous-réseau VLAN.
> 3. **Persistance et contrôle :** `--runtime-to-permanent`, `--reload` et vérification via `--list-all`.

---

## Table de correspondance des hôtes sources

| Nom d'hôte | Adresse IP | Rôle / Périmètre |
| :--- | :--- | :--- |
| **`pmadm`** | `10.10.30.50` | Administration |
| **`plbastion`** | `10.10.40.12` | Bastion / Teleport |
| **`plartex`** | `10.10.40.14` | Serveur applicatif (`artex` sur `8787/tcp`) |
| **`plbdd2`** | `10.10.50.12` | Base de données PostgreSQL |
| **`plbdd4`** | `10.10.50.14` | Base de données PostgreSQL |
| **`plbdd6`** | `10.10.50.16` | Base de données PostgreSQL |
| **`pliam`** | `10.10.60.10` | Gestion des identités (IAM) |
| **`plad1` / `plad2`** | — | Contrôleurs de domaine Active Directory |
| **`plmistral`** |  `10.10.30.14` | Serveur LLM / API (`11434/tcp`) |

---

## Matrice récapitulative des flux autorisés

| Machine cible | IP cible | Port(s) / Protocole(s) | Source(s) autorisée(s) | État / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`plbdd6`** | `10.10.50.16` | `5432/tcp` | `pliam` (`10.10.60.10`) | Remplacer l'ouverture globale `5432/tcp` par la `rich rule` |
| **`plbdd4`** | `10.10.50.14` | `5432/tcp` | `plartex` (`10.10.40.14`) | Restreindre `5432/tcp` à `10.10.40.14` |
| **`plbdd2`** | — | `5432/tcp` | `plbastion` (`10.10.40.12`) | Restreindre `5432/tcp` à `10.10.40.12` |
| **`plad1` / `plad2`** | `10.10.30.10/10.10.30.12` | `53`, `88`, `135`, `389`, `445`, `464`, `636`, `3268`, `3269`, `50000-55000` | VLAN `10.10.20.0/24` à `10.10.70.0/24` | Validé sur `plad1` (`84 rich rules`, `ports:` vide).
| **`plmistral`** | `10.10.30.14` | `11434/tcp` | `plartex` (`10.10.40.14`) | Remplacer l'ouverture globale `11434/tcp` par la `rich rule` |
| **`plartex`** | `10.10.40.14` | `8787/tcp` | `pmadm` (`10.10.30.50`), `plbastion` (`10.10.40.12`) | Exposé via Teleport (`artex.bastion.abest.ovh`, `env: PRD`) |

---

## Détail des commandes par machine

### 1. `plbdd6` (`10.10.50.16`)
* **Flux :** `pliam` (`10.10.60.10`) $\rightarrow$ `5432/tcp` (PostgreSQL)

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

---

### 2. `plbdd4` (`10.10.50.14`)
* **Flux :** `plartex` (`10.10.40.14`) $\rightarrow$ `5432/tcp` (PostgreSQL)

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

---

### 3. `plbdd2`
* **Flux :** `plbastion` (`10.10.40.12`) $\rightarrow$ `5432/tcp` (PostgreSQL)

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

---

### 4. `plad1` et `plad2`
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
```

---

### 5. `plmistral`
* **Flux :** `plartex` (`10.10.40.14`) $\rightarrow$ `11434/tcp`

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

---

### 6. `plartex` (`10.10.40.14`)
* **Flux :** `pmadm` (`10.10.30.50`) et `plbastion` (`10.10.40.12`) $\rightarrow$ `8787/tcp`
* **Configuration Teleport (`app_service`) :**
  * `name: artex`
  * `uri: "http://10.10.40.14:8787/"`
  * `public_addr: "artex.bastion.abest.ovh"`
  * `env: PRD`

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
