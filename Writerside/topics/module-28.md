# Module 28 : SEO & best practices Next.js

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** l'importance du SEO (Search Engine Optimization) et le rôle du rendu côté serveur (SSR/SSG).
* **Gérer** les balises `<head>` de manière dynamique pour chaque page avec `next/head`.
* **Mettre en place** des métadonnées essentielles pour le SEO : `title`, `description`, et balises Open Graph pour le
  partage social.
* **Générer** un `sitemap.xml` et un `robots.txt` pour guider les moteurs de recherche.
* **Comprendre** l'importance des Core Web Vitals (Signaux Web Essentiels) et comment Next.js aide à les optimiser.

### Introduction : La vitrine et le plan de votre magasin

Imaginez que votre site web est un magasin dans une grande rue commerçante (Internet). Google est le client le plus
important du monde, qui passe son temps à parcourir cette rue pour créer un annuaire de tous les magasins.

Pour que ce client comprenne ce que vous vendez et vous recommande à d'autres, vous devez soigner deux choses :

1. **Votre Vitrine (Les balises `<head>`)** : C'est la première chose que Google regarde.
    * **Le nom du magasin (la balise `<title>`)** : C'est le plus important. Il doit être clair et descriptif.
    * **Le slogan sous l'enseigne (la balise `meta description`)** : Un court résumé qui donne envie d'entrer.
    * **Une belle photo de la vitrine pour les réseaux sociaux (les balises `Open Graph`)** : Quand quelqu'un partage un
      lien vers votre magasin, c'est cette image qui apparaît.

2. **Le Plan du Magasin (Le `sitemap.xml`)** : Vous donnez à Google un plan détaillé de tous les rayons et de tous les
   produits de votre magasin. Cela l'aide à ne rien oublier et à comprendre comment tout est organisé.

Le **SEO (Search Engine Optimization)**, ou optimisation pour les moteurs de recherche, est l'art de rendre votre "
magasin" aussi clair, accessible et attractif que possible pour les clients comme Google. Heureusement, Next.js, avec
son rendu côté serveur, nous donne tous les outils pour exceller dans ce domaine.

### L'essentiel : Rendre Next.js irrésistible pour Google

#### 1. Pourquoi SSR/SSG est crucial pour le SEO

Les robots de Google (Googlebot) parcourent le web pour "crawler" (lire) les pages. Ils sont de plus en plus capables
d'exécuter du JavaScript, mais ils préfèrent de loin recevoir une page HTML complète et déjà rendue.

* **Application React classique (CSR)** : Google reçoit une page quasi vide avec un `<div id="root"></div>` et un gros
  fichier JavaScript. Il doit exécuter le JavaScript pour voir le contenu. C'est lent et parfois, il ne le fait pas
  complètement.
* **Application Next.js (SSR/SSG)** : Google reçoit une page HTML complète avec tout le contenu déjà présent. Il peut la
  lire et l'indexer immédiatement. C'est la voie royale pour un bon référencement.

#### 2. Gérer le `<head>` avec `next/head`

Chaque page de votre site doit avoir un titre (`<title>`) et une description (`<meta name="description">`) uniques et
pertinents. Next.js nous fournit le composant `<Head>` pour gérer cela facilement.

```jsx
// src/pages/articles/[id].js
import Head from 'next/head';

function ArticleDetailPage({article}) {
    if (!article) {
        return <p>Article non trouvé.</p>;
    }

    return (
        <div>
            <Head>
                {/* On génère le titre et la description dynamiquement */}
                <title>{article.title} - Mon Super Blog</title>
                <meta name="description" content={article.content.substring(0, 155) + '...'}/>
            </Head>

            <article>
                <h1>{article.title}</h1>
                {/* ... */}
            </article>
        </div>
    );
}

// ... getServerSideProps ou getStaticProps
```

Tout ce que vous mettez dans le composant `<Head>` sera rendu dans la balise `<head>` de votre document HTML final.

#### 3. Les balises Open Graph pour le partage social

Quand vous partagez un lien sur Facebook, Twitter ou LinkedIn, la plateforme essaie de créer un joli aperçu avec une
image, un titre et une description. Elle cherche pour cela des balises spécifiques, définies par le protocole **Open
Graph (og)**.

