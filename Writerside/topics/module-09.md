# Module 9 : Intégration front-back : API REST Symfony + fetch/axios

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Configurer** la communication inter-domaines (CORS) dans Symfony pour autoriser les requêtes de votre front-end.
* **Consommer** les endpoints de votre API REST Symfony depuis une application Next.js en utilisant `fetch`.
* **Récupérer** des données côté serveur (`getServerSideProps`) et les passer en props à vos composants pour
  l'affichage.
* **Gérer** les erreurs de communication entre le front-end et le back-end (API indisponible, ressource non trouvée...).
* **Utiliser** la librairie `axios` comme alternative à `fetch` pour des appels API plus structurés.

### Introduction : Le système de commande électronique du restaurant

Imaginez notre restaurant. Le serveur (notre application Next.js) prend la commande du client. La cuisine (notre API
Symfony) attend les ordres. Comment le serveur transmet-il la commande ? S'il crie à travers la salle, c'est le chaos.
S'il écrit sur un bout de papier, il peut y avoir des erreurs de lecture.

La solution moderne ? Un **système de commande électronique**. Le serveur tape la commande sur une tablette. La tablette
envoie une requête structurée et standardisée (une "commande") via le réseau Wi-Fi de l'établissement. Un écran en
cuisine affiche instantanément la commande, sans ambiguïté. Le chef la prépare et, une fois prête, le système notifie le
serveur que le plat (la "réponse") est disponible au passe-plat.

Dans ce module, nous allons installer et utiliser ce "système de commande électronique". Notre tablette sera l'API
`fetch` du navigateur (ou la librairie `axios`), la commande sera la requête HTTP, et le plat servi sera la réponse JSON
de notre API Symfony. C'est le moment où tout s'assemble !

### L'essentiel : De la requête à l'affichage

#### 1. Le prérequis : La poignée de main (CORS)

Avant même d'envoyer la première commande, il y a une règle de sécurité fondamentale à respecter. Par défaut, les
navigateurs web interdisent à une page web (ex: `http://localhost:3000`) de faire des requêtes vers un autre domaine (
ex: `http://localhost:8000`). C'est la **Same-Origin Policy**.

* **Analogie : Le badge d'accès à la cuisine**
  Un serveur embauché pour la salle n'a pas automatiquement le droit d'entrer dans la cuisine. Il doit avoir un badge,
  une autorisation explicite. Le **CORS (Cross-Origin Resource Sharing)** est le protocole qui permet à notre serveur
  Symfony de dire : "J'autorise les serveurs venant de `http://localhost:3000` à me passer des commandes."

Dans Symfony, la gestion du CORS est grandement simplifiée par un bundle.

<procedure title="Configuration du CORS dans Symfony">
    <p>Ouvrez le terminal dans votre projet Symfony (<code>bloggy</code>).</p>
    <step>
        Installez le bundle NelmioCorsBundle :
        <code-block lang="bash">
        composer require nelmio/cors-bundle
        </code-block>
    </step>
    <step>
        Symfony va vous proposer d'activer la "recette" du bundle. Acceptez. Cela va créer un fichier de configuration pour vous.
    </step>
    <step>
        Ouvrez le nouveau fichier <code>config/packages/nelmio_cors.yaml</code> et configurez-le pour autoriser votre application Next.js :
        <code-block lang="yaml">
        # config/packages/nelmio_cors.yaml
        nelmio_cors:
            defaults:
                origin_regex: true
                allow_origin: ['%env(CORS_ALLOW_ORIGIN)%']
                allow_methods: ['GET', 'OPTIONS', 'POST', 'PUT', 'PATCH', 'DELETE']
                allow_headers: ['Content-Type', 'Authorization']
                expose_headers: ['Link']
                max_age: 3600
            paths:
                '^/': null
        </code-block>
    </step>
    <step>
        Enfin, ajoutez l'URL de votre front-end dans votre fichier <code>.env</code> ou <code>.env.local</code> de Symfony :
        <code-block lang="dotenv">
        # .env ou .env.local de Symfony
        CORS_ALLOW_ORIGIN='^https://?localhost(:[0-9]+)?$'
        </code-block>
        Cette expression régulière autorise toutes les requêtes venant de localhost, quel que soit le port. C'est parfait pour le développement.
    </step>
