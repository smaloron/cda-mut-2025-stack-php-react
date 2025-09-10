# Module 26 : Sécurité avancée : OAuth2, SSO, Identity Providers

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** le problème que résout OAuth2 : l'accès délégué.
* **Décrire** les rôles clés dans un flux OAuth2 (Resource Owner, Client, Authorization Server, Resource Server).
* **Distinguer** les différents "grant types" (flux) d'OAuth2, en particulier l'Authorization Code Flow.
* **Comprendre** le concept de Single Sign-On (SSO) et le rôle d'un Identity Provider (IdP) comme Keycloak ou Auth0.
* **Mettre en place** une authentification "social login" (ex: "Se connecter avec Google") dans Symfony en utilisant le
  `knpuniversity/oauth2-client-bundle`.

### Introduction : Le service de voiturier de luxe

Imaginez que votre application est un immeuble de luxe avec un garage sécurisé. Vous (l'**Utilisateur** / **Resource
Owner**) possédez une magnifique voiture (vos **Données** / **Resource**) garée à l'intérieur.

Vous souhaitez utiliser un service de lavage de voiture à la demande (l'**Application Tierce** / **Client**). Comment
allez-vous leur donner accès à votre voiture ?

* **La mauvaise méthode (Login/Password)** : Vous donnez les clés de votre voiture et le code du garage au laveur. Il a
  maintenant un accès total et permanent à votre voiture, à votre garage, et à tout ce qui s'y trouve. C'est extrêmement
  dangereux.

* **La bonne méthode (OAuth2)** : Vous ne donnez pas vos clés. Vous allez voir le concierge de l'immeuble (le **Serveur
  d'Autorisation** / **Authorization Server**). Vous lui dites : "Je souhaite autoriser le service de lavage à accéder à
  ma voiture, uniquement pour la laver, et uniquement pour la prochaine heure." Le concierge vérifie votre identité,
  puis donne au laveur un **badge d'accès temporaire et à usage unique** (un **Access Token**). Ce badge ne permet que
  d'ouvrir la porte du garage et de démarrer votre voiture, rien de plus. Le service de sécurité du garage (le **Serveur
  de Ressources** / **Resource Server**) vérifiera ce badge à chaque fois que le laveur tentera d'accéder à la voiture.

**OAuth2** est ce protocole standard qui permet à un utilisateur d'accorder un accès limité à ses ressources à une
application tierce, sans jamais partager ses identifiants.

### L'essentiel : OAuth2 et le "Social Login"

Le cas d'usage le plus courant d'OAuth2 que nous rencontrons tous les jours est le "Se connecter avec
Google/Facebook/GitHub...".

Dans ce scénario :

* **Resource Owner** : C'est vous, l'utilisateur.
* **Client** : C'est notre application (ex: `bloggy.com`).
* **Authorization Server** & **Resource Server** : C'est Google. Les données sont votre profil Google.

Le flux est le suivant (Authorization Code Flow) :

```plantuml
@startuml
!theme vibrant
autonumber

actor User as "Utilisateur"
participant Client as "Notre App (Bloggy)"
participant IdP as "Serveur d'Autorisation (Google)"
participant ResourceServer as "Serveur de Ressources (Google)"

User -> Client: Clique sur "Se connecter avec Google"
Client -> IdP: 1. Redirige l'utilisateur vers Google\n(avec client_id, redirect_uri, scope)
User -> IdP: 2. S'authentifie auprès de Google\net autorise notre application
IdP --> Client: 3. Redirige l'utilisateur vers notre app\n(sur redirect_uri, avec un "authorization_code")

group "Échange en back-channel (invisible pour l'utilisateur)"
    Client -> IdP: 4. Envoie le "authorization_code"\n(avec client_id, client_secret)
    IdP -> IdP: Valide le code
    IdP --> Client: 5. Renvoie un "access_token"
end

Client -> ResourceServer: 6. Fait un appel API pour récupérer le profil\n(Header: Authorization: Bearer <access_token>)
ResourceServer -> ResourceServer: Valide l'access_token
ResourceServer --> Client: 7. Renvoie les données du profil (email, nom...)

Client -> Client: 8. Crée un compte local ou connecte l'utilisateur existant
Client --> User: 9. Affiche la page "Bienvenue !"
@enduml
```

