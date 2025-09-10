# Module 14 : Optimisation : caching, SSR performance

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Analyser** la performance de votre application front-end en utilisant des outils comme Lighthouse et le React
  Profiler.
* **Optimiser** le rendu de vos composants React en utilisant la mémoïsation avec `React.memo`.
* **Comprendre** et **appliquer** les différentes stratégies de rendu de Next.js (SSR, SSG, ISR, CSR) pour optimiser les
  performances.
* **Mettre en place** des stratégies de cache avancées côté front-end (cache HTTP, SWR).
* **Identifier** les goulots d'étranglement courants dans une application full-stack (taille des images, nombre de
  requêtes, bundle size).

### Introduction : La préparation d'une voiture de course

Construire une application, c'est comme construire une voiture. Jusqu'à présent, nous avons assemblé un véhicule solide
et fonctionnel. Il a un moteur puissant (Symfony), une carrosserie élégante (React/Next.js), et un système de sécurité
fiable. Il roule. Mais maintenant, nous voulons participer à une course. Pour gagner, il ne suffit pas de rouler, il
faut être **rapide**.

L'optimisation, c'est la préparation de notre voiture pour la course.

* **Alléger le châssis** : On retire tout ce qui est inutile pour réduire le poids (réduire la taille du bundle
  JavaScript).
* **Améliorer l'aérodynamisme** : On s'assure que la voiture fend l'air avec le moins de résistance possible (optimiser
  le chemin de rendu critique).
* **Régler le moteur** : On s'assure que chaque pièce du moteur fonctionne à son plein potentiel sans gaspiller d'
  énergie (éviter les re-rendus inutiles dans React).
* **Prévoir les arrêts au stand** : On met en place des stratégies pour que le pilote ait ce dont il a besoin au moment
  où il en a besoin, sans attente (stratégies de cache de données).

Dans ce module, nous allons ouvrir le capot de notre application Next.js et la transformer en une véritable bête de
course.

### L'essentiel : Identifier et corriger les freins à la performance

#### 1. L'audit : Le passage au banc d'essai

Avant de modifier quoi que ce soit, il faut mesurer. On ne peut pas améliorer ce que l'on ne mesure pas.

* **Lighthouse** : C'est un outil d'audit intégré directement dans les outils de développement de Chrome. Il analyse
  votre page et vous donne un score de 0 à 100 sur plusieurs catégories (Performance, Accessibilité, SEO...) ainsi que
  des conseils concrets pour vous améliorer. C'est votre premier point de départ.
* **React Developer Tools (Profiler)** : C'est une extension de navigateur qui vous permet d'analyser les rendus de vos
  composants React. Il vous montre quels composants se mettent à jour, pourquoi, et combien de temps cela prend. C'est
  l'outil indispensable pour chasser les re-rendus inutiles.

<procedure title="Auditer votre application avec Lighthouse">
    <step>
        Ouvrez votre application Next.js en mode <b>production</b>. C'est crucial, car le mode développement est beaucoup plus lent.
        <code-block lang="bash">
        npm run build
        npm run start
        </code-block>
    </step>
    <step>
        Ouvrez votre page dans Chrome. Ouvrez les Outils de développement (F12 ou clic droit > Inspecter).
    </step>
    <step>
        Allez dans l'onglet "Lighthouse".
    </step>
    <step>
        Cliquez sur "Analyze page load". Lighthouse va simuler une visite et vous générer un rapport détaillé. Analysez les opportunités d'amélioration qu'il vous propose.
    </step>
</procedure>

#### 2. `React.memo` : Ne pas reconstruire ce qui n'a pas changé

Le problème de performance le plus courant dans React est le **re-rendu inutile**. Par défaut, quand un composant parent
se met à jour, tous ses composants enfants se mettent à jour aussi, même si leurs `props` n'ont pas changé.

