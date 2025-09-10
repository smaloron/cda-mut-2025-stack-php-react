# Module 4 : Doctrine : ORM et PostgreSQL

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** ce qu'est un ORM et l'avantage d'utiliser Doctrine.
* **Connecter** votre application Symfony à une base de données PostgreSQL.
* **Créer** des classes PHP, appelées "Entités", pour représenter vos tables de base de données.
* **Générer** et **exécuter** des migrations pour construire et faire évoluer le schéma de votre base de données en
  toute sécurité.
* **Utiliser** les Repositories Doctrine pour lire des données depuis la base et les utiliser dans vos contrôleurs.

### Introduction : Le commis de cuisine bilingue

Jusqu'à présent, notre liste d'articles était dans un simple tableau PHP. C'est pratique pour tester, mais totalement
irréaliste. Si on redémarre le serveur, tout est perdu ! Nous avons besoin d'un vrai système de stockage, un "
garde-manger" fiable : une base de données. Nous avons choisi PostgreSQL.

Maintenant, un nouveau problème se pose : notre chef (le code PHP) ne parle pas la même langue que le gestionnaire du
stock (la base de données, qui parle SQL). On pourrait forcer notre chef à apprendre le SQL, mais ce n'est pas son
métier, c'est source d'erreurs et c'est fastidieux.

La solution ? Embaucher un commis de cuisine parfaitement bilingue ! C'est le rôle de **Doctrine**, notre **ORM (
Object-Relational Mapper)**.

* Vous donnez des ordres en PHP à Doctrine : "Donne-moi l'article qui a l'ID 5".
* Doctrine traduit votre demande en SQL optimisé : `SELECT * FROM article WHERE id = 5;`.
* Il va chercher les données dans le garde-manger (PostgreSQL).
* Puis il vous ramène non pas des données brutes, mais un objet `Article` propre et facile à manipuler en PHP.

Grâce à Doctrine, vous n'écrirez quasiment jamais de SQL. Vous manipulerez des objets PHP, et il s'occupera de la
traduction et de la persistance des données. C'est plus propre, plus sûr et beaucoup plus productif.

### L'essentiel : De l'objet à la ligne en base de données

#### 1. Prérequis : Lancer PostgreSQL avec Docker

Avant de connecter Symfony, il nous faut une base de données qui tourne ! C'est là que Docker entre en jeu. Nous
n'allons pas installer PostgreSQL sur notre machine, mais lancer un "conteneur" qui le contient.

À la racine de votre projet, créez un fichier `docker-compose.yml` avec le contenu suivant :

```yaml
# docker-compose.yml
version: '3.8'

services:
  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bloggy_db
      POSTGRES_USER: db_user
      POSTGRES_PASSWORD: db_password
    ports:
      - "5432:5432"
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

<procedure title="Lancer la base de données">
    <p>Ouvrez votre terminal à la racine du projet.</p>
    <step>
        Exécutez la commande :
        <code-block lang="bash">
        docker-compose up -d
        </code-block>
        L'option <code>-d</code> (detached) lance le conteneur en arrière-plan.
    </step>
    <step>
        Docker va télécharger l'image de PostgreSQL (la première fois) et démarrer le service. Votre base de données est maintenant accessible !
    </step>
</procedure>

#### 2. Connexion : Le fichier `.env.local`

Rappelez-vous, dans le module 2, nous avions préparé notre fichier `.env.local`. Les informations dans
`docker-compose.yml` (`POSTGRES_DB`, `POSTGRES_USER`...) doivent correspondre parfaitement à la variable
`DATABASE_URL` :

```dotenv
# .env.local

