# Module 15 : Tests E2E (Cypress / Playwright)

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Différencier** les tests unitaires, les tests d'intégration et les tests de bout en bout (E2E).
* **Installer et configurer** un framework de test E2E comme Cypress dans un projet Next.js.
* **Rédiger** un scénario de test qui simule les actions d'un utilisateur réel : naviguer entre les pages, remplir un
  formulaire, cliquer sur des boutons.
* **Écrire des assertions** pour vérifier que l'interface utilisateur réagit comme attendu après une action.
* **Intégrer** l'exécution des tests E2E dans un pipeline de CI/CD.

### Introduction : Le pilote d'essai sur le circuit

Jusqu'à présent, nos tests ressemblaient à des ingénieurs en blouse blanche testant chaque pièce séparément :

* **Tests unitaires (PHPUnit)** : "Est-ce que cette bougie d'allumage produit bien une étincelle ?" On teste la plus
  petite pièce possible, de manière isolée.
* **Tests d'intégration** : "Si je connecte la batterie à la bougie via le faisceau, est-ce que l'étincelle se produit
  toujours ?" On teste comment quelques pièces fonctionnent ensemble.

Maintenant, nous passons aux **tests de bout en bout (End-to-End ou E2E)**. C'est complètement différent. Nous ne sommes
plus l'ingénieur, nous sommes le **pilote d'essai**. On ne se soucie plus de *comment* le moteur fonctionne à
l'intérieur. On monte dans la voiture (on lance l'application dans un vrai navigateur), on tourne la clé de contact (on
visite la page d'accueil), on appuie sur l'accélérateur (on clique sur un bouton), et on vérifie qu'on avance (on
observe le résultat sur la page).

Les tests E2E sont le niveau de confiance le plus élevé. Ils valident que l'ensemble de votre stack (front-end,
back-end, base de données) collabore correctement pour accomplir un scénario utilisateur critique.

### L'essentiel : Simuler un utilisateur avec Cypress

**Cypress** est l'un des outils les plus populaires pour les tests E2E. Il est réputé pour son expérience de
développement interactive, qui vous permet de voir votre application réagir en temps réel aux commandes de test.

#### 1. Installation et configuration

<procedure title="Installer Cypress dans le projet Next.js">
    <step>
        Ouvrez le terminal dans votre projet Next.js (<code>bloggy-next</code>).
    </step>
    <step>
        Installez Cypress en tant que dépendance de développement :
        <code-block lang="bash">
        npm install --save-dev cypress
        </code-block>
    </step>
    <step>
        Ouvrez l'interface de Cypress pour qu'il configure votre projet :
        <code-block lang="bash">
        npx cypress open
        </code-block>
        La première fois, Cypress va créer une structure de dossiers (<code>cypress/</code>) et des fichiers de configuration. Suivez l'assistant pour configurer les tests E2E.
    </step>
    <step>
        Cypress crée un fichier de configuration, souvent <code>cypress.config.js</code>. Il est important d'y ajouter la <code>baseUrl</code> pour que Cypress sache quelle URL tester.
        
<code-block lang="javascript">
        // cypress.config.js
        const { defineConfig } = require("cypress");

        module.exports = defineConfig({
          e2e: {
            baseUrl: 'http://localhost:3000', // L'URL de votre app Next.js en dev
            setupNodeEvents(on, config) {
              // implement node event listeners here
            },
          },
        });
</code-block>
    
</step>

</procedure>

#### 2. Écrire notre premier scénario de test

Un test Cypress ressemble à une série d'instructions données à un robot qui contrôle un navigateur. Les tests se
trouvent dans le dossier `cypress/e2e/`.

Créons un test simple qui vérifie que la page d'accueil se charge et contient un titre.

```javascript
// cypress/e2e/homepage.cy.js

// 'describe' regroupe une série de tests liés
describe('Navigation', () => {
    // 'it' décrit un cas de test spécifique
    it('should navigate to the home page', () => {
        // 1. Visiter la page d'accueil (utilise la baseUrl)
        cy.visit('/');

        // 2. Chercher un élément <h1> qui contient le texte "Nos Articles"
        // 'should' est une assertion : l'élément doit être visible
        cy.get('h1').contains('Nos Articles').should('be.visible');
    });
});
```

**Anatomie d'un test Cypress :**

* `cy.visit('/')` : Dit au navigateur de charger l'URL racine.
* `cy.get('h1')` : Sélectionne un ou plusieurs éléments en utilisant un sélecteur CSS.
* `.contains('Nos Articles')` : Affine la sélection pour ne garder que les éléments qui contiennent ce texte.
* `.should('be.visible')` : C'est l'**assertion**. On vérifie que l'élément trouvé est bien visible à l'écran.

