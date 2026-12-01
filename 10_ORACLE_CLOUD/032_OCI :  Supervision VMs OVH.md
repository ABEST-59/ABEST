# Documentation Technique OCI — Observability & Management

**Périmètre :** Observability & Management (Management Agent & Plugins)  
**Région OCI :** France Central (Paris)  
**Compartiment cible :** `ovh-observability`  
**Date de mise à jour :** 1er décembre 2026  

---

## 1. Administration & Clés d'installation (Install keys)

Depuis **Observability & Management > Management Agent > Administration**, la gestion des clés d'installation permet de rattacher les agents déployés sur les serveurs OVHcloud au compartiment OCI dédié :

* **Clé d'installation (`Install key`) :** `ovh-vms-key`
* **Compartiment cible :** `ovh-observability`
* **Créée par :** `...bzojgnvocwa`
* **Date de création :** 1er déc. 2026 à 07:55:13 UTC
* **Expiration (`Days remaining`) :** `Unlimited`
* **Installations restantes (`Remaining agent installations`) :** `0`
* **Mise à jour automatique (`Automatic upgrade`) :** `Disabled` (au niveau de la tenancy / compartiment racine)

---

## 2. Téléchargement du paquet logiciel

Dans l'onglet **General > Software downloads**, le binaire correspondant à l'architecture des serveurs cibles a été retenu :

* **Nom du téléchargement :** `Agent for LINUX (X86_64)`
* **Type de paquet (`Package type`) :** `RPM`
* **Version :** `261120.4929`
* **Taille :** `170.34 MB`
* **Empreinte SHA-256 :** `8849b7d88d5c3f1c6d69468394efc98003a1ee361eff884d8910518fcafc2103`

---

## 3. Installation et mise en service sur les VMs OVHcloud

Sur chaque serveur Linux cible, le déploiement de l'agent s'effectue en trois étapes :

1. **Installation du paquet RPM :**
   ```bash
   sudo rpm -ivh oracle.mgmt_agent.261120.4929.Linux-x86_64.rpm
   ```

2. **Initialisation et enregistrement de l'agent via le fichier de réponse (`response file`) :**
   ```bash
   sudo /opt/oracle/mgmt_agent/agent_inst/bin/setup.sh opts=/tmp/ovh-vms-key.rsp
   ```

3. **Vérification de l'état du service système :**
   ```bash
   sudo systemctl status mgmt_agent
   ```

---

## 4. Déploiement des plugins sur un agent

Une fois l'agent enregistré et visible dans **Observability & Management > Management Agent > Agents**, l'activation des capacités de collecte se fait via l'action **Deploy Plugins** :

* **Agent ciblé :** `plartex.ldap.abest.ovh` *(d'autres agents sont également référencés dans la liste)*
* **Plugin sélectionné :** `Operations Insights Host Service` (1 plugin sélectionné)
* **Validation :** Clic sur **Update** pour déclencher le déploiement sur l'agent

### 4.1. Rôle des plugins disponibles

| Plugin | Rôle principal | Cas d'usage typique |
| :--- | :--- | :--- |
| **Operations Insights Host Service** | Collecte les métriques système avancées de l'hôte (CPU, mémoire, stockage, I/O) pour l'analyse de capacité et les prévisions de tendance. | Suivre l'utilisation des ressources des serveurs et anticiper les saturations (déployé sur `plartex.ldap.abest.ovh`). |
| **Database Management and Operations Insights Service** | Supervise les performances, le diagnostic et l'optimisation des capacités des bases de données (notamment Oracle). | Analyser l'état, les performances et la capacité de bases de données hébergées sur la machine. |
| **Database Management for MySQL Service** | Assure le suivi des performances, de la disponibilité et de la configuration des instances MySQL. | Monitorer des serveurs MySQL (requêtes, connexions, latence, espace) depuis OCI. |
| **Java Management Service** | Inventorie et surveille les runtimes et applications Java déployés sur l'hôte. | Cartographier les versions de JVM, détecter les failles/obsolescences et suivre l'activité Java. |
| **Java Management Service for Kubernetes** | Étend la surveillance Java aux charges de travail exécutées dans des clusters Kubernetes. | Observer les runtimes et pods Java dans un environnement conteneurisé Kubernetes. |
| **Java Usage Tracking** | Suit l'utilisation effective des environnements Java (exécutions, applications, versions utilisées). | Auditer l'usage réel de Java sur les serveurs pour la conformité et le suivi de licences. |
| **Log Analytics** | Collecte, indexe, parse et analyse les journaux système et applicatifs de manière centralisée. | Centraliser les logs Linux/applicatifs, lancer des recherches et détecter des anomalies. |
| **OS Management Hub** | Gère le cycle de vie du système d'exploitation (correctifs/patches, paquets, conformité, configurations). | Maintenir les VMs Linux à jour (sécurité, mises à jour de paquets) et suivre leur état de conformité. |
| **Stack Monitoring** | Découvre et supervise de bout en bout les applications et leurs dépendances (serveurs web, middleware, bases, hôtes). | Obtenir une vue topologique et applicative complète de la pile technique. |

---

## 5. Points de vigilance & prochaines étapes

* **Quota de la clé d'installation (`Remaining agent installations = 0`) :** Vérifier si le compteur indique `0` installations restantes avant de déployer sur de nouvelles machines, et créer ou ajuster la clé si nécessaire.
* **Mise à jour automatique (`Automatic upgrade`) :** Actuellement désactivée (`Disabled`) ; à évaluer selon ta politique de maintenance des agents.
* **Généralisation aux autres serveurs et services :** Vérifier l'état actif du plugin sur `plartex.ldap.abest.ovh`, répéter le déploiement sur les autres agents selon les besoins, puis documenter les sections suivantes (*Logging*, *Monitoring / Alarms* ou *Operations Insights*).