# postgresql://<user>:<password>@<host>:<port>/<dbname>
DATABASE_URL="postgresql://db_user:db_password@127.0.0.1:5432/bloggy_db?serverVersion=16&charset=utf8"
```

Grâce à ça, Symfony sait maintenant où trouver la base de données.

#### 3. Les Entités : Le plan de l'architecte

Une entité est une classe PHP qui représente une table dans votre base de données. Chaque propriété de la classe
correspondra à une colonne de la table.

Créons notre entité `Article` avec la console magique de Symfony.

<procedure title="Créer une entité">
    <step>
        Exécutez la commande :
        <code-block lang="bash">
        symfony console make:entity Article
        </code-block>
    </step>
    <step>
        Symfony va vous poser une série de questions pour définir les propriétés de votre entité. Ajoutez les champs suivants :
        <ul>
            <li><code>title</code> (type: string, length: 255, nullable: no)</li>
            <li><code>slug</code> (type: string, length: 255, nullable: no)</li>
            <li><code>content</code> (type: text, nullable: yes)</li>
            <li><code>createdAt</code> (type: datetime_immutable, nullable: no)</li>
        </ul>
        Quand il vous demande un autre champ, appuyez sur Entrée pour terminer.
    </step>
</procedure>

Symfony a créé deux fichiers :

* `src/Entity/Article.php` : La classe entité.
* `src/Repository/ArticleRepository.php` : Une classe pour retrouver les entités en base.

Ouvrons `src/Entity/Article.php` :

```php
// src/Entity/Article.php
namespace App\Entity;

use App\Repository\ArticleRepository;
use Doctrine\DBAL\Types\Types;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity(repositoryClass: ArticleRepository::class)]
class Article
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private ?string $title = null;

    #[ORM\Column(length: 255)]
    private ?string $slug = null;

    #[ORM\Column(type: Types::TEXT, nullable: true)]
    private ?string $content = null;

    #[ORM\Column]
    private ?\DateTimeImmutable $createdAt = null;

    // ... getters and setters générés automatiquement
}
```

Les attributs `#[ORM\...]` sont des métadonnées qui expliquent à Doctrine comment cette classe et ses propriétés doivent
être "mappées" à la base de données.

```plantuml
@startuml
!theme vibrant

class Article {
  -id: int
  -title: string
  -slug: string
  -content: string
  -createdAt: DateTimeImmutable
  +getId(): int
  +getTitle(): string
  +setTitle(string): self
  ' ... autres getters/setters
}

rectangle "Doctrine ORM" as ORM

database "Table `article`" as DBTable {
  column(id) [PK]
  column(title)
  column(slug)
  column(content)
  column(created_at)
}

Article <-. ORM : "est mappée à"
ORM .-> DBTable : "génère et lit depuis"

@enduml
```

#### 4. Les Migrations : Le permis de construire

