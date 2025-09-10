# Module 20 : Doctrine avancée : migrations, perfs, héritage

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Gérer** des schémas de base de données complexes en utilisant des stratégies d'héritage de Doctrine.
* **Automatiser** des logiques métier en utilisant les événements du cycle de vie (Lifecycle Callbacks) des entités.
* **Écrire** des requêtes personnalisées et optimisées avec le Query Builder et le DQL.
* **Créer** des Repositories personnalisés pour centraliser votre logique de requête.
* **Améliorer** les performances de la base de données en comprenant et en utilisant les index.

### Introduction : La gestion d'un entrepôt sophistiqué

Imaginez que notre garde-manger de restaurant est devenu un immense entrepôt de grande distribution. Gérer cet entrepôt
demande des compétences plus avancées que de simplement ranger des boîtes sur une étagère.

* **La gestion des variantes (L'héritage)** : Vous vendez des T-shirts. Il y a des T-shirts à manches courtes et des
  T-shirts à manches longues. Ils partagent beaucoup de caractéristiques (prix, couleur, marque), mais ont aussi des
  différences (longueur de manche). Allez-vous créer deux types de fiches produits complètement séparées ? Ou une
  fiche "Vêtement" de base, avec des variantes "T-shirt manches courtes" et "T-shirt manches longues" ? Doctrine nous
  permet de modéliser ces relations d'**héritage**.

* **Les procédures automatiques (Les Lifecycle Callbacks)** : À chaque fois qu'une nouvelle palette de produits arrive,
  vous voulez automatiquement vérifier la date de péremption et mettre à jour l'inventaire. Au lieu de le faire
  manuellement à chaque fois, vous mettez en place une procédure automatique qui se déclenche à chaque "nouvelle
  arrivée". Les **Lifecycle Callbacks** de Doctrine font exactement ça : ils déclenchent votre code à des moments clés
  de la vie d'une entité (création, mise à jour...).

* **Les commandes spéciales (Le DQL et le Query Builder)** : Parfois, vous avez besoin d'une liste très spécifique : "
  Donne-moi tous les produits bio de la marque X qui sont en stock depuis plus de 3 mois". Une simple recherche ne
  suffit pas. Il faut rédiger une "commande spéciale". Le **DQL (Doctrine Query Language)** et le **Query Builder** sont
  les outils pour construire ces requêtes complexes, en parlant un langage objet plutôt que du SQL brut.

### L'essentiel : Maîtriser le cycle de vie et les requêtes

#### 1. Les événements du cycle de vie (Lifecycle Callbacks)

Doctrine nous permet d'exécuter des méthodes sur nos entités à des moments précis : juste avant qu'elles ne soient
persistées, mises à jour, supprimées, etc.

* **Analogie : Les notifications de votre téléphone**
  Vous pouvez configurer votre téléphone pour qu'il vibre *avant* qu'un appel n'arrive (`prePersist`), qu'il allume l'
  écran *après* avoir reçu un SMS (`postLoad`), etc. Ce sont des actions automatiques déclenchées par des événements.

Le cas d'usage le plus courant est la gestion des horodatages (`createdAt`, `updatedAt`).

```php
// src/Entity/Article.php
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\HasLifecycleCallbacks] // Etape 1: Activer les callbacks pour cette entité
class Article
{
    // ...
    #[ORM\Column]
    private ?\DateTimeImmutable $createdAt = null;

    #[ORM\Column]
    private ?\DateTimeInterface $updatedAt = null;

    // Etape 2: Créer une méthode qui se déclenchera avant la première insertion
    #[ORM\PrePersist]
    public function setCreatedAtValue(): void
    {
        $this->createdAt = new \DateTimeImmutable();
        $this->updatedAt = new \DateTimeImmutable(); // On initialise aussi updatedAt
    }

    // Etape 3: Créer une méthode qui se déclenchera avant chaque mise à jour
    #[ORM\PreUpdate]
    public function setUpdatedAtValue(): void
    {
        $this->updatedAt = new \DateTime();
    }
}
```

Maintenant, vous n'avez plus jamais besoin de vous soucier de définir ces dates manuellement dans votre code. Doctrine
le fera pour vous, de manière fiable et automatique, à chaque fois que vous sauvegarderez un article.

#### 2. Les Repositories personnalisés et le Query Builder

Par défaut, les repositories Doctrine ont des méthodes simples comme `find()`, `findAll()`, `findBy()`. Mais dès que
vous avez besoin d'une requête plus complexe, il faut créer votre propre méthode.

* **Le Query Builder** est un outil qui vous permet de construire une requête DQL pas à pas, de manière fluide et
  sécurisée (il gère la protection contre les injections SQL).

Créons une méthode dans `ArticleRepository` pour trouver tous les articles publiés récemment.

1. D'abord, on indique à notre entité `Article` qu'elle utilise un repository personnalisé :
   `#[ORM\Entity(repositoryClass: ArticleRepository::class)]` (c'est déjà fait par `make:entity`).

2. Ensuite, on ajoute notre méthode dans `src/Repository/ArticleRepository.php` :

```php
// src/Repository/ArticleRepository.php
namespace App\Repository;

use App\Entity\Article;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

class ArticleRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, Article::class);
    }

    /**
     * Trouve les articles publiés dans les X derniers jours.
     * @return Article[]
     */
    public function findRecentlyPublished(int $days = 7): array
    {
        $dateLimit = new \DateTime("-{$days} days");

        // On commence à construire la requête
        return $this->createQueryBuilder('a') // 'a' est un alias pour l'entité Article
            ->andWhere('a.publishedAt IS NOT NULL')
            ->andWhere('a.publishedAt > :date_limit')
            ->setParameter('date_limit', $dateLimit)
            ->orderBy('a.publishedAt', 'DESC')
            ->getQuery() // On transforme la construction en un objet Requête
            ->getResult() // On exécute la requête et on récupère les résultats
        ;
    }
}
```

Maintenant, dans n'importe quel service ou contrôleur, vous pouvez injecter `ArticleRepository` et appeler
`$articleRepository->findRecentlyPublished(30)` pour avoir les articles du dernier mois. Votre logique de requête est
centralisée, réutilisable et facile à lire.

#### Exercice 1 : Trouver des articles par catégorie

**Énoncé** : Créez une méthode `findByCategorySlug(string $slug)` dans votre `ArticleRepository`. Elle doit retourner
tous les articles appartenant à une catégorie dont le slug est donné en paramètre.
**Indice** : Vous devrez utiliser une jointure (`->join()` ou `->innerJoin()`).

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

```php
// src/Repository/ArticleRepository.php
// ...

class ArticleRepository extends ServiceEntityRepository
{
    // ...

    /**
     * @return Article[]
     */
    public function findByCategorySlug(string $slug): array
    {
        return $this->createQueryBuilder('a')
            // On fait une jointure avec la relation 'category' de l'article,
            // et on lui donne l'alias 'c'.
            ->innerJoin('a.category', 'c')
            // On ajoute une condition sur le champ 'slug' de la catégorie
            ->andWhere('c.slug = :slug')
            ->setParameter('slug', $slug)
            ->orderBy('a.createdAt', 'DESC')
            ->getQuery()
            ->getResult()
        ;
    }
}
```

</tab>
</tabs>

### Pour aller plus loin : Stratégies d'héritage

Quand des entités partagent des propriétés communes, l'héritage est une solution élégante.

**Exemple** : Dans notre blog, nous avons des `Articles` et peut-être des `News`. Les deux ont un `title`, un `slug`, un
`author`, `createdAt`.

Doctrine propose plusieurs stratégies pour mapper cet héritage à la base de données :

1. **Mapped Superclass** : La plus simple. Vous créez une classe de base (ex: `AbstractPost`) avec les champs communs,
   mais **elle n'est pas une entité elle-même**. `Article` et `News` héritent de cette classe. En base de données, vous
   aurez deux tables (`article` et `news`), et les colonnes communes seront dupliquées dans chaque table. C'est simple
   et performant.

2. **Single Table Inheritance (STI)** : La plus performante. Toutes les entités (`Article`, `News`) sont stockées dans *
   *une seule et même table** (`post`). Une colonne spéciale, le "discriminateur" (ex: `type`), indique si la ligne est
   un article ou une news. C'est très rapide en lecture, mais peut devenir une table énorme avec beaucoup de colonnes
   `NULL`.

3. **Class Table Inheritance (CTI)** : La plus "propre" au niveau de la base de données. Il y a une table de base `post`
   avec les champs communs, et des tables `article` et `news` qui ne contiennent que leurs champs spécifiques et une clé
   étrangère vers `post`. C'est normalisé, mais les requêtes nécessitent des jointures complexes, ce qui peut être lent.

**Exemple avec Mapped Superclass**

```php
// src/Entity/AbstractPost.php
#[ORM\MappedSuperclass] // Ce n'est pas une table
abstract class AbstractPost
{
    #[ORM\Id] // ...
    protected ?int $id = null;
    
    #[ORM\Column]
    protected ?string $title = null;
    // ... autres champs communs
}

// src/Entity/Article.php
#[ORM\Entity]
class Article extends AbstractPost
{
    // L'ID et le title sont hérités
    #[ORM\Column(type: 'text')]
    private ?string $content = null; // Champ spécifique à Article
}
```

### TP : Optimiser et refactoriser la logique de données

**Énoncé :**

L'objectif est de nettoyer notre code en utilisant les concepts avancés de Doctrine.

1. **Étape 1 : Mettre en place un Trait pour l'horodatage.**
    * Les `LifecycleCallbacks` pour `createdAt` et `updatedAt` sont utiles pour beaucoup d'entités. Pour éviter de
      dupliquer ce code, créez un **Trait** PHP (`TimestampableTrait`) qui contient les propriétés `$createdAt` et
      `$updatedAt` ainsi que les méthodes `setCreatedAtValue()` et `setUpdatedAtValue()`.
    * Utilisez ce trait dans vos entités `Article` et `Comment`. N'oubliez pas l'attribut `#[ORM\HasLifecycleCallbacks]`
      sur les entités qui l'utilisent.

2. **Étape 2 : Créer un Repository personnalisé pour les commentaires.**
    * Créez une méthode `findRecentForArticle(Article $article, int $limit = 5)` dans `CommentRepository`.
    * Cette méthode doit utiliser le Query Builder pour récupérer les 5 derniers commentaires d'un article donné.

3. **Étape 3 : Ajouter un index pour la performance.**
    * La recherche par slug de catégorie (`findByCategorySlug`) est une requête que nous allons faire souvent. Pour
      l'accélérer, nous devons ajouter un **index** sur la colonne `slug` de la table `category`.
    * Dans l'entité `Category`, ajoutez un attribut `#[ORM\Index]` au niveau de la classe pour déclarer cet index.
    * Générez et exécutez une nouvelle migration. Vous verrez que Doctrine crée une commande SQL `CREATE INDEX ...`.

#### Correction TP : Optimiser et refactoriser {collapsible="true"}



##### Étape 1 : Le Trait Timestampable

```php
// src/Entity/Trait/TimestampableTrait.php
namespace App\Entity\Trait;

use Doctrine\ORM\Mapping as ORM;

trait TimestampableTrait
{
    #[ORM\Column]
    private ?\DateTimeImmutable $createdAt = null;

    #[ORM\Column]
    private ?\DateTimeInterface $updatedAt = null;

    #[ORM\PrePersist]
    public function setCreatedAtValue(): void
    {
        $this->createdAt = new \DateTimeImmutable();
        $this->updatedAt = new \DateTimeImmutable();
    }

    #[ORM\PreUpdate]
    public function setUpdatedAtValue(): void
    {
        $this->updatedAt = new \DateTime();
    }
    // Ajoutez les getters si besoin
}
```

**Utilisation dans `Article.php`**

```php
// src/Entity/Article.php
use App\Entity\Trait\TimestampableTrait;

#[ORM\Entity(...)]
#[ORM\HasLifecycleCallbacks]
class Article
{
    use TimestampableTrait;
    // ... le reste de l'entité (sans createdAt/updatedAt et les méthodes associées)
}
```

##### Étape 2 : CommentRepository

```php
// src/Repository/CommentRepository.php
// ...
class CommentRepository extends ServiceEntityRepository
{
    // ...
    /**
     * @return Comment[]
     */
    public function findRecentForArticle(Article $article, int $limit = 5): array
    {
        return $this->createQueryBuilder('c')
            ->andWhere('c.article = :article')
            ->setParameter('article', $article)
            ->orderBy('c.createdAt', 'DESC')
            ->setMaxResults($limit)
            ->getQuery()
            ->getResult();
    }
}
```

##### Étape 3 : Ajouter un index

```php
// src/Entity/Category.php
#[ORM\Entity(...)]
// On déclare un index nommé 'IDX_CATEGORY_SLUG' sur la colonne 'slug'
#[ORM\Index(columns: ['slug'], name: 'IDX_CATEGORY_SLUG')] 
class Category
{
    // ...
    #[ORM\Column(length: 255, unique: true)] // Un slug devrait être unique
    private ?string $slug = null;
    // ...
}
```

Après avoir lancé `make:migration` et `doctrine:migrations:migrate`, la base de données sera optimisée pour les
recherches rapides sur les slugs de catégories.


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle annotation faut-il ajouter sur une méthode d'entité pour qu'elle soit exécutée automatiquement juste avant une
   mise à jour (`UPDATE`) ?
    - `#[ORM\PreUpdate]`
    - `#[ORM\PostUpdate]`
    - `#[ORM\BeforeUpdate]`
    - `#[ORM\OnUpdate]`

2. Le DQL (Doctrine Query Language) est un langage de requête qui opère sur...
    - Des tables et des colonnes SQL.
    - Des objets entité et leurs propriétés.
    - Des fichiers XML.
    - Des documents JSON.

3. Quelle stratégie d'héritage Doctrine stocke toutes les classes enfants dans une seule et même table de base de
   données ?
    - Mapped Superclass
    - Class Table Inheritance (CTI)
    - Single Table Inheritance (STI)
    - Multi Table Inheritance (MTI)

**Questions ouvertes**

4. Quel est l'avantage principal de créer une méthode de requête personnalisée dans un `Repository` plutôt que de
   construire la requête directement dans un contrôleur ?
5. Qu'est-ce qu'un "index" de base de données et pourquoi est-il important pour la performance ? Donnez une analogie.

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** `#[ORM\PreUpdate]`
2. **Réponse correcte :** Des objets entité et leurs propriétés.
3. **Réponse correcte :** Single Table Inheritance (STI)

**Réponses aux questions ouvertes**

4. L'avantage principal est la **centralisation et la réutilisabilité** du code (principe DRY - Don't Repeat Yourself).
   En plaçant la logique de requête dans le Repository, elle peut être réutilisée par plusieurs contrôleurs ou services.
   Cela rend le code plus propre, plus facile à maintenir (si la requête doit changer, on ne la modifie qu'à un seul
   endroit) et plus facile à tester. Les contrôleurs restent "maigres" et se concentrent sur la gestion du flux HTTP.

5. Un index de base de données est une structure de données spéciale qui permet de retrouver très rapidement des lignes
   dans une table en fonction des valeurs d'une ou plusieurs colonnes. **Analogie :** C'est comme l'**index à la fin
   d'un livre**. Pour trouver toutes les pages qui parlent de "Symfony", au lieu de lire tout le livre page par page (
   un "full table scan"), vous allez à l'index, vous trouvez le mot "Symfony", et il vous donne immédiatement la liste
   de toutes les pages concernées. C'est beaucoup plus rapide. Il est crucial d'ajouter des index sur les colonnes
   fréquemment utilisées dans les clauses `WHERE`, les jointures ou les `ORDER BY`.

