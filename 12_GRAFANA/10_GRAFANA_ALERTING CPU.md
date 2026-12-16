# Règle d'alerte Grafana : CPU Usage Above 90%

Ce document détaille la configuration de la règle d'alerte **CPU Usage Above 90%** dans Grafana, permettant de détecter une utilisation CPU élevée sur les instances surveillées et de déclencher la création automatique d'un ticket Jira.

---

## 1. Informations générales

| Paramètre | Valeur |
| :--- | :--- |
| **Nom de la règle** | `CPU Usage Above 90%` |
| **Dossier (Folder)** | `Grafana-Jira` |
| **Labels** | Aucun label sélectionné |
| **Source de données (Data source)** | `grafanacloud-fondcouch1052` |
| **Mode d'édition** | Code (PromQL) |

---

## 2. Requête et condition d'alerte

### Requête PromQL

La règle calcule le pourcentage d'utilisation CPU (hors états `idle`, `iowait` et `steal`) sur les cibles correspondant au job `integrations/(node_exporter|unix)` :

```promql
(((count by (instance) (count(node_cpu_seconds_total{job=~"integrations/(node_exporter|unix)"}) by (cpu, instance))) - sum by (instance) (sum by (instance, mode)(irate(node_cpu_seconds_total{mode=~"idle|iowait|steal", job=~"integrations/(node_exporter|unix)"}[5m])))) * 100) / count by (instance) (count(node_cpu_seconds_total{job=~"integrations/(node_exporter|unix)"}) by (cpu, instance))
```

### Paramètres de requête et condition

- **Plage temporelle / options affichées :** `10m` to now, `MD = 43200`, `Min. Interval = 1s`
- **Type de requête :** Instant (`Format: Time series`, `Step: auto`, `Legend: Auto`)
- **Condition d'alerte :** `WHEN QUERY` `IS ABOVE` `90` (seuil de 90 % d'utilisation CPU)

---

## 3. Comportement d'évaluation

| Paramètre | Valeur configurée | Description |
| :--- | :--- | :--- |
| **Evaluation group and interval** | `cpu_90_percent_5m` | Les règles du groupe sont évaluées toutes les `5m`. |
| **Pending period** | `5m` | La condition doit rester vraie pendant `5m` avant de passer en état d'alerte (`Firing`). |
| **Keep firing for** | `0s` (`None`) | L'alerte repasse immédiatement à l'état normal dès que la condition n'est plus remplie. |
| **Pause evaluation** | Désactivé | L'évaluation de la règle est active. |
| **No data and error handling** | Valeurs par défaut | Non modifié dans les captures. |

---

## 4. Configuration des notifications

### Destinataire et routage

- **Alertmanager :** `grafana`
- **Contact point :** `JIRA_Create_Ticket` (déclenche la création d'un ticket Jira lorsqu'une alerte se déclenche)

### Groupement et timings

- **Mute timings :** Aucun intervalle défini
- **Active timings :** Aucun intervalle défini
- **Override grouping :** Activé
  - **Group by :** `grafana_folder`, `alertname`, `instance` *(les alertes sont regroupées par instance en plus du dossier et du nom de la règle)*
- **Override timings :** Désactivé *(timings hérités par défaut : Group wait `30s`, Group interval `5m`, Repeat interval `4h`)*

---

## 5. Message de notification et annotations

Les champs suivants sont actuellement vides / non renseignés et peuvent être complétés pour enrichir le ticket Jira ou la notification :

- **Summary (optionnel) :** Non renseigné *(recommandé : résumé court de l'incident)*
- **Description (optionnel) :** Non renseigné *(recommandé : détail de la règle et contexte)*
- **Runbook URL (optionnel) :** Non renseigné *(recommandé : lien vers la procédure de diagnostic/résolution)*
- **Custom annotations / Dashboard & panel link :** Non configurés

---

## 6. Points d'attention et recommandations

- **Enrichir le message de notification :** Renseigner au minimum `Summary`, `Description` et `Runbook URL` afin que les tickets créés via `JIRA_Create_Ticket` contiennent directement le contexte utile aux équipes d'exploitation.
- **Vérifier les labels et timings :** Ajouter des labels (ex. environnement ou sévérité) si nécessaire pour le filtrage ou le routage, et vérifier si `Repeat interval` (`4h`) correspond au comportement souhaité pour la relance des tickets.