Notre plan (l'entité) est prêt, mais le bâtiment (la table en base de données) n'existe pas encore. Une migration est un
fichier PHP contenant les instructions SQL pour mettre à jour la base de données afin qu'elle corresponde à nos entités.

<procedure title="Générer et exécuter une migration">
    <step>
        <b>Étape 1 : Générer la migration</b>
        <br/>
        Doctrine va comparer vos entités avec l'état actuel de la base de données et générer le "plan de construction".
        <code-block lang="bash">
        symfony console make:migration
        </code-block>
        Symfony va créer un nouveau fichier dans <code>migrations/</code>. Jetez un œil à ce fichier : il contient du code SQL `CREATE TABLE article...`.
    </step>
    <step>
        <b>Étape 2 : Exécuter la migration</b>
        <br/>
        Cette commande applique le plan à la base de données.
        <code-block lang="bash">
        symfony console doctrine:migrations:migrate
        </code-block>
        Symfony vous demandera confirmation. Tapez `yes`. Ça y est, votre table `article` est créée dans PostgreSQL !
    </step>
</procedure>

<tip>
Ce processus en deux étapes est extrêmement puissant. Vous pouvez envoyer le fichier de migration sur Git. Vos collègues n'auront qu'à exécuter la commande `migrate` pour avoir leur base de données parfaitement à jour. Fini le "envoie-moi un dump de ta base" !
</tip>

#### Exercice 1 : Créer une entité `Category`

**Énoncé** : En utilisant la console, créez une nouvelle entité `Category` avec une seule propriété : `name` (string,
255, non nullable). Ensuite, générez et exécutez la migration pour créer la table correspondante.

##### Correction exercice 1 {collapsible='true'}

1. **Créer l'entité** :
   ```bash
   symfony console make:entity Category
   ```
    * `name`, string, 255, not nullable.

2. **Générer la migration** :
   ```bash
   symfony console make:migration
   ```
   Vous devriez voir un message indiquant qu'une nouvelle migration a été générée pour créer la table `category`.

3. **Exécuter la migration** :
   ```bash
   symfony console doctrine:migrations:migrate
   ```
   Confirmez avec `yes`. Votre table `category` est maintenant créée.

### Pour aller plus loin : Relations entre entités

Un blog n'a pas seulement des articles, il a aussi des catégories. Et il y a une relation entre eux :

* Un article appartient à **une seule** catégorie (`ManyToOne`).
* Une catégorie peut avoir **plusieurs** articles (`OneToMany`).

Déclarons cette relation dans notre code.

<procedure title="Ajouter une relation ManyToOne">
    <p>Nous allons modifier l'entité <code>Article</code> pour la lier à <code>Category</code>.</p>
    <step>
        Relancez la commande <code>make:entity</code> sur l'entité existante :
        <code-block lang="bash">
        symfony console make:entity Article
        </code-block>
    </step>
    <step>
        Symfony détecte que l'entité existe et vous propose d'ajouter des champs.
        <ul>
            <li>Nom du champ : <code>category</code> (au singulier)</li>
            <li>Type : <code>relation</code></li>
            <li>Classe de l'entité liée : <code>Category</code></li>
            <li>Type de relation : <b><code>ManyToOne</code></b> (Beaucoup d'articles pour Une catégorie)</li>
            <li>Champ nullable ? : <code>no</code> (un article doit avoir une catégorie)</li>
            <li>Ajouter une propriété <code>$articles</code> dans <code>Category</code> ? : <code>yes</code> (cela crée automatiquement la relation inverse <code>OneToMany</code>)</li>
        </ul>
    </step>
    <step>
        Examinez les fichiers modifiés <code>Article.php</code> et <code>Category.php</code>. Doctrine a ajouté les propriétés et les attributs de relation.
    </step>
    <step>
        <b>Générez et exécutez la migration</b> pour appliquer ce changement (ajout de la colonne <code>category_id</code> et de la clé étrangère) à votre base de données.
        <code-block lang="bash">
        symfony console make:migration
        symfony console doctrine:migrations:migrate
        </code-block>
    </step>
</procedure>

### TP : Remplacer les données statiques par Doctrine

Notre objectif est de refactoriser `ArticleController` pour qu'il utilise la base de données au lieu de notre tableau
statique.

**Énoncé :**

1. **Étape 1 : Créer des données de test (Fixtures).**
   Un projet sans données est difficile à tester. Nous allons créer une commande pour peupler notre base.
    * Installez le bundle de fixtures : `composer require --dev doctrine/doctrine-fixtures-bundle`.
    * Créez une classe de fixtures : `symfony console make:fixtures AppFixtures`.
    * Dans `src/DataFixtures/AppFixtures.php`, écrivez le code pour créer 2-3 catégories et 5-6 articles liés à ces
      catégories.
    * Chargez les fixtures : `symfony console doctrine:fixtures:load`.

2. **Étape 2 : Refactoriser la méthode `list()`.**
    * Modifiez `Api/ArticleController::list()` pour qu'elle utilise `ArticleRepository`.
    * Injectez `ArticleRepository` dans la méthode.
    * Utilisez la méthode `$articleRepository->findAll()` pour récupérer tous les articles.
    * Retournez ces articles en JSON.

3. **Étape 3 : Refactoriser la méthode `show()`.**
    * Modifiez `Api/ArticleController::show()` pour utiliser `ArticleRepository`.
    * Utilisez la méthode `$articleRepository->find($id)` pour trouver un article par son ID.
    * Si l'article n'est pas trouvé, `find()` retourne `null`. Gérez ce cas en renvoyant une erreur 404.
    * Si l'article est trouvé, retournez-le en JSON.

<warning title="Problème de la sérialisation">
Vous allez rencontrer un problème en essayant de retourner directement les objets Doctrine en JSON. Ils contiennent des références circulaires (Article -> Category -> Articles...). Pour l'instant, nous allons manuellement construire un tableau avec les données dont nous avons besoin. Nous verrons des solutions plus élégantes plus tard avec les **groupes de sérialisation**.
</warning>

#### Correction TP : Remplacer les données statiques par Doctrine {collapsible="true"}

##### Étape 1 : Créer les fixtures

Après `composer require --dev doctrine/doctrine-fixtures-bundle` et `symfony console make:fixtures AppFixtures`, voici
le contenu du fichier de fixtures :

```php
// src/DataFixtures/AppFixtures.php
namespace App\DataFixtures;

use App\Entity\Article;
use App\Entity\Category;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class AppFixtures extends Fixture
{
    public function load(ObjectManager $manager): void
    {
        // Création des catégories
        $categoryTech = new Category();
        $categoryTech->setName('Technologie');
        $manager->persist($categoryTech);

        $categoryLifestyle = new Category();
        $categoryLifestyle->setName('Art de vivre');
        $manager->persist($categoryLifestyle);

        // Création de 5 articles
        for ($i = 1; $i <= 5; $i++) {
            $article = new Article();
            $article->setTitle("Titre de l'article n°$i");
            $article->setSlug("titre-de-l-article-n-$i");
            $article->setContent("Contenu de l'article n°$i...");
            $article->setCreatedAt(new \DateTimeImmutable());
            
            // On associe une catégorie sur deux
            $article->setCategory($i % 2 === 0 ? $categoryTech : $categoryLifestyle);
            
            $manager->persist($article);
        }

        $manager->flush(); // Exécute les requêtes SQL
    }
}
```

Puis, pour charger ces données :

```bash
# -n pour ne pas poser de question
symfony console doctrine:fixtures:load -n 
```

##### Étape 2 et 3 : Refactoriser le contrôleur

Voici le `ArticleController` mis à jour.

```php
// src/Controller/Api/ArticleController.php
namespace App\Controller\Api;

use App\Repository\ArticleRepository;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

#[Route('/api')]
class ArticleController extends AbstractController
{
    /**
     * Etape 2: Lister les articles depuis la BDD
     */
    #[Route('/articles', name: 'api_articles_list', methods: ['GET'])]
    public function list(ArticleRepository $articleRepository): JsonResponse
    {
        $articles = $articleRepository->findAll();
        
        // On doit transformer les objets en tableaux pour éviter les références circulaires
        $articlesData = [];
        foreach ($articles as $article) {
            $articlesData[] = [
                'id' => $article->getId(),
                'title' => $article->getTitle(),
                'slug' => $article->getSlug(),
                'createdAt' => $article->getCreatedAt()->format('Y-m-d H:i:s'),
                'category' => $article->getCategory()->getName(), // On récupère le nom de la catégorie
            ];
        }

        return $this->json($articlesData);
    }

    /**
     * Etape 3: Afficher un article depuis la BDD
     */
    #[Route('/articles/{id}', name: 'api_article_show', methods: ['GET'])]
    public function show(int $id, ArticleRepository $articleRepository): JsonResponse
    {
        $article = $articleRepository->find($id);

        if (!$article) {
            return $this->json(
                ['message' => "L'article avec l'id $id n'a pas été trouvé."],
                Response::HTTP_NOT_FOUND
            );
        }
        
        // Transformation de l'objet en tableau
        $articleData = [
            'id' => $article->getId(),
            'title' => $article->getTitle(),
            'slug' => $article->getSlug(),
            'content' => $article->getContent(),
            'createdAt' => $article->getCreatedAt()->format('Y-m-d H:i:s'),
            'category' => $article->getCategory()->getName(),
        ];

        return $this->json($articleData);
    }
    
    // ... La méthode create() peut être laissée telle quelle pour l'instant
}
```

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le rôle principal d'un ORM comme Doctrine ?
   - a) Optimiser les images du site web.
   - b) Traduire les objets PHP en requêtes SQL et vice-versa.
   - c) Gérer le cache de l'application.
   - d) Créer des fichiers de template HTML.

