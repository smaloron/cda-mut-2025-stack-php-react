# Module 6 : Tests avec PhpUnit, Mock

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** l'importance des tests automatisés dans un projet de développement.
* **Installer et configurer** PHPUnit dans un projet Symfony.
* **Rédiger** des tests unitaires pour valider le comportement de vos classes de service.
* **Utiliser** les assertions de PHPUnit pour vérifier les résultats de votre code.
* **Simuler** des dépendances externes (comme les repositories) en utilisant des "Mocks" pour isoler le code que vous
  testez.

### Introduction : La dégustation du chef

Un grand chef ne goûte pas son plat uniquement une fois qu'il est terminé et servi au client. Ce serait trop tard ! Il
goûte chaque composant séparément au fur et à mesure de la préparation. Il goûte la sauce pour vérifier
l'assaisonnement. Il goûte la cuisson des légumes. Il vérifie la tendreté de la viande. C'est cette série de
micro-vérifications qui garantit la qualité du plat final.

Écrire des **tests unitaires**, c'est adopter la discipline du grand chef. Au lieu de tester toute l'application d'un
coup en cliquant partout (ce qui est long et fastidieux), nous allons écrire du code qui teste automatiquement chaque "
ingrédient" de notre application (une classe, une méthode) de manière isolée.

Pourquoi faire ça ?

* **Pour la confiance** : Vous saurez immédiatement si un changement casse quelque chose. Fini la peur de la
  régression !
* **Pour la qualité** : Cela vous force à écrire du code plus simple et mieux structuré.
* **Pour la documentation** : Les tests décrivent comment votre code est censé fonctionner.

Dans ce module, nous allons apprendre à "goûter" notre code de manière automatique avec PHPUnit, le standard de test en
PHP.

### L'essentiel : Votre premier test unitaire

#### 1. Installation et préparation

Bonne nouvelle ! Le squelette de projet Symfony est déjà pré-configuré pour utiliser PHPUnit. Il vous suffit d'installer
les dépendances de développement :

```bash
composer require --dev phpunit
```

Symfony a déjà créé un dossier `tests/` pour vous. C'est ici que tous nos fichiers de test vivront, en miroir de la
structure de `src/`. Par exemple, le test pour `src/Service/MyService.php` se trouvera dans
`tests/Service/MyServiceTest.php`.

#### 2. Notre première classe à tester : un simple service

Pour commencer, nous avons besoin de quelque chose à tester. Créons un service très simple, un "Slugger", qui transforme
une chaîne de caractères en "slug" (un format valide pour les URLs).

1. Créez le service avec la console :
   ```bash
   symfony console make:service Util/Slugger
   ```

2. Écrivez la logique dans `src/Util/Slugger.php` :
   ```php
   // src/Util/Slugger.php
   namespace App\Util;
   
   class Slugger
   {
       public function slugify(string $input): string
       {
           // Remplace les caractères non alphanumériques par un tiret
           $slug = preg_replace('/[^a-zA-Z0-9]+/', '-', $input);
           
           // Met tout en minuscule
           $slug = strtolower($slug);
           
           // Retire les tirets en début et fin de chaîne
           $slug = trim($slug, '-');
           
           return $slug;
       }
   }
   ```
   Cette classe est parfaite pour un premier test : elle n'a aucune dépendance et son fonctionnement est prévisible.

#### 3. Écrire le test avec PHPUnit

Générons maintenant le fichier de test pour notre `Slugger`.

1. Utilisez la console :
   ```bash
   symfony console make:test
   ```
   Symfony vous demandera pour quelle classe vous voulez créer un test. Tapez `Slugger` et validez. Il créera
   `tests/Util/SluggerTest.php`.

2. Ouvrons ce fichier et écrivons notre premier cas de test.

   ```php
   // tests/Util/SluggerTest.php
   namespace App\Tests\Util;
   
   use App\Util\Slugger;
   use PHPUnit\Framework\TestCase;
   
   class SluggerTest extends TestCase
   {
       // Une méthode de test doit commencer par le mot "test"
       public function testSlugify(): void
       {
           // ETAPE 1: Initialisation (Arrange)
           $slugger = new Slugger();
   
           // ETAPE 2: Action (Act)
           $result = $slugger->slugify('Ceci Est un Titre d\'Article !');
   
           // ETAPE 3: Assertion (Assert)
           $this->assertEquals('ceci-est-un-titre-d-article', $result);
       }
   }
   ```

Ce test suit le modèle classique **Arrange-Act-Assert** :

1. **Arrange** : On prépare l'environnement, on instancie notre classe.
2. **Act** : On exécute la méthode que l'on veut tester.
3. **Assert** : C'est le moment de la "dégustation". On vérifie que le résultat obtenu est bien celui qu'on attendait.
   `assertEquals` est une **assertion** qui vérifie que deux valeurs sont égales.

