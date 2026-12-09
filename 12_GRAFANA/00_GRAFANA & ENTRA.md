# Authentification SSO Grafana avec Microsoft Entra ID

Cette documentation décrit la configuration de l'authentification unique (**SSO**) entre une instance **Grafana** et **Microsoft Entra ID** (anciennement Azure Active Directory), établie à partir des paramètres observés.

---

## 1. Informations de référence et paramètres configurés

### Côté Microsoft Entra ID (`Inscriptions d'applications > Grafana`)

* **Nom d'affichage** : `Grafana`
* **ID d'application (client)** : `54ea9bfb-8fe9-42c2-8baa-d996e127473a`
* **ID de l'objet** : `230694dc-65fc-4fbd-aacb-2430c1cafca8`
* **ID de l'annuaire (locataire / Tenant ID)** : `6f5c4709-5bf8-4411-b061-52bb7db07843`
* **Types de comptes pris en charge** : Mon organisation uniquement
* **URI de redirection (type Web)** : `https://fondcouch1052.grafana.net/login/azuread`
* **Certificats & secrets (Secrets client)** :
  * Description : `Grafana`
  * Date d'expiration : `07/12/2028`
  * ID de secret : `8341b0fb-c826-4e5d-8651-30ade353c19c`
  * Valeur : configurée (à conserver en lieu sûr, ne jamais exposer en clair)

### Côté Grafana (`Administration > Authentication > Entra ID`)

* **Display name** : `Microsoft`
* **Client authentication** : `Client secret` (secret renseigné)
* **Scopes** : `openid`, `email`, `profile`
* **Auth URL** : `https://login.microsoftonline.com/6f5c4709-5bf8-4411-b061-52bb7db07843/oauth2/v2.0/authorize`
* **Token URL** : `https://login.microsoftonline.com/6f5c4709-5bf8-4411-b061-52bb7db07843/oauth2/v2.0/token`
* **Token exchange timeout (seconds)** : `15`
* **Allow sign up** : activé
* **Auto login** : désactivé
* **Skip organization role sync** : activé
* **Allowed domains** : `abest.ovh`
* **Use PKCE** : activé
* **Use refresh token** : activé
* **TLS skip verify** : désactivé

---

## 2. Procédure de configuration

### Étape 1 : Enregistrement et configuration dans Microsoft Entra ID

1. Connectez-vous au portail Microsoft Entra et accédez à **Utilisateurs > Inscriptions d'applications**.
2. Sélectionnez l'application **Grafana** (ou créez-en une nouvelle).
3. Depuis **Vue d'ensemble**, relevez :
   * **ID d'application (client)**
   * **ID de l'annuaire (locataire)**
4. Rendez-vous dans **Authentication** (ou **Authentification**) > onglet **Configuration d'URI de redirection** :
   * Ajoutez une URI de type **Web** : `https://<votre-instance-grafana>/login/azuread` (exemple : `https://fondcouch1052.grafana.net/login/azuread`).
5. Rendez-vous dans **Certificats & secrets** > onglet **Secrets client** :
   * Cliquez sur **Nouveau secret client**, définissez une description et une durée de validité.
   * Copiez immédiatement la **Valeur** du secret (elle ne sera plus affichée intégralement ensuite) et notez la date d'expiration pour planifier le renouvellement.

### Étape 2 : Configuration dans Grafana

1. Dans Grafana, ouvrez **Administration > Authentication > Entra ID**.
2. Renseignez les champs principaux :
   * **Display name** : `Microsoft`
   * **Client authentication** : `Client secret`
   * **Client ID** : ID d'application (client) Entra ID
   * **Client secret** : valeur du secret client généré dans Entra ID
   * **Scopes** : `openid`, `email`, `profile`
   * **Auth URL** et **Token URL** : endpoints OAuth 2.0 v2.0 correspondant au locataire (`<TENANT_ID>`)
3. Configurez les options d'accès et de sécurité :
   * Activez **Allow sign up** si les utilisateurs Entra ID doivent être créés automatiquement à leur première connexion.
   * Renseignez **Allowed domains** (ex. `abest.ovh`) pour restreindre l'accès aux domaines autorisés.
   * Gardez **Use PKCE** et **Use refresh token** activés, et **TLS skip verify** désactivé.
4. Cliquez sur **Save** puis testez la connexion via le bouton **Sign in with Microsoft** sur la page de login Grafana.

---

## 3. Équivalent fichier de configuration (`grafana.ini`)

Pour un déploiement géré par fichier `grafana.ini` ou variables d'environnement, la configuration équivalente est la suivante :

```ini
[auth.azuread]
enabled = true
name = Microsoft
allow_sign_up = true
auto_login = false
client_id = 54ea9bfb-8fe9-42c2-8baa-d996e127473a
client_secret = <VOTRE_SECRET_CLIENT>
scopes = openid email profile
auth_url = https://login.microsoftonline.com/6f5c4709-5bf8-4411-b061-52bb7db07843/oauth2/v2.0/authorize
token_url = https://login.microsoftonline.com/6f5c4709-5bf8-4411-b061-52bb7db07843/oauth2/v2.0/token
allowed_domains = abest.ovh
use_pkce = true
use_refresh_token = true
skip_org_role_sync = true
```

---

## 4. Gestion des utilisateurs et des rôles dans Grafana

La gestion des rôles (**Admin**, **Editor**, **Viewer**) s'effectue directement dans Grafana via **Administration > Users and access > Users** :

* Les comptes créés via le SSO Entra ID apparaissent avec l'origine **`AzureAD`** (ex. `adm.cld.bt@abest.ovh`, `adm.cld.st@abest.ovh` avec le rôle `Admin`), aux côtés des comptes locaux (`grafana.com`, ex. `sthorez`).

* **Pourquoi gérer les rôles localement plutôt que via les groupes Entra ID ?** L'utilisation des groupes de sécurité / fonctionnalités avancées de groupes liées aux licences Azure AD / Entra ID étant payante, l'option **Skip organization role sync** est activée : l'authentification reste assurée par Entra ID (filtrée par domaine autorisé `abest.ovh`), tandis que les rôles Grafana sont attribués manuellement dans l'interface Grafana sans dépendre d'une synchronisation de groupes payante.

## 5. Bonnes pratiques et maintenance

* **Rotation des secrets** : anticipez le renouvellement du secret client avant sa date d'expiration (`07/12/2028` dans la configuration actuelle) afin d'éviter toute interruption d'authentification. Mettez à jour la valeur dans Grafana dès la création du nouveau secret côté Entra ID, puis supprimez l'ancien secret.

* **Sécurité des identifiants** : ne stockez jamais la valeur en clair du secret client dans un dépôt Git non chiffré ; privilégiez un gestionnaire de secrets ou des variables d'environnement injectées au démarrage.

* **Contrôle des accès** : vérifiez régulièrement la liste des utilisateurs dans **Administration > Users and access > Users** afin d'ajuster les rôles (`Admin`, `Editor`, `Viewer`) ou de supprimer les comptes qui ne doivent plus accéder à Grafana.