#### Mettre en place le "Login with GitHub" dans Symfony

Grâce à la communauté Symfony, ce flux complexe est simplifié par le `knpuniversity/oauth2-client-bundle`.

<procedure title="Configuration du login social avec GitHub">
    <step>
        <b>Créer une OAuth App sur GitHub</b> :
        <ul>
            <li>Allez dans votre profil GitHub > Settings > Developer settings > OAuth Apps > New OAuth App.</li>
            <li><b>Application name</b> : Mon Bloggy App</li>
            <li><b>Homepage URL</b> : L'URL de votre site (ex: <code>http://localhost:8000</code>).</li>
            <li><b>Authorization callback URL</b> : C'est l'URL sur laquelle GitHub redirigera l'utilisateur après l'autorisation. C'est une route que nous allons créer. Mettez : `http://localhost:8000/connect/github/check`.</li>
            <li>Une fois créée, GitHub vous donnera un **Client ID** et un **Client Secret**. Gardez-les précieusement.</li>
        </ul>
    </step>
    <step>
        <b>Installer les dépendances</b> :
        <code-block lang="bash">
        composer require knpuniversity/oauth2-client-bundle league/oauth2-github
        </code-block>
    </step>
    <step>
        <b>Configurer le bundle</b> : Créez un fichier <code>config/packages/knpu_oauth2_client.yaml</code>.
        <code-block lang="yaml">
        knpu_oauth2_client:
            clients:
                # La clé 'github_main' est un nom que vous choisissez
                github_main:
                    type: github
                    client_id: '%env(GITHUB_CLIENT_ID)%'
                    client_secret: '%env(GITHUB_CLIENT_SECRET)%'
                    # L'URL vers laquelle rediriger l'utilisateur pour l'autorisation
                    redirect_route: connect_github_check
                    redirect_params: {}
        </code-block>
        Ajoutez vos `GITHUB_CLIENT_ID` et `GITHUB_CLIENT_SECRET` dans votre fichier <code>.env.local</code>.
    </step>
    <step>
        <b>Créer le contrôleur de connexion</b> : Ce contrôleur aura deux routes.
        
<code-block lang="php">
        // src/Controller/GithubController.php
        namespace App\Controller;

        use KnpU\OAuth2ClientBundle\Client\ClientRegistry;
        use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
        use Symfony\Component\HttpFoundation\Request;
        use Symfony\Component\Routing\Annotation\Route;
        
        class GithubController extends AbstractController
        {
            /**
             * Lien pour démarrer le processus d'authentification
             */
            #[Route('/connect/github', name: 'connect_github_start')]
            public function connectAction(ClientRegistry $clientRegistry)
            {
                // Redirige vers GitHub
                return $clientRegistry
                    ->getClient('github_main') // Récupère le client configuré
                    ->redirect([
                        'read:user', 'user:email' // Les "scopes", permissions que l'on demande
                    ]);
            }
        
            /**
             * Après avoir été redirigé par GitHub, le firewall interceptera cette route
             */
            #[Route('/connect/github/check', name: 'connect_github_check')]
            public function connectCheckAction(Request $request, ClientRegistry $clientRegistry)
            {
                // Cette méthode peut rester vide.
                // Le bundle et le firewall s'occupent de tout.
            }
        }
        
</code-block>
    
</step>
    <step>
        <b>Configurer la sécurité</b> : Créez un "Authenticator" qui gérera la logique de récupération de l'utilisateur.
        <code-block lang="bash">
        symfony console make:authenticator Security/GithubAuthenticator
        </code-block>
        Adaptez cet authenticator pour qu'il utilise le client OAuth2. La logique est : "après l'autorisation, je récupère l'email de l'utilisateur depuis GitHub. S'il existe dans ma BDD, je le connecte. Sinon, je crée un nouveau compte."
    </step>

</procedure>