```jsx
// Dans le composant <Head> de la page article
<Head>
    <title>{article.title} - Mon Super Blog</title>
    <meta name="description" content={article.summary}/>

    {/* -- Balises Open Graph -- */}
    <meta property="og:title" content={article.title}/>
    <meta property="og:description" content={article.summary}/>
    <meta property="og:image" content={article.imageUrl}/>
    <meta property="og:url" content={`https://mon-super-blog.com/articles/${article.slug}`}/>
    <meta property="og:type" content="article"/>

    {/* -- Balises Twitter Card (similaires) -- */}
    <meta name="twitter:card" content="summary_large_image"/>
    <meta name="twitter:title" content={article.title}/>
    <meta name="twitter:description" content={article.summary}/>
    <meta name="twitter:image" content={article.imageUrl}/>
</Head>
```

Remplir ces balises est crucial pour que votre contenu soit attractif lorsqu'il est partagé.

#### Exercice 1 : Créer un composant SEO réutilisable

**Énoncé** : Pour éviter de répéter toutes ces balises sur chaque page, créez un composant `Seo.jsx` qui accepte des
`props` comme `title`, `description`, et `imageUrl`, et qui rend le composant `<Head>` avec toutes les balises SEO
nécessaires. Utilisez-le ensuite sur votre page d'accueil et sur votre page de détail d'article.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. **Créer le composant `src/components/Seo.jsx`**
   ```jsx
   import Head from 'next/head';
   
   const Seo = ({ title, description, imageUrl, url }) => {
     const siteName = "Mon Super Blog";
     const fullTitle = `${title} | ${siteName}`;
   
     return (
       <Head>
         <title>{fullTitle}</title>
         <meta name="description" content={description} />
   
         <meta property="og:title" content={fullTitle} />
         <meta property="og:description" content={description} />
         {imageUrl && <meta property="og:image" content={imageUrl} />}
         {url && <meta property="og:url" content={url} />}
         <meta property="og:site_name" content={siteName} />
         <meta property="og:type" content="website" />
   
         <meta name="twitter:card" content="summary_large_image" />
         <meta name="twitter:title" content={fullTitle} />
         <meta name="twitter:description" content={description} />
         {imageUrl && <meta name="twitter:image" content={imageUrl} />}
       </Head>
     );
   };
   
   export default Seo;
   ```

2. **Utilisation dans une page `src/pages/index.js`**
   ```jsx
   import Seo from '../components/Seo';
   
   export default function HomePage() {
     return (
       <div>
         <Seo
           title="Accueil"
           description="Bienvenue sur le meilleur blog tech !"
         />
         <h1>Page d'accueil</h1>
         {/* ... */}
       </div>
     );
   }
   ```

Cette approche centralise votre logique SEO et rend vos pages beaucoup plus propres.

</tab>
</tabs>

### Pour aller plus loin : Sitemaps, robots.txt et Core Web Vitals

#### `sitemap.xml` et `robots.txt`

* **`robots.txt`** : C'est un fichier texte placé à la racine de votre site (dans le dossier `public/`) qui donne des
  instructions aux robots d'indexation. Il leur dit quelles parties du site ils ont le droit de visiter et lesquelles
  ils doivent ignorer (ex: les pages d'administration).
  ```plain text
  # public/robots.txt
  User-agent: *
  Allow: /
  
  Disallow: /admin
  Disallow: /api/
  
  Sitemap: https://mon-super-blog.com/sitemap.xml
  ```

* **`sitemap.xml`** : C'est le plan de votre site. Pour un site statique, on peut le générer au moment du build. Pour un
  site dynamique, on peut créer une page Next.js qui le génère côté serveur.
  Next.js 13+ a des fonctionnalités intégrées, mais pour le Pages Router, on crée une "page API" qui génère le XML.

#### Core Web Vitals (Signaux Web Essentiels)

Google ne se contente plus de lire votre contenu. Il mesure aussi l'**expérience utilisateur** de votre page. Les Core
Web Vitals sont trois métriques clés :

* **LCP (Largest Contentful Paint)** : La vitesse de chargement. Le temps que met le plus gros élément (image ou bloc de
  texte) à s'afficher.
* **FID (First Input Delay)** : L'interactivité. Le temps entre la première interaction de l'utilisateur (un clic) et la
  réponse du navigateur.
* **CLS (Cumulative Layout Shift)** : La stabilité visuelle. Mesure à quel point les éléments de la page bougent de
  manière inattendue pendant le chargement (ex: une pub qui apparaît et décale tout le texte).

Next.js est conçu pour exceller sur ces métriques grâce à ses optimisations automatiques (code splitting, optimisation
des images, pré-chargement...). Garder un œil sur votre score Lighthouse est le meilleur moyen de les surveiller.

### TP : Générer un sitemap dynamique

**Énoncé :**

L'objectif est de créer un endpoint qui génère dynamiquement le `sitemap.xml` de notre blog en se basant sur les
articles présents en base de données.

1. **Étape 1 : Créer la route API.**
    * Dans le Pages Router, on crée un endpoint en créant un fichier dans `src/pages/api/`. Créez
      `src/pages/sitemap.xml.js`.

2. **Étape 2 : Récupérer les données.**
    * Dans ce fichier, la fonction par défaut `handler(req, res)` sera exécutée côté serveur.
    * Faites un appel `fetch` à votre API Symfony (`/api/articles`) pour récupérer la liste de tous vos articles.

3. **Étape 3 : Générer le XML.**
    * Construisez une chaîne de caractères au format XML pour le sitemap.
    * Le sitemap doit contenir l'URL de la page d'accueil, de la page de liste des articles, et une URL pour chaque
      article individuel.
    * Exemple de structure :
      ```xml
      <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
        <url>
          <loc>https://votresite.com/</loc>
        </url>
        <url>
          <loc>https://votresite.com/articles/slug-de-l-article</loc>
        </url>
        ...
      </urlset>
      ```

4. **Étape 4 : Envoyer la réponse.**
    * Configurez l'en-tête de la réponse pour indiquer que c'est du XML : `res.setHeader('Content-Type', 'text/xml');`.
    * Envoyez la chaîne de caractères XML dans la réponse : `res.write(sitemap); res.end();`.
    * Testez en visitant `http://localhost:3000/sitemap.xml` (vous devrez peut-être créer une route `/api/sitemap.xml`
      pour que cela fonctionne).

