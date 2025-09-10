# Module 13 : Sécurité : authentification, autorisations

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Distinguer** clairement l'authentification ("qui êtes-vous ?") de l'autorisation ("qu'avez-vous le droit de
  faire ?").
* **Implémenter** un système d'authentification basé sur les JSON Web Tokens (JWT) dans Symfony.
* **Protéger** des routes d'API spécifiques pour qu'elles ne soient accessibles qu'aux utilisateurs authentifiés ou
  ayant un certain rôle.
* **Stocker** un JWT de manière sécurisée côté client dans votre application Next.js.
* **Créer** des pages et des composants protégés dans Next.js qui ne sont accessibles qu'aux utilisateurs connectés.

### Introduction : La sécurité d'une boîte de nuit

Imaginez que votre application est une boîte de nuit branchée. La sécurité se fait en deux étapes :

1. **L'Authentification (Le physionomiste à l'entrée)** : Vous arrivez à l'entrée. Le physionomiste vous demande votre
   carte d'identité. Il vérifie que vous êtes bien la personne que vous prétendez être et que vous avez l'âge légal. Une
   fois votre identité validée, il vous laisse entrer. L'authentification, c'est ce processus unique de **vérification
   de l'identité**.

2. **L'Autorisation (Le bracelet que l'on vous donne)** : Une fois à l'intérieur, on vous met un bracelet.
    * Un bracelet standard vous donne le droit d'aller au bar et sur la piste de danse.
    * Un bracelet VIP vous donne le droit, en plus, d'accéder au carré VIP.
      À chaque fois que vous voulez accéder à une zone, le personnel de sécurité ne regarde plus votre carte d'identité,
      il regarde simplement la couleur de votre bracelet. L'autorisation, c'est la vérification des **droits** que vous
      possédez pour effectuer une action ou accéder à une ressource.

Dans ce module, nous allons mettre en place notre physionomiste (le système de login) qui délivrera des bracelets
inviolables (les JWT), puis nous posterons des gardes (la protection des routes) qui vérifieront ces bracelets partout
dans notre application.

### L'essentiel : L'authentification avec JWT

Pour une API REST découplée, la méthode d'authentification la plus courante est le **JSON Web Token (JWT)**.

* **Analogie : Le bracelet de festival infalsifiable**
  Un JWT est comme un bracelet de festival high-tech. Il contient des informations sur vous (votre nom, vos droits VIP)
  et il est scellé par une signature cryptographique que seul l'organisateur (notre serveur Symfony) peut créer. Quand
  vous le présentez, le personnel n'a pas besoin d'appeler le bureau central ; il peut vérifier l'authenticité de la
  signature directement. C'est un système **sans état (stateless)**, ce qui est parfait pour les API.

Un JWT est composé de 3 parties : Header, Payload, Signature.

Le flux d'authentification est le suivant :

```plantuml
@startuml
!theme vibrant
autonumber

actor Client as "User (Next.js)"
participant Server as "API (Symfony)"

Client -> Server: POST /api/login_check\n(avec email/password)
Server -> Server: Vérifie les identifiants en BDD
alt Identifiants valides
    Server -> Server: Crée un JWT (contenant user_id, roles)
    Server --> Client: Réponse 200 OK\n(avec le token JWT)
    Client -> Client: Stocke le token (ex: localStorage)
else Identifiants invalides
    Server --> Client: Réponse 401 Unauthorized
end

note right of Client
  Pour les requêtes suivantes...
end note

Client -> Server: GET /api/me\n(Header: Authorization: Bearer <token>)
Server -> Server: Valide la signature du token
alt Token valide
    Server --> Client: Réponse 200 OK\n(avec les données de l'utilisateur)
else Token invalide/expiré
    Server --> Client: Réponse 401 Unauthorized
end

@enduml
```

#### 1. Mise en place de l'authentification JWT dans Symfony

Heureusement, un bundle très populaire, `lexik/jwt-authentication-bundle`, fait tout le travail difficile pour nous.

