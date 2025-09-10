# Module 8 : Next.js : SSR et routing

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** les différences fondamentales entre le rendu côté client (CSR), le rendu côté serveur (SSR) et la
  génération de site statique (SSG).
* **Créer** une nouvelle application Next.js.
* **Mettre en place** un système de navigation entre les pages basé sur le système de fichiers (file-system routing).
* **Utiliser** le composant `Link` pour des transitions de pages optimisées.
* **Récupérer** des données côté serveur avec `getServerSideProps` pour pré-remplir vos pages.

### Introduction : Le restaurant prêt à servir vs. le kit repas

Imaginez deux types de restaurants :

1. **Le Restaurant "Kit Repas" (React côté client - CSR)** : Vous arrivez, on vous donne une boîte avec tous les
   ingrédients bruts (le code JavaScript) et la recette (la logique). Vous devez retourner à votre table, déballer,
   couper, cuisiner et assembler votre propre plat. C'est flexible, mais ça demande un effort initial et du temps avant
   de pouvoir manger.
2. **Le Restaurant Traditionnel (Next.js côté serveur - SSR)** : Vous arrivez, vous vous asseyez, et quelques minutes
   plus tard, un plat chaud et entièrement préparé (la page HTML) arrive devant vous. Vous pouvez commencer à manger
   immédiatement. Les finitions (ajouter du sel, verser la sauce) peuvent se faire à table (le JavaScript s'exécute pour
   rendre la page interactive).

**Next.js** est un framework construit *sur* React. Il ne remplace pas React, il lui donne des super-pouvoirs. Son
super-pouvoir principal est de transformer notre application "Kit Repas" en un "Restaurant Traditionnel". Il exécute
notre code React sur le serveur pour générer une page HTML complète, qu'il envoie au navigateur. Le résultat ? Un temps
de chargement perçu beaucoup plus rapide et un meilleur référencement (SEO), car les moteurs de recherche voient
directement le contenu.

### L'essentiel : De la page blanche à la page pré-rendue

#### 1. Créer son premier projet Next.js

La création d'un projet Next.js est aussi simple que pour une application React de base, grâce à une commande dédiée.