</procedure>

Notre cuisine est maintenant prête à recevoir des commandes de notre salle de restaurant.

#### 2. La première commande : `fetch` dans `getServerSideProps`

Nous allons maintenant connecter notre page qui liste les articles (que nous allons créer dans Next.js) à notre API
Symfony. Nous utiliserons la fonction `fetch`, qui est intégrée à Node.js (côté serveur) et aux navigateurs (côté
client).

Créons une page `src/pages/articles/index.js` dans notre projet `bloggy-next`.

```jsx
// src/pages/articles/index.js
import Link from 'next/link';

// Le composant reçoit les articles via les props, comme dans le module précédent
function ArticlesListPage({articles}) {
    // Gestion du cas où il y a une erreur
    if (!articles) {
        return <p>Impossible de charger les articles pour le moment.</p>;
    }

    return (
        <div>
            <h1>Nos Articles</h1>
            <ul>
                {articles.map((article) => (
                    <li key={article.id}>
                        <Link href={`/articles/${article.id}`}>
                            <a>{article.title}</a>
                        </Link>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export async function getServerSideProps() {
    try {
        // On appelle notre API Symfony !
        const response = await fetch('http://localhost:8000/api/articles');

        // Si la réponse n'est pas OK (ex: 404, 500), on gère l'erreur
        if (!response.ok) {
            console.error('API response was not ok.', response.status);
            return {props: {articles: null}}; // On passe null au composant
        }

        // On transforme la réponse JSON en objet JavaScript
        const articlesData = await response.json();

        return {
            props: {
                articles: articlesData, // On passe les données au composant
            },
        };
    } catch (error) {
        console.error('Failed to fetch articles:', error);
        return {props: {articles: null}}; // En cas d'erreur réseau
    }
}

export default ArticlesListPage;
```

Et voilà ! Le pont est construit. Le flux est le suivant :

```plantuml
@startuml
!theme vibrant

participant "Navigateur" as Browser
participant "Serveur Next.js" as NextServer
participant "API Symfony" as SymfonyApi

autonumber

Browser -> NextServer: Demande la page /articles
group "Exécution de getServerSideProps"
    NextServer -> SymfonyApi: GET http://localhost:8000/api/articles
    SymfonyApi -> SymfonyApi: Récupère les articles (BDD, Cache...)
    SymfonyApi --> NextServer: Réponse 200 OK avec JSON des articles
end
NextServer -> NextServer: Fait le rendu HTML de la page avec les données
NextServer --> Browser: Envoie la page HTML complète

@enduml
```

#### Exercice 1 : Créer une page de détail pour un article

**Énoncé** : En vous basant sur le code précédent et le TP du module 8, créez la page dynamique
`src/pages/articles/[id].js`. Cette page doit :

1. Utiliser `getServerSideProps` pour récupérer l'ID de l'article depuis `context.params`.
2. Faire un appel `fetch` à votre API Symfony sur l'endpoint `/api/articles/{id}`.
3. Afficher le titre et le contenu de l'article dans le composant.
4. Gérer le cas où l'article n'est pas trouvé (l'API renvoie une 404).

##### Correction exercice 1 {collapsible='true'}

```jsx
// src/pages/articles/[id].js
import Link from 'next/link';

function ArticleDetailPage({article}) {
    if (!article) {
        return (
            <div>
                <h1>Article non trouvé</h1>
                <p>
                    L'article que vous cherchez n'existe pas.
                </p>
                <Link href="/articles"><a>Retour à la liste</a></Link>
            </div>
        );
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <p><em>Catégorie : {article.category}</em></p>
            <div dangerouslySetInnerHTML={{__html: article.content}}/>
            <hr/>
            <Link href="/articles"><a>Retour à la liste</a></Link>
        </article>
    );
}

export async function getServerSideProps(context) {
    const {id} = context.params;

    try {
        const response = await fetch(`http://localhost:8000/api/articles/${id}`);

        // Si l'API renvoie une 404, on veut afficher une page d'erreur
        if (!response.ok) {
            return {
                // Cette option de Next.js rendra directement la page 404
                notFound: true,
            };
        }

        const articleData = await response.json();

        return {
            props: {
                article: articleData,
            },
        };
    } catch (error) {
        console.error(`Failed to fetch article ${id}:`, error);
        // En cas d'erreur serveur, on peut passer une prop d'erreur
        return {props: {article: null}};
    }
}