<procedure title="Configuration de l'authentification JWT">
    <step>
        <b>Installer les dépendances</b> :
        <code-block lang="bash">
        composer require lexik/jwt-authentication-bundle
        </code-block>
    </step>
    <step>
        <b>Générer les clés de sécurité</b> : Le bundle a besoin de clés privée et publique pour signer et vérifier les tokens.
        <code-block lang="bash">
        mkdir -p config/jwt
        openssl genpkey -out config/jwt/private.pem -aes256 -algorithm rsa -pkeyopt rsa_keygen_bits:4096
        openssl pkey -in config/jwt/private.pem -out config/jwt/public.pem -pubout
        </code-block>
        (On vous demandera un mot de passe pour la clé privée, mettez ce que vous voulez et notez-le).
    </step>
    <step>
        <b>Configurer le bundle</b> : Créez <code>config/packages/lexik_jwt_authentication.yaml</code>.
        <code-block lang="yaml">
        lexik_jwt_authentication:
            secret_key:       '%env(resolve:JWT_SECRET_KEY)%'
            public_key:       '%env(resolve:JWT_PUBLIC_KEY)%'
            pass_phrase:      '%env(JWT_PASSPHRASE)%'
            token_ttl:        3600 # Durée de vie du token en secondes (1h)
        </code-block>
        Et ajoutez les variables correspondantes dans votre <code>.env.local</code>.
    </step>
    <step>
        <b>Configurer la sécurité de Symfony</b> : Modifiez <code>config/packages/security.yaml</code>.
        <code-block lang="yaml">
        security:
            # ...
            enable_authenticator_manager: true
            password_hashers:
                App\Entity\User: 'auto'
            providers:
                app_user_provider:
                    entity:
                        class: App\Entity\User
                        property: email
            firewalls:
                # Firewall pour l'authentification
                login:
                    pattern: ^/api/login
                    stateless: true
                    json_login:
                        check_path: /api/login_check # Le bundle écoute sur cette route
                        success_handler: lexik_jwt_authentication.handler.authentication_success
                        failure_handler: lexik_jwt_authentication.handler.authentication_failure
                # Firewall pour les routes API sécurisées
                api:
                    pattern:   ^/api
                    stateless: true
                    jwt: ~ # On active l'authentification par JWT ici
        </code-block>
    </step>
</procedure>

<warning title="Prérequis sur l'entité User">
Pour que cela fonctionne, votre entité <code>User</code> doit implémenter <code>UserInterface</code> et <code>PasswordAuthenticatedUserInterface</code>. La commande <code>make:user</code> de Symfony le fait pour vous. Assurez-vous aussi d'avoir une propriété `roles` (de type `json`) qui contient au moins `["ROLE_USER"]`.
</warning>

#### 2. Protéger des routes spécifiques

Maintenant que le firewall `api` est configuré, toutes les routes commençant par `/api` (sauf `/api/login`)
nécessiteront un token JWT valide.

Si vous voulez un contrôle plus fin, par exemple pour autoriser l'accès à certaines routes pour tout le monde, ou
restreindre d'autres aux administrateurs, vous pouvez le configurer dans `security.yaml` ou directement dans le
contrôleur.

```php
// src/Controller/Api/ArticleController.php
use Symfony\Component\Security\Http\Attribute\IsGranted;

// ...

class ArticleController extends AbstractController
{
    #[Route('/api/articles', name: 'api_article_create', methods: ['POST'])]
    // Seuls les utilisateurs avec le rôle ADMIN peuvent accéder à cette méthode.
    #[IsGranted('ROLE_ADMIN')] 
    public function create(): JsonResponse
    {
        // ... logique de création
    }
}
```

#### Exercice 1 : Créer un endpoint de profil utilisateur

