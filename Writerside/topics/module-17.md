# Module 17 : Internationalisation (i18n)

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** ce qu'est l'internationalisation (i18n) et la localisation (l10n).
* **Mettre en place** une librairie d'i18n comme `react-i18next` dans une application Next.js.
* **Organiser** les fichiers de traduction (JSON) pour différentes langues.
* **Traduire** des chaînes de caractères simples, gérer le pluriel et les interpolations.
* **Implémenter** un sélecteur de langue pour permettre à l'utilisateur de changer la langue de l'interface.

### Introduction : Le restaurant qui s'adapte à ses clients

Imaginez que vous ouvrez une succursale de votre restaurant à Tokyo. Allez-vous garder votre menu écrit en français ?
Bien sûr que non. C'est le meilleur moyen de n'avoir aucun client. Un bon restaurateur fera l'effort de :

1. **Préparer le terrain (Internationalisation - i18n)** : Il conçoit sa cuisine et ses processus pour qu'ils soient
   flexibles. Il ne code pas en dur "sel" et "poivre" sur ses contenants, mais utilise des étiquettes qu'il pourra
   changer. Il s'assure que ses caisses enregistreuses peuvent gérer le Yen. C'est l'étape de **préparation technique**
   pour pouvoir supporter plusieurs langues et cultures. Le terme `i18n` vient de l'anglais "internationalization" (un '
   i', 18 lettres, un 'n').

2. **S'adapter au marché local (Localisation - l10n)** : Une fois sur place, il **traduit** son menu en japonais. Il
   adapte les formats de date, les devises, et peut-être même certaines recettes pour plaire au palais local. C'est l'
   étape de **création du contenu** pour une langue et une région spécifiques.

Dans ce module, nous allons d'abord préparer notre application à être traduite (i18n), puis nous créerons les fichiers
de traduction pour la rendre effectivement multilingue (l10n).

### L'essentiel : Rendre notre application Next.js multilingue

Nous allons utiliser `react-i18next` et `i18next`, des librairies standards de l'écosystème React pour gérer l'i18n.

#### 1. Installation et configuration

<procedure title="Mise en place de react-i18next">
    <step>
        <b>Installer les dépendances</b> :
        <code-block lang="bash">
        npm install react-i18next i18next
        </code-block>
    </step>
    <step>
        <b>Organiser les traductions</b> : Créez une structure de dossiers pour vos fichiers de traduction.
        <code-block lang="text">
        public/
        └── locales/
            ├── en/
            │   └── common.json
            └── fr/
                └── common.json
        </code-block>
    </step>
    <step>
        <b>Remplir les fichiers de traduction</b> :
        <code-block lang="json">
        // public/locales/en/common.json
        {
          "welcome_message": "Welcome to our application!",
          "article_count_one": "{{count}} article",
          "article_count_other": "{{count}} articles"
        }
        </code-block>
        <code-block lang="json">
        // public/locales/fr/common.json
        {
          "welcome_message": "Bienvenue sur notre application !",
          "article_count_one": "{{count}} article",
          "article_count_other": "{{count}} articles"
        }
        </code-block>
    </step>
    <step>
        <b>Configurer i18next</b> : Créez un fichier de configuration pour i18next.
        
<code-block lang="javascript">
        // src/i18n.js
        import i18n from 'i18next';
        import { initReactI18next } from 'react-i18next';

        i18n
          .use(initReactI18next) // Passe i18n à react-i18next
          .init({
            // On charge les traductions manuellement pour un exemple simple
            resources: {
              en: {
                common: {
                  "welcome_message": "Welcome to our application!",
                  "article_count_plural": "{{count}} articles"
                }
              },
              fr: {
                common: {
                  "welcome_message": "Bienvenue sur notre application !",
                  "article_count_plural": "{{count}} articles"
                }
              }
            },
            lng: "fr", // Langue par défaut
            fallbackLng: "en", // Langue de secours
            interpolation: {
              escapeValue: false // React s'occupe déjà de la protection XSS
            },
            ns: ['common'], // 'namespace' de traduction par défaut
            defaultNS: 'common'
          });
        
        export default i18n;
        
</code-block>
        
<warning title="Chargement des traductions dans Next.js">
        
