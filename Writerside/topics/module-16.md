# Module 16 : React/Next avancé : hooks avancés, context, Redux

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Résoudre** le problème du "prop drilling" en utilisant le Context API de React.
* **Gérer** des logiques d'état complexes de manière prédictible avec le hook `useReducer`.
* **Créer** vos propres hooks personnalisés (`custom hooks`) pour encapsuler et réutiliser des logiques métier.
* **Comprendre** l'architecture de Redux (Store, Actions, Reducers) pour une gestion d'état globale et centralisée.
* **Choisir** la bonne stratégie de gestion d'état en fonction de la complexité de votre application.

### Introduction : Le système de communication du restaurant

Imaginez notre restaurant qui grandit. Nous avons maintenant plusieurs salles, une terrasse, plusieurs cuisines...

* **Le "Prop Drilling" (La chaîne humaine)** : Pour que le plongeur sache que la table 12 a besoin de plus de verres,
  l'information doit passer du serveur au maître d'hôtel, puis au chef de cuisine, puis au commis, et enfin au plongeur.
  C'est long, et chaque personne intermédiaire doit connaître une information qui ne la concerne pas.
* **Le Context API (L'interphone)** : On installe un interphone. Le serveur peut maintenant parler directement au
  plongeur sans déranger personne d'autre. C'est un canal de communication direct pour une information spécifique (ex:
  l'état de la vaisselle, le thème de la soirée...).
* **Redux (Le quartier général centralisé)** : On construit une tour de contrôle. Chaque événement (une commande, un
  client qui part, un stock qui baisse) est signalé au QG. Le QG met à jour son grand tableau de bord. Tous les
  employés (les composants) qui s'intéressent à une information spécifique regardent le tableau de bord et réagissent
  quand elle change. C'est un système très structuré, parfait pour des opérations très complexes.

Dans ce module, nous allons équiper notre restaurant de ces systèmes de communication avancés pour le rendre plus
efficace et plus facile à gérer.

### L'essentiel : De l'état local à l'état global

#### 1. Le Context API : L'interphone pour éviter le "prop drilling"

Le Context API est une solution intégrée à React pour partager des données considérées comme "globales" pour un arbre de
composants, sans avoir à passer les props manuellement à chaque niveau. C'est parfait pour des données comme :
l'utilisateur authentifié, le thème (clair/sombre), la langue sélectionnée...

**Comment ça marche ?**

1. **Créer le contexte** : On crée un "canal" avec `createContext`.
2. **Fournir le contexte** : On utilise un composant `Provider` en haut de l'arbre pour "diffuser" une valeur dans ce
   canal.
3. **Consommer le contexte** : N'importe quel composant enfant, peu importe sa profondeur, peut "écouter" ce canal avec
   le hook `useContext`.

Reprenons l'exemple de notre `AuthContext` du module 13, qui est l'exemple parfait d'utilisation du Context API.

```jsx
// 1. Création du canal
const AuthContext = createContext(null);

// 2. Le Provider qui diffuse la valeur
export const AuthProvider = ({children}) => {
    // ... logique de login/logout avec useState
    const value = {user, token, login, logout};
    return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

// 3. Le consommateur dans un composant enfant
function UserProfile() {
    // On se branche sur le canal AuthContext
    const {user} = useContext(AuthContext);

    if (!user) return <p>Veuillez vous connecter.</p>;
    return <p>Bienvenue, {user.email} !</p>;
}
```

`UserProfile` n'a pas besoin de recevoir `user` en prop. Il le récupère directement du contexte. Fini le "prop
drilling" !

#### 2. `useReducer` : Gérer les états complexes

`useState` est parfait pour les états simples (un booléen, une chaîne, un nombre). Quand l'état devient un objet
complexe avec de multiples actions qui peuvent le modifier, `useState` peut devenir brouillon.

`useReducer` est une alternative à `useState` qui s'inspire de l'architecture de Redux. Il est idéal pour gérer des
transitions d'état complexes.

* **Analogie : La machine à café sophistiquée**
    * `useState` : C'est une machine avec un seul bouton "Faire un café". Simple.
    * `useReducer` : C'est une machine avec plusieurs options : "Espresso", "Lungo", "Cappuccino"... Vous ne dites pas à
      la machine *comment* faire le café, vous lui envoyez une **action** ("Je veux un cappuccino"), et elle s'occupe de
      la logique complexe (moudre le café, chauffer le lait, mélanger...).

**Comment ça marche ?**

1. **Le Reducer** : Une fonction pure qui prend l'état actuel et une action, et retourne le **nouvel état**.
2. **Le Hook** : `const [state, dispatch] = useReducer(reducer, initialState);`
    * `state` : L'état actuel.
    * `dispatch` : La fonction pour envoyer des actions au reducer.

**Exemple : Un panier d'achat**

```jsx
import {useReducer} from 'react';

// 1. Le Reducer : la logique de mise à jour
function cartReducer(state, action) {
    switch (action.type) {
        case 'ADD_ITEM':
            return {...state, items: [...state.items, action.payload]};
        case 'REMOVE_ITEM':
            return {
                ...state,
                items: state.items.filter(item => item.id !== action.payload.id)
            };
        case 'CLEAR_CART':
            return {...state, items: []};
        default:
            throw new Error();
    }
}

function ShoppingCart() {
    const initialState = {items: []};
    // 2. L'appel au hook
    const [cartState, dispatch] = useReducer(cartReducer, initialState);

    return (
        <div>
            <h2>Panier ({cartState.items.length})</h2>
            {/* On envoie une action au clic */}
            <button onClick={() => dispatch({type: 'ADD_ITEM', payload: {id: 1, name: 'Pain'}})}>
                Ajouter du Pain
            </button>
            <button onClick={() => dispatch({type: 'CLEAR_CART'})}>
                Vider le panier
            </button>
        </div>
    );
}
```

La logique de mise à jour est centralisée et prédictible, ce qui rend le composant plus facile à tester et à maintenir.

#### 3. Les Custom Hooks : Créer nos propres outils

Vous vous retrouvez à copier-coller la même logique (un `useState` + un `useEffect`) dans plusieurs composants ? C'est
le signe qu'il faut créer un **Custom Hook**.

Un Custom Hook est simplement une fonction JavaScript dont le nom commence par `use` et qui peut appeler d'autres hooks.
C'est le meilleur moyen de partager de la logique d'état entre composants.

**Exemple : Un hook pour suivre la taille de la fenêtre**

```jsx
import {useState, useEffect} from 'react';

// Le Custom Hook
export function useWindowSize() {
    const [size, setSize] = useState({width: undefined, height: undefined});

    useEffect(() => {
        function handleResize() {
            setSize({width: window.innerWidth, height: window.innerHeight});
        }

        window.addEventListener('resize', handleResize);
        handleResize(); // Appel initial
        return () => window.removeEventListener('resize', handleResize); // Nettoyage
    }, []);

    return size;
}

// Utilisation dans n'importe quel composant
function ResponsiveComponent() {
    const {width} = useWindowSize(); // Super simple !

    return <p>La largeur de la fenêtre est de {width}px.</p>;
}
```

#### Exercice 1 : Créer un custom hook `useFetch`

**Énoncé** : Créez un custom hook `useFetch(url)` qui s'occupe de la logique de fetch de données (état de chargement,
état d'erreur, données). Il doit retourner un objet `{ data, isLoading, error }`. Utilisez-le dans un composant pour
afficher une liste d'utilisateurs depuis l'API JSONPlaceholder.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. **Le Custom Hook `useFetch.js`**
   ```jsx
   import { useState, useEffect } from 'react';
   import axios from 'axios';

   export function useFetch(url) {
     const [data, setData] = useState(null);
     const [isLoading, setIsLoading] = useState(true);
     const [error, setError] = useState(null);

     useEffect(() => {
       // On crée une fonction async à l'intérieur pour utiliser await
       const fetchData = async () => {
         setIsLoading(true);
         try {
           const response = await axios.get(url);
           setData(response.data);
           setError(null);
         } catch (err) {
           setError(err);
           setData(null);
         } finally {
           setIsLoading(false);
         }
       };

       fetchData();
     }, [url]); // Se ré-exécute si l'URL change

     return { data, isLoading, error };
   }
   ```

2. **Utilisation dans un composant `UserList.jsx`**
   ```jsx
   import { useFetch } from './useFetch';

   function UserList() {
     const { data: users, isLoading, error } = useFetch('https://jsonplaceholder.typicode.com/users');

     if (isLoading) return <p>Chargement...</p>;
     if (error) return <p>Erreur: {error.message}</p>;

     return (
       <ul>
         {users.map(user => <li key={user.id}>{user.name}</li>)}
       </ul>
     );
   }
   ```

</tab>
</tabs>

### Pour aller plus loin : Redux, le quartier général

Quand l'état de votre application devient très grand, partagé par de nombreux composants qui ne sont pas parents, et que
les mises à jour peuvent provenir de n'importe où, le Context API peut atteindre ses limites (problèmes de performance,
logique éparpillée). C'est là que **Redux** entre en jeu.

Redux est une librairie de gestion d'état qui impose une architecture très stricte.

* **Store** : Un objet unique qui contient **tout** l'état de votre application. C'est la "source unique de vérité".
* **Actions** : Des objets simples qui décrivent ce qui s'est passé (ex:
  `{ type: 'TODO_ADDED', payload: 'Faire les courses' }`).