**Énoncé** : Créez un endpoint `GET /api/me` qui ne doit être accessible qu'à un utilisateur authentifié. Ce endpoint
doit retourner les informations de l'utilisateur actuellement connecté (id, email, roles).

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. Créez un `Api/UserController.php` si vous ne l'avez pas déjà.
2. Ajoutez la méthode suivante :

   ```php
   // src/Controller/Api/UserController.php
   namespace App\Controller\Api;

   use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
   use Symfony\Component\HttpFoundation\JsonResponse;
   use Symfony\Component\Routing\Annotation\Route;
   use Symfony\Component\Security\Http\Attribute\IsGranted;

   class UserController extends AbstractController
   {
       #[Route('/api/me', name: 'api_me', methods: ['GET'])]
       #[IsGranted('ROLE_USER')] // Protection : l'utilisateur doit au moins être connecté.
       public function me(): JsonResponse
       {
           // La méthode $this->getUser() renvoie l'objet User de l'utilisateur
           // dont le token a été utilisé pour faire la requête.
           $user = $this->getUser();
   
           if (!$user) {
               return $this->json(['message' => 'Utilisateur non trouvé'], 404);
           }
   
           $userData = [
               'id' => $user->getId(),
               'email' => $user->getEmail(),
               'roles' => $user->getRoles(),
           ];
   
           return $this->json($userData);
       }
   }
   ```
   Pour tester, vous devez d'abord faire un `POST` sur `/api/login_check` avec des identifiants valides pour obtenir un
   token, puis faire un `GET` sur `/api/me` en ajoutant l'en-tête `Authorization: Bearer <votre_token>`.

</tab>
</tabs>

### Pour aller plus loin : Intégration côté Front-end

#### Stocker le JWT

Une fois le token reçu, le client doit le stocker pour pouvoir le renvoyer dans les requêtes suivantes. La méthode la
plus simple est le `localStorage` du navigateur.

```javascript
// Dans la fonction de soumission du formulaire de login
const response = await axios.post('/api/login_check', {username, password});
const token = response.data.token;

// On stocke le token dans le localStorage
localStorage.setItem('authToken', token);
```

<warning title="Sécurité et XSS">

Stocker le JWT dans le <code>localStorage</code> est simple mais le rend vulnérable aux attaques XSS (Cross-Site Scripting). Si un script malveillant est injecté dans votre page, il peut lire et voler le token. Une alternative plus sécurisée est d'utiliser des cookies <code>HttpOnly</code>, que nous n'aborderons pas en détail ici mais qui est la pratique recommandée en production.

</warning>

#### Envoyer le token à chaque requête

Nous devons ajouter l'en-tête `Authorization` à chaque requête vers notre API. Le faire manuellement partout est
fastidieux. Les intercepteurs `axios` sont parfaits pour ça.

```javascript
// Dans un fichier de configuration d'axios, ex: src/lib/axios.js
import axios from 'axios';

const apiClient = axios.create({
    baseURL: process.env.NEXT_PUBLIC_API_URL,
});

// Intercepteur pour ajouter le token à chaque requête sortante
apiClient.interceptors.request.use(config => {
    const token = localStorage.getItem('authToken');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

export default apiClient;
```

#### Gérer l'état d'authentification et les pages protégées

Pour savoir dans toute l'application si l'utilisateur est connecté, le meilleur outil est le **Context API** de React.
On crée un "contexte" d'authentification qui contiendra l'état de l'utilisateur et les fonctions `login`/`logout`.

### TP : Mettre en place un flux d'authentification complet

**Énoncé :**

1. **Étape 1 : Finaliser le back-end.**
    * Assurez-vous que votre entité `User` est correcte et que vos `security.yaml` et `lexik_jwt_authentication.yaml`
      sont bien configurés.
    * Utilisez les fixtures pour créer un utilisateur normal (`ROLE_USER`) et un admin (`ROLE_USER`, `ROLE_ADMIN`).
    * Protégez la route `POST /api/articles` pour qu'elle ne soit accessible qu'aux `ROLE_ADMIN`.

2. **Étape 2 : Créer un Contexte d'Authentification.**
    * Dans votre projet Next.js, créez un fichier `src/context/AuthContext.js`.
    * Créez un `AuthContext` qui expose `user`, `token`, une fonction `login(email, password)` et une fonction
      `logout()`.
    * La fonction `login` doit appeler l'API, stocker le token, et mettre à jour l'état. `logout` doit effacer le token
      et l'état.
    * Entourez votre application principale (`src/pages/_app.js`) avec le `AuthProvider`.

3. **Étape 3 : Créer la page de connexion.**
    * Créez une page `src/pages/login.js`.
    * Créez un formulaire de connexion (email/password).
    * Au `submit`, appelez la fonction `login` de votre `AuthContext`.
    * En cas de succès, redirigez l'utilisateur vers la page d'accueil.

