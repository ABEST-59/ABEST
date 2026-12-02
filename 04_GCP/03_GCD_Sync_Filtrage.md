# Documentation Technique : Synchronisation Active Directory vers Google Workspace (GCDS)

## 1. Principe et Fonctionnement de GCDS

**Google Cloud Directory Sync (GCDS)** permet de synchroniser les identités de votre annuaire local **Active Directory (AD)** vers **Google Workspace**.

### Caractéristiques principales

* **Sens de synchronisation :** **Unidirectionnel strict** ($\text{AD} \rightarrow \text{Google Workspace}$).
* **Mots de passe :** Non gérés par GCDS (nécessite l'installation de **GSPS** — *Google Password Sync* — sur chaque contrôleur de domaine).
* **Déclenchement :** Exécution via une **tâche planifiée** (Planificateur de tâches Windows ou `cron` sous Linux) appelant la commande `sync-cmd`.
* **Filtrage :** Basé sur des **requêtes LDAP** directes et des règles d'exclusion.
* **Base d'état :** Aucune base de données locale ; GCDS compare à la volée l'état de l'Active Directory avec celui de Google Workspace.

> **Règle d'or :** GCDS considère l'Active Directory comme la seule source de vérité. Tout objet présent dans Google Workspace (et dans le périmètre géré) qui ne correspond plus aux règles LDAP de GCDS sera **suspendu ou supprimé**.

---

## 2. Filtrage par attribut personnalisé (`msDS-cloudExtensionAttribute1`)

Pour ne synchroniser qu'un périmètre précis d'utilisateurs sans restructurer les Unités d'Organisation (OU) de l'AD, l'utilisation d'un attribut d'extension est recommandée.

### Prérequis dans Active Directory

Sur chaque compte utilisateur à synchroniser, renseigner l'attribut suivant via l'éditeur d'attributs ou PowerShell :

* **Attribut :** `msDS-cloudExtensionAttribute1`
* **Valeur :** `OUI`

#### Commandes PowerShell de gestion :

```powershell
# Attribuer la valeur OUI à un utilisateur
Set-ADUser -Identity "j.dupont" -Replace @{"msDS-cloudExtensionAttribute1"="OUI"}

# Lister tous les utilisateurs ayant l'attribut à OUI
Get-ADUser -Filter 'msDS-cloudExtensionAttribute1 -eq "OUI"' -Properties msDS-cloudExtensionAttribute1 | Select-Object Name, SamAccountName, UserPrincipalName, msDS-cloudExtensionAttribute1
```

### Configuration de la règle LDAP dans GCDS

1. Ouvrir **Configuration Manager** sur le serveur hébergeant GCDS.
2. Aller dans **User Accounts** (Comptes utilisateur) $\rightarrow$ **Search Rules** (Règles de recherche).
3. Éditer la règle principale (**Edit LDAP User Sync Rule**) et saisir la requête suivante dans le champ **Rule** :

```ldap
(&(objectCategory=person)(objectClass=user)(userPrincipalName=*)(msDS-cloudExtensionAttribute1=OUI)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))
```

#### Détail des conditions de la requête :

* `(objectCategory=person)(objectClass=user)` : Cible uniquement les comptes utilisateurs.
* `(userPrincipalName=*)` : Exige qu'un UPN (adresse de connexion) soit défini.
* `(msDS-cloudExtensionAttribute1=OUI)` : Filtre uniquement les comptes marqués `OUI`.
* `(!(userAccountControl:1.2.840.113556.1.4.803:=2))` : Exclut les comptes désactivés dans l'AD.

4. Cliquer sur **Test LDAP Query** pour valider que seuls les comptes attendus remontent, puis cliquer sur **Apply** et **OK**.

---

## 3. Sécurisation de la synchronisation

### A. Protéger les comptes spécifiques (Super-Admins, comptes de service)

Les comptes créés uniquement dans Google Workspace (comme le compte Super-Administrateur de secours) doivent être exclus de GCDS pour ne jamais être suspendus :

1. Aller dans **User Accounts** $\rightarrow$ **Exclusion Rules** (Règles d'exclusion).
2. Ajouter une règle de type **Google User Email** (Adresse e-mail exacte ou expression régulière) pour ignorer ces comptes.

### B. Configurer les seuils de sécurité (Limites de suppression)

1. Aller dans **User Accounts** $\rightarrow$ **Additional Settings** (Paramètres supplémentaires).
2. Configurer l'action par défaut sur **Suspend** (Suspendre) plutôt que **Delete** (Supprimer).
3. Définir une limite maximale de suspensions/suppressions par cycle (ex. bloquer la synchro si plus de $5\%$ ou $10$ utilisateurs sont affectés simultanément).

### C. Simulation obligatoire

Avant toute mise en production ou après chaque modification de filtre LDAP :

1. Aller dans l'onglet **Sync** (Synchroniser).
2. Cliquer sur **Simulate sync** (Simuler la synchronisation).
3. Analyser le rapport généré : vérifier attentivement les sections **Users to add**, **Users to suspend** et **Users to delete**.

---

## 4. Procédure d'urgence : Restauration après suspension ou suppression

Si un changement de filtre LDAP a provoqué la suspension ou la suppression non désirée de comptes dans Google Workspace :

1. **Stopper l'automatisation immédiatement :**
   * Ouvrir le **Planificateur de tâches Windows** (ou `crontab` sous Linux) sur le serveur GCDS.
   * **Désactiver** la tâche planifiée exécutant `sync-cmd`.

2. **Restaurer les utilisateurs dans Google Workspace :**
   * Se connecter à [admin.google.com](https://admin.google.com).
   * Aller dans **Répertoire** $\rightarrow$ **Utilisateurs**.
   * Appliquer le filtre **Statut : Suspendu** (et vérifier la section **Utilisateurs supprimés récemment** — rétention maximale de $20$ jours).
   * Sélectionner les comptes concernés et cliquer sur **Réactiver** / **Restaurer**.

3. **Corriger le périmètre AD :**
   * Vérifier que l'attribut `msDS-cloudExtensionAttribute1` est bien renseigné à `OUI` (sans espaces superflus) sur tous les comptes légitimes.

4. **Valider avant relance :**
   * Relancer une **Simulation** dans **Configuration Manager**.
   * Une fois le rapport propre (aucune suspension/suppression anormale), lancer une synchronisation manuelle puis réactiver la tâche planifiée.