#### 4. Lancer les tests

Pour exécuter tous les tests de votre application, la commande est très simple :

```bash
# Depuis la racine du projet
./bin/phpunit
```

Vous devriez voir un message vert indiquant que les tests sont passés avec succès !

```text
PHPUnit 9.5.10 by Sebastian Bergmann and contributors.

.                                                                   1 / 1 (100%)

Time: 00:00.045, Memory: 6.00 MB

OK (1 test, 1 assertion)
```

Ce petit point vert est votre meilleur ami. Il vous dit : "Le Slugger fonctionne comme prévu, tu peux continuer à coder
en toute confiance."

#### Exercice 1 : Ajouter un cas de test

**Énoncé** : Dans `SluggerTest.php`, ajoutez une nouvelle méthode de test nommée `testSlugifyWithExtraDashes` qui
vérifie que la chaîne `"---Un Titre Bizarre---"` est correctement transformée en `"un-titre-bizarre"`.

##### Correction exercice 1 {collapsible='true'}

```php
// tests/Util/SluggerTest.php
// ...

class SluggerTest extends TestCase
{
    public function testSlugify(): void
    {
        // ... test précédent
    }

    public function testSlugifyWithExtraDashes(): void
    {
        // Arrange
        $slugger = new Slugger();

        // Act
        $result = $slugger->slugify('---Un Titre Bizarre---');

        // Assert
        $this->assertEquals('un-titre-bizarre', $result);
    }
}
```

En relançant `./bin/phpunit`, vous devriez maintenant voir deux points verts et le message `OK (2 tests, 2 assertions)`.

### Pour aller plus loin : Simuler les dépendances avec les Mocks

Notre `Slugger` était facile à tester car il était isolé. Mais la plupart de nos classes ont des **dépendances**. Par
exemple, un service qui calcule des statistiques sur les articles dépendra de `ArticleRepository`.

**Le problème** : Si on teste notre service, on ne veut PAS que le test fasse de vrais appels à la base de données via
le repository. Pourquoi ?

* **Lenteur** : Un appel à la base de données est des milliers de fois plus lent qu'un appel en mémoire.
* **Fragilité** : Le test pourrait échouer si la base de données n'est pas disponible ou si les données changent.
* **Isolation** : On veut tester NOTRE service, pas le fonctionnement de Doctrine ou du Repository.

**La solution : les Mocks (ou "doubles de test")**

* **Analogie : Le cascadeur de cinéma**
  Pour une scène de film dangereuse, on ne va pas demander à l'acteur principal de sauter d'un immeuble. On engage un *
  *cascadeur** (un "double") qui ressemble à l'acteur et qui va exécuter l'action demandée (le saut) de manière
  contrôlée.

Un **mock** est un cascadeur pour nos dépendances. C'est un faux objet qui se fait passer pour le vrai (
`ArticleRepository`), mais dont on contrôle entièrement le comportement.

**Exemple : Testons un service de statistiques**

1. **Le service à tester** (`src/Service/ArticleStatsService.php`)
   ```php
   // src/Service/ArticleStatsService.php
   namespace App\Service;
   
   use App\Repository\ArticleRepository;
   
   class ArticleStatsService
   {
       private ArticleRepository $articleRepository;
   
       public function __construct(ArticleRepository $articleRepository)
       {
           $this->articleRepository = $articleRepository;
       }
   
       public function getTotalArticleCount(): int
       {
           // Cette méthode dépend du repository
           return $this->articleRepository->count([]);
       }
   }
   ```

2. **Le test avec un Mock** (`tests/Service/ArticleStatsServiceTest.php`)
   ```php
   // tests/Service/ArticleStatsServiceTest.php
   namespace App\Tests\Service;
   
   use App\Repository\ArticleRepository;
   use App\Service\ArticleStatsService;
   use PHPUnit\Framework\TestCase;
   
   class ArticleStatsServiceTest extends TestCase
   {
       public function testGetTotalArticleCount(): void
       {
           // Arrange
           // 1. On crée notre "cascadeur" pour ArticleRepository
           $mockRepository = $this->createMock(ArticleRepository::class);
   
           // 2. On lui donne son script : "Quand on appellera ta méthode 'count',
           // tu devras répondre la valeur 42, sans poser de questions."
           $mockRepository->method('count')->willReturn(42);
   
           // On instancie notre service avec le faux repository
           $statsService = new ArticleStatsService($mockRepository);
   
           // Act
           $result = $statsService->getTotalArticleCount();
   
           // Assert
           $this->assertEquals(42, $result);
       }
   }
   ```
   Ce test est rapide comme l'éclair, totalement indépendant de la base de données, et il valide parfaitement que notre
   service appelle bien la méthode `count()` et retourne son résultat. Nous avons testé le service en isolation
   parfaite.