</tab>
</tabs>

### Conclusion

Vous avez plongé dans les rouages de Doctrine et êtes passé du statut d'utilisateur à celui d'architecte de données.
Vous ne vous contentez plus d'entités simples, vous savez comment modéliser des relations complexes avec l'héritage,
comment automatiser la logique avec les événements, et surtout, comment écrire des requêtes performantes et bien
organisées. La gestion de votre "entrepôt" est maintenant plus robuste, plus intelligente et plus rapide.

Maintenant que nos fondations back-end sont d'une solidité à toute épreuve, il est temps de se demander : sont-elles
aussi rapides qu'elles pourraient l'être ? Comment trouver les goulots d'étranglement cachés ? Dans le prochain module,
nous allons mettre notre application sur un banc d'essai et utiliser des outils de "profiling" pour analyser et
optimiser ses performances au niveau microscopique.

### Projets pour s'entraîner

* **Niveau Débutant : Requête avec un `COUNT`**
    * **Objectif** : S'entraîner avec le Query Builder et les fonctions d'agrégation.
    * **Piste technique** : Créez une méthode `countByCategory(Category $category)` dans `ArticleRepository` qui ne
      retourne pas les articles, mais simplement le **nombre** d'articles dans une catégorie donnée. Vous devrez
      utiliser `->select('COUNT(a.id)')` et `->getSingleScalarResult()`.

* **Niveau Intermédiaire : Mettre en place la stratégie STI**
    * **Objectif** : Pratiquer l'héritage de Doctrine.
    * **Piste technique** : Créez une entité `MediaObject` (qui sera la classe parente) et deux entités enfants,
      `ImageObject` et `VideoObject`, qui en héritent. `ImageObject` aura une propriété `filePath`, tandis que
      `VideoObject` aura une propriété `youtubeUrl`. Configurez l'héritage en mode "Single Table Inheritance". Créez un
      `MediaObjectRepository` avec une méthode pour trouver toutes les images ou toutes les vidéos.

* **Niveau Avancé : Utiliser les `Event Subscribers`**
    * **Objectif** : Découvrir une manière plus puissante de gérer les événements.
    * **Piste technique** : Les Lifecycle Callbacks sont simples mais limités (on ne peut pas injecter de services).
      Renseignez-vous sur les `Doctrine Event Subscribers`. Créez un `SluggerSubscriber` qui écoute les événements
      `prePersist` et `preUpdate`. S'il voit qu'une entité est une instance de `Article` et que son slug est vide ou a
      changé, il utilise un service `Slugger` injecté pour générer et définir le slug automatiquement. C'est une
      approche beaucoup plus découplée et puissante.