#### 3. Lancer les tests

1. **Assurez-vous que votre application est en cours d'exécution** (`npm run dev`). Cypress teste une application
   vivante.
2. **Ouvrez l'interface de Cypress** : `npx cypress open`.
3. Dans l'interface, choisissez votre navigateur et cliquez sur le fichier de test `homepage.cy.js`.

Une fenêtre de navigateur s'ouvrira et vous verrez Cypress exécuter vos instructions pas à pas. C'est magique !

#### Exercice 1 : Tester la navigation vers la page de détail

**Énoncé** : En partant du test précédent, ajoutez un nouveau cas de test (`it(...)`) qui :

1. Visite la page d'accueil.
2. Clique sur le lien du premier article de la liste.
3. Vérifie que l'URL a changé et contient maintenant `/articles/`.
4. Vérifie qu'un `<h1>` contenant le titre de cet article est visible sur la nouvelle page.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

```javascript
// cypress/e2e/navigation.cy.js (on peut renommer le fichier)

describe('Navigation', () => {
    it('should navigate to the home page', () => {
        cy.visit('/');
        cy.get('h1').contains('Nos Articles').should('be.visible');
    });

    it('should navigate to an article detail page', () => {
        // On suppose que votre API renvoie toujours les mêmes articles (fixtures)
        // et que le premier a pour titre "Titre de l'article n°1"
        const firstArticleTitle = "Titre de l'article n°1";

        // 1. Visiter la page d'accueil
        cy.visit('/');

        // 2. Trouver un lien qui contient le titre et cliquer dessus
        cy.contains('a', firstArticleTitle).click();

        // 3. Vérifier que l'URL a changé
        cy.url().should('include', '/articles/');

        // 4. Vérifier que le H1 de la page de détail est correct
        cy.get('h1').contains(firstArticleTitle).should('be.visible');
    });
});
```

</tab>
</tabs>

### Pour aller plus loin : Interagir avec les formulaires et intégrer à la CI

#### Tester les formulaires

Les tests E2E sont parfaits pour valider des scénarios complexes comme la soumission de formulaires.

```javascript
// cypress/e2e/login.cy.js

describe('Login form', () => {
    it('should allow a user to log in and redirect', () => {
        // On intercepte la requête vers l'API pour ne pas dépendre du back-end
        // C'est une technique avancée pour isoler le front-end
        cy.intercept('POST', 'http://localhost:8000/api/login_check', {
            statusCode: 200,
            body: {token: 'fake-jwt-token'},
        }).as('loginRequest');

        cy.visit('/login');

        // On remplit le formulaire
        cy.get('input[type="email"]').type('test@example.com');
        cy.get('input[type="password"]').type('password123');

        // On soumet le formulaire
        cy.get('button[type="submit"]').click();

        // On attend que la requête interceptée soit effectuée
        cy.wait('@loginRequest');

        // On vérifie qu'on a bien été redirigé
        cy.url().should('not.include', '/login');
        cy.url().should('eq', 'http://localhost:3000/'); // On est revenu à l'accueil
    });
});
```

#### Exécuter les tests en "headless" dans la CI

L'interface de Cypress est géniale pour développer les tests, mais dans notre pipeline CI/CD, nous voulons les exécuter
en ligne de commande, sans interface graphique ("headless").

La commande pour cela est `npx cypress run`.

On peut intégrer cela à notre workflow GitHub Actions.

```yaml
# Dans .github/workflows/main.yml, après le job de test unitaire du front-end

- name: Run E2E tests
  if: matrix.app == 'frontend'
  run: |
    # On a besoin que l'app tourne en arrière-plan pour que Cypress la teste
    npm run build
    npm run start & # Le '&' lance le serveur en arrière-plan
    # On attend un peu que le serveur démarre
    sleep 10
    # On lance les tests Cypress
    npx cypress run
```

<warning>