#### Correction TP : Générer un sitemap dynamique {collapsible="true"}



```javascript
// src/pages/api/sitemap.xml.js
// Note: Dans le Pages Router, ce fichier serait plutôt à la racine,
// mais la logique reste la même. Pour l'API route : src/pages/api/sitemap.xml.js

// Fonction pour générer le sitemap
const generateSitemap = (articles) => {
    const baseUrl = 'https://mon-super-blog.com'; // À remplacer par votre vrai domaine

    const articleUrls = articles
        .map(article => `<url><loc>${baseUrl}/articles/${article.id}</loc></url>`)
        .join('');

    return `<?xml version="1.0" encoding="UTF-8"?>
   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
     <url><loc>${baseUrl}</loc></url>
     <url><loc>${baseUrl}/articles</loc></url>
     ${articleUrls}
   </urlset>
  `;
};

// Le handler de la route API
export default async function handler(req, res) {
    try {
        const response = await fetch('http://localhost:8000/api/articles');
        const apiData = await response.json();
        const articles = apiData['hydra:member'] || apiData; // S'adapte si API Platform ou non

        // Générer le sitemap
        const sitemap = generateSitemap(articles);

        // Envoyer la réponse
        res.setHeader('Content-Type', 'text/xml');
        res.write(sitemap);
        res.end();
    } catch (error) {
        console.error(error);
        res.status(500).end();
    }
}
```



### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Pourquoi le rendu côté serveur (SSR/SSG) est-il bénéfique pour le SEO ?
    - Il permet de se passer de JavaScript.
    - Il envoie une page HTML complète au robot d'indexation, qui peut la lire immédiatement sans avoir à exécuter de
      JavaScript.
    - Il garantit un meilleur classement dans Google.
    - Il bloque les robots des moteurs de recherche concurrents.

2. Quelle balise est la plus importante pour le SEO et représente le titre de votre page dans les résultats de
   recherche ?
    - `<meta name="keywords">`
    - `<h1>`
    - `<title>`
    - `<meta property="og:title">`