* **Reducers** : Des fonctions pures (comme avec `useReducer`) qui prennent l'état actuel et une action, et retournent
  le nouvel état.
* **Dispatch** : La fonction pour envoyer une action au store.

Le flux de données est unidirectionnel et strict, ce qui rend les applications complexes plus faciles à déboguer.
Aujourd'hui, on utilise **Redux Toolkit**, une surcouche qui simplifie grandement l'écriture de code Redux.

### TP : Créer un gestionnaire de thème (clair/sombre) avec le Context API

**Énoncé :**

L'objectif est de permettre à l'utilisateur de basculer entre un thème clair et un thème sombre, et que ce choix soit
accessible à n'importe quel composant de l'application sans "prop drilling".

1. **Étape 1 : Créer le `ThemeContext`.**
    * Créez un fichier `src/context/ThemeContext.js`.
    * Utilisez `createContext` pour créer un `ThemeContext`.
    * Créez un `ThemeProvider` qui contiendra la logique.

2. **Étape 2 : Gérer l'état du thème.**
    * Dans `ThemeProvider`, utilisez `useState` pour gérer le thème actuel (une chaîne de caractères `'light'` ou
      `'dark'`).
    * Créez une fonction `toggleTheme` qui inverse la valeur de cet état.

3. **Étape 3 : Fournir le contexte.**
    * La valeur fournie par le `Provider` doit être un objet contenant le thème actuel et la fonction `toggleTheme`.
    * Dans `src/pages/_app.js`, entourez votre application avec ce `ThemeProvider`.