export default ArticleDetailPage;
```

### Pour aller plus loin : `axios` et le fetching côté client

#### `axios` : Une alternative plus robuste

`fetch` est excellent car il est natif, mais il peut être un peu verbeux, notamment pour la gestion des erreurs. `axios`
est une librairie très populaire qui simplifie les appels HTTP.

**Avantages :**

* Transforme automatiquement les réponses JSON.
* Gère mieux les erreurs (une réponse 4xx ou 5xx lève directement une exception).
* Permet de créer des "instances" avec une configuration de base (URL de base, en-têtes...).

**Exemple avec `axios` :**

1. Installation : `npm install axios`
2. Le code refactorisé :

```js
// Dans getServerSideProps
import axios from 'axios';

// ...
export async function getServerSideProps() {
    try {
        const response = await axios.get('http://localhost:8000/api/articles');
        return {
            props: {
                // La donnée est directement dans response.data
                articles: response.data,
            },
        };
    } catch (error) {
        // axios lève une erreur pour les status >= 400
        console.error('Failed to fetch articles with axios:', error.message);
        return {props: {articles: null}};
    }
}
```

Le code est un peu plus concis et la gestion d'erreur est plus naturelle avec `try...catch`.

#### Fetching côté client avec `useEffect`

Parfois, on n'a pas besoin de pré-rendre toutes les données. Pour des données moins critiques ou qui changent très
souvent (comme une section de commentaires), on peut les charger côté client, *après* que la page a été affichée. C'est
le rôle du hook `useEffect`.

```jsx
// Dans un composant CommentsSection.jsx
import {useState, useEffect} from 'react';

function CommentsSection({articleId}) {
    const [comments, setComments] = useState([]);
    const [isLoading, setIsLoading] = useState(true);

    useEffect(() => {
        // Cette fonction s'exécute après le premier rendu du composant
        fetch(`http://localhost:8000/api/articles/${articleId}/comments`)
            .then(res => res.json())
            .then(data => {
                setComments(data);
                setIsLoading(false);
            });
    }, [articleId]); // Le tableau de dépendances : ré-exécute l'effet si articleId change

    if (isLoading) return <p>Chargement des commentaires...</p>;

    return (
        <ul>
            {comments.map(comment => <li key={comment.id}>{comment.content}</li>)}
        </ul>
    );
}
```

### TP : Connexion complète du blog

**Énoncé :**

L'objectif est de rendre notre application Next.js entièrement dynamique en la branchant sur l'API Symfony que nous
avons construite dans les modules précédents.

1. **Étape 1 : Vérification des prérequis.**
    * Assurez-vous que votre projet Symfony (`bloggy`) est lancé et accessible (`symfony server:start`).
    * Assurez-vous que le `nelmio/cors-bundle` est bien configuré pour accepter les requêtes de votre projet Next.js.
    * Assurez-vous que vos fixtures sont chargées (`doctrine:fixtures:load`) pour avoir des données.

2. **Étape 2 : Connecter la page de liste des articles.**
    * Créez (ou modifiez) la page `src/pages/articles/index.js` dans votre projet Next.js (`bloggy-next`).
    * Utilisez `getServerSideProps` et `fetch` (ou `axios`) pour appeler votre endpoint `GET /api/articles`.
    * Affichez la liste des articles. Pour chaque article, créez un lien avec le composant `<Link>` qui pointe vers sa
      page de détail (ex: `/articles/1`).

3. **Étape 3 : Connecter la page de détail d'un article.**
    * Créez (ou modifiez) la page `src/pages/articles/[id].js`.
    * Utilisez `getServerSideProps` pour récupérer l'ID et appeler votre endpoint `GET /api/articles/{id}`.
    * Affichez toutes les informations de l'article (titre, contenu, catégorie...).

4. **Étape 4 (Bonus) : Créer un article depuis le front-end.**
    * Créez une nouvelle page `src/pages/articles/new.js`.
    * Créez un formulaire simple avec des champs pour le titre et le contenu (utilisez `useState` pour contrôler les
      inputs).
    * À la soumission du formulaire, faites un appel `POST` avec `fetch` ou `axios` à votre endpoint Symfony
      `POST /api/articles`. Vous devrez configurer les en-têtes (`'Content-Type': 'application/json'`) et le corps de la
      requête (`JSON.stringify(data)`).
    * Une fois la requête réussie, redirigez l'utilisateur vers la page de liste des articles en utilisant le
      `useRouter` de Next.js.

#### Correction TP : Connexion complète du blog {collapsible="true"}

##### Étape 2 et 3 : Pages de liste et de détail

Ces étapes sont identiques aux exemples et exercices déjà corrigés dans ce module. Le point clé est de remplacer l'URL
de `jsonplaceholder` par `http://localhost:8000/api/articles`.