Le code de l'authenticator est complexe et dépasse le cadre de ce résumé, mais le bundle fournit une excellente
documentation et des `make` commandes pour le générer.

#### Exercice 1 : Identifier les rôles OAuth2

**Énoncé** : Vous utilisez Spotify (Client) pour écouter une playlist que vous avez créée sur Deezer (Resource Server).
Vous cliquez sur "Importer ma playlist Deezer". Spotify vous redirige vers Deezer pour vous connecter et autoriser
l'accès. Dans ce scénario, qui est le `Resource Owner`, le `Client`, l'`Authorization Server` et le `Resource Server` ?

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

* **Resource Owner** (Propriétaire des données) : C'est **vous**, l'utilisateur. Votre playlist est votre donnée.
* **Client** (Application tierce) : C'est **Spotify**, l'application qui demande l'accès à vos données.
* **Authorization Server** (Serveur d'autorisation) : C'est **Deezer**, qui vous demande votre mot de passe et votre
  consentement.
* **Resource Server** (Serveur de ressources) : C'est aussi **Deezer**, qui héberge l'API permettant à Spotify de
  récupérer les données de la playlist une fois l'autorisation accordée.

</tab>
</tabs>

### Pour aller plus loin : SSO et Identity Providers (IdP)

Que se passe-t-il quand une entreprise a des dizaines d'applications internes (Intranet, RH, Messagerie...) ? Va-t-on
demander aux employés de se souvenir de 10 mots de passe différents ? Non. On met en place le **Single Sign-On (SSO)**.

* **Analogie : Le badge d'accès de l'entreprise**
  Quand vous arrivez le matin, vous passez votre badge une seule fois au portique d'entrée principal. Ce portique
  vérifie votre identité. Ensuite, pour accéder à la cafétéria, à votre bureau, ou à la salle de réunion, vous n'avez
  plus besoin de prouver qui vous êtes. Vous présentez simplement votre badge, et les portes s'ouvrent si vous avez les
  droits.

Le SSO est un mécanisme qui permet à un utilisateur de s'authentifier **une seule fois** auprès d'un système central, et
d'être ensuite automatiquement reconnu par toutes les applications qui font confiance à ce système.

Ce système central est un **Identity Provider (IdP)**.

* Des services comme **Okta**, **Auth0**, ou des logiciels open-source comme **Keycloak** sont des IdP.
* Ils gèrent toute la complexité de l'authentification (login/password, 2FA, social logins...).
* Les applications (appelées **Service Providers - SP**) ne gèrent plus les mots de passe. Elles délèguent
  l'authentification à l'IdP.
* Quand un utilisateur non authentifié arrive sur une application, elle le redirige vers l'IdP. Une fois authentifié,
  l'IdP le redirige vers l'application avec une preuve d'identité (un token ou une assertion SAML).

Mettre en place un IdP est la solution standard pour la gestion des identités dans les architectures microservices et
les environnements d'entreprise.

### TP : Mettre en place le "Login with Google"

**Énoncé :**

L'objectif est d'ajouter une option "Se connecter avec Google" à votre application Symfony. Le processus est très
similaire à celui pour GitHub.

1. **Étape 1 : Créer un projet sur Google Cloud Console.**
    * Allez sur [Google Cloud Console](https://console.cloud.google.com/).
    * Créez un nouveau projet.
    * Allez dans "API & Services" > "OAuth consent screen", configurez-le (nom de l'application, etc.).
    * Allez dans "Credentials" > "Create Credentials" > "OAuth client ID".
    * Choisissez "Web application".
    * Ajoutez `http://localhost:8000/connect/google/check` comme "Authorized redirect URIs".
    * Récupérez votre **Client ID** et votre **Client Secret**.

2. **Étape 2 : Installer et configurer le bundle.**
    * Installez la dépendance client pour Google : `composer require league/oauth2-google`.
    * Dans votre fichier `knpu_oauth2_client.yaml`, ajoutez une nouvelle configuration pour le client Google.
      ```yaml
      knpu_oauth2_client:
          clients:
              # ... votre client github
              google:
                  type: google
                  client_id: '%env(GOOGLE_CLIENT_ID)%'
                  client_secret: '%env(GOOGLE_CLIENT_SECRET)%'
                  redirect_route: connect_google_check
                  redirect_params: {}
      ```
    * Ajoutez les variables d'environnement correspondantes dans `.env.local`.

3. **Étape 3 : Créer les routes et l'authenticator.**
    * Ajoutez un nouveau contrôleur (ou de nouvelles méthodes) pour les routes `/connect/google` et
      `/connect/google/check`.
    * Créez un nouvel authenticator, `GoogleAuthenticator`, en vous inspirant de celui de GitHub. Il devra utiliser le
      client `google` pour récupérer les informations de l'utilisateur et le connecter.

4. **Étape 4 : Ajouter le bouton sur la page de connexion.**
    * Sur votre page de login (côté Next.js ou Twig), ajoutez un lien `<a>` qui pointe vers la route `/connect/google`.
    * Testez le flux complet : cliquez sur le lien, autorisez l'application sur la page Google, et vérifiez que vous
      êtes bien redirigé et connecté à votre application.

#### Correction TP : Mettre en place le "Login with Google" {collapsible="true"}



Ce TP est très similaire au processus décrit pour GitHub. La complexité réside principalement dans l'écriture de l'
authenticator. Voici à quoi ressemblerait la méthode `authenticate` d'un tel authenticator :

```php
// src/Security/GoogleAuthenticator.php (extrait)
use KnpU\OAuth2ClientBundle\Security\Authenticator\OAuth2Authenticator;
// ...

class GoogleAuthenticator extends OAuth2Authenticator
{
    // ... (supports, onAuthenticationSuccess, onAuthenticationFailure)

    public function authenticate(Request $request): Passport
    {
        $client = $this->clientRegistry->getClient('google');
        $accessToken = $this->fetchAccessToken($client);

        return new SelfValidatingPassport(
            new UserBadge($accessToken->getToken(), function () use ($accessToken, $client) {
                /** @var GoogleUser $googleUser */
                $googleUser = $client->fetchUserFromToken($accessToken);
                $email = $googleUser->getEmail();

                // 1. Chercher l'utilisateur dans votre BDD
                $existingUser = $this->entityManager->getRepository(User::class)->findOneBy(['email' => $email]);

                if ($existingUser) {
                    return $existingUser;
                }

                // 2. Ou créer un nouvel utilisateur
                $newUser = new User();
                $newUser->setEmail($email);
                // ... définir d'autres propriétés
                $this->entityManager->persist($newUser);
                $this->entityManager->flush();

                return $newUser;
            })
        );
    }
}
```

Ce code est le cœur de la logique : il récupère l'utilisateur depuis Google, puis essaie de le trouver ou de le créer
dans notre propre base de données.

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le but principal du protocole OAuth2 ?
    - Chiffrer les bases de données.
    - Permettre à un utilisateur d'accorder à une application un accès limité à ses données sur un autre service, sans
      partager son mot de passe.
    - Remplacer complètement l'authentification par email/mot de passe.
    - Accélérer les requêtes HTTP.

2. Dans le flux "Login with GitHub", votre application est considérée comme :
    - Le Resource Owner
    - Le Client
    - L'Authorization Server
    - Le Resource Server

3. Le Single Sign-On (SSO) permet à un utilisateur de :
    - S'authentifier une seule fois pour accéder à de multiples applications.
    - Avoir le même mot de passe pour toutes les applications.
    - Se connecter sans mot de passe.
    - Partager sa session de manière non sécurisée.

**Questions ouvertes**

4. Qu'est-ce qu'un "scope" dans le contexte d'une requête d'autorisation OAuth2 ? Donnez un exemple.
5. Pourquoi une architecture microservices bénéficie-t-elle particulièrement de la mise en place d'un Identity
   Provider (IdP) centralisé ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Permettre à un utilisateur d'accorder à une application un accès limité à ses données sur un
   autre service, sans partager son mot de passe.
2. **Réponse correcte :** Le Client
3. **Réponse correcte :** S'authentifier une seule fois pour accéder à de multiples applications.

**Réponses aux questions ouvertes**

4. Un "scope" est une permission que l'application cliente demande à l'utilisateur. Il définit l'étendue de l'accès que
   l'application aura aux données de l'utilisateur. C'est un moyen de limiter les privilèges. Par exemple, lors de la
   connexion avec GitHub, notre application pourrait demander les scopes `read:user` (pour lire les informations de base
   du profil) et `user:email` (pour lire l'adresse email privée de l'utilisateur). L'utilisateur verra ces demandes sur
   l'écran de consentement et pourra les accepter ou les refuser.

5. Dans une architecture microservices, chaque service peut avoir besoin d'authentifier des utilisateurs ou des
   machines. Sans IdP, chaque microservice devrait implémenter sa propre logique d'authentification, gérer sa propre
   base de données d'utilisateurs, et les mots de passe seraient dupliqués ou devraient être synchronisés, ce qui est un
   cauchemar de sécurité et de maintenance. Avec un IdP centralisé, tous les services délèguent l'authentification à ce
   point unique. Les services deviennent plus simples, plus sécurisés (pas de gestion de mots de passe), et cela permet
   de mettre en place facilement le SSO à travers tout l'écosystème de services.

</tab>
</tabs>

### Conclusion

Vous avez maintenant exploré les standards de l'industrie pour la gestion de l'identité dans des systèmes complexes et
distribués. Vous comprenez comment fonctionne l'accès délégué avec OAuth2 et comment l'utiliser pour des fonctionnalités
pratiques comme le "social login". Vous avez également eu un aperçu de la puissance du SSO et du rôle central d'un
Identity Provider dans les architectures modernes. La sécurité n'est plus seulement une question de mot de passe, c'est
une question de gestion de confiance et d'accès contrôlé entre des systèmes.

Notre application est de plus en plus professionnelle, mais la sécurité est un domaine où l'on ne peut jamais être trop
prudent. Dans le prochain module, nous allons nous concentrer sur la sécurité de nos "boîtes" elles-mêmes : comment
s'assurer que nos images Docker sont exemptes de vulnérabilités connues et suivent les meilleures pratiques de sécurité.

### Projets pour s'entraîner

* **Niveau Débutant : Personnaliser les informations utilisateur**
    * **Objectif** : Synchroniser plus de données lors du login social.
    * **Piste technique** : Modifiez votre `GithubAuthenticator` (ou `GoogleAuthenticator`). Après avoir récupéré
      l'utilisateur depuis le service externe, récupérez aussi son nom ou son avatar. Ajoutez ces champs à votre entité
      `User` et assurez-vous qu'ils sont mis à jour dans votre base de données à chaque connexion.

* **Niveau Intermédiaire : Implémenter un client OAuth2 personnalisé**
    * **Objectif** : Comprendre le fonctionnement interne d'un client OAuth2.
    * **Piste technique** : Trouvez une API qui utilise OAuth2 mais qui n'a pas de provider pré-fait dans la librairie
      `league/oauth2-client` (ex: une API moins connue). Lisez la documentation de `league/oauth2-client` pour apprendre
      à créer votre propre classe de `Provider` en héritant de `AbstractProvider`. Implémentez les méthodes requises (
      `getBaseAuthorizationUrl`, `getBaseAccessTokenUrl`, `getResourceOwnerDetailsUrl`).

* **Niveau Avancé : Mettre en place Keycloak localement**
    * **Objectif** : Expérimenter avec un véritable Identity Provider.
    * **Piste technique** : (Projet complexe) Ajoutez un service Keycloak à votre `docker-compose.yml`. Démarrez-le et
      accédez à son interface d'administration. Créez un "realm" et un "client" pour votre application Symfony. Utilisez
      un bundle comme `stephanecollot/keycloak-bundle` pour configurer Symfony afin qu'il délègue son authentification à
      votre instance Keycloak via le protocole OpenID Connect (une surcouche d'OAuth2 pour l'authentification).