2. Quelle commande permet de comparer vos entités à la base de données et de générer un fichier de migration ?
   - a) `symfony console doctrine:migrations:migrate`
   - b) `symfony console make:entity`
   - c) `symfony console make:migration`
   - d) `symfony console doctrine:schema:update`

3. Dans une entité, quel attribut utilise-t-on pour marquer la propriété qui sert de clé primaire ?
   - a) `#[ORM\PrimaryKey]`
   - b) `#[ORM\GeneratedValue]`
   - c) `#[ORM\Id]`
   - d) `#[ORM\Column(primary: true)]`

**Questions ouvertes**

4. Expliquez en deux phrases la différence entre `make:migration` et `doctrine:migrations:migrate`. Pourquoi ces deux
   étapes sont-elles séparées ?
5. Qu'est-ce qu'une "Entité" dans le contexte de Doctrine ? Quel est son équivalent dans la base de données ?

</tab>
<tab title="Réponses">

1.  **b) Traduire les objets PHP en requêtes SQL et vice-versa.** C'est la définition même du mapping objet-relationnel.
2.  **c) `symfony console make:migration`**. C'est la commande qui génère le "plan" de modification.
3.  **c) `#[ORM\Id]`**. C'est l'attribut standard pour identifier la clé primaire de l'entité.
4.  `make:migration` **génère** le fichier de migration (le plan) en comparant le code et la base, mais ne modifie pas la base. `doctrine:migrations:migrate` **applique** ce plan à la base de données. Elles sont séparées pour permettre de vérifier le plan (le fichier de migration) avant de l'appliquer, et pour pouvoir le versionner avec Git, permettant à toute l'équipe de l'exécuter.
5.  Une Entité est une classe PHP qui représente une ligne de données. Elle contient des propriétés qui sont mappées à des colonnes. Son équivalent dans la base de données est une **table**. Une instance de l'entité (un objet) correspond à une **ligne** dans cette table.