<procedure title="Création d'un projet Next.js">
    <p>Ouvrez votre terminal dans votre dossier de projets (au même niveau que <code>bloggy</code> et <code>bloggy-front</code>).</p>
    <step>
        Exécutez la commande de création officielle :
        <code-block lang="bash">
        npx create-next-app@latest
        </code-block>
    </step>
    <step>
        L'installateur va vous poser plusieurs questions. Voici des choix recommandés pour commencer :
        <ul>
            <li><b>What is your project named?</b> → <code>bloggy-next</code></li>
            <li><b>Would you like to use TypeScript?</b> → <code>No</code> (pour l'instant)</li>
            <li><b>Would you like to use ESLint?</b> → <code>Yes</code></li>
            <li><b>Would you like to use Tailwind CSS?</b> → <code>No</code> (pour ne pas complexifier)</li>
            <li><b>Would you like to use `src/` directory?</b> → <code>Yes</code> (pour une meilleure organisation)</li>
            <li><b>Would you like to use App Router (recommended)?</b> → <code>No</code> (Nous allons commencer avec le <b>Pages Router</b> qui est plus simple à appréhender pour les concepts de base du SSR. L'App Router est plus récent et puissant, mais sa logique est un peu différente).</li>
            <li><b>Would you like to customize the default import alias?</b> → <code>No</code> (Appuyez sur Entrée)</li>
        </ul>
    </step>
    <step>
        Naviguez dans le nouveau dossier et lancez le serveur de développement :
        <code-block lang="bash">
        cd bloggy-next
        npm run dev
        </code-block>
        Votre site est maintenant en ligne, généralement sur <a href="http://localhost:3000">http://localhost:3000</a>.
    </step>
</procedure>

<warning title="App Router vs Pages Router">
Next.js a récemment introduit le "App Router", une nouvelle façon de structurer les applications. Pour ce cours, nous utilisons le "Pages Router" car il illustre plus directement les concepts de SSR par page (<code>getServerSideProps</code>). Les concepts fondamentaux restent les mêmes, mais la syntaxe et l'emplacement des fichiers diffèrent.
</warning>

#### 2. Le routage par le système de fichiers

Avec notre application React de base, il fallait un "routeur" spécial pour gérer les différentes pages. Next.js
simplifie radicalement cela.

* **Analogie : Le classeur bien organisé**
  Imaginez un classeur où chaque intercalaire correspond à une section de votre document. Pour trouver la section "
  Factures", vous allez directement à l'intercalaire "Factures". Le routage dans Next.js, c'est pareil. La structure de
  vos dossiers et fichiers dans le répertoire `src/pages/` définit directement les URLs de votre site.

Comment ça marche ?

* `src/pages/index.js` → `/` (la page d'accueil)
* `src/pages/about.js` → `/about`
* `src/pages/contact.js` → `/contact`
* `src/pages/blog/index.js` → `/blog`
* `src/pages/blog/[slug].js` → `/blog/mon-super-article` (route dynamique)

C'est simple, intuitif et il n'y a aucune configuration à faire.

##### Exercice 1 : Créer une page "À propos"

**Énoncé** : Créez une nouvelle page "À propos" sur votre site. Elle doit être accessible à l'URL `/about` et afficher
un titre `<h1>À propos de nous</h1>` et un paragraphe de description.

###### Correction exercice 1 {collapsible='true'}

1. Créez un nouveau fichier `src/pages/about.js`.
2. Mettez-y le code d'un composant React de base :

   ```jsx
   // src/pages/about.js
   
   function AboutPage() {
     return (
       <div>
         <h1>À propos de nous</h1>
         <p>
           Nous sommes une super équipe en train d'apprendre Next.js !
         </p>
       </div>
     );
   }
   
   export default AboutPage;
   ```
3. Sauvegardez, et sans même recharger, naviguez sur `http://localhost:3000/about`. La page apparaît !

#### 3. Naviguer entre les pages avec `Link`

Pour créer des liens entre nos pages, on pourrait utiliser la balise HTML classique `<a>`. Mais ce serait dommage ! Cela
provoquerait un rechargement complet de la page, et on perdrait la fluidité d'une application monopage (SPA).

Next.js fournit un composant spécial : `<Link>`.

* **Analogie : Le téléporteur**
  Utiliser une balise `<a>`, c'est comme prendre sa voiture pour aller d'un bâtiment à l'autre dans un grand campus.
  C'est long, il faut se garer, etc. Utiliser `<Link>`, c'est comme prendre un téléporteur : la transition est quasi
  instantanée, sans effort.

Le composant `<Link>` précharge le code de la page de destination en arrière-plan, ce qui rend la navigation côté client
extrêmement rapide.

```jsx
// src/pages/index.js
import Link from 'next/link'; // On importe le composant

export default function HomePage() {
    return (
        <div>
            <h1>Page d'accueil</h1>
            <nav>
                {/* On entoure notre balise <a> avec le composant Link */}
                <Link href="/about">
                    <a>Aller à la page À propos</a>
                </Link>
            </nav>
        </div>
    );
}
```

<tip>

Dans les versions plus récentes de Next.js, vous n'avez même plus besoin d'imbriquer une balise `<a>` à l'intérieur de `<Link>`. Vous pouvez directement écrire : `<Link href="/about">Aller à la page À propos</Link>`. 

</tip>

#### 4. `getServerSideProps` : Le pré-remplissage côté serveur

C'est ici que la magie de Next.js opère vraiment. Comment faire pour qu'une page affiche des données dynamiques (venant
de notre API Symfony, par exemple) et qu'elle soit quand même rendue sur le serveur ? Avec la fonction
`getServerSideProps`.

C'est une fonction spéciale que vous pouvez exporter depuis un fichier de page.

1. **Avant** que la page ne soit envoyée au navigateur, Next.js exécute `getServerSideProps` sur le serveur.
2. Cette fonction peut faire des choses que seul un serveur peut faire : accéder à une base de données, appeler une API
   avec des clés secrètes...
3. Elle retourne un objet `props`.
4. Next.js prend ces `props`, les injecte dans votre composant de page, et fait le rendu HTML final.
5. Il envoie le HTML complet au client.

```jsx
// src/pages/blog.js
// C'est notre composant React, il reçoit les "posts" en props.
function BlogPage({posts}) {
    return (
        <div>
            <h1>Mon Blog</h1>
            <ul>
                {posts.map((post) => (
                    <li key={post.id}>{post.title}</li>
                ))}
            </ul>
        </div>
    );
}

// C'est la fonction spéciale exécutée sur le serveur.
export async function getServerSideProps() {
    // Dans un vrai projet, on appellerait notre API Symfony ici :
    // const res = await fetch('http://mon-api-symfony.com/api/articles');
    // const posts = await res.json();

    // Pour l'exemple, on simule l'appel API.
    const posts = [
        {id: 1, title: 'Apprendre Next.js, c\'est génial'},
        {id: 2, title: 'Les avantages du SSR'},
    ];

    // Ce qui est retourné ici sera passé comme props au composant BlogPage.
    return {
        props: {
            posts,
        },
    };
}

export default BlogPage;
```

Quand un utilisateur demande la page `/blog`, il reçoit directement le HTML avec la liste des articles, sans attendre un
appel API côté client.

### Pour aller plus loin : SSG avec `getStaticProps`

Next.js propose une autre stratégie encore plus performante pour les pages dont le contenu ne change pas à chaque
requête : la **Génération de Site Statique (SSG)**.

* **Analogie : Le plat préparé à l'avance**
  Le SSR, c'est le plat cuisiné à la minute. Le SSG, c'est le plat signature du chef, préparé en grande quantité avant
  le service car il sait qu'il sera beaucoup commandé. Quand un client le demande, il n'y a plus qu'à le servir, c'est
  instantané.

Avec `getStaticProps`, la page est générée **une seule fois au moment du build** (quand vous préparez votre application
pour la production). Le résultat est un fichier HTML statique, qui peut être servi ultra-rapidement par un CDN.

C'est parfait pour des pages comme :

* Les articles de blog (leur contenu change rarement).
* Les pages marketing.
* La documentation.

La syntaxe est presque identique :

```jsx
// src/pages/posts/[id].js

// ... le composant PostPage qui reçoit "post" en prop

// Exécuté au moment du build
export async function getStaticProps(context) {
    const {id} = context.params;
    // Appel API pour récupérer le post avec l'ID "id"
    // ...
    return {
        props: {
            post,
        },
        // Optionnel : re-générer la page toutes les X secondes (Incremental Static Regeneration)
        revalidate: 60,
    };
}

// Next.js a besoin de savoir quelles pages générer
export async function getStaticPaths() {
    // Appel API pour récupérer tous les IDs de posts
    // ...
    const paths = allPostIds.map(id => ({params: {id: String(id)}}));
    return {
        paths,
        fallback: false, // Si une page n'est pas dans la liste, renvoie 404
    };
}
```

### TP : Créer une page de liste d'utilisateurs avec SSR

**Énoncé :**

Nous allons créer une page qui affiche une liste d'utilisateurs récupérée depuis une API externe (nous utiliserons l'API
de test [JSONPlaceholder](https://jsonplaceholder.typicode.com/)).

1. **Étape 1 : Créer la page.**
    * Créez une nouvelle page à l'URL `/users`. Le fichier sera donc `src/pages/users.js`.

2. **Étape 2 : Mettre en place `getServerSideProps`.**
    * Dans ce fichier, exportez une fonction `async function getServerSideProps()`.
    * À l'intérieur de cette fonction, utilisez `fetch` pour appeler l'URL `https://jsonplaceholder.typicode.com/users`.
    * Convertissez la réponse en JSON.
    * Retournez les données des utilisateurs dans l'objet `props`.

3. **Étape 3 : Afficher les données dans le composant.**
    * Créez le composant de page `UsersPage` qui reçoit la liste des utilisateurs en `props`.
    * Affichez le nom et l'email de chaque utilisateur dans une liste non ordonnée (`<ul>`).

4. **Étape 4 (Bonus) : Créer une page de détail.**
    * Créez une page dynamique `src/pages/users/[id].js`.
    * Utilisez le composant `Link` dans la liste des utilisateurs pour lier chaque nom d'utilisateur à sa page de
      détail (ex: `/users/1`).
    * Dans `[id].js`, utilisez `getServerSideProps` pour ne récupérer que les données de l'utilisateur correspondant à
      l'ID de l'URL (`context.params.id`).
    * Affichez toutes les informations de cet utilisateur.

#### Correction TP : Créer une page de liste d'utilisateurs avec SSR {collapsible="true"}

##### Étape 1 à 3 : La page de liste

```jsx
// src/pages/users.js
import Link from 'next/link';
import Head from 'next/head';

function UsersPage({users}) {
    return (
        <div>
            <Head>
                <title>Liste des Utilisateurs</title>
            </Head>
            <h1>Liste des Utilisateurs</h1>
            <ul>
                {users.map((user) => (
                    <li key={user.id}>
                        <Link href={`/users/${user.id}`}>
                            <a>{user.name}</a>
                        </Link>
                        - ({user.email})
                    </li>
                ))}
            </ul>
        </div>
    );
}

export async function getServerSideProps() {
    console.log("Fetching data on server-side..."); // Ce log n'apparaîtra que dans le terminal de votre serveur, jamais dans le navigateur !

    const res = await fetch('https://jsonplaceholder.typicode.com/users');
    const users = await res.json();

    return {
        props: {
            users,
        },
    };
}

export default UsersPage;
```

<tip>Le composant <code>&lt;Head&gt;</code> de Next.js permet de modifier dynamiquement les balises du <code>&lt;head&gt;</code> de votre page (comme le titre), ce qui est excellent pour le SEO.</tip>

##### Étape 4 : La page de détail

```jsx
// src/pages/users/[id].js
import Head from 'next/head';

function UserDetailPage({user}) {
    // Gestion du cas où l'utilisateur n'est pas trouvé
    if (!user) {
        return <p>Utilisateur non trouvé.</p>;
    }

    return (
        <div>
            <Head>
                <title>{user.name}</title>
            </Head>
            <h1>{user.name}</h1>
            <p><strong>Email:</strong> {user.email}</p>
            <p><strong>Téléphone:</strong> {user.phone}</p>
            <p><strong>Site web:</strong> {user.website}</p>
            <p><strong>Entreprise:</strong> {user.company.name}</p>
        </div>
    );
}

export async function getServerSideProps(context) {
    const {id} = context.params;

    try {
        const res = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
        if (!res.ok) {
            // Si l'API renvoie une 404 par exemple
            return {props: {user: null}};
        }
        const user = await res.json();
        return {props: {user}};
    } catch (error) {
        // En cas d'erreur réseau
        return {props: {user: null}};
    }
}

export default UserDetailPage;
```

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le principal avantage du Rendu Côté Serveur (SSR) par rapport au Rendu Côté Client (CSR) ?
   - a) Le code JavaScript est plus facile à écrire.
   - b) Le premier chargement de la page est plus rapide et le contenu est immédiatement visible, ce qui est meilleur 
     pour le SEO.
   - c) Il n'est plus nécessaire d'écrire du code CSS.
   - d) Les applications SSR n'ont pas besoin d'API pour fonctionner.