* **Analogie : Le peintre paresseux**
  Imaginez que vous demandez à un peintre de repeindre le mur du salon en bleu. Un peintre normal ne repeint que le
  salon. Un peintre "naïf" (React par défaut) repeint le salon, puis la cuisine, puis la chambre... juste au cas où.
  C'est une énorme perte de temps et de peinture.

`React.memo` est une fonction d'ordre supérieur qui dit à un composant : "Ne te redessine que si tes `props` ont
réellement changé". C'est comme dire au peintre : "Ne repeins cette pièce que si je te demande une nouvelle couleur pour
*cette pièce*".

**Avant :**

```jsx
// components/ArticlePreview.jsx
function ArticlePreview({title, author}) {
    console.log(`Rendu de l'article : ${title}`); // S'affichera à chaque rendu du parent
    return (
        <div>
            <h3>{title}</h3>
            <p>Par {author}</p>
        </div>
    );
}

export default ArticlePreview;
```

**Après :**

```jsx
import {memo} from 'react'; // On importe memo

function ArticlePreview({title, author}) {
    console.log(`Rendu de l'article : ${title}`); // Ne s'affichera que si title ou author changent
    return (
        <div>
            <h3>{title}</h3>
            <p>Par {author}</p>
        </div>
    );
}

// On entoure notre composant avec memo
export default memo(ArticlePreview);
```

Si vous avez une longue liste de ces composants, la différence de performance peut être spectaculaire.

#### Exercice 1 : Mémoïser un composant

**Énoncé** : Reprenez le composant `UserProfile` du module 7. Dans `App.jsx`, mettez-le dans un composant parent qui a
un état (comme un compteur). Observez (avec un `console.log`) que `UserProfile` se re-dessine à chaque fois que l'état
du parent change. Ensuite, appliquez `React.memo` à `UserProfile` et constatez qu'il ne se re-dessine plus inutilement.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. **Le composant enfant `UserProfile.jsx` (modifié avec un log)**
   ```jsx
   import { memo } from 'react';

   function UserProfile({ name, avatarUrl }) {
     console.log(`Rendu de UserProfile pour ${name}`);
     return (
       <div>
         <img src={avatarUrl} alt={`Avatar de ${name}`} width="100" />
         <h2>{name}</h2>
       </div>
     );
   }
   
   // Pour la correction, on entoure directement avec memo {collapsible="true"}
   export default memo(UserProfile);
   ```

2. **Le composant parent `App.jsx` avec un état**
   ```jsx
   import { useState } from 'react';
   import UserProfile from './components/UserProfile';

   function App() {
     const [count, setCount] = useState(0);

     return (
       <div>
         <h1>Mon Application</h1>
         <button onClick={() => setCount(c => c + 1)}>
           Incrémenter : {count}
         </button>
         <hr />
         {/* Les props de UserProfile ne changent jamais */}
         <UserProfile 
           name="Alice" 
           avatarUrl="https://i.pravatar.cc/150?u=alice"
         />
       </div>
     );
   }

   export default App;
   ```
   **Résultat :** Sans `memo`, le message "Rendu de UserProfile pour Alice" s'affiche dans la console à chaque clic sur
   le bouton. Avec `memo`, il ne s'affiche qu'une seule fois, au premier rendu.

</tab>
</tabs>

#### 3. Choisir la bonne stratégie de rendu dans Next.js

Next.js est un outil d'optimisation puissant, à condition de choisir le bon outil pour la bonne tâche.

| Stratégie                                     | Quand l'utiliser ?                                                                | Avantages                                                    | Inconvénients                                            |
| --------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------- |
| **SSG** (`getStaticProps`)                    | Pages dont le contenu est le même pour tous les utilisateurs (articles de blog, docs, marketing). | **Le plus rapide**. Pages pré-générées, servies par CDN.     | Les données ne sont pas à jour en temps réel.            |
| **ISR** (`getStaticProps` avec `revalidate`)  | Pages SSG qui ont besoin d'être rafraîchies périodiquement (ex: liste de produits). | Très rapide, mais avec des données relativement fraîches.     | Peut servir des données légèrement obsolètes.           |
| **SSR** (`getServerSideProps`)                | Pages dont le contenu est unique à chaque utilisateur ou doit être 100% à jour.   | Données toujours fraîches, bon pour le SEO.                  | **Le plus lent**. Bloque le rendu en attendant les données. |
| **CSR** (`useEffect` côté client)             | Parties non critiques de la page, tableaux de bord hautement interactifs.         | La page initiale se charge vite. Idéal pour les données utilisateur. | Mauvais pour le SEO. Le contenu apparaît avec un délai.  |

**Une bonne architecture est souvent hybride** : une page d'article de blog peut être en SSG, mais la section des
commentaires en bas de la page peut être chargée en CSR.

### Pour aller plus loin : Optimisations avancées

* **Optimisation des images (`next/image`)** : N'utilisez **jamais** la balise `<img>` standard dans Next.js. Utilisez
  le composant `<Image>` de `next/image`. Il optimise automatiquement vos images : il les redimensionne, les compresse
  dans des formats modernes (comme WebP) et implémente le "lazy loading" (l'image ne se charge que quand elle arrive
  dans la vue de l'utilisateur). C'est l'une des optimisations les plus impactantes.

* **Bundling et Code Splitting** : Next.js fait du "code splitting" automatiquement. Chaque page ne charge que le
  JavaScript dont elle a besoin. Vous pouvez aller plus loin avec le `dynamic import` (`import()`) pour ne charger des
  composants lourds (ex: une librairie de graphiques) que lorsque l'utilisateur clique sur un bouton pour les afficher.

* **Cache de données avec SWR/React Query** : Pour les données chargées côté client (CSR), `fetch` est basique. Des
  librairies comme **SWR** (développée par Vercel, l'équipe de Next.js) ou **React Query** sont des "data fetchers" de
  nouvelle génération. Ils gèrent automatiquement le cache, la revalidation en arrière-plan, la synchronisation entre
  onglets, etc. C'est un gain de performance et d'expérience utilisateur énorme.

### TP : Optimiser une page de blog

**Énoncé :**

Nous allons prendre notre page d'article et la passer au crible des optimisations.

1. **Étape 1 : Passer de SSR à SSG.**
    * Notre page `src/pages/articles/[id].js` utilise actuellement `getServerSideProps`. Le contenu d'un article ne
      change pas à chaque requête. C'est un candidat parfait pour le SSG.
    * Transformez `getServerSideProps` en `getStaticProps`.
    * Implémentez la fonction requise `getStaticPaths` pour dire à Next.js quels articles pré-générer au build. Vous
      devrez appeler votre API `/api/articles` pour obtenir la liste de tous les IDs.
    * Ajoutez une option `revalidate: 60` à `getStaticProps` pour que Next.js régénère la page toutes les minutes si de
      nouvelles requêtes arrivent (Incremental Static Regeneration).

2. **Étape 2 : Optimiser les images.**
    * Ajoutez une propriété `imageUrl` à votre entité `Article` dans Symfony (et mettez à jour les fixtures avec des
      URLs d'images, par exemple depuis `picsum.photos`).
    * Faites en sorte que votre API renvoie cette URL.
    * Dans votre page d'article Next.js, affichez cette image en utilisant le composant `<Image>` de `next/image` au
      lieu de `<img>`.
    * Vous devrez configurer les domaines d'images autorisés dans `next.config.js`.

3. **Étape 3 : Charger un composant lourd dynamiquement.**
    * Imaginez que vous ayez un composant très lourd pour afficher les réactions des utilisateurs (ex: `EmojiPicker`).
    * Créez un faux composant `HeavyComponent.jsx` qui affiche simplement un message.
    * Dans votre page d'article, importez ce composant en utilisant `dynamic` de `next/dynamic`.
    * Affichez-le en bas de la page. Observez dans l'onglet "Network" des outils de développement qu'un nouveau chunk de
      JavaScript est chargé séparément.

#### Correction TP : Optimiser une page de blog {collapsible="true"}



##### Étape 1 : Passer à SSG + ISR

```jsx
// src/pages/articles/[id].js
// ... (le composant reste le même)

