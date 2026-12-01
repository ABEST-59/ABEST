# Documentation Technique OCI — Supervision OVHcloud

**Périmètre :** Identity & Security (IAM) — *Validé*  
**Date de mise en place :** 30 novembre 2026  

---

## 1. Architecture Identity & Security (IAM)

### 1.1. Compartiments (Compartments)
Un compartiment dédié isole logiquement toutes les ressources d'observabilité sous le compartiment racine (`casmir69 (root)`) :

* **Nom du compartiment :** `ovh-observability`
* **Statut :** Active
* **OCID :** `...zjz2ykkixn6q`
* **Compartiment parent :** `casmir69 (root)`
* **Date de création :** 30 nov. 2026 à 11:14 UTC

---

### 1.2. Domaine d'identité (Identity Domain)
Un domaine d'identité dédié héberge les comptes et groupes utilisés par les agents de supervision :

* **Nom du domaine :** `ovh-monitoring-agents`
* **Type de domaine :** Free
* **Compartiment :** `ovh-observability`
* **Statut :** Active
* **Date de création :** 30 nov. 2026 à 11:19:15 UTC

---

### 1.3. Utilisateurs et Groupes (`ovh-monitoring-agents`)

#### Compte de service / Utilisateur
* **Nom d'utilisateur (Username) :** `CaSmir69@live.fr`
* **Nom d'affichage (Display name) :** `svc-ovh-telemetry svc-ovh-telemetry`
* **Adresse e-mail :** `CaSmir69@live.fr`
* **Statut :** Active
* **Appartenance :** Membre du groupe `ovh-monitoring-group`

#### Groupes configurés
* **`ovh-monitoring-group`** *(Créé le 30 nov. 2026 à 11:25:52 UTC)* : Groupe fonctionnel contenant le compte de service `CaSmir69@live.fr` (`svc-ovh-telemetry`).
* **`All Domain Users`** *(Groupe système)* : Ensemble des utilisateurs du domaine.
* **`Domain_Administrators`** *(Groupe système)* : Administrateurs du domaine d'identité.

---

### 1.4. Stratégies IAM (Policies)
La politique `ovh-observability-policy` est attachée au compartiment `ovh-observability` et accorde au groupe `ovh-monitoring-group` l'ensemble des droits nécessaires à l'enregistrement des agents et à l'envoi des données de télémétrie :

* **Nom de la politique :** `ovh-observability-policy`
* **Statut :** Active
* **Compartiment :** `ovh-observability`
* **Nombre de règles :** 7

#### Règles (Statements) actives :
```text
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to use log-content in compartment ovh-observability
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to manage metrics in compartment ovh-observability
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to manage alarms in compartment ovh-observability
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to manage log-groups in compartment ovh-observability
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to manage management-agents in compartment ovh-observability
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to manage management-agent-install-keys in compartment ovh-observability
allow group 'ovh-monitoring-agents'/'ovh-monitoring-group' to manage logs in compartment ovh-observability
```

---

## 2. Prérequis avant déploiement des agents

* **Authentification externe (API Key) :** Pour permettre aux serveurs OVHcloud de s'authentifier auprès d'OCI avec le compte `CaSmir69@live.fr` (`svc-ovh-telemetry`), il est nécessaire d'avoir généré une **API Signing Key** dans le profil de cet utilisateur et récupéré le fichier `~/.oci/config` ainsi que la clé privée `.pem`.

---

## 3. Observability & Management
*(Section à compléter avec la configuration des clés d'installation, Management Agents, Log Groups, Custom Logs et Alarmes.)*
