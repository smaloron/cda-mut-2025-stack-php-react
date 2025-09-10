# Module 7 : React : fondements

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Créer et lancer** une nouvelle application React en utilisant Vite.
* **Écrire** des interfaces utilisateur en utilisant la syntaxe JSX.
* **Construire** votre application en assemblant des composants fonctionnels réutilisables.
* **Faire communiquer** les composants en leur passant des données via les `props`.
* **Gérer l'état interne** et l'interactivité d'un composant avec les hooks `useState` et `useEffect`.

### Introduction : Le jeu de construction de votre interface

Imaginez que vous devez construire une maquette complexe, comme un château fort, en utilisant des LEGO. Comment vous y
prendriez-vous ? Vous n'allez pas essayer de sculpter le château dans un seul gros bloc. Vous allez construire des
briques individuelles, puis des petits murs, une tour, un pont-levis... Chaque élément est indépendant et peut même être
réutilisé (la même tour peut être construite à plusieurs endroits). Une fois que vous avez tous ces petits éléments,
vous les assemblez pour former le château final.

Développer avec **React**, c'est exactement ça. Vous ne construisez pas une page web d'un seul tenant. Vous construisez
des "briques" d'interface autonomes et réutilisables appelées **composants**. Un composant peut être aussi simple qu'un
bouton, ou aussi complexe qu'un formulaire de recherche. Ensuite, vous assemblez ces composants pour créer votre
application complète. Cette approche rend vos interfaces plus faciles à construire, à comprendre et à maintenir.

Dans ce module, nous allons ouvrir notre première boîte de LEGO React et apprendre à créer et assembler nos premières
briques.

### L'essentiel : De l'idée au composant interactif

#### 1. Créer son premier projet React

Autrefois, démarrer un projet JavaScript moderne était compliqué. Il fallait configurer des dizaines d'outils.
Aujourd'hui, des outils comme **Vite** nous préparent un atelier de développement complet en une seule commande.

* **Analogie : Vite, le kit de démarrage de l'artisan**
  Vite est comme un établi pré-équipé que vous recevez en kit. Il contient déjà tous les outils essentiels (un serveur
  de développement ultra-rapide, un système pour empaqueter votre code, etc.), bien rangés et prêts à l'emploi. Vous
  pouvez vous concentrer sur votre art (le code) immédiatement.