4. **Étape 4 : Consommer le contexte.**
    * Créez un composant `ThemeToggleButton.jsx` qui utilise `useContext` pour récupérer `toggleTheme` et l'appelle au
      clic sur un bouton.
    * Dans votre composant de page principale, utilisez `useContext` pour récupérer la valeur du thème et appliquez une
      classe (`light-theme` ou `dark-theme`) au `div` principal pour changer les couleurs via CSS.

#### Correction TP : Créer un gestionnaire de thème {collapsible="true"}

##### Étape 1 & 2 & 3 : `ThemeContext.js` et `_app.js`

```jsx
// src/context/ThemeContext.js
import {createContext, useState, useContext} from 'react';

const ThemeContext = createContext();

export const ThemeProvider = ({children}) => {
    const [theme, setTheme] = useState('light');

    const toggleTheme = () => {
        setTheme(prevTheme => (prevTheme === 'light' ? 'dark' : 'light'));
    };

    const value = {theme, toggleTheme};

    return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
};

export const useTheme = () => useContext(ThemeContext);
```

```jsx
// src/pages/_app.js
import {ThemeProvider} from '../context/ThemeContext';
import '../styles/globals.css'; // Assurez-vous d'avoir ce fichier

function MyApp({Component, pageProps}) {
    return (
        <ThemeProvider>
            <Component {...pageProps} />
        </ThemeProvider>
    );
}

export default MyApp;
```

##### Étape 4 : Les composants consommateurs

```jsx
// src/components/ThemeToggleButton.jsx
import {useTheme} from '../context/ThemeContext';

export default function ThemeToggleButton() {
    const {theme, toggleTheme} = useTheme();

    return (
        <button onClick={toggleTheme}>
            Passer au thème {theme === 'light' ? 'Sombre' : 'Clair'}
        </button>
    );
}
```

```jsx
// src/pages/index.js (exemple)
import {useTheme} from '../context/ThemeContext';
import ThemeToggleButton from '../components/ThemeToggleButton';

export default function HomePage() {
    const {theme} = useTheme();

    // On ajoute la classe au body ou à un div parent
    // useEffect est bien pour les effets de bord comme manipuler le DOM direct
    useEffect(() => {
        document.body.className = `${theme}-theme`;
    }, [theme]);

    return (
        <div>
            <h1>Bienvenue</h1>
            <ThemeToggleButton/>
            <p>Le thème actuel est {theme}.</p>
        </div>
    );
}
```

**`globals.css` (exemple)**

```css
body.light-theme {
    background-color: #ffffff;
    color: #333333;
}

body.dark-theme {
    background-color: #333333;
    color: #ffffff;
}
```


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Le "prop drilling" est un problème qui survient quand :
    - On a trop de props sur un seul composant.
    - On doit faire passer des props à travers de multiples niveaux de composants intermédiaires qui n'en ont pas
      besoin.
    - On utilise `useState` avec un objet trop complexe.
    - On oublie de passer une `key` à des éléments dans une liste.