Dans un projet Next.js réel, on ne charge pas les ressources comme ça. On utilise <code>next-i18next</code> qui gère le chargement des bons fichiers de langue côté serveur (dans <code>getStaticProps</code>/<code>getServerSideProps</code>) pour une performance optimale. L'exemple ci-dessus est simplifié pour illustrer les concepts de base.
        
</warning>

    
</step>
    
<step>
        <b>Initialiser dans l'application</b> : Importez la configuration dans votre point d'entrée.
        <code-block lang="javascript">
        // src/pages/_app.js
        import '../i18n'; // Importe le fichier de configuration
        // ... le reste de votre _app.js
        </code-block>
    </step>

</procedure>

#### 2. Utiliser les traductions dans les composants

Une fois la configuration en place, traduire du texte dans un composant est très simple grâce au hook `useTranslation`.

```jsx
// src/components/Header.jsx
import {useTranslation} from 'react-i18next';

function Header() {
    // Le hook 't' est la fonction de traduction
    const {t} = useTranslation('common');

    return (
        <header>
            {/* On utilise la fonction 't' avec la clé de traduction */}
            <h1>{t('welcome_message')}</h1>
        </header>
    );
}
```

`react-i18next` va automatiquement trouver la bonne traduction en fonction de la langue active.

#### 3. Gérer le pluriel et les variables (interpolation)

La traduction est rarement statique. On a souvent besoin d'y insérer des variables ou de gérer le pluriel.

```jsx
// src/components/ArticleCounter.jsx
import {useTranslation} from 'react-i18next';

function ArticleCounter({count}) {
    const {t} = useTranslation('common');

    return (
        <div>
            {/*
        Le deuxième argument de 't' est un objet d'options.
        - 'count' est utilisé pour la gestion du pluriel.
        - Les autres clés sont utilisées pour l'interpolation (remplacer {{...}}).
      */}
            <p>{t('article_count', {count: count})}</p>
        </div>
    );
}
```

`i18next` est assez intelligent pour choisir la bonne clé en fonction de la valeur de `count` et des règles de pluriel
de la langue (`_one`, `_other`, `_zero`, etc.).

#### Exercice 1 : Créer un sélecteur de langue

**Énoncé** : Créez un composant `LanguageSwitcher.jsx` avec deux boutons : "Français" et "English". Au clic sur un
bouton, la langue de toute l'application doit changer.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

Le hook `useTranslation` nous donne aussi accès à l'instance `i18n`, qui a une méthode `changeLanguage`.

```jsx
// src/components/LanguageSwitcher.jsx
import {useTranslation} from 'react-i18next';

function LanguageSwitcher() {
    const {i18n} = useTranslation();

    const handleLanguageChange = (lang) => {
        i18n.changeLanguage(lang);
    };

    return (
        <div>
            <button
                onClick={() => handleLanguageChange('fr')}
                disabled={i18n.language === 'fr'}
            >
                Français
            </button>
            <button
                onClick={() => handleLanguageChange('en')}
                disabled={i18n.language === 'en'}
            >
                English
            </button>
        </div>
    );
}

export default LanguageSwitcher;
```

Vous pouvez maintenant placer ce composant n'importe où dans votre application pour permettre aux utilisateurs de
changer de langue dynamiquement.

</tab>
</tabs>

### Pour aller plus loin : i18n dans Next.js avec `next-i18next`

Comme mentionné, pour une intégration parfaite avec le SSR/SSG de Next.js, la librairie `next-i18next` est la solution
recommandée. Elle s'occupe de :

* Détecter la langue préférée de l'utilisateur (via le navigateur ou l'URL).
* Charger uniquement les fichiers de traduction nécessaires pour une page donnée côté serveur.
* Transmettre les traductions et la configuration au client via les `props` de la page.

La configuration est un peu plus complexe :

1. On crée un fichier `next-i18next.config.js`.
2. On entoure notre `_app.js` avec `appWithTranslation`.
3. Dans chaque page qui a besoin de traductions, on doit utiliser `serverSideTranslations` à l'intérieur de
   `getStaticProps` ou `getServerSideProps` pour charger les bons fichiers.

**Exemple dans une page :**

```jsx
// src/pages/index.js
import {useTranslation} from 'next-i18next';
import {serverSideTranslations} from 'next-i18next/serverSideTranslations';

export default function Home() {
    const {t} = useTranslation('common');
    return <h1>{t('welcome_message')}</h1>;
}

// On charge les traductions pour le namespace 'common' pour la locale détectée
export async function getStaticProps({locale}) {
    return {
        props: {
            ...(await serverSideTranslations(locale, ['common'])),
        },
    };
}
```