##### Étape 4 : Créer un article (page `new.js`)

```jsx
// src/pages/articles/new.js
import {useState} from 'react';
import {useRouter} from 'next/router'; // Pour la redirection

function NewArticlePage() {
    const [title, setTitle] = useState('');
    const [content, setContent] = useState('');
    const [error, setError] = useState(null);
    const router = useRouter();

    const handleSubmit = async (event) => {
        event.preventDefault();
        setError(null);

        const articleData = {
            title,
            content,
            // Dans une vraie app, on enverrait aussi slug, categoryId, etc.
            // Notre API Symfony devra être adaptée pour gérer ça.
            // Pour l'instant, on suppose que l'API peut gérer title/content.
        };

        try {
            const response = await fetch('http://localhost:8000/api/articles', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify(articleData),
            });

            if (!response.ok) {
                throw new Error('La création de l\'article a échoué.');
            }

            // Redirection vers la liste des articles
            router.push('/articles');

        } catch (err) {
            setError(err.message);
        }
    };

    return (
        <div>
            <h1>Créer un nouvel article</h1>
            <form onSubmit={handleSubmit}>
                <div>
                    <label htmlFor="title">Titre</label>
                    <input
                        id="title"
                        type="text"
                        value={title}
                        onChange={(e) => setTitle(e.target.value)}
                        required
                    />
                </div>
                <div>
                    <label htmlFor="content">Contenu</label>
                    <textarea
                        id="content"
                        value={content}
                        onChange={(e) => setContent(e.target.value)}
                        required
                    />
                </div>
                <button type="submit">Créer</button>
                {error && <p style={{color: 'red'}}>{error}</p>}
            </form>
        </div>
    );
}

export default NewArticlePage;
```

<warning>Pour que ce bonus fonctionne, l'endpoint `POST /api/articles` de Symfony doit être capable de recevoir du JSON et de créer une entité. Cela nécessite de récupérer le corps de la requête (`$request->getContent()`) et de le désérialiser (avec le `Serializer` de Symfony, par exemple).</warning>

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. À quoi sert la configuration CORS côté back-end (Symfony) ?
   - a) À sécuriser la base de données contre les injections SQL.
   - b) À autoriser les navigateurs à exécuter des requêtes vers notre API depuis un domaine différent.
   - c) À compresser les réponses JSON pour qu'elles soient plus légères.
   - d) À traduire le PHP en JavaScript.

2. Vous utilisez `fetch` pour appeler une API. La requête se passe bien, mais l'API renvoie un statut 404. Que se
   passe-t-il dans votre code ?
   - a) `fetch` lève une exception qui est attrapée par le bloc `catch`.
   - b) La promesse de `fetch` est résolue, mais la propriété `response.ok` sera `false`.
   - c) `fetch` retourne `null`.
   - d) Le navigateur affiche directement une page 404.

3. Dans quel contexte s'exécute le code à l'intérieur de `useEffect(() => { ... }, [])` ?
   - a) Côté serveur, avant que la page ne soit construite.
   - b) Côté client, une seule fois, après que le composant a été affiché à l'écran.
   - c) Côté client, à chaque fois que le composant est mis à jour.
   - d) Sur le serveur de l'API (Symfony).

**Questions ouvertes**

4. Décrivez le chemin complet d'une donnée, de la base de données PostgreSQL jusqu'à son affichage sur une page Next.js
   en utilisant le SSR.