<procedure title="Création d'un projet React avec Vite">
    <p>Ouvrez votre terminal dans votre dossier de projets (au même niveau que votre projet Symfony <code>bloggy</code>).</p>
    <step>
        Exécutez la commande de création :
        <code-block lang="bash">
        npm create vite@latest
        </code-block>
    </step>
    <step>
        Vite va vous poser quelques questions :
        <ul>
            <li><b>Project name?</b> → <code>bloggy-front</code></li>
            <li><b>Select a framework?</b> → Choisissez <code>React</code> avec les flèches du clavier.</li>
            <li><b>Select a variant?</b> → Choisissez <code>JavaScript</code> (ou TypeScript si vous êtes à l'aise avec).</li>
        </ul>
    </step>
    <step>
        Suivez les instructions affichées à l'écran pour finaliser l'installation :
        <code-block lang="bash">
        cd bloggy-front
        npm install
        </code-block>
    </step>
    <step>
        Lancez le serveur de développement :
        <code-block lang="bash">
        npm run dev
        </code-block>
        Votre terminal vous donnera une URL locale (généralement <a href="http://localhost:5173">http://localhost:5173</a>). Ouvrez-la : votre première application React est en ligne !
    </step>
</procedure>

#### 2. JSX : Quand HTML rencontre JavaScript

En explorant le code dans `src/App.jsx`, vous verrez quelque chose qui ressemble à du HTML, mais dans un fichier
JavaScript. C'est le **JSX**.

* **Analogie : La recette de cuisine illustrée**
  Imaginez une recette où, à côté des instructions, vous avez une photo du plat à cette étape. C'est plus facile à
  suivre. JSX, c'est pareil : vous écrivez à quoi votre interface doit *ressembler*, directement dans votre logique
  JavaScript.

JSX vous permet d'écrire du balisage de type HTML, mais avec la pleine puissance de JavaScript.

```jsx
// Un exemple de JSX
const userName = "Marie";
const greeting = <p>Bienvenue sur notre site, {userName} !</p>;

// {userName} est une expression JavaScript.
// React va la remplacer par la valeur de la variable.
```

<warning title="Différences clés avec le HTML">
JSX est très proche du HTML, mais attention à quelques points :
<ul>
    <li>L'attribut <code>class</code> devient <code>className</code> (car <code>class</code> est un mot réservé en JavaScript).</li>
    <li>Les balises doivent toujours être fermées (ex: <code>&lt;img src="..."&gt;</code> devient <code>&lt;img src="..." /&gt;</code>).</li>
    <li>Pour injecter du JavaScript, on utilise des accolades <code>{ }</code>.</li>
</ul>
</warning>

#### 3. Les Composants : Nos briques LEGO

Un composant React est simplement une fonction JavaScript qui retourne du JSX. Par convention, le nom de la fonction
commence par une majuscule.

Créons notre premier composant personnalisé.

1. Créez un dossier `src/components`.
2. Créez un fichier `src/components/Welcome.jsx`.

```jsx
// src/components/Welcome.jsx

// C'est un composant fonctionnel. Une simple fonction.
function Welcome() {
    // Elle retourne du JSX qui décrit ce qu'elle doit afficher.
    return <h1>Bonjour, chers développeurs !</h1>;
}

// On exporte le composant pour pouvoir l'utiliser ailleurs.
export default Welcome;
```

Maintenant, utilisons cette "brique" dans notre composant principal `App.jsx`.

```jsx
// src/App.jsx
import Welcome from './components/Welcome'; // On importe notre brique

function App() {
    return (
        <div>
            {/* On utilise notre composant comme une balise HTML */}
            <Welcome/>
            <p>Ceci est notre première application React.</p>
        </div>
    );
}

export default App;
```

```plantuml
@startuml
!theme vibrant

package "Composants React" {
    [App]
    [Welcome]
}

[App] ..> [Welcome] : "importe et utilise"

@enduml
```

#### 4. Les Props : Personnaliser nos briques

Notre composant `Welcome` est bien, mais il dit toujours la même chose. Comment le rendre plus flexible pour qu'il
puisse saluer différentes personnes ? En utilisant les **props** (abréviation de *properties*).

* **Analogie : Les instructions de montage**
  Quand vous construisez un meuble en kit, la notice vous dit : "Prenez la vis A et vissez-la dans le trou B". `A` et
  `B` sont des instructions, des paramètres. Les props sont les paramètres que vous passez à vos composants pour leur
  dire comment se comporter ou quoi afficher.

Un composant parent passe des props à un composant enfant via des attributs, comme en HTML.

```jsx
// Dans App.jsx, on passe une prop "name" à notre composant
<Welcome name="Alice"/>
<Welcome name="Bob"/>
```

Le composant enfant reçoit ces props en tant que premier argument de sa fonction, sous forme d'un objet.

```jsx
// src/components/Welcome.jsx

// La fonction reçoit un objet "props" en argument.
function Welcome(props) {
    // On accède à la prop "name" via props.name
    return <h1>Bonjour, {props.name} !</h1>;
}

// Ou en utilisant la déstructuration, ce qui est plus courant :
// function Welcome({ name }) {
//   return <h1>Bonjour, { name } !</h1>;
// }

export default Welcome;
```

Maintenant, nous avons un composant réutilisable et configurable !

##### Exercice 1 : Un composant de profil utilisateur

**Énoncé** : Créez un composant `UserProfile.jsx` qui accepte deux props : `name` et `avatarUrl`. Il doit afficher le
nom de l'utilisateur dans un `<h2>` et son image de profil dans une balise `<img>`. Utilisez-le deux fois dans `App.jsx`
avec des données différentes.

###### Correction exercice 1 {collapsible='true'}

1. **Créer le fichier `src/components/UserProfile.jsx`**
   ```jsx
   // src/components/UserProfile.jsx
   
   function UserProfile({ name, avatarUrl }) {
     return (
       <div className="user-profile">
         <img src={avatarUrl} alt={`Avatar de ${name}`} width="100" />
         <h2>{name}</h2>
       </div>
     );
   }
   
   export default UserProfile;
   ```

2. **L'utiliser dans `src/App.jsx`**
   ```jsx
   // src/App.jsx
   import UserProfile from './components/UserProfile';
   
   function App() {
     return (
       <div>
         <h1>Nos Utilisateurs</h1>
         <UserProfile 
           name="Alice" 
           avatarUrl="https://i.pravatar.cc/150?u=alice" 
         />
         <UserProfile 
           name="Bob" 
           avatarUrl="https://i.pravatar.cc/150?u=bob"
         />
       </div>
     );
   }
   
   export default App;
   ```

### Pour aller plus loin : State & Hooks, la mémoire du composant

Les props sont parfaites pour les données qui viennent d'en haut. Mais que se passe-t-il si un composant a besoin de se
souvenir de quelque chose qui peut changer suite à une interaction de l'utilisateur (un clic, un texte tapé...) ? Les
props sont en lecture seule. Nous avons besoin de l'**état** (le **state**).

* **Analogie : L'ardoise magique du composant**
  Imaginez que chaque composant possède une petite ardoise magique. Il peut y écrire des informations (`state`). Quand
  il veut changer quelque chose, il n'efface pas directement : il demande à l'ardoise de se mettre à jour. Quand
  l'ardoise se met à jour, elle se redessine entièrement, montrant la nouvelle information.

Pour utiliser cette "ardoise", on utilise un **Hook**, une fonction spéciale de React. Le plus important est `useState`.

```jsx
// src/components/Counter.jsx
import {useState} from 'react'; // On importe le hook

function Counter() {
    // On demande à React une "case mémoire" (un état).
    // useState(0) veut dire : "la valeur de départ est 0".
    // Il nous retourne :
    // 1. La valeur actuelle (count)
    // 2. Une fonction pour la mettre à jour (setCount)
    const [count, setCount] = useState(0);

    const increment = () => {
        // On utilise la fonction pour demander une mise à jour.
        setCount(count + 1);
    };

    return (
        <div>
            <p>Vous avez cliqué {count} fois</p>
            {/* Au clic, on appelle notre fonction increment */}
            <button onClick={increment}>Cliquez-moi</button>
        </div>
    );
}

export default Counter;
```

À chaque clic, `setCount` est appelé. React est notifié du changement, et il "re-dessine" (re-render) le composant
`Counter` avec la nouvelle valeur de `count`. C'est le cœur de l'interactivité en React.

Un autre hook essentiel est `useEffect`. Il permet d'exécuter du code *après* que le composant a été affiché à l'écran.
C'est parfait pour aller chercher des données sur notre API Symfony !

### TP : Une To-Do List interactive

Créons une petite application de liste de tâches qui combine tout ce que nous avons vu.

**Énoncé :**

1. **Étape 1 : Structure des composants.**
    * Dans `App.jsx`, supprimez le code existant.
    * Créez un composant `TodoItem.jsx` qui prend une prop `text` et l'affiche dans un `<li>`.
    * Créez un composant `TodoList.jsx` qui prend une prop `todos` (un tableau de chaînes de caractères) et utilise
      `map()` pour afficher une liste de composants `TodoItem`.

2. **Étape 2 : Gérer l'état.**
    * Dans `App.jsx`, utilisez `useState` pour créer un état `todos`, initialisé avec un tableau de tâches (ex:
      `['Apprendre React', 'Créer une ToDo List']`).
    * Passez cet état en prop au composant `TodoList`.

3. **Étape 3 : Ajouter des tâches.**
    * Créez un composant `TodoForm.jsx` avec un `<input>` et un `<button>`.
    * Utilisez `useState` dans `TodoForm` pour contrôler la valeur de l'input.
    * Dans `App.jsx`, créez une fonction `addTodo(text)` qui met à jour l'état `todos` en ajoutant une nouvelle tâche.
    * Passez cette fonction `addTodo` en prop à `TodoForm`.
    * Quand le formulaire est soumis, `TodoForm` doit appeler la fonction `addTodo` avec le texte de l'input, puis vider
      l'input.

#### Correction TP : Une To-Do List interactive {collapsible="true"}

##### `src/components/TodoItem.jsx`

```jsx
function TodoItem({text}) {
    return <li>{text}</li>;
}

export default TodoItem;
```

##### `src/components/TodoList.jsx`

```jsx
import TodoItem from './TodoItem';

function TodoList({todos}) {
    return (
        <ul>
            {todos.map((todo, index) => (
                <TodoItem key={index} text={todo}/>
            ))}
        </ul>
    );
}

export default TodoList;
```

<tip>L'attribut <code>key</code> est crucial. React l'utilise pour identifier de manière unique chaque élément dans une liste et optimiser les mises à jour.</tip>

##### `src/components/TodoForm.jsx`

```jsx
import {useState} from 'react';

function TodoForm({addTodo}) {
    const [inputValue, setInputValue] = useState('');

    const handleSubmit = (event) => {
        // Empêche la page de se recharger
        event.preventDefault();
        if (inputValue.trim() === '') return; // Ne pas ajouter de tâche vide

        addTodo(inputValue);
        setInputValue(''); // Vider le champ après ajout
    };

    return (
        <form onSubmit={handleSubmit}>
            <input
                type="text"
                value={inputValue}
                onChange={(e) => setInputValue(e.target.value)}
                placeholder="Ajouter une nouvelle tâche"
            />
            <button type="submit">Ajouter</button>
        </form>
    );
}

export default TodoForm;
```

##### `src/App.jsx` (le chef d'orchestre)

```jsx
import {useState} from 'react';
import TodoList from './components/TodoList';
import TodoForm from './components/TodoForm';
import './App.css'; // Un peu de style ne fait pas de mal

function App() {
    const [todos, setTodos] = useState([
        'Apprendre React',
        'Créer une ToDo List',
        'Connecter le front et le back',
    ]);

    // La fonction qui permet d'ajouter une tâche
    const addTodo = (text) => {
        // On crée un nouveau tableau en ajoutant la nouvelle tâche
        const newTodos = [...todos, text];
        setTodos(newTodos);
    };

    return (
        <div className="App">
            <h1>Ma To-Do List</h1>
            <TodoForm addTodo={addTodo}/>
            <TodoList todos={todos}/>
        </div>
    );
}

export default App;
```

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. En JSX, comment insérer la valeur de la variable JavaScript `const name = "John"` dans une balise `<h1>` ?
   - a) `<h1>$name</h1>`
   - b) `<h1>{{ name }}</h1>`
   - c) `<h1>{name}</h1>`
   - d) `<h1>${name}</h1>`