4. **Étape 4 : Créer une page protégée.**
    * Modifiez la page de création d'article (`src/pages/articles/new.js`).
    * Utilisez le `AuthContext` pour vérifier si un utilisateur est connecté.
    * S'il n'est pas connecté, redirigez-le vers la page de login.

#### Correction TP : Mettre en place un flux d'authentification complet {collapsible="true"}


##### Étape 2 : Le Contexte d'Authentification (simplifié)

```jsx
// src/context/AuthContext.js
import {createContext, useState, useContext} from 'react';
import axios from 'axios';
import {useRouter} from 'next/router';

const AuthContext = createContext();

export const AuthProvider = ({children}) => {
    const [user, setUser] = useState(null);
    const [token, setToken] = useState(null);
    const router = useRouter();

    const login = async (email, password) => {
        try {
            const response = await axios.post('http://localhost:8000/api/login_check', {
                username: email, // Symfony attend 'username' par défaut
                password: password,
            });
            const {token} = response.data;
            setToken(token);
            localStorage.setItem('authToken', token);
            // Dans une vraie app, on irait chercher les infos user avec /api/me
            // setUser(userInfo);
            router.push('/'); // Redirection
        } catch (error) {
            console.error("Erreur de connexion", error);
            // Gérer l'affichage de l'erreur
        }
    };

    const logout = () => {
        setUser(null);
        setToken(null);
        localStorage.removeItem('authToken');
        router.push('/login');
    };

    const authContextValue = {user, token, login, logout};

    return <AuthContext.Provider value={authContextValue}>{children}</AuthContext.Provider>;
};

export const useAuth = () => useContext(AuthContext);
```

**`src/pages/_app.js`**

```jsx
import {AuthProvider} from '../context/AuthContext';

// ...
function MyApp({Component, pageProps}) {
    return (
        <AuthProvider>
            <Component {...pageProps} />
        </AuthProvider>
    );
}

// ...
```

##### Étape 3 : Page de connexion

```jsx
// src/pages/login.js
import {useState} from 'react';
import {useAuth} from '../context/AuthContext';

export default function LoginPage() {
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    const {login} = useAuth();

    const handleSubmit = (e) => {
        e.preventDefault();
        login(email, password);
    };
    // ... JSX du formulaire qui met à jour email et password
}
```

##### Étape 4 : Page protégée

```jsx
// src/pages/articles/new.js
import {useEffect} from 'react';
import {useRouter} from 'next/router';
import {useAuth} from '../context/AuthContext';

export default function NewArticlePage() {
    const {token} = useAuth(); // On récupère le token du contexte
    const router = useRouter();

    useEffect(() => {
        // On vérifie côté client si le token est présent
        const storedToken = localStorage.getItem('authToken');
        if (!storedToken) {
            router.push('/login');
        }
    }, [router]);

    // ... JSX du formulaire de création d'article
}
```

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la principale caractéristique d'un système d'authentification basé sur JWT ?
    - Il nécessite une session stockée sur le serveur pour chaque utilisateur.
    - Il est "stateless" (sans état), le serveur n'a pas besoin de stocker d'informations sur les sessions.
    - Il ne fonctionne qu'avec des bases de données SQL.
    - Il ne peut pas gérer les rôles et permissions.

2. Comment un client doit-il envoyer un JWT au serveur pour s'authentifier sur une route protégée ?
    - Dans un cookie nommé `jwt_token`.
    - En tant que paramètre d'URL, ex: `?token=...`
    - Dans l'en-tête HTTP `Authorization` avec le préfixe `Bearer `.
    - Dans le corps d'une requête POST.

3. Dans Symfony, si vous voulez qu'une route soit accessible uniquement aux utilisateurs ayant le rôle `ROLE_ADMIN`,
   quelle est la meilleure approche ?
    - Vérifier manuellement `$this->getUser()->getRoles()` dans le contrôleur.
    - Utiliser l'attribut `#[IsGranted('ROLE_ADMIN')]` sur la méthode du contrôleur.
    - Créer un firewall séparé juste pour les administrateurs.
    - Mettre l'URL dans un fichier `.htpasswd`.

**Questions ouvertes**

4. Décrivez le flux complet d'une requête vers une page protégée côté client. Qu'est-ce qui se passe si l'utilisateur
   n'est pas connecté ?