5. Pourquoi pourrait-on choisir `axios` plutôt que `fetch` pour un projet d'envergure ? Citez deux raisons.

</tab>
<tab title="Réponses">

1.  **b) À autoriser les navigateurs à exécuter des requêtes vers notre API depuis un domaine différent.** C'est la définition même du CORS.
2.  **b) La promesse de `fetch` est résolue, mais la propriété `response.ok` sera `false`.** C'est un point clé (et un piège) de `fetch` : il ne rejette la promesse que pour des erreurs réseau, pas pour des codes d'erreur HTTP.
3.  **b) Côté client, une seule fois, après que le composant a été affiché à l'écran.** Le tableau de dépendances vide `[]` signifie que l'effet ne doit pas se ré-exécuter lors des mises à jour.
4.  **Next.js (`getServerSideProps`)** envoie une requête HTTP GET à l'API Symfony. 2. **Symfony (Contrôleur)** reçoit la requête. 3. Le contrôleur demande les données à **Doctrine (Repository)**. 4. Doctrine génère une requête SQL et l'envoie à **PostgreSQL**. 5. PostgreSQL retourne les données brutes. 6. Doctrine transforme les données en objets Entité. 7. Le contrôleur Symfony **sérialise** les objets en JSON et les renvoie dans la réponse HTTP. 8. **Next.js** reçoit la réponse JSON, la passe en `props` à son composant de page, génère le HTML final et l'envoie au navigateur.
5.  Deux raisons de choisir `axios` : 1. **Gestion d'erreur simplifiée** : `axios` rejette automatiquement les promesses pour les codes d'erreur HTTP (4xx, 5xx), ce qui permet de tout gérer dans un seul bloc `catch`. 2. **Configuration centralisée** : On peut créer une instance `axios` avec une URL de base, des en-têtes par défaut (comme un token d'authentification), et des intercepteurs pour gérer les requêtes/réponses de manière globale, ce qui rend le code plus propre et plus facile à maintenir.

</tab>
</tabs>

### Conclusion

C'est un jalon majeur que vous venez de franchir ! Le pont est construit, le dialogue est établi. Votre application
n'est plus constituée de deux parties isolées, mais d'un système full-stack cohérent et fonctionnel. Vous savez comment
sécuriser la communication avec CORS, comment récupérer des données avec différentes stratégies (SSR, CSR), et comment
gérer les inévitables erreurs qui peuvent survenir.

Notre restaurant est désormais pleinement opérationnel. La salle communique avec la cuisine, les plats sont préparés sur
commande et servis aux clients. Mais pour l'instant, notre restaurant est une construction unique sur notre propre
terrain. Comment faire pour le "packager" de manière à pouvoir le reconstruire à l'identique n'importe où, que ce soit
sur l'ordinateur d'un collègue ou sur un serveur en production ? La réponse est dans le prochain module : Docker et la
conteneurisation.

### Projets pour s'entraîner

* **Niveau Débutant : Affichage de la météo**
    * **Objectif** : Pratiquer les appels à une API externe.
    * **Piste technique** : Créez une page Next.js qui utilise `getServerSideProps` pour appeler une API météo
      gratuite (comme OpenWeatherMap). Affichez la température et la description du temps pour une ville donnée.

* **Niveau Intermédiaire : Un Pokedex**
    * **Objectif** : Gérer la pagination et les appels multiples.
    * **Piste technique** : Utilisez l'API publique PokeAPI. Créez une page qui liste les 20 premiers Pokémons. Ajoutez
      des boutons "Suivant" et "Précédent" qui, au clic, refont un appel API côté client (`useEffect`) pour charger la
      page suivante/précédente de résultats.

* **Niveau Avancé : Interface de gestion complète**
    * **Objectif** : Implémenter un CRUD (Create, Read, Update, Delete) complet.
    * **Piste technique** : Reprenez le TP du blog. Créez les endpoints manquants dans Symfony (`PUT /api/articles/{id}`
      et `DELETE /api/articles/{id}`). Côté Next.js, sur la page de détail de l'article, ajoutez des boutons "Modifier"
      et "Supprimer". "Modifier" doit mener à un formulaire pré-rempli qui fera une requête `PUT` à la soumission. "
      Supprimer" doit faire une requête `DELETE` et rediriger l'utilisateur.