3. Lequel de ces "Core Web Vitals" mesure la stabilité visuelle de la page pendant son chargement ?
    - LCP (Largest Contentful Paint)
    - FID (First Input Delay)
    - CLS (Cumulative Layout Shift)
    - FCP (First Contentful Paint)

**Questions ouvertes**

4. Qu'est-ce que le protocole Open Graph et quel est son but principal ?
5. Expliquez le rôle du fichier `robots.txt`. Est-ce une mesure de sécurité ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Il envoie une page HTML complète au robot d'indexation, qui peut la lire immédiatement sans
   avoir à exécuter de JavaScript.
2. **Réponse correcte :** `<title>` (même si `<h1>` est aussi très important sur la page elle-même).
3. **Réponse correcte :** CLS (Cumulative Layout Shift)

**Réponses aux questions ouvertes**

4. Le protocole Open Graph est un ensemble de balises `meta` (comme `og:title`, `og:image`) que l'on place dans le
   `<head>` d'une page web. Son but principal est de contrôler la manière dont le contenu de la page est représenté
   lorsqu'il est partagé sur les réseaux sociaux (Facebook, Twitter, LinkedIn, etc.), en permettant de définir un titre,
   une description, une image et d'autres métadonnées spécifiques pour cet aperçu.

5. Le fichier `robots.txt` est un fichier d'instructions destiné aux "gentils" robots d'indexation (comme Googlebot). Il
   leur indique quelles parties d'un site ils sont autorisés ou non à explorer. Ce n'est **PAS une mesure de sécurité**.
   Un robot malveillant peut (et va) ignorer complètement ce fichier. Son but est d'éviter l'indexation de pages non
   pertinentes (pages de recherche, administration) et de gérer le "budget crawl" que les moteurs de recherche allouent
   à un site.

</tab>
</tabs>

### Conclusion

Votre application n'est plus seulement une prouesse technique, c'est aussi une plateforme visible et bien intégrée à l'
écosystème du web. Vous savez comment optimiser votre contenu pour être compris et apprécié par les moteurs de
recherche, et comment soigner votre image sur les réseaux sociaux. En maîtrisant les outils de Next.js comme le rendu
serveur et la gestion du `<head>`, vous avez un avantage concurrentiel majeur pour créer des sites web performants et
bien référencés.

Nous avons couvert presque tous les aspects de la création d'une application moderne. Mais dans le monde professionnel,
un projet n'est jamais figé. Il existe en plusieurs versions (développement, pré-production, production) et doit parfois
s'adapter à différents clients. Dans le prochain module, nous aborderons la gestion de ces environnements multiples.

### Projets pour s'entraîner

* **Niveau Débutant : Ajouter des "favicon"**
    * **Objectif** : Apprendre à gérer les différentes icônes de site.
    * **Piste technique** : Utilisez un générateur de favicon en ligne pour créer toutes les icônes nécessaires (
      `favicon.ico`, `apple-touch-icon.png`, etc.). Placez-les dans votre dossier `public/` et ajoutez les balises
      `<link>` correspondantes dans votre composant `Seo.jsx` ou dans un `<Head>` global dans `_app.js`.

* **Niveau Intermédiaire : Mettre en place les données structurées (JSON-LD)**
    * **Objectif** : Améliorer l'affichage de vos pages dans les résultats de recherche.
    * **Piste technique** : Renseignez-vous sur les "données structurées" et le format JSON-LD (recommandé par Google).
      Pour un article de blog, vous pouvez décrire l'article avec des propriétés standardisées (auteur, date de
      publication, etc.). Ajoutez un tag `<script type="application/ld+json">` dans le `<Head>` de votre page d'article,
      qui contient ces données structurées. Cela peut permettre à Google d'afficher des "rich results" (résultats
      enrichis).

* **Niveau Avancé : SEO international (hreflang)**
    * **Objectif** : Gérer le SEO pour un site multilingue.
    * **Piste technique** : Si vous avez implémenté l'i18n, vous devez indiquer à Google les différentes versions
      linguistiques de chaque page. Renseignez-vous sur les balises `<link rel="alternate" hreflang="x" />`. Dans votre
      page `[id].js`, vous devrez générer une de ces balises pour chaque langue disponible, pointant vers l'URL de l'
      article dans cette langue (ex: `/fr/articles/mon-slug`, `/en/articles/my-slug`).