Exécuter des tests E2E dans une CI peut être complexe (il faut que l'API back-end soit aussi disponible, etc.). Il existe des "Actions" GitHub dédiées comme <code>cypress-io/github-action</code> qui simplifient grandement ce processus.

</warning>

### TP : Tester le scénario de création d'un article

**Énoncé :**

Ce TP va simuler le parcours complet d'un administrateur qui se connecte et crée un nouvel article.

1. **Étape 1 : Préparer le terrain.**
    * Assurez-vous d'avoir une page de connexion (`/login`) et une page de création d'article (`/articles/new`) dans
      votre application Next.js.
    * Le formulaire de création doit avoir un champ pour le titre et un `textarea` pour le contenu.

2. **Étape 2 : Intercepter les appels API.**
    * Dans votre fichier de test, interceptez la requête `POST /api/login_check` pour simuler une connexion réussie.
    * Interceptez la requête `POST /api/articles` pour simuler une création d'article réussie. Vous pouvez faire en
      sorte qu'elle retourne le nouvel article créé.

3. **Étape 3 : Écrire le scénario de test.**
    * Le test doit d'abord visiter la page de connexion, remplir les champs et se connecter.
    * Ensuite, il doit naviguer vers la page de création d'article. (Vous pouvez ajouter un lien "Créer un article" qui
      n'est visible qu'après la connexion, et Cypress devra cliquer dessus).
    * Il doit remplir le titre et le contenu du nouvel article.
    * Il doit cliquer sur le bouton "Créer".

4. **Étape 4 : Faire les assertions.**
    * Vérifiez que le test est bien redirigé vers la page de liste des articles après la création.
    * Vérifiez que le titre du nouvel article que vous venez de créer apparaît bien dans la liste sur la page d'accueil.

#### Correction TP : Tester le scénario de création d'un article {collapsible="true"}



```javascript
// cypress/e2e/article_creation.cy.js

describe('Article Creation Flow', () => {
    // On peut définir des variables pour les réutiliser
    const newArticle = {
        title: 'Mon Super Article de Test E2E',
        content: 'Ceci est le contenu généré par Cypress.',
        id: 123,
        // ... autres champs si besoin pour l'affichage en liste
    };

    beforeEach(() => {
        // Cette fonction s'exécute avant chaque 'it'.
        // On prépare nos interceptions ici.
        cy.intercept('POST', '**/api/login_check', {
            statusCode: 200,
            body: {token: 'fake-jwt-for-e2e'},
        }).as('loginReq');

        cy.intercept('POST', '**/api/articles', {
            statusCode: 201,
            body: newArticle,
        }).as('createArticleReq');

        // On simule aussi la liste des articles pour la page d'accueil
        cy.intercept('GET', '**/api/articles', {
            statusCode: 200,
            body: [newArticle], // La liste contiendra notre nouvel article après redirection
        }).as('getArticlesReq');

        // On stocke un faux token pour simuler l'état "connecté" après le login
        // car le rechargement de page vide le state React mais pas le localStorage
        cy.window().then((win) => {
            win.localStorage.setItem('authToken', 'fake-jwt-for-e2e');
        });
    });

    it('should allow an admin to log in, create an article, and see it in the list', () => {
        // 1. Connexion
        cy.visit('/login');
        cy.get('input[type="email"]').type('admin@example.com');
        cy.get('input[type="password"]').type('securepassword');
        cy.get('button[type="submit"]').click();
        cy.wait('@loginReq'); // On attend la fin de la requête de login

        // 2. Navigation vers la page de création
        // On suppose qu'un lien "Créer un article" apparaît
        cy.contains('a', 'Créer un article').click();
        cy.url().should('include', '/articles/new');

        // 3. Remplissage du formulaire
        cy.get('input#title').type(newArticle.title);
        cy.get('textarea#content').type(newArticle.content);
        cy.get('button[type="submit"]').click();

        // 4. Attente et Assertions
        cy.wait('@createArticleReq');
        cy.url().should('eq', 'http://localhost:3000/articles'); // Ou '/' selon votre redirection

        // On vérifie que la liste contient notre nouvel article
        cy.contains(newArticle.title).should('be.visible');
    });
});
```



### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la principale différence entre un test unitaire et un test E2E ?
    - Le test unitaire est écrit en JavaScript, le test E2E en PHP.
    - Le test unitaire vérifie une petite partie de code de manière isolée, tandis que le test E2E simule un parcours
      utilisateur complet à travers toute l'application.
    - Les tests unitaires sont lents et les tests E2E sont rapides.
    - Les tests unitaires ne peuvent pas avoir d'assertions.

2. Quelle commande Cypress utiliseriez-vous pour simuler la saisie du texte "mon@email.com" dans un champ de
   formulaire ?
    - `cy.get('input[type="email"]').fill('mon@email.com')`
    - `cy.get('input[type="email"]').setValue('mon@email.com')`
    - `cy.get('input[type="email"]').type('mon@email.com')`
    - `cy.get('input[type="email"]').input('mon@email.com')`

3. Dans le contexte des tests E2E, que signifie "headless" ?
    - Exécuter les tests sans connexion internet.
    - Exécuter les tests sans écrire de code JavaScript.
    - Exécuter les tests dans un navigateur, mais sans que l'interface graphique du navigateur ne soit affichée.
    - Un test qui n'a pas de partie `<head>`.