2. Dans Next.js avec le Pages Router, quel fichier correspondrait à l'URL `/products/shoes` ?
   - a) `src/pages/products-shoes.js`
   - b) `src/pages/products/shoes.js`
   - c) `src/pages/products/[category].js`
   - d) `src/app/products/shoes/page.js`

3. Quand la fonction `getServerSideProps` est-elle exécutée ?
   - a) Côté client, après le premier rendu de la page.
   - b) Une seule fois, au moment du build de l'application.
   - c) Côté serveur, à chaque fois qu'une nouvelle requête pour la page est reçue.
   - d) Côté client, juste avant que l'utilisateur ne clique sur un lien.

**Questions ouvertes**

4. Expliquez la différence entre `getServerSideProps` et `getStaticProps`. Dans quel cas utiliseriez-vous l'un plutôt
   que l'autre ?
5. Pourquoi est-il préférable d'utiliser le composant `<Link>` de Next.js plutôt qu'une balise `<a>` standard pour la
   navigation interne ?

</tab>
<tab title="Réponses">

1.  **b) Le premier chargement de la page est plus rapide et le contenu est immédiatement visible, ce qui est meilleur pour le SEO.** C'est la raison d'être du SSR.
2.  **b) `src/pages/products/shoes.js`**. Le routage basé sur les fichiers mappe directement la structure des dossiers aux URLs.
3.  **c) Côté serveur, à chaque fois qu'une nouvelle requête pour la page est reçue.** C'est ce qui garantit que les données sont toujours fraîches.
4.  `getServerSideProps` (SSR) s'exécute **à chaque requête** sur le serveur. On l'utilise pour des pages dont les données doivent être absolument à jour à chaque visite (ex: un tableau de bord, le profil d'un utilisateur connecté). `getStaticProps` (SSG) s'exécute **au moment du build**. On l'utilise pour des pages dont le contenu change rarement (ex: un article de blog, une page de documentation, une page marketing).
5.  La balise `<a>` provoque un rechargement complet de la page depuis le serveur, ce qui est lent et réinitialise l'état de l'application (comme la position de défilement). Le composant `<Link>` effectue une navigation côté client : il ne charge que le JavaScript nécessaire pour la nouvelle page et met à jour l'URL, ce qui donne une expérience utilisateur beaucoup plus fluide et rapide, similaire à une application de bureau.

</tab>
</tabs>

### Conclusion

Vous venez d'ajouter une couche de sophistication et de performance considérable à vos compétences front-end. Vous ne
savez plus seulement construire des interfaces interactives avec React, vous savez aussi comment les servir à vos
utilisateurs de la manière la plus efficace possible avec Next.js. Vous comprenez la différence cruciale entre CSR, SSR
et SSG, et vous savez choisir la bonne stratégie en fonction du type de page.

Notre "restaurant" a maintenant une salle magnifique et un service impeccable. Les plats arrivent chauds et vite sur la
table. La dernière étape, et non la moindre, est de s'assurer que les commandes passées en salle arrivent bien à la
cuisine, et que les plats préparés en cuisine sont bien ceux qui sont servis. Dans le prochain module, nous allons enfin
connecter les deux mondes : nous allons faire en sorte que notre application Next.js consomme l'API de notre back-end
Symfony.

### Projets pour s'entraîner

* **Niveau Débutant : Un blog statique**
    * **Objectif** : Maîtriser `getStaticProps` et les routes dynamiques.
    * **Piste technique** : Créez quelques fichiers Markdown dans un dossier de votre projet. Utilisez une librairie
      comme `gray-matter` pour lire ces fichiers côté serveur dans `getStaticProps` et `getStaticPaths`. Créez une page
      d'index qui liste les articles et des pages de détail dynamiques (`/posts/[slug].js`) qui affichent le contenu
      d'un article.

* **Niveau Intermédiaire : Une application "Potter DB"**
    * **Objectif** : Pratiquer le SSR avec une API externe.
    * **Piste technique** : Utilisez l'API gratuite et publique sur les personnages de Harry Potter (ex:
      `https://hp-api.onrender.com/api/characters`). Créez une page `/characters` qui affiche la liste de tous les
      personnages en utilisant `getServerSideProps`. Créez une page de détail dynamique (`/characters/[id].js`) pour
      afficher les informations d'un seul personnage.

* **Niveau Avancé : Un catalogue de produits**
    * **Objectif** : Combiner SSR et SSG.
    * **Piste technique** : Imaginez un site e-commerce. La page listant tous les produits (`/products`) pourrait
      utiliser le SSR (`getServerSideProps`) pour être toujours à jour avec les stocks. En revanche, la page de détail
      d'un produit spécifique (`/products/[id]`) pourrait être générée statiquement avec `getStaticProps` et se
      régénérer périodiquement (avec l'option `revalidate`), car les détails d'un produit changent moins souvent.
      Essayez de mettre en œuvre cette architecture hybride.