Cette approche garantit que la page est pré-rendue sur le serveur directement dans la bonne langue, ce qui est optimal
pour le SEO et la performance.

### TP : Internationaliser la page d'accueil de notre blog

**Énoncé :**

L'objectif est de traduire complètement la page d'accueil qui liste les articles.

1. **Étape 1 : Préparation.**
    * Installez et configurez `react-i18next` comme vu dans la première partie (la version simplifiée suffit pour le
      TP).
    * Créez les fichiers de traduction `fr/common.json` et `en/common.json`.

2. **Étape 2 : Ajouter les clés de traduction.**
    * Ajoutez les clés suivantes dans vos fichiers JSON (et traduisez-les) :
        * `home_title`: "Nos Articles"
        * `loading_articles`: "Chargement des articles..."
        * `error_loading_articles`: "Erreur lors du chargement des articles."
        * `article_list_title`: "Liste des derniers articles"

3. **Étape 3 : Traduire le composant.**
    * Dans votre page `src/pages/articles/index.js`, utilisez le hook `useTranslation` pour récupérer la fonction `t`.
    * Remplacez tous les textes statiques par des appels à `t('key')`.

4. **Étape 4 : Mettre en place le sélecteur de langue.**
    * Créez le composant `LanguageSwitcher.jsx` de l'exercice 1.
    * Ajoutez-le sur votre page d'accueil.
    * Vérifiez que vous pouvez basculer entre le français et l'anglais et que tous les textes de la page se mettent à
      jour correctement.

#### Correction TP : Internationaliser la page d'accueil {collapsible="true"}


##### Étape 1 & 2 : Fichiers de traduction

```json
// public/locales/fr/common.json
{
  "home_title": "Nos Articles",
  "loading_articles": "Chargement des articles...",
  "error_loading_articles": "Erreur lors du chargement des articles.",
  "article_list_title": "Liste des derniers articles"
}
```

```json
// public/locales/en/common.json
{
  "home_title": "Our Articles",
  "loading_articles": "Loading articles...",
  "error_loading_articles": "Error while loading articles.",
  "article_list_title": "List of the latest articles"
}
```

##### Étape 3 & 4 : La page `articles/index.js`

```jsx
// src/pages/articles/index.js
import Link from 'next/link';
import {useTranslation} from 'react-i18next';
import LanguageSwitcher from '../../components/LanguageSwitcher'; // Assurez-vous du chemin

function ArticlesListPage({articles, error}) {
    const {t} = useTranslation('common');

    if (error) {
        return <p>{t('error_loading_articles')}</p>;
    }

    // Next.js gère le chargement côté serveur, donc on n'a pas vraiment d'état "loading" ici,
    // mais on pourrait l'avoir pour une approche CSR.
    if (!articles) {
        return <p>{t('loading_articles')}</p>;
    }

    return (
        <div>
            <header style={{display: 'flex', justifyContent: 'space-between', alignItems: 'center'}}>
                <h1>{t('home_title')}</h1>
                <LanguageSwitcher/>
            </header>

            <h2>{t('article_list_title')}</h2>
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

// La logique de fetching des données reste la même
export async function getServerSideProps() {
    try {
        const response = await fetch('http://localhost:8000/api/articles');
        if (!response.ok) throw new Error('API response not ok');
        const articlesData = await response.json();
        return {props: {articles: articlesData}};
    } catch (error) {
        return {props: {error: true, articles: null}};
    }
}

export default ArticlesListPage;
```

En lançant l'application, vous devriez voir les textes en français. En cliquant sur "English", tous les titres devraient
basculer en anglais instantanément.


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la différence entre i18n et l10n ?
    - i18n est pour le front-end, l10n est pour le back-end.
    - i18n est l'étape technique de préparation de l'application au multilingue, l10n est l'étape de traduction et d'
      adaptation culturelle du contenu.
    - Il n'y a aucune différence, ce sont des synonymes.
    - i18n gère le texte, l10n gère les images et les dates.

2. Dans `react-i18next`, quel hook est utilisé pour accéder à la fonction de traduction `t` ?
    - `useTranslate()`
    - `useI18n()`
    - `useContext(I18nContext)`
    - `useTranslation()`