// Renommé en getStaticProps
export async function getStaticProps(context) {
    const {id} = context.params;
    const res = await fetch(`http://localhost:8000/api/articles/${id}`);
    const article = await res.json();

    if (!article) {
        return {notFound: true};
    }

    return {
        props: {article},
        revalidate: 60, // On régénère la page au besoin, toutes les 60 secondes max
    };
}

// Nouvelle fonction requise pour le SSG dynamique
export async function getStaticPaths() {
    const res = await fetch('http://localhost:8000/api/articles');
    const articles = await res.json();

    // On crée un tableau de chemins basé sur les IDs
    const paths = articles.map((article) => ({
        params: {id: String(article.id)},
    }));

    return {paths, fallback: 'blocking'}; // 'blocking' génère la page si elle n'existe pas encore
}
```

##### Étape 2 : Optimiser les images

1. **Configuration dans `next.config.js`**
   ```js
   /** @type {import('next').NextConfig} */
   const nextConfig = {
     reactStrictMode: true,
     images: {
       domains: ['picsum.photos'], // On autorise ce domaine
     },
   };
   module.exports = nextConfig;
   ```
2. **Utilisation dans le composant**
   ```jsx
   // Dans le composant ArticleDetailPage
   import Image from 'next/image';
   // ...
   <article>
     <h1>{article.title}</h1>
     {article.imageUrl && (
       <Image
         src={article.imageUrl}
         alt={`Image pour ${article.title}`}
         width={800}
         height={400}
         objectFit="cover"
       />
     )}
     {/* ... reste du contenu */}
   </article>
   ```

##### Étape 3 : Import dynamique

```jsx
// src/pages/articles/[id].js
import dynamic from 'next/dynamic';