5. Expliquez ce qu'est une attaque XSS et pourquoi stocker un JWT dans le `localStorage` y est sensible.

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Il est "stateless" (sans état), le serveur n'a pas besoin de stocker d'informations sur les
   sessions.
2. **Réponse correcte :** Dans l'en-tête HTTP `Authorization` avec le préfixe `Bearer `.
3. **Réponse correcte :** Utiliser l'attribut `#[IsGranted('ROLE_ADMIN')]` sur la méthode du contrôleur.

**Réponses aux questions ouvertes**

4.
    1. L'utilisateur tente d'accéder à la page protégée. 2. Le composant de la page se monte. 3. Un `useEffect` ou un
       composant d'ordre supérieur (HOC) s'exécute. 4. Il vérifie la présence du token d'authentification dans le
       `localStorage` ou dans un contexte React. 5. **Si le token est absent ou invalide**, le code déclenche une
       redirection vers la page de connexion en utilisant le routeur de Next.js. 6. **Si le token est présent**, le
       rendu de la page continue normalement.

5. Une attaque XSS (Cross-Site Scripting) se produit lorsqu'un attaquant parvient à injecter du code JavaScript
   malveillant dans une page web qui est ensuite exécutée par le navigateur d'une victime. Si le JWT est stocké dans le
   `localStorage`, ce script malveillant peut y accéder librement (via `localStorage.getItem('authToken')`) et l'envoyer
   au serveur de l'attaquant. L'attaquant peut alors usurper l'identité de la victime. Les cookies `HttpOnly`, en
   revanche, ne sont pas accessibles via JavaScript, ce qui protège contre ce type de vol de token.

</tab>
</tabs>

### Conclusion

Vous avez maintenant ajouté le système immunitaire à votre application. Elle n'est plus une structure ouverte, mais une
forteresse capable de distinguer les amis des inconnus et de donner des accès différenciés. Vous avez mis en œuvre un
des schémas d'authentification les plus standards du web moderne (JWT) et vous savez comment l'intégrer de bout en bout,
du back-end Symfony au front-end Next.js.

Notre application est désormais fonctionnelle, performante, automatisée et sécurisée. Elle a toutes les qualités d'une
application professionnelle. Mais peut-on encore l'améliorer ? La performance est une quête sans fin. Dans le prochain
module, nous allons nous remettre dans la peau d'un ingénieur performance et explorer des techniques avancées pour
rendre notre front-end encore plus rapide et réactif.

### Projets pour s'entraîner

* **Niveau Débutant : Affichage conditionnel**
    * **Objectif** : Pratiquer la logique d'affichage basée sur l'état d'authentification.
    * **Piste technique** : Dans votre barre de navigation, affichez un lien "Connexion" si l'utilisateur n'est pas
      connecté, et son email ainsi qu'un bouton "Déconnexion" s'il est connecté. Utilisez votre `AuthContext` pour cela.

* **Niveau Intermédiaire : Implémenter les Refresh Tokens**
    * **Objectif** : Gérer la persistance de la connexion de manière sécurisée.
    * **Piste technique** : Un JWT a une durée de vie courte. Pour maintenir un utilisateur connecté plus longtemps, on
      utilise des "refresh tokens". Renseignez-vous sur le `gesdinet/jwt-refresh-token-bundle` pour Symfony. Implémentez
      le flux où, lorsque le JWT principal expire, votre front-end utilise un refresh token (à durée de vie plus longue)
      pour en demander un nouveau de manière transparente, sans que l'utilisateur ait à se reconnecter.

* **Niveau Avancé : Autorisations basées sur la possession**
    * **Objectif** : Mettre en place des règles d'autorisation fines.
    * **Piste technique** : Un utilisateur ne devrait pouvoir modifier que SES propres articles, pas ceux des autres (
      même s'il a le `ROLE_USER`). Créez un "Voter" de sécurité dans Symfony. C'est une classe qui implémente une
      logique d'autorisation complexe. Le Voter vérifiera si l'utilisateur courant (`$token->getUser()`) est bien le
      propriétaire de l'article (`$subject->getAuthor()`) sur lequel il tente de faire une action (`'edit'`).
      Utilisez-le pour protéger votre route `PUT /api/articles/{id}`.