3. Pour traduire la chaîne "Vous avez {{count}} messages", comment passeriez-vous la variable `count` à la fonction
   `t` ?
    - `t('key', count)`
    - `t('key', { count: count })`
    - `t('key' + count)`
    - `t('key').replace('{{count}}', count)`

**Questions ouvertes**

4. Pourquoi l'utilisation d'une librairie comme `next-i18next` est-elle particulièrement importante dans un projet
   Next.js par rapport à une simple application React (créée avec Vite) ?
5. Outre la traduction du texte, citez deux autres aspects de la localisation qui sont importants pour une application
   internationale.

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** i18n est l'étape technique de préparation de l'application au multilingue, l10n est l'étape de
   traduction et d'adaptation culturelle du contenu.
2. **Réponse correcte :** `useTranslation()`
3. **Réponse correcte :** `t('key', { count: count })`

**Réponses aux questions ouvertes**

4. Dans une simple application React (CSR), toute la logique i18n s'exécute côté client. Dans Next.js, qui fait du rendu
   côté serveur (SSR/SSG), il est crucial que le serveur puisse générer la page **directement dans la bonne langue**.
   `next-i18next` s'intègre avec `getServerSideProps`/`getStaticProps` pour charger uniquement les traductions
   nécessaires sur le serveur, ce qui est essentiel pour la performance (on n'envoie pas toutes les langues au client)
   et le SEO (les moteurs de recherche voient directement la page traduite).

5. Deux autres aspects importants de la localisation sont :
    * **Le formatage des nombres et des devises** (ex: 1,000.00$ en anglais vs 1 000,00 € en français).
    * **Le formatage des dates et des heures** (ex: MM/DD/YYYY aux États-Unis vs DD/MM/YYYY en Europe).
    * (Autres réponses valides : gestion des fuseaux horaires, adaptation des images ou des couleurs, respect des
      régulations locales comme le RGPD).

</tab>
</tabs>

### Conclusion

Votre application vient de briser la barrière de la langue. Elle est maintenant prête à conquérir le monde ! Vous savez
comment structurer votre code et votre contenu pour supporter plusieurs langues, et comment utiliser des outils
professionnels pour gérer les traductions, le pluriel et les variables. Vous comprenez également les enjeux spécifiques
de l'i18n dans un framework de rendu serveur comme Next.js.

Notre restaurant peut maintenant imprimer son menu dans n'importe quelle langue. Mais que se passe-t-il si nous voulons
ajouter un service de livraison avec un suivi de commande en temps réel ? Ou si nous voulons que les chefs soient
notifiés instantanément d'une nouvelle commande sans avoir à rafraîchir leur écran ? Pour cela, nous avons besoin d'une
communication bidirectionnelle et instantanée. Dans le prochain module, nous allons explorer le monde passionnant du
temps réel avec les WebSockets et Mercure.

### Projets pour s'entraîner

* **Niveau Débutant : Formater des dates**
    * **Objectif** : S'entraîner avec des librairies de formatage.
    * **Piste technique** : Utilisez la librairie `date-fns` ou `moment.js`. Dans votre composant qui affiche la date de
      création d'un article, utilisez `i18n.language` pour détecter la langue active et formatez la date en
      conséquence (ex: "January 10, 2024" en anglais, "10 janvier 2024" en français).

* **Niveau Intermédiaire : Traductions dans Symfony**
    * **Objectif** : Gérer les traductions également côté back-end.
    * **Piste technique** : Certains textes peuvent venir de l'API (ex: messages d'erreur de validation). Installez et
      configurez le composant `symfony/translation`. Apprenez à utiliser le service `TranslatorInterface` pour traduire
      des messages d'erreur dans vos contrôleurs ou services. L'en-tête `Accept-Language` envoyé par le navigateur peut
      être utilisé pour déterminer la langue à utiliser.

* **Niveau Avancé : Détection automatique de la langue et persistance**
    * **Objectif** : Améliorer l'expérience utilisateur.
    * **Piste technique** : Installez le package `i18next-browser-languagedetector`. Configurez-le pour qu'il détecte la
      langue du navigateur de l'utilisateur lors de sa première visite. De plus, faites en sorte que le choix de langue
      de l'utilisateur soit sauvegardé dans le `localStorage` pour qu'il persiste entre les sessions.