2. Quand est-il plus approprié d'utiliser `useReducer` plutôt que `useState` ?
    - Pour tous les états, `useReducer` est toujours meilleur.
    - Uniquement pour les booléens.
    - Quand la logique de mise à jour de l'état est complexe et implique plusieurs sous-valeurs, ou quand l'état suivant
      dépend du précédent.
    - Quand on a besoin de partager l'état entre plusieurs composants.

3. Quelle est la convention de nommage pour un custom hook ?
    - Il doit commencer par `on`, comme `onFetchData`.
    - Il doit être en majuscules, comme `FETCH_DATA`.
    - Il doit commencer par `use`, comme `useFetch`.
    - Il n'y a pas de convention.

**Questions ouvertes**

4. Expliquez la principale différence d'architecture entre le Context API et Redux pour la gestion d'état global.
5. Quels sont les deux arguments de la fonction "reducer" (utilisée par `useReducer` ou Redux) et que doit-elle toujours
   retourner ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** On doit faire passer des props à travers de multiples niveaux de composants intermédiaires qui
   n'en ont pas besoin.
2. **Réponse correcte :** Quand la logique de mise à jour de l'état est complexe et implique plusieurs sous-valeurs, ou
   quand l'état suivant dépend du précédent.
3. **Réponse correcte :** Il doit commencer par `use`, comme `useFetch`.

**Réponses aux questions ouvertes**

4. La principale différence est la **centralisation**. Avec le **Context API**, on peut créer plusieurs "contextes"
   indépendants, chacun avec son propre `Provider`. L'état est distribué là où il est nécessaire. Avec **Redux**, il n'y
   a qu'**un seul `store` global** pour toute l'application. Tout l'état est dans un seul endroit, et toutes les
   modifications passent par un flux strict d'actions et de reducers. Redux est plus centralisé et plus structuré.

5. Les deux arguments d'un reducer sont : 1. l'**état actuel (`state`)** et 2. l'**action (`action`)** qui a été
   dispatchée. Elle doit **toujours** retourner une **nouvelle version de l'état (`newState`)**. Il est crucial qu'elle
   soit une fonction "pure", c'est-à-dire qu'elle ne doit pas modifier l'état original (mutation), mais en retourner une
   copie modifiée.

</tab>
</tabs>

### Conclusion

Vous avez ajouté à votre boîte à outils de développeur React des instruments de haute précision. Vous ne gérez plus
seulement l'état, vous l'architecturez. Vous savez comment créer des canaux de communication directs avec le Context
API, comment gérer des logiques complexes avec `useReducer`, et comment encapsuler et réutiliser la logique avec les
custom hooks. Vous avez même eu un aperçu de Redux, la solution industrielle pour les applications à très grande
échelle.

Savoir choisir le bon outil de gestion d'état pour le bon problème est une compétence qui distingue un développeur React
expérimenté. Vous êtes maintenant équipé pour construire des applications front-end non seulement fonctionnelles, mais
aussi maintenables et scalables.

Nous avons couvert une quantité phénoménale de sujets, du back-end au front-end, du déploiement à l'optimisation. Dans
les prochains modules, nous aborderons des sujets plus spécialisés qui ajoutent encore plus de professionnalisme à vos
applications, comme l'internationalisation (i18n) et les fonctionnalités temps réel.

### Projets pour s'entraîner

* **Niveau Débutant : Hook `useLocalStorage`**
    * **Objectif** : Pratiquer la création de custom hooks.
    * **Piste technique** : Créez un hook `useLocalStorage(key, initialValue)`. Il doit se comporter comme `useState`,
      mais il doit aussi synchroniser sa valeur avec le `localStorage` du navigateur. Quand la valeur change, elle est
      sauvegardée. Au premier chargement, il doit essayer de lire la valeur depuis le `localStorage`.

* **Niveau Intermédiaire : Panier d'achat avec `useReducer` et `Context`**
    * **Objectif** : Combiner les concepts avancés.
    * **Piste technique** : Créez un `CartContext` dont l'état est géré par un `useReducer` (avec des actions
      `ADD_ITEM`, `REMOVE_ITEM`, `UPDATE_QUANTITY`). Fournissez ce contexte à votre application. Créez une page de
      produits où chaque produit a un bouton "Ajouter au panier" qui dispatche une action. Créez un composant "Panier"
      qui affiche le contenu du panier et permet de modifier les quantités ou de supprimer des articles en dispatchant
      d'autres actions.

* **Niveau Avancé : Introduction à Redux Toolkit**
    * **Objectif** : Faire ses premiers pas avec Redux.
    * **Piste technique** : Installez `@reduxjs/toolkit` et `react-redux`. Suivez le tutoriel "quick start" de la
      documentation officielle pour recréer votre application de To-Do List ou de compteur, mais cette fois, avec un
      store Redux global. Vous découvrirez les "slices", les "actions creators" et le hook `useSelector`.