**Questions ouvertes**

4. Pourquoi est-il souvent utile d'intercepter les requêtes API (`cy.intercept`) dans les tests E2E au lieu de laisser
   le front-end communiquer avec le vrai back-end ?
5. Décrivez la "pyramide des tests". Où se situent les tests E2E et pourquoi devrait-on en avoir moins que des tests
   unitaires ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Le test unitaire vérifie une petite partie de code de manière isolée, tandis que le test E2E
   simule un parcours utilisateur complet à travers toute l'application.
2. **Réponse correcte :** `cy.get('input[type="email"]').type('mon@email.com')`
3. **Réponse correcte :** Exécuter les tests dans un navigateur, mais sans que l'interface graphique du navigateur ne
   soit affichée.

**Réponses aux questions ouvertes**

4. Intercepter les requêtes API rend les tests E2E **plus rapides, plus stables et plus fiables**. Cela permet d'isoler
   le front-end : on teste le comportement de l'application React/Next.js sans dépendre de l'état ou de la disponibilité
   du back-end. Le test ne plantera pas si l'API est en panne ou si les données en base ont changé. Cela permet de
   contrôler précisément les données renvoyées par l'API pour tester tous les cas de figure (cas d'erreur, liste vide,
   etc.).

5. La pyramide des tests est un modèle qui préconise d'avoir beaucoup de tests rapides et peu coûteux à la base, et de
   moins en moins de tests lents et coûteux au sommet.
    * **Base : Tests Unitaires** (nombreux) : Rapides, stables, faciles à écrire, testent de petites unités.
    * **Milieu : Tests d'Intégration** (quelques-uns) : Testent la collaboration entre plusieurs unités.
    * **Sommet : Tests E2E** (peu nombreux) : Lents, fragiles (peuvent casser pour des raisons mineures), coûteux à
      maintenir, mais fournissent la plus grande confiance en validant des parcours utilisateurs complets.
      On en a moins car ils sont plus longs à exécuter et plus complexes à maintenir. La majorité des bugs doivent être
      attrapés par les tests unitaires et d'intégration.

</tab>
</tabs>

### Conclusion

Vous avez ajouté la dernière et la plus haute couche de sécurité à votre processus de développement. Vous n'avez plus
seulement confiance dans les pièces détachées de votre application, vous avez confiance dans l'expérience globale qu'
elle procure. Vous savez comment automatiser un pilote d'essai qui vérifiera sans relâche vos fonctionnalités les plus
critiques, vous protégeant contre les régressions subtiles que les autres types de tests ne peuvent pas attraper.

Notre application est maintenant complète, performante, sécurisée, et son processus de qualité est entièrement
automatisé. Nous avons couvert l'ensemble du cycle de vie d'une application moderne. Mais le monde de React est vaste et
puissant. Pour construire des applications front-end encore plus complexes et maintenables, il nous faut des outils pour
gérer l'état de manière plus globale. Dans le prochain module, nous plongerons dans des concepts avancés de React comme
le Context API et Redux.

### Projets pour s'entraîner

* **Niveau Débutant : Tester le cas d'erreur de connexion**
    * **Objectif** : Pratiquer l'interception et les assertions sur les erreurs.
    * **Piste technique** : Copiez votre test de connexion. Modifiez l'`intercept` pour qu'il retourne un statut
      `401 Unauthorized`. Le test doit alors vérifier qu'un message d'erreur "Identifiants incorrects" apparaît sur la
      page et que l'utilisateur n'est pas redirigé.

* **Niveau Intermédiaire : Écrire des commandes personnalisées**
    * **Objectif** : Rendre les tests plus lisibles et réutilisables.
    * **Piste technique** : Le processus de connexion sera répété dans de nombreux tests. Apprenez à créer une "Custom
      Command" dans Cypress (dans `cypress/support/commands.js`). Créez une commande `cy.login(email, password)` qui
      encapsule la visite de la page, le remplissage des champs et la soumission du formulaire.

* **Niveau Avancé : Tester avec Playwright**
    * **Objectif** : Découvrir un autre outil E2E majeur.
    * **Piste technique** : Installez Playwright (développé par Microsoft) dans un projet. Essayez de réécrire l'un de
      vos tests Cypress avec la syntaxe de Playwright. Comparez l'expérience de développement, la syntaxe (qui est
      `async/await` par défaut) et les fonctionnalités, comme sa capacité à tester sur plusieurs navigateurs (Chrome,
      Firefox, Safari) en parallèle.