</tab>
</tabs>

### Conclusion

Quel bond en avant ! Notre application est passée d'un simple jouet avec des données volatiles à une application robuste
avec une persistance des données professionnelle. Vous avez connecté la cuisine à un immense garde-manger bien organisé.

Vous savez désormais comment modéliser vos données avec des classes PHP (Entités), comment faire évoluer votre base de
données de manière propre et reproductible (Migrations) et comment interroger ces données depuis vos contrôleurs (
Repositories). C'est le cœur de toute application back-end.

Notre restaurant est de plus en plus populaire, et les clients commandent souvent les mêmes plats. À chaque fois, notre
chef fait un aller-retour au grand garde-manger, même pour prendre du sel. Ne pourrions-nous pas être plus efficaces ?
Dans le prochain module, nous allons installer un "comptoir de service rapide" avec Redis pour mettre en cache les
requêtes les plus fréquentes et servir nos clients encore plus vite !

### Projets pour s'entraîner

* **Niveau Débutant : Entité `Tag`**
    * **Objectif** : Ajouter un système de tags à notre blog.
    * **Piste technique** : Créez une entité `Tag` (`name`). Un article peut avoir plusieurs tags, et un tag peut être
      sur plusieurs articles. C'est une relation **ManyToMany**. Utilisez `symfony console make:entity Article` pour
      ajouter la relation. Doctrine créera automatiquement la table de liaison pour vous !

* **Niveau Intermédiaire : Gestion des Auteurs**
    * **Objectif** : Associer des auteurs aux articles.
    * **Piste technique** : Créez une entité `User` (`email`, `firstname`, `lastname`). Établissez une relation
      `ManyToOne` entre `Article` et `User` (un article a un auteur). Mettez à jour vos fixtures pour créer des auteurs
      et les lier aux articles. Adaptez la sérialisation manuelle dans le contrôleur pour inclure le nom de l'auteur.

* **Niveau Avancé : Système de Commentaires**
    * **Objectif** : Permettre d'ajouter des commentaires à un article.
    * **Piste technique** : Créez une entité `Comment` (`content`, `createdAt`, `authorName`). Liez-la avec une relation
      `ManyToOne` à l'entité `Article`. Créez un nouveau endpoint `GET /api/articles/{id}/comments` qui retourne tous
      les commentaires pour un article donné. Pour cela, vous devrez créer une méthode personnalisée dans
      `ArticleRepository` ou `CommentRepository` (par exemple, `findByArticleId($articleId)`).