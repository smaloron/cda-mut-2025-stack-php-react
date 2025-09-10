# Module 22 : Testing avancé : BDD avec Behat ou autres

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** les principes du Behavior-Driven Development (BDD).
* **Rédiger** des scénarios de test en utilisant la syntaxe Gherkin (Given / When / Then).
* **Installer et configurer** Behat, le framework BDD de référence en PHP, dans un projet Symfony.
* **Implémenter** les méthodes de "contexte" qui font le lien entre les phrases Gherkin et le code de votre application.
* **Utiliser** le BDD pour guider votre développement et améliorer la communication au sein de l'équipe.

### Introduction : La recette de cuisine collaborative

Imaginez que vous êtes le chef d'un grand restaurant, et le propriétaire vient vous voir avec une nouvelle idée de plat.

* **L'approche classique (similaire au TDD)** : Le propriétaire vous donne une liste d'ingrédients et de contraintes
  techniques. "Je veux une sauce à base de tomates, cuite à 80°C pendant 20 minutes, avec 5g de sel." Vous, le chef,
  écrivez des tests pour vérifier chaque contrainte technique, puis vous cuisinez. À la fin, le propriétaire goûte et
  dit "Ah, ce n'est pas tout à fait ce que j'imaginais..."

* **L'approche BDD** : Le propriétaire et vous vous asseyez ensemble et vous écrivez la recette dans un langage que vous
  comprenez tous les deux.
    * **Étant donné** que j'ai des tomates fraîches et du basilic.
    * **Quand** je fais mijoter la sauce pendant 20 minutes avec de l'ail.
    * **Alors** la sauce doit avoir un goût riche et une couleur rouge vif.
      Ce texte simple est un **scénario**. C'est un contrat. Maintenant, votre travail de chef (développeur) est de
      prendre chaque phrase de ce scénario et d'écrire le code (et les tests) qui permettent de le réaliser. Le
      propriétaire ne comprend pas votre code, mais il comprend parfaitement le scénario et peut valider que c'est bien
      ce qu'il veut.

Le **Behavior-Driven Development (BDD)** est une méthodologie de développement qui part de ce principe : on décrit
d'abord le **comportement** attendu de l'application du point de vue de l'utilisateur, en langage naturel, puis on écrit
le code pour que l'application respecte ce comportement. **Behat** est l'outil qui nous permet d'automatiser la
vérification de ces scénarios.

### L'essentiel : De la phrase à l'action avec Behat et Gherkin

#### 1. Le langage Gherkin : Décrire le comportement

Le BDD utilise un langage structuré mais lisible appelé **Gherkin**. Un fichier Gherkin (avec une extension `.feature`)
décrit une "fonctionnalité" (`Feature`).

Une fonctionnalité est composée de plusieurs **Scenarios**. Chaque scénario est une suite d'étapes qui commencent par
les mots-clés :

* `Given` (Étant donné) : Met en place le contexte initial. C'est la situation de départ.
* `When` (Quand) : Décrit l'action que l'utilisateur (ou le système) effectue. C'est l'événement déclencheur.
* `Then` (Alors) : Décrit le résultat attendu. C'est l'assertion, la vérification.
* `And` (Et), `But` (Mais) : Permettent d'enchaîner plusieurs étapes du même type.

```gherkin
# features/authentication.feature

Feature: User Authentication
  In order to access protected content
  As a visitor
  I need to be able to log in

  Scenario: Successful login with valid credentials
    Given I am a registered user with email "user@example.com" and password "password123"
    And I am on the "/login" page
    When I fill in "email" with "user@example.com"
    And I fill in "password" with "password123"
    And I press "Connexion"
    Then I should be redirected to "/"
    And I should see "Bienvenue, user@example.com"
```

#### 2. Mettre en place Behat dans Symfony

<procedure title="Configuration de Behat">
    <step>
        <b>Installer les dépendances</b> :
        <code-block lang="bash">
        composer require --dev behat/behat behat/mink behat/mink-extension behat/mink-browserkit-driver
        </code-block>
    </step>
    <step>
        <b>Initialiser Behat</b> :
        <code-block lang="bash">
        ./vendor/bin/behat --init
        </code-block>
        Cela crée un dossier <code>features/</code> et une classe de contexte <code>features/bootstrap/FeatureContext.php</code>.
    </step>
    <step>
        <b>Configurer Behat</b> : Créez un fichier <code>behat.yml</code> à la racine de votre projet Symfony.
        <code-block lang="yaml">
        # behat.yml
        default:
            suites:
                default:
                    contexts:
                        - FeatureContext
            extensions:
                Behat\MinkExtension:
                    base_url: http://localhost # URL de base de votre application
                    sessions:
                        default:
                            symfony: ~ # On utilise le driver Symfony pour simuler un navigateur
        </code-block>
    </step>
</procedure>
<warning>Le driver `symfony` de Mink est très rapide car il ne lance pas de vrai navigateur. Il interagit directement avec le Kernel de Symfony. Pour des tests qui nécessitent du JavaScript, il faudrait utiliser un driver comme `selenium2` ou `symfony_panther`.</warning>

#### 3. Le "Context" : La colle entre Gherkin et le code

Quand vous lancez Behat, il lit vos fichiers `.feature`. Pour chaque phrase, il cherche une méthode correspondante dans
votre classe de contexte (`FeatureContext`).

Lançons Behat en mode "dry run" pour voir les méthodes qu'il nous propose de créer :

```bash
./vendor/bin/behat --dry-run --append-snippets
```

Behat va vous dire que les étapes sont "undefined" et va vous générer les squelettes de méthodes à coller dans votre
`FeatureContext.php`.

```php
// features/bootstrap/FeatureContext.php
use Behat\Behat\Context\Context;
use Behat\Gherkin\Node\PyStringNode;
use Behat\Gherkin\Node\TableNode;
use Behat\MinkExtension\Context\MinkContext; // Très utile !

class FeatureContext extends MinkContext implements Context
{
    /**
     * @Given I am a registered user with email ":email" and password ":password"
     */
    public function iAmARegisteredUserWithEmailAndPassword($email, $password)
    {
        // Ici, on écrirait le code pour créer un utilisateur en base de données de test
        // ex: $user = new User(); $user->setEmail($email); ...
        throw new \Behat\Behat\Tester\Exception\PendingException();
    }
    
    // ... autres méthodes générées
}
```

Votre travail est de "remplir les trous" :

* `@Given` : Préparer l'état de la base de données.
* `@When` : Utiliser les méthodes de Mink (qui est hérité) pour simuler les actions utilisateur (`$this->visit()`,
  `$this->fillField()`, `$this->pressButton()`).
* `@Then` : Utiliser les assertions de Mink pour vérifier le résultat (`$this->assertPageContainsText()`,
  `$this->assertUrlMatches()`).

#### Exercice 1 : Implémenter une étape "Then"

**Énoncé** : En vous basant sur la documentation de `MinkContext` ou en explorant ses méthodes, implémentez l'étape
`@Then I should be redirected to ":url"` de notre scénario.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">
La classe `MinkContext` fournit déjà une méthode `assertPageAddress()`. Nous allons donc simplement créer une méthode qui l'appelle.

```php
// features/bootstrap/FeatureContext.php
// ...

class FeatureContext extends MinkContext implements Context
{
    // ...

    /**
     * @Then I should be redirected to :url
     */
    public function iShouldBeRedirectedTo($url)
    {
        // On récupère l'URL de base définie dans behat.yml
        $baseUrl = $this->getMinkParameter('base_url');
        // On construit l'URL complète
        $fullUrl = rtrim($baseUrl, '/') . $url;

        // On utilise l'assertion de Mink
        $this->assertSession()->addressEquals($fullUrl);
    }
    
    // Une autre assertion utile
    /**
     * @Then I should see :text
     */
    public function iShouldSee($text)
    {
        $this->assertPageContainsText($text);
    }
}
```

<tip>En réalité, Behat peut souvent faire le lien automatiquement avec les méthodes de `MinkContext` si vous les annotez correctement, mais créer vos propres méthodes sémantiques est une bonne pratique.</tip>

</tab>
</tabs>

### Pour aller plus loin : Gérer l'état entre les scénarios

Un principe fondamental du BDD est que chaque **scénario doit être indépendant**. L'utilisateur créé dans le premier
scénario ne doit pas exister dans le second.

Pour cela, on utilise des **Hooks**, des méthodes qui s'exécutent avant ou après chaque scénario.

* `@BeforeScenario` : Parfait pour nettoyer la base de données et la remettre à zéro.
* `@AfterScenario` : Pour d'autres actions de nettoyage.

```php
// FeatureContext.php

class FeatureContext implements Context
{
    private $entityManager;
    private $kernel;

    public function __construct(KernelInterface $kernel)
    {
        $this->kernel = $kernel;
    }

    /**
     * @BeforeScenario
     */
    public function cleanDatabase()
    {
        // On utilise la console Symfony pour vider et recréer la BDD de test
        $this->runCommand('doctrine:database:drop --force --env=test');
        $this->runCommand('doctrine:database:create --env=test');
        $this->runCommand('doctrine:migrations:migrate --no-interaction --env=test');
    }

    // Une méthode helper pour lancer des commandes
    private function runCommand($command) { ... }
}
```

Cette approche garantit que chaque test s'exécute dans un environnement propre et prévisible.

### TP : Tester la création d'un article en BDD

**Énoncé :**

L'objectif est d'écrire et d'implémenter un scénario BDD complet qui valide la fonctionnalité de création d'article par
un administrateur.

1. **Étape 1 : Écrire le fichier `.feature`.**
    * Créez un fichier `features/article_creation.feature`.
    * Écrivez un scénario qui décrit les étapes suivantes :
        * Étant donné qu'un administrateur est connecté.
        * Et qu'il est sur la page de création d'un nouvel article.
        * Quand il remplit le champ "Titre" avec "Mon nouvel article BDD" et le champ "Contenu" avec "Contenu de test".
        * Et qu'il appuie sur "Créer l'article".
        * Alors il doit être redirigé vers la page de cet article.
        * Et la page doit contenir le texte "Mon nouvel article BDD".

2. **Étape 2 : Définir les méthodes de contexte.**
    * Lancez `behat --dry-run` pour générer les squelettes de méthodes manquantes.
    * Collez-les dans votre `FeatureContext.php`.

3. **Étape 3 : Implémenter les méthodes.**
    * **Given an admin is logged in** : Vous devrez simuler une connexion. Le plus simple est de créer un utilisateur
      admin en BDD, puis de simuler une visite de la page de login et une soumission de formulaire directement dans
      cette étape.
    * **Given I am on the "..." page** : Utilisez `$this->visit($page)`.
    * **When I fill in "..." with "..."** : Utilisez `$this->fillField($field, $value)`.
    * **When I press "..."** : Utilisez `$this->pressButton($button)`.
    * **Then I should be redirected to the article page** : C'est la partie la plus délicate. Vous devrez récupérer
      l'article créé en BDD pour construire son URL.
    * **Then the page should contain "..."** : Utilisez `$this->assertPageContainsText($text)`.

4. **Étape 4 : Lancer les tests.**
    * Exécutez `./vendor/bin/behat`. Si tout est correct, le scénario doit passer.

#### Correction TP : Tester la création d'un article en BDD {collapsible="true"}



##### Étape 1 : `article_creation.feature`

```gherkin
Feature: Article creation
  In order to share knowledge
  As an administrator
  I need to be able to create new articles

  Scenario: Create a new article with valid data
    Given I am an administrator and I am logged in
    And I am on "/articles/new"
    When I fill in "title" with "Mon nouvel article BDD"
    And I fill in "content" with "Contenu de test"
    And I press "Créer"
    Then I should be on the page for the article "Mon nouvel article BDD"
    And I should see "Mon nouvel article BDD"
```

##### Étape 3 : Implémentation du `FeatureContext` (extraits)

```php
// features/bootstrap/FeatureContext.php

class FeatureContext extends MinkContext implements Context
{
    // ... (constructeur et cleanDatabase)
    
    /**
     * @Given I am an administrator and I am logged in
     */
    public function iAmAnAdministratorAndIAmLoggedIn()
    {
        // Créer l'admin en BDD
        $admin = new User();
        $admin->setEmail('admin@example.com');
        $hashedPassword = $this->kernel->getContainer()->get('security.password_hasher')
            ->hashPassword($admin, 'password');
        $admin->setPassword($hashedPassword);
        $admin->setRoles(['ROLE_ADMIN']);
        
        $em = $this->kernel->getContainer()->get('doctrine')->getManager();
        $em->persist($admin);
        $em->flush();

        // Simuler la connexion
        $this->visit('/login');
        $this->fillField('email', 'admin@example.com');
        $this->fillField('password', 'password');
        $this->pressButton('Connexion');
    }

    /**
     * @Then I should be on the page for the article :title
     */
    public function iShouldBeOnThePageForTheArticle($title)
    {
        // Récupérer l'article en BDD pour obtenir son slug/id
        $em = $this->kernel->getContainer()->get('doctrine')->getManager();
        $article = $em->getRepository(Article::class)->findOneBy(['title' => $title]);
        
        if (!$article) {
            throw new \Exception("Article not found with title: " . $title);
        }

        // Vérifier l'URL (suppose que l'URL est /articles/{slug})
        $this->assertPageAddress(sprintf('/articles/%s', $article->getSlug()));
    }
}
```

Les autres étapes (`fillField`, `pressButton`, `assertPageContainsText`) sont déjà fournies par le `MinkContext` hérité,
Behat les trouvera automatiquement.



### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le principal objectif du Behavior-Driven Development (BDD) ?
    - Remplacer les tests unitaires.
    - Écrire des tests uniquement après que le code soit terminé.
    - Améliorer la communication entre les développeurs, les testeurs et les experts métier en utilisant un langage
      commun.
    - Tester uniquement l'interface utilisateur.

2. En Gherkin, quel mot-clé est utilisé pour décrire l'action effectuée par l'utilisateur ?
    - `Given`
    - `When`
    - `Then`
    - `And`

3. Dans Behat, la classe "Context" a pour rôle de :
    - Stocker les données de la base de données.
    - Traduire les phrases en langage naturel (Gherkin) en code PHP exécutable.
    - Définir l'interface utilisateur de l'application.
    - Gérer les erreurs HTTP.

**Questions ouvertes**

4. Quelle est la différence fondamentale entre un test E2E écrit avec Cypress et un test BDD écrit avec Behat ?
5. Pourquoi est-il crucial que chaque scénario Behat soit indépendant des autres ? Comment y parvient-on généralement ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Améliorer la communication entre les développeurs, les testeurs et les experts métier en
   utilisant un langage commun.
2. **Réponse correcte :** `When`
3. **Réponse correcte :** Traduire les phrases en langage naturel (Gherkin) en code PHP exécutable.

**Réponses aux questions ouvertes**

4. La différence fondamentale réside dans l'**intention** et le **point de départ**. Un test E2E avec Cypress est écrit
   du point de vue du développeur ou du testeur QA. Il se concentre sur la simulation technique des interactions (
   `cy.get('#id').click()`). Un test BDD avec Behat part d'une **spécification en langage naturel** (
   `Quand je clique sur "Connexion"`), qui sert de "contrat" avec le métier. L'implémentation technique dans le contexte
   est une conséquence de cette spécification, pas le point de départ. Le BDD met l'accent sur le **comportement attendu
   ** et la collaboration.

5. L'indépendance des scénarios garantit la **fiabilité** et la **prédictibilité** des tests. Si un scénario dépend de
   l'état laissé par un scénario précédent, l'échec du premier entraînera l'échec du second, même si la fonctionnalité
   du second est correcte. Cela rend le débogage très difficile. On y parvient en utilisant des **hooks** (comme
   `@BeforeScenario`) pour **nettoyer l'environnement** (généralement la base de données de test) avant chaque exécution
   de scénario, assurant ainsi qu'il démarre toujours d'un état connu et propre.

</tab>
</tabs>

### Conclusion

Vous avez ajouté une nouvelle corde très puissante à votre arc de testeur. Le BDD avec Behat n'est pas seulement un
outil de test, c'est une méthodologie qui change la façon de concevoir et de communiquer autour d'un projet. En
décrivant les fonctionnalités en langage Gherkin, vous créez une documentation vivante qui est toujours synchronisée
avec le comportement réel de votre application. C'est un pont solide entre le monde technique et le monde métier.

Notre application est maintenant testée sous tous les angles : ses pièces, ses parcours, et même son comportement
spécifié. Mais dans le monde réel, les applications ne vivent pas dans une bulle. Elles génèrent des informations, des
erreurs, des avertissements. Comment garder un œil sur la santé de notre application une fois qu'elle est en production,
au milieu de milliers d'utilisateurs ? Dans le prochain module, nous allons nous équiper de stéthoscopes et de moniteurs
pour surveiller et diagnostiquer notre application en direct.

### Projets pour s'entraîner

* **Niveau Débutant : Scénario d'échec de connexion**
    * **Objectif** : Pratiquer les assertions négatives.
    * **Piste technique** : Écrivez un nouveau scénario dans `authentication.feature` pour un utilisateur qui entre un
      mot de passe incorrect. L'étape `Then` devrait être `Then I should see "Invalid credentials."` et
      `Then I should still be on the "/login" page`.

* **Niveau Intermédiaire : Utiliser les "Tables" Gherkin**
    * **Objectif** : Apprendre à passer des données structurées aux étapes.
    * **Piste technique** : Renseignez-vous sur les `TableNode` en Gherkin. Modifiez votre scénario de création de
      formulaire pour utiliser une table :
    ```gherkin
    When I fill in the following:
      | title   | Mon nouvel article BDD |
      | content | Contenu de test        |
    ```
  Votre méthode de contexte recevra un objet `TableNode` que vous pourrez parcourir pour remplir les champs. C'est très
  pratique pour les formulaires complexes.

* **Niveau Avancé : Intégrer Behat avec Panther pour les tests JavaScript**
    * **Objectif** : Tester des applications avec des interactions JavaScript.
    * **Piste technique** : Remplacez le driver `mink-browserkit-driver` par `symfony/panther`. Configurez votre
      `behat.yml` pour utiliser le driver `panther`. Panther va lancer un vrai navigateur Chrome (headless par défaut).
      Réécrivez un de vos scénarios pour tester une interaction qui dépend du JavaScript (ex: l'ouverture d'un menu
      déroulant au clic). Vous devrez peut-être ajouter des étapes pour "attendre" que des éléments apparaissent (
      `$this->getSession()->wait(...)`).