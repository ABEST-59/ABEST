# Documentation Technique : Règle de Filtrage de Synchronisation AD vers Entra ID (Microsoft Entra Connect)

## 1. Vue d'ensemble et objectif
Cette documentation décrit le fonctionnement et la configuration de la règle de synchronisation entrante personnalisée mise en place dans **Microsoft Entra Connect** (*Synchronization Rules Editor*).

L'objectif de cette règle est d'appliquer un **filtrage basé sur un attribut** (*Attribute-based filtering*) afin d'empêcher la synchronisation vers Microsoft Entra ID (Azure AD) de tous les comptes utilisateurs Active Directory ne possédant pas la valeur `OUI` sur l'attribut d'extension dédié.

---

## 2. Paramètres généraux de la règle (Description)

| Paramètre | Valeur configurée | Explication |
| :--- | :--- | :--- |
| **Nom (Name)** | `In from AD - User Group Filter` | Identifiant de la règle personnalisée. |
| **Description** | `In from AD - User Group Filter` | Description de la règle. |
| **Direction** | `Inbound` | Règle entrante (de l'Active Directory local vers le Metaverse Entra Connect). |
| **Système connecté (Connected System)** | `ldap.abest.ovh` | Connecteur Active Directory source. |
| **Type d'objet source (Connected System Object Type)** | `user` | S'applique uniquement aux objets de type utilisateur dans l'AD. |
| **Type d'objet cible (Metaverse Object Type)** | `person` | Cible les objets de type personne dans le Metaverse. |
| **Type de lien (Link Type)** | `Join` | Lie l'objet AD à un objet existant dans le Metaverse sans en créer de nouveau s'il n'existe pas. |
| **Priorité (Precedence)** | `50` | Priorité élevée (inférieure à 100), s'exécutant avant les règles standards Microsoft (qui commencent à `100` pour `In from AD - User Join`). |
| **Synchronisation de mot de passe (Enable Password Sync)** | Activé (`True`) | Autorise le passage du hachage de mot de passe pour cette règle. |
| **Désactivé (Disabled)** | Désactivé (`False`) | La règle est actuellement active. |

---

## 3. Filtre d'étendue (Scoping Filter)

Le filtre d'étendue détermine à quels objets utilisateurs la règle va s'appliquer.

* **Attribut (Attribute) :** `msDS-cloudExtensionAttribute1` *(tronqué à `msDS-cloudExtensionAttribut` dans l'interface)*
* **Opérateur (Operator) :** `NOTEQUAL`
* **Valeur (Value) :** `OUI`

**Logique appliquée :**  
La règle cible tous les utilisateurs dont l'attribut `msDS-cloudExtensionAttribute1` est **différent** de `OUI` (cela inclut les valeurs vides/`null` ou toute autre chaîne de caractères).

---

## 4. Règles de jointure (Join Rules)

* **Configuration :** Aucune règle de jointure configurée (`0`).
* **Impact :** Cette règle ne sert pas à associer les comptes entre l'AD et le Metaverse (c'est le rôle de la règle standard `In from AD - User Join` en priorité 100).

---

## 5. Transformations (Transformations)

Lorsqu'un utilisateur correspond au filtre d'étendue défini à l'étape 3, la transformation suivante est appliquée dans le Metaverse :

| Type de flux (FlowType) | Attribut cible (Target Attribute) | Source | Apply Once | Type de fusion (Merge Type) |
| :--- | :--- | :--- | :--- | :--- |
| `Constant` | `cloudFiltered` | `True` | Non (`False`) | `Update` |

**Logique appliquée :**  
* L'attribut interne du Metaverse `cloudFiltered` est forcé à la valeur booléenne `True`.
* Dans Microsoft Entra Connect, tout objet ayant `cloudFiltered = True` est **exclu de l'exportation** vers Entra ID (et supprimé d'Entra ID s'il y était synchronisé précédemment).

---

## 6. Synthèse du fonctionnement (Workflow)

1. **Cas A : L'utilisateur possède `msDS-cloudExtensionAttribute1 = OUI` dans l'AD**
   * La condition `NOTEQUAL OUI` est fausse.
   * La règle `In from AD - User Group Filter` (Priorité 50) est ignorée.
   * Les règles standards suivantes (Priorités 100+) prennent le relais et **l'utilisateur est synchronisé vers Entra ID**.

2. **Cas B : L'utilisateur n'a pas `msDS-cloudExtensionAttribute1 = OUI` (attribut vide ou autre valeur)**
   * La condition `NOTEQUAL OUI` est vraie.
   * La règle s'exécute en priorité 50 et définit `cloudFiltered = True`.
   * **L'utilisateur est bloqué dans le Metaverse et n'est pas synchronisé vers Entra ID** (ou est déplacé vers la corbeille Entra ID s'il existait déjà).

---

## 7. Procédure d'exploitation (Ajouter / Retirer un utilisateur de la synchro)

* **Pour autoriser la synchronisation d'un utilisateur :**
  1. Ouvrir la console *Utilisateurs et ordinateurs Active Directory* (avec les fonctionnalités avancées activées) ou l'éditeur d'attributs.
  2. Ouvrir les propriétés du compte utilisateur cible -> onglet **Éditeur d'attributs**.
  3. Rechercher l'attribut `msDS-cloudExtensionAttribute1`.
  4. Définir la valeur exactement sur **`OUI`** (en majuscules).
  5. Attendre le prochain cycle de synchronisation (30 min par défaut) ou forcer un cycle delta via PowerShell :
     ```powershell
     Start-ADSyncSyncCycle -PolicyType Delta
     ```

* **Pour stopper la synchronisation d'un utilisateur :**
  1. Vider l'attribut `msDS-cloudExtensionAttribute1` (ou modifier sa valeur).
  2. Au prochain cycle de synchronisation, le compte sera déprovisionné d'Entra ID.
