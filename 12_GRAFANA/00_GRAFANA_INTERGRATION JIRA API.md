# Configuration de l'intégration Jira (Grafana Alerting)

Ce document décrit les paramètres de configuration du point de contact (*Contact Point*) Grafana permettant de créer automatiquement des tickets dans Jira lors du déclenchement d'une alerte.

---

## 1. Paramètres généraux

Dans le menu **Alerting > Contact points**, la configuration principale est définie comme suit :

| Paramètre | Valeur | Description |
| :--- | :--- | :--- |
| **Name** | `JIRA_Create_Ticket` | Nom identifiant le point de contact dans Grafana. |
| **Integration** | `Jira` | Type d'intégration sélectionné. |
| **API URL** | `https://casmir69.atlassian.net/rest/api/3` | URL de l'API de l'instance Jira (version 3 supportée). |
| **Project Key** | `INC` | Clé du projet Jira cible où seront créés les tickets. |
| **Issue Type** | `Bug` | Type de ticket créé par défaut (ex: Bug, Task, Story). |

---

## 2. Paramètres optionnels Jira (*Optional Jira settings*)

### Authentification
* **HTTP Basic Authentication - Username** : *Configuré* (Identifiant / email du compte Atlassian).
* **HTTP Basic Authentication - Password** : *Configuré* (Mot de passe ou API Token Atlassian).
* **Authorization Header - Personal Access Token** : *Non renseigné* (Utilisé uniquement si l'authentification par Bearer Token est privilégiée).

### Personnalisation du ticket
* **Summary** : Titre du ticket Jira (limité à 255 caractères). *Non personnalisé (valeur par défaut).*
* **Description** : Corps du ticket Jira (limité à 32 767 caractères). *Non personnalisé (valeur par défaut).*
* **Labels** : Étiquettes à assigner au ticket. *Aucune étiquette configurée.*
* **Priority** : Priorité du ticket (ex: High, Medium, Low). *Non définie.*

### Gestion du cycle de vie (Transitions & Déduplication)
* **Resolve Transition** : *Non renseigné* (Nom de la transition de workflow pour résoudre le ticket lorsque l'alerte repasse à l'état OK).
* **Reopen Transition** : *Non renseigné* (Nom de la transition pour rouvrir un ticket).
* **Reopen Duration** : `10m` (Durée par défaut en minutes durant laquelle un ticket fermé peut être rouvert au lieu d'en créer un nouveau).
* **"Won't fix" Transition** : *Non renseigné* (Permet d'ignorer les tickets ayant cette résolution lors d'une réouverture).
* **Custom field ID for deduplication** : `10000` (ID par défaut du champ personnalisé Jira stockant la clé de déduplication pour éviter les doublons de tickets).
* **Custom Field Data** : *Aucun* (Permet d'injecter des données supplémentaires dans des champs personnalisés Jira).

---

## 3. Paramètres de notification (*Notification settings*)

* **Disable resolved message** : `Désactivé` (Décoché).
  * *Comportement :* Grafana enverra une notification de résolution `[OK]` à Jira lorsque l'état de l'alerte redeviendra normal.

---

## 4. Actions disponibles

Depuis l'interface d'édition, les actions suivantes sont accessibles :
* **Test** : Permet d'envoyer une alerte fictive pour vérifier la connexion avec l'instance `casmir69.atlassian.net` et valider la création d'un ticket dans le projet `INC`.
* **Duplicate** : Duplique cette configuration de point de contact.
* **Delete** : Supprime ce point de contact.