// On importe le composant de manière dynamique
const HeavyComponent = dynamic(() => import('../../components/HeavyComponent'), {
    loading: () => <p>Chargement du composant lourd...</p>,
    ssr: false, // On peut même désactiver le SSR pour ce composant
});

function ArticleDetailPage({article}) {
    // ...
    return (
        <article>
            {/* ... */}
            <hr/>
            <HeavyComponent/>
        </article>
    );
}

// ...
```


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Vous avez une page de tableau de bord qui affiche des données spécifiques à l'utilisateur connecté. Quelle stratégie
   de rendu est la plus appropriée ?
    - SSG (`getStaticProps`)
    - ISR (`getStaticProps` avec `revalidate`)
    - SSR (`getServerSideProps`) ou CSR (`useEffect` côté client)
    - Utiliser uniquement du HTML statique.

2. Quel est le principal avantage du composant `<Image>` de `next/image` par rapport à une balise `<img>` standard ?
    - Il permet d'ajouter des bordures colorées facilement.
    - Il optimise automatiquement la taille, le format et le chargement des images pour de meilleures performances.
    - Il peut afficher des vidéos au format GIF.
    - Il est plus facile à styliser avec CSS.

3. `React.memo` est un outil pour :
    - Mémoriser les notes de l'utilisateur dans le `localStorage`.
    - Mettre en cache les appels API.
    - Empêcher un composant de se re-rendre si ses `props` n'ont pas changé.
    - Écrire des commentaires dans le code React.

**Questions ouvertes**

4. Décrivez un scénario où une page utiliserait une approche de rendu "hybride", combinant du SSG/SSR et du CSR.
5. Qu'est-ce que le "bundle size" et pourquoi est-il important de le réduire pour la performance web ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** SSR (`getServerSideProps`) ou CSR (`useEffect` côté client). SSG/ISR sont inappropriés car le
   contenu est personnalisé pour chaque utilisateur et ne peut pas être partagé.
2. **Réponse correcte :** Il optimise automatiquement la taille, le format et le chargement des images pour de
   meilleures performances.
3. **Réponse correcte :** Empêcher un composant de se re-rendre si ses `props` n'ont pas changé.

**Réponses aux questions ouvertes**

4. Un scénario hybride typique est une page de produit sur un site e-commerce. Le **corps principal** de la page (
   description du produit, photos, spécifications) peut être généré en **SSG** ou **ISR** car il change peu. Cependant,
   des sections comme "l'état du stock en temps réel", "les avis des clients" ou "les produits recommandés pour vous"
   peuvent être chargées en **CSR** (`useEffect`) après l'affichage de la page principale, car elles sont soit
   dynamiques, soit personnalisées pour l'utilisateur.

5. Le "bundle size" est la taille totale du code JavaScript qui doit être téléchargé, analysé et exécuté par le
   navigateur pour que la page devienne interactive. Il est crucial de le réduire car un bundle plus gros signifie un
   temps de chargement plus long, en particulier sur les connexions mobiles lentes. Un gros bundle bloque le "thread
   principal" du navigateur, ce qui retarde l'interactivité (l'utilisateur ne peut pas cliquer sur les boutons) et
   dégrade l'expérience utilisateur globale.

</tab>
</tabs>

### Conclusion

Vous avez transformé votre voiture fonctionnelle en une machine de course. Vous ne vous contentez plus de faire
fonctionner les choses ; vous savez comment les faire fonctionner **vite**. Vous avez appris à auditer, à mesurer et à
identifier les goulots d'étranglement. Vous maîtrisez les techniques d'optimisation clés de l'écosystème React/Next.js,
de la mémoïsation des composants au choix stratégique du mode de rendu.

Notre application est maintenant rapide comme l'éclair. Mais comment être sûr qu'elle le reste ? Comment valider que
l'expérience utilisateur complète, du clic sur un bouton à l'affichage des données de l'API, fonctionne comme prévu
après chaque modification ? Les tests unitaires sont excellents pour les pièces du moteur, mais il nous faut un pilote
d'essai pour tester la voiture sur un vrai circuit. C'est l'objet de notre prochain module : les tests de bout en bout (
E2E) avec Cypress ou Playwright.

### Projets pour s'entraîner

* **Niveau Débutant : Auditer et améliorer**
    * **Objectif** : Se familiariser avec Lighthouse.
    * **Piste technique** : Prenez un de vos anciens projets (ou même le TP de ce module). Lancez un audit Lighthouse.
      Choisissez une des "opportunités" faciles qu'il vous propose (ex: "Properly size images" ou "Eliminate
      render-blocking resources") et essayez de la corriger. Relancez l'audit et voyez votre score augmenter.

* **Niveau Intermédiaire : Implémenter SWR**
    * **Objectif** : Découvrir un data fetcher moderne.
    * **Piste technique** : Créez une page qui charge des données côté client (CSR). Implémentez-la d'abord avec `fetch`
      dans un `useEffect`. Ensuite, refactorisez-la pour utiliser la librairie `swr`. Observez les avantages : moins de
      code "boilerplate", revalidation automatique lorsque vous changez d'onglet et revenez, etc.

* **Niveau Avancé : Migration partielle vers l'App Router**
    * **Objectif** : Explorer la nouvelle génération de Next.js.
    * **Piste technique** : (Pour les plus aventureux). Créez un nouveau projet Next.js en utilisant cette fois le **App
      Router**. Essayez de recréer votre page de liste d'articles. Vous découvrirez que le fetching de données se fait
      directement dans les "Server Components" et que les concepts de `getServerSideProps` ont évolué. C'est un
      excellent moyen de se préparer à l'avenir de Next.js.