2. Quelle est la principale différence entre les `props` et le `state` ?
   - a) Les props sont utilisées dans les composants de classe, le state dans les composants fonctionnels.
   - b) Les props sont passées par un composant parent et sont en lecture seule, tandis que le state est géré à
   l'intérieur du composant et peut être modifié.
   - c) Le state est utilisé pour les chaînes de caractères, les props pour les nombres.
   - d) Le state ne peut être utilisé que dans le composant `App.jsx`.

3. À quoi sert le hook `useState` ?
   - a) À ajouter un état (une mémoire interne) à un composant fonctionnel.
   - b) À exécuter des effets de bord, comme des appels API.
   - c) À définir les propriétés d'un composant.
   - d) À styliser un composant.

**Questions ouvertes**

4. Expliquez avec vos propres mots ce qu'est un composant React et pourquoi cette approche est puissante.
5. Décrivez le flux de données lorsque vous ajoutez une nouvelle tâche dans le TP. Qui détient l'état ? Qui déclenche la
   mise à jour ?

</tab>
<tab title="Réponses">

1.  **c) `<h1>{name}</h1>`**. Les accolades sont la syntaxe pour "échapper" vers JavaScript à l'intérieur du JSX.
2.  **b) Les props sont passées par un composant parent et sont en lecture seule, tandis que le state est géré à l'intérieur du composant et peut être modifié.** C'est la distinction fondamentale entre les deux.
3.  **a) À ajouter un état (une mémoire interne) à un composant fonctionnel.** C'est sa seule et unique fonction.
4.  Un composant React est une brique d'interface réutilisable et autonome, généralement écrite sous forme de fonction JavaScript qui retourne du JSX. Cette approche est puissante car elle permet de décomposer une interface complexe en petits morceaux gérables, faciles à tester, à maintenir et à réutiliser dans différentes parties de l'application (comme des briques LEGO).
5.  Le flux est "vers le haut" puis "vers le bas". L'état (la liste des tâches) est détenu par le composant parent `App`. La mise à jour est déclenchée par l'enfant `TodoForm` lorsqu'on soumet le formulaire. `TodoForm` appelle la fonction `addTodo` (reçue en prop) qui, elle, vit dans `App`. Cette fonction met à jour l'état de `App`. Le nouvel état est alors re-passé en prop "vers le bas" à `TodoList`, qui se met à jour pour afficher la nouvelle liste.

</tab>
</tabs>

### Conclusion

Félicitations, vous avez fait vos premiers pas dans le monde de React ! Vous avez quitté le confort du back-end pour
vous aventurer dans la construction d'interfaces utilisateur dynamiques et interactives. Vous savez maintenant comment
découper une interface en composants, comment les faire communiquer avec les props, et comment leur donner vie avec le
state et les hooks.

Vous avez assemblé vos premières briques LEGO pour construire une petite application fonctionnelle. Mais pour l'instant,
notre château est construit côté client. Cela a des inconvénients en termes de performance au premier chargement et de
référencement par les moteurs de recherche.

Dans le prochain module, nous allons découvrir Next.js, un super-pouvoir pour React, qui nous permettra de
pré-construire nos pages côté serveur pour offrir une expérience encore plus rapide et optimisée. Nous allons
transformer notre application React en une application de calibre production.

### Projets pour s'entraîner

* **Niveau Débutant : Un générateur de couleurs aléatoires**
    * **Objectif** : Maîtriser `useState` et les événements.
    * **Piste technique** : Créez un composant avec un bouton. Gardez une couleur dans le `state` (ex: `'#FFFFFF'`). Au
      clic sur le bouton, générez une nouvelle couleur hexadécimale aléatoire et mettez à jour l'état. Appliquez cette
      couleur comme style de fond à une `<div>`.

* **Niveau Intermédiaire : Un convertisseur de devises simple**
    * **Objectif** : Gérer plusieurs états et des formulaires contrôlés.
    * **Piste technique** : Créez un composant avec deux champs de saisie (Euros et Dollars). Utilisez `useState` pour
      chaque devise. Quand vous tapez dans un champ, le `onChange` met à jour son propre état, mais calcule et met aussi
      à jour l'état de l'autre champ en appliquant un taux de change fixe.

* **Niveau Avancé : Une mini-application de recherche de GIFs**
    * **Objectif** : Utiliser `useState` et `useEffect` pour interagir avec une API externe.
    * **Piste technique** : Utilisez l'API gratuite de Giphy. Créez un champ de recherche dont la valeur est stockée
      dans un état. Utilisez `useEffect` pour déclencher un appel à l'API Giphy chaque fois que le texte de recherche
      change (pensez à "débouncer" ou à ajouter un bouton de recherche pour ne pas faire trop d'appels). Affichez les
      résultats dans une grille d'images.