### TP : Tester un service de publication d'articles

**Énoncé :**

Nous allons créer et tester un service `PublicationManager` qui "publie" un article. La publication consiste à mettre à
jour une propriété de l'article et à sauvegarder le changement.

1. **Étape 1 : Préparer l'entité.**
    * Modifiez l'entité `Article` (`make:entity Article`) pour ajouter une propriété `publishedAt` de type
      `datetime_immutable`, nullable (`yes`).
    * Générez et exécutez la migration.

2. **Étape 2 : Créer le service.**
    * Créez un service `App\Service\PublicationManager`. Ce service doit dépendre de
      `Doctrine\ORM\EntityManagerInterface`.
    * Créez une méthode `publish(Article $article): bool` dans ce service. Cette méthode doit :
        * Mettre la date actuelle dans `$article->setPublishedAt()`.
        * Appeler `$this->entityManager->flush()` pour sauvegarder.
        * Retourner `true`.

3. **Étape 3 : Créer le test unitaire.**
    * Générez la classe de test pour `PublicationManager`.
    * Dans la méthode de test, créez un mock de `EntityManagerInterface`.
    * Créez un objet `Article` réel (pas un mock).
    * Configurez le mock de l'entity manager pour qu'il s'attende à être appelé **une seule fois** (
      `expects($this->once())`) sur sa méthode `flush`.
    * Appelez la méthode `publish()` de votre service.

4. **Étape 4 : Faire les assertions.**
    * Vérifiez que la méthode `publish()` a bien retourné `true`.
    * Vérifiez que la propriété `publishedAt` de votre objet `$article` n'est plus `null`.

#### Correction TP : Tester un service de publication d'articles {collapsible="true"}

##### Étape 1 et 2 : Entité et Service

Après migration, votre service devrait ressembler à ça :

```php
// src/Service/PublicationManager.php
namespace App\Service;

use App\Entity\Article;
use Doctrine\ORM\EntityManagerInterface;

class PublicationManager
{
    private EntityManagerInterface $entityManager;

    public function __construct(EntityManagerInterface $entityManager)
    {
        $this->entityManager = $entityManager;
    }

    public function publish(Article $article): bool
    {
        $article->setPublishedAt(new \DateTimeImmutable());

        $this->entityManager->flush();

        return true;
    }
}
```

##### Étape 3 et 4 : Le test unitaire

```php
// tests/Service/PublicationManagerTest.php
namespace App\Tests\Service;

use App\Entity\Article;
use App\Service\PublicationManager;
use Doctrine\ORM\EntityManagerInterface;
use PHPUnit\Framework\TestCase;

class PublicationManagerTest extends TestCase
{
    public function testPublish(): void
    {
        // ARRANGE
        // Création de l'article à tester
        $article = new Article();
        // On vérifie l'état initial : pas de date de publication
        $this->assertNull($article->getPublishedAt());

        // Création du mock pour l'EntityManager
        $entityManagerMock = $this->createMock(EntityManagerInterface::class);

        // Configuration du mock : on s'attend à ce que la méthode 'flush'
        // soit appelée exactement une fois.
        $entityManagerMock->expects($this->once())->method('flush');

        // Instanciation du service avec le mock
        $publicationManager = new PublicationManager($entityManagerMock);

        // ACT
        $result = $publicationManager->publish($article);

        // ASSERT
        // On vérifie que la méthode a retourné true
        $this->assertTrue($result);

        // On vérifie que la date de publication a bien été ajoutée à l'objet
        $this->assertNotNull($article->getPublishedAt());
        $this->assertInstanceOf(\DateTimeImmutable::class, $article->getPublishedAt());
    }
}
```

Ce test est un excellent exemple de test unitaire : il vérifie la logique interne de la méthode `publish` (
`setPublishedAt` est appelé) et son interaction avec ses dépendances (`flush` est appelé), le tout sans jamais toucher à
la base de données.

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Lequel de ces énoncés ne représente PAS un avantage des tests unitaires ?
   a) Ils garantissent que l'application est totalement exempte de bugs.
   b) Ils donnent confiance pour refactoriser le code.
   c) Ils servent de documentation technique pour les classes.
   d) Ils détectent rapidement les régressions après une modification du code.

2. Dans un test, à quoi sert un "mock" ?
   a) À simuler des données entrantes, comme des requêtes HTTP.
   b) À remplacer une dépendance d'une classe par un faux objet contrôlable pour l'isoler.
   c) À écrire des assertions plus complexes.
   d) À accélérer l'exécution de PHPUnit lui-même.

3. Quelle assertion PHPUnit utiliseriez-vous pour vérifier qu'une variable contient bien une instance de la classe
   `App\Entity\Article` ?
   a) `$this->assertEquals('App\Entity\Article', $variable);`
   b) `$this->assertTrue($variable instanceof \App\Entity\Article);`
   c) `$this->isInstanceOf(\App\Entity\Article::class, $variable);`
   d) `$this->assertInstanceOf(\App\Entity\Article::class, $variable);`

**Questions ouvertes**

4. Expliquez le principe "Arrange, Act, Assert" (AAA) avec vos propres mots.
5. Pourquoi est-il crucial de ne pas faire d'appels à la base de données ou à des API externes dans un test unitaire ?

</tab>
<tab title="Réponses">

1.  **a) Ils garantissent que l'application est totalement exempte de bugs.** C'est un mythe. Les tests ne prouvent que la présence de bugs (s'ils échouent), jamais leur absence totale. Ils ne peuvent pas tester des scénarios que vous n'avez pas imaginés.
2.  **b) À remplacer une dépendance d'une classe par un faux objet contrôlable pour l'isoler.** C'est la définition même d'un mock dans le contexte des tests unitaires.
3.  **d) `$this->assertInstanceOf(\App\Entity\Article::class, $variable);`** C'est l'assertion dédiée pour vérifier le type d'un objet.
4.  **Arrange** : C'est la phase de préparation où l'on met en place tout le nécessaire pour le test (création d'objets, de mocks). **Act** : C'est l'action unique que l'on teste, l'appel de la méthode cible. **Assert** : C'est la phase de vérification où l'on compare le résultat obtenu avec le résultat attendu.
5.  Il est crucial de ne pas faire d'appels externes pour garantir que les tests sont **rapides**, **fiables** et **isolés**. Les appels externes sont lents, peuvent échouer pour des raisons indépendantes du code (réseau, service tiers en panne), et empêchent de tester la logique de la classe de manière isolée.

</tab>
</tabs>

### Conclusion

Vous venez d'acquérir une des compétences les plus importantes d'un développeur professionnel : la capacité à tester
votre propre code. Vous savez désormais comment mettre en place un "laboratoire de dégustation" pour chaque ingrédient
de votre application. Vous savez écrire des tests simples, mais surtout, vous savez utiliser les mocks pour maîtriser
des situations complexes et isoler vos classes.

Cette discipline va vous faire gagner un temps précieux sur le long terme. Chaque test que vous écrivez est un garde-fou
qui veillera sur votre code pour les mois et années à venir.

Notre cuisine (le back-end Symfony) est maintenant bien organisée, performante, persistante et, surtout, de qualité
contrôlée. Il est grand temps d'ouvrir les portes de notre restaurant et de nous occuper de la salle et de l'expérience
client. Dans le prochain module, nous allons changer de monde et nous plonger dans les fondements de React pour
construire notre interface utilisateur !

### Projets pour s'entraîner

* **Niveau Débutant : Tester un validateur**
    * **Objectif** : Écrire des tests pour une classe de validation simple.
    * **Piste technique** : Créez un service `EmailValidator` avec une méthode `isValid(string $email): bool`. La
      méthode doit retourner `true` si l'email contient un `@` et `false` sinon (validation très basique). Écrivez
      plusieurs tests : un pour un email valide, un pour un email invalide, un pour une chaîne vide.

* **Niveau Intermédiaire : Tester une interaction de service**
    * **Objectif** : Tester un service qui utilise un autre service.
    * **Piste technique** : Créez un `RegistrationService` qui dépend de votre `EmailValidator`. Sa méthode
      `register(string $email)` doit appeler l'`EmailValidator`. Si l'email est valide, elle retourne `true`, sinon
      `false`. Dans votre test, mockez l'`EmailValidator`. Testez les deux cas : quand le mock retourne `true` et quand
      il retourne `false`.

* **Niveau Avancé : Tester la gestion d'exceptions**
    * **Objectif** : Tester qu'une méthode lève bien une exception dans un cas d'erreur.
    * **Piste technique** : Créez un `PaymentService` qui dépend d'un `ExternalGateway` (une interface que vous créez).
      Dans le test, mockez le `Gateway`. Configurez le mock pour que sa méthode `processPayment()` lève une
      `\Exception`. Dans votre service, la méthode `pay()` doit attraper cette exception et retourner `false`. Dans le
      test, vérifiez que le retour est bien `false`. Pour aller plus loin, cherchez la méthode `expectException()` de
      PHPUnit pour tester qu'une exception est bien levée quand elle n'est pas attrapée.