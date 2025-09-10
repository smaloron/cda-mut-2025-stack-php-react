# Module 19 : API avancée : GraphQL ou API Platform

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** les limites de REST et les avantages d'architectures comme GraphQL ou API Platform.
* **Mettre en place** API Platform sur un projet Symfony pour exposer automatiquement des endpoints CRUD pour vos
  entités.
* **Personnaliser** la sérialisation des données avec les groupes de sérialisation pour contrôler précisément les champs
  exposés.
* **Comprendre** comment API Platform gère automatiquement le tri, le filtrage et la pagination.
* **Effectuer** des requêtes vers une API construite avec API Platform depuis le front-end.

### Introduction : Le restaurant à la carte vs. le menu fixe

Imaginez deux types de restaurants :

1. **Le Restaurant à Menu Fixe (API REST classique)** : Vous avez le choix entre le "Menu Viande" et le "Menu Poisson".
   Le Menu Viande comprend une entrée, un steak-frites et un dessert. Si vous ne voulez que le steak, c'est impossible.
   Si vous voulez le steak avec la salade du Menu Poisson, il faut commander les deux menus. C'est rigide. Vous souffrez
   de "over-fetching" (recevoir des plats que vous ne voulez pas) et de "under-fetching" (devoir commander plusieurs
   menus pour avoir tout ce que vous voulez).

2. **Le Restaurant "Composez votre assiette" (GraphQL / API Platform)** : Ici, on vous donne la liste de tous les
   ingrédients disponibles en cuisine : steak, frites, salade, tomate, poisson, riz... C'est **vous**, le client, qui
   décrivez l'assiette exacte que vous voulez. "Je voudrais un steak, avec des frites et quelques feuilles de salade."
   Vous recevez exactement ça, en une seule commande. C'est flexible, efficace et donne le pouvoir au client.

**API Platform** est un framework construit sur Symfony qui transforme votre API REST en un restaurant "Composez votre
assiette". Il lit vos entités Doctrine et génère automatiquement pour vous une API hyper-puissante, complète (CRUD),
documentée, avec des fonctionnalités avancées de filtrage, de tri, de pagination, et même une compatibilité GraphQL !
C'est un gain de productivité phénoménal.

### L'essentiel : Générer une API complète avec API Platform

API Platform est si puissant qu'il peut remplacer une grande partie du code que nous avons écrit manuellement dans nos
contrôleurs.

#### 1. Installation et configuration

<procedure title="Mise en place d'API Platform">
    <step>
        <b>Installer le bundle</b> :
        <code-block lang="bash">
        composer require api
        </code-block>
        La "recette" Symfony va configurer le bundle pour vous.
    </step>
    <step>
        <b>Exposer une entité</b> : Pour transformer une entité en ressource API, il suffit d'ajouter un seul attribut ! Modifions notre entité <code>Article</code>.
        
<code-block lang="php">
        // src/Entity/Article.php
        namespace App\Entity;

        use ApiPlatform\Metadata\ApiResource; // Important !
        use Doctrine\ORM\Mapping as ORM;
        
        #[ORM\Entity(repositoryClass: ArticleRepository::class)]
        #[ApiResource] // Et c'est tout !
        class Article
        {
            // ... toutes vos propriétés
        }
        
</code-block>
    
</step>
    <step>
        <b>Découvrir l'API</b> : Lancez votre serveur Symfony. Naviguez vers <code>/api</code> (ou l'URL racine de votre projet). API Platform a généré une magnifique interface de documentation interactive (Swagger UI / OpenAPI) pour vous. Vous pouvez y voir tous les "plats" (endpoints) disponibles pour votre ressource "Article" :
        <ul>
            <li><code>GET /api/articles</code> (lister la collection)</li>
            <li><code>POST /api/articles</code> (créer un nouvel article)</li>
            <li><code>GET /api/articles/{id}</code> (récupérer un article)</li>
            <li><code>PUT /api/articles/{id}</code> (remplacer un article)</li>
            <li><code>DELETE /api/articles/{id}</code> (supprimer un article)</li>
        </ul>
        Vous pouvez même tester ces endpoints directement depuis l'interface !
    </step>

</procedure>

En ajoutant une seule ligne, `#[ApiResource]`, nous avons créé une API CRUD complète, documentée et fonctionnelle,
remplaçant tout notre `ArticleController` !

#### 2. Contrôler les données exposées : Les groupes de sérialisation

Par défaut, API Platform expose toutes les propriétés de votre entité. C'est rarement ce que l'on veut. On veut par
exemple afficher le contenu d'un article uniquement sur la page de détail, pas dans la liste. Pour cela, on utilise les
**groupes de sérialisation**.

* **Analogie : Les niveaux de détail sur une carte**
  Une carte peut avoir plusieurs "couches" d'information. La couche "routes" montre les autoroutes. La couche "villes"
  montre les noms des villes. Vous pouvez choisir d'afficher l'une, l'autre, ou les deux. Les groupes de sérialisation
  sont ces couches d'information pour vos données.

```php
// src/Entity/Article.php
use Symfony\Component\Serializer\Annotation\Groups;

#[ORM\Entity(repositoryClass: ArticleRepository::class)]
// On définit les groupes à utiliser pour chaque opération
#[ApiResource(
    normalizationContext: ['groups' => ['article:read']], // Pour les GET
    denormalizationContext: ['groups' => ['article:write']] // Pour les POST, PUT
)]
class Article
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    #[Groups(['article:read'])] // L'ID est visible en lecture
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    #[Groups(['article:read', 'article:write'])] // Le titre est lisible ET inscriptible
    private ?string $title = null;

    #[ORM\Column(type: Types::TEXT, nullable: true)]
    #[Groups(['article:read', 'article:write'])] // Le contenu aussi
    private ?string $content = null;

    #[ORM\ManyToOne(inversedBy: 'articles')]
    #[ORM\JoinColumn(nullable: false)]
    #[Groups(['article:read'])] // On veut lire la catégorie associée
    private ?Category $category = null;
}
```

Maintenant, seuls les champs marqués avec `article:read` seront retournés par les requêtes `GET`. Seuls les champs
marqués `article:write` pourront être envoyés dans une requête `POST`.

#### 3. Le pouvoir des filtres et de la pagination

API Platform inclut des filtres pour permettre au client de rechercher, trier et paginer les résultats, sans écrire une
seule ligne de code côté serveur.

```php
// src/Entity/Article.php
use ApiPlatform\Metadata\ApiFilter;
use ApiPlatform\Doctrine\Orm\Filter\SearchFilter;
use ApiPlatform\Doctrine\Orm\Filter\OrderFilter;

#[ApiResource(...)]
// On ajoute un filtre de recherche sur les champs 'title' et 'content'
#[ApiFilter(SearchFilter::class, properties: ['title' => 'partial', 'content' => 'partial'])]
// On ajoute un filtre de tri
#[ApiFilter(OrderFilter::class, properties: ['createdAt' => 'DESC'])]
class Article { ... }
```

Maintenant, votre client peut faire des requêtes comme :

* `GET /api/articles?title=Symfony` : Cherche les articles dont le titre contient "Symfony".
* `GET /api/articles?order[createdAt]=asc` : Trie les articles par date de création croissante.
* `GET /api/articles?page=2` : Affiche la deuxième page de résultats (la pagination est activée par défaut !).

#### Exercice 1 : Exposer l'entité `Category`

**Énoncé** : Rendez votre entité `Category` disponible via API Platform.

1. Ajoutez l'attribut `#[ApiResource]` à la classe `Category`.
2. Utilisez les groupes de sérialisation pour que les propriétés `id` et `name` soient lisibles (`category:read`).
3. Dans l'entité `Article`, sur la propriété `$category`, assurez-vous que la catégorie est bien exposée dans le groupe
   `article:read`.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. **Fichier `src/Entity/Category.php`**
   ```php
   // src/Entity/Category.php
   namespace App\Entity;

   use ApiPlatform\Metadata\ApiResource;
   use Symfony\Component\Serializer\Annotation\Groups;
   // ...

   #[ORM\Entity(repositoryClass: CategoryRepository::class)]
   #[ApiResource(
       normalizationContext: ['groups' => ['category:read']]
   )]
   class Category
   {
       #[ORM\Id]
       #[ORM\GeneratedValue]
       #[ORM\Column]
       #[Groups(['category:read'])] // Groupe pour la lecture de la catégorie
       private ?int $id = null;

       #[ORM\Column(length: 255)]
       #[Groups(['category:read'])] // Groupe pour la lecture de la catégorie
       private ?string $name = null;
   
       // ... relation avec Article
   }
   ```

2. **Vérification dans `src/Entity/Article.php`**
   ```php
   // src/Entity/Article.php
   // ...
   class Article
   {
       // ...
       #[ORM\ManyToOne(inversedBy: 'articles')]
       #[ORM\JoinColumn(nullable: false)]
       #[Groups(['article:read'])] // Cette ligne est cruciale
       private ?Category $category = null;
       // ...
   }
   ```
   Désormais, une requête `GET /api/articles/1` devrait retourner un JSON contenant une clé `category` avec l'objet de
   la catégorie imbriqué.

</tab>
</tabs>

### Pour aller plus loin : GraphQL avec API Platform

L'un des super-pouvoirs d'API Platform est sa capacité à exposer votre API non seulement en REST, mais aussi en *
*GraphQL**, presque sans effort.

**GraphQL** est un langage de requête pour les API. Au lieu d'avoir plusieurs endpoints (un pour la liste, un pour le
détail...), GraphQL n'a qu'**un seul endpoint**. Le client envoie une "requête" qui décrit la structure des données
qu'il veut, et le serveur répond avec un JSON qui correspond exactement à cette structure.

1. **Installation** : `composer require api-platform/graphql`
2. **Configuration** : La recette s'occupe de tout.

C'est tout. Vraiment.

Maintenant, naviguez vers `/api/graphql` (parfois juste `/graphql`). Vous trouverez une interface **GraphiQL**, un IDE
dans votre navigateur pour écrire et tester des requêtes GraphQL.

**Exemple de requête GraphQL :**

```graphql
# Requête pour lister les articles et ne récupérer que leur titre
query {
  articles {
    edges {
      node {
        title
      }
    }
  }
}

# Requête pour un article spécifique, avec sa catégorie
query {
  article(id: "/api/articles/1") {
    id
    title
    category {
      name
    }
  }
}
```

Avec GraphQL, le front-end a un contrôle total sur les données qu'il reçoit, ce qui élimine complètement les problèmes
de over/under-fetching.

### TP : Construire une API pour le blog avec API Platform

**Énoncé :**

L'objectif est de remplacer notre API manuelle par une API générée par API Platform.

1. **Étape 1 : Installation et configuration.**
    * Sur votre projet Symfony, installez API Platform (`composer require api`).
    * Supprimez (ou commentez) les anciens contrôleurs API que nous avions créés (`Api/ArticleController`, etc.) pour
      éviter les conflits de routes.

2. **Étape 2 : Exposition des ressources.**
    * Ajoutez l'attribut `#[ApiResource]` à vos entités `Article`, `Category` et `User`.

3. **Étape 3 : Configurer les groupes de sérialisation.**
    * Créez un schéma de groupes cohérent. Par exemple :
        * Pour `Article` :
            * `article:list` pour la vue en liste (id, title, slug, category name).
            * `article:detail` pour la vue de détail (tous les champs de la liste + content + author info).
        * Pour `Category` : `category:read` (id, name).
        * Pour `User` : `user:read` (id, email).
    * Configurez les `normalizationContext` dans l'attribut `#[ApiResource]` de l'entité `Article` pour utiliser ces
      groupes : la collection (`GET /api/articles`) doit utiliser `article:list`, et l'item (`GET /api/articles/{id}`)
      doit utiliser `article:detail`.
    * Appliquez les annotations `#[Groups]` sur les propriétés de vos entités.

4. **Étape 4 : Tester avec le front-end.**
    * Adaptez les appels `fetch` dans votre application Next.js pour qu'ils correspondent aux nouvelles URLs et au
      nouveau format de données d'API Platform (qui inclut des métadonnées comme `@id`, `@type`...).
    * Testez la liste des articles et la page de détail.

#### Correction TP : Construire une API pour le blog {collapsible="true"}



##### Étape 3 : Configuration de l'entité Article

```php
// src/Entity/Article.php
use ApiPlatform\Metadata\Get;
use ApiPlatform\Metadata\GetCollection;

#[ORM\Entity(repositoryClass: ArticleRepository::class)]
#[ApiResource(
    operations: [
        // On définit explicitement les opérations pour la collection et l'item
        new GetCollection(normalizationContext: ['groups' => 'article:list']),
        new Get(normalizationContext: ['groups' => 'article:detail']),
        // On pourrait ajouter Post, Put, etc. avec leur propre 'denormalizationContext'
    ]
)]
class Article
{
    #[ORM\Id] // ...
    #[Groups(['article:list', 'article:detail'])]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    #[Groups(['article:list', 'article:detail'])]
    private ?string $title = null;

    #[ORM\Column(length: 255)]
    #[Groups(['article:list', 'article:detail'])]
    private ?string $slug = null;

    #[ORM\Column(type: Types::TEXT, nullable: true)]
    #[Groups(['article:detail'])] // Uniquement dans la vue de détail
    private ?string $content = null;

    #[ORM\ManyToOne]
    #[ORM\JoinColumn(nullable: false)]
    #[Groups(['article:list', 'article:detail'])]
    private ?Category $category = null;

    #[ORM\ManyToOne]
    #[Groups(['article:detail'])] // Uniquement dans la vue de détail
    private ?User $author = null;
}
```

**`Category.php` et `User.php` doivent aussi avoir leurs propriétés annotées avec les groupes
correspondants (`article:list`, `article:detail`).** Par exemple, dans `Category.php` :

```php
#[ORM\Column(length: 255)]
#[Groups(['article:list', 'article:detail'])] // La catégorie est lue dans les deux contextes
private ?string $name = null;
```

##### Étape 4 : Adaptation du front-end

La structure de données d'API Platform est au format [Hydra](https://www.hydra-cg.com/) par défaut. La liste des
articles sera dans une clé `hydra:member`.

```javascript
// Dans getServerSideProps pour la liste des articles
export async function getServerSideProps() {
    const response = await fetch('http://localhost:8000/api/articles');
    const data = await response.json();

    // Les articles sont dans la clé 'hydra:member'
    const articles = data['hydra:member'];

    return {props: {articles}};
}
```

L'adaptation consiste principalement à prendre en compte cette nouvelle structure de réponse.


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le principal avantage de GraphQL par rapport à REST ?
    - Il est plus rapide car il n'utilise pas le protocole HTTP.
    - Il permet au client de demander précisément les données dont il a besoin, évitant le over-fetching et le
      under-fetching.
    - Il n'a pas besoin de base de données.
    - Il est plus facile à mettre en cache.

2. Dans API Platform, quel est le moyen le plus simple d'exposer une entité Doctrine en tant que ressource API CRUD ?
    - Écrire un contrôleur et des routes pour chaque action (GET, POST, etc.).
    - Utiliser un `Voter` de sécurité.
    - Ajouter l'attribut `#[ApiResource]` sur la classe de l'entité.
    - Configurer un fichier `api.xml`.

3. À quoi servent les "groupes de sérialisation" dans API Platform ?
    - À regrouper les utilisateurs par permissions.
    - À définir des groupes de serveurs dans un cluster.
    - À contrôler précisément quels champs d'une entité sont exposés (lus) ou acceptés (écrits) dans différents
      contextes (liste, détail, etc.).
    - À créer des groupes de discussion dans un chat.

**Questions ouvertes**

4. Qu'est-ce que l'"auto-documentation" dans le contexte d'API Platform et pourquoi est-ce si utile ?
5. API Platform active la pagination par défaut. Comment un client ferait-il une requête pour obtenir la troisième page
   de résultats pour la ressource `articles` ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Il permet au client de demander précisément les données dont il a besoin, évitant le
   over-fetching et le under-fetching.
2. **Réponse correcte :** Ajouter l'attribut `#[ApiResource]` sur la classe de l'entité.
3. **Réponse correcte :** À contrôler précisément quels champs d'une entité sont exposés (lus) ou acceptés (écrits) dans
   différents contextes (liste, détail, etc.).

**Réponses aux questions ouvertes**

4. L'auto-documentation signifie qu'API Platform génère automatiquement une documentation interactive et standardisée (
   au format OpenAPI/Swagger) en se basant sur le code de vos entités (types de données, relations, etc.). C'est
   extrêmement utile car cela garantit que la documentation est **toujours à jour** avec l'API réelle. Cela sert de
   contrat clair entre le back-end et le front-end, et permet aux développeurs front-end de comprendre et de tester
   l'API sans avoir à lire le code PHP.

5. Le client ajouterait simplement le paramètre de requête `page` à l'URL. La requête serait donc :
   `GET /api/articles?page=3`.

</tab>
</tabs>

### Conclusion

Vous avez découvert une manière radicalement plus rapide et plus puissante de construire des API avec Symfony. En
utilisant API Platform, vous avez automatisé la création de la plupart des fonctionnalités CRUD répétitives, vous
permettant de vous concentrer sur la logique métier unique de votre application. Vous savez maintenant comment exposer
des ressources, contrôler finement les données échangées, et même fournir des fonctionnalités avancées comme le filtrage
et la pagination sans effort.

Votre "restaurant" a évolué. Vous n'offrez plus seulement un menu fixe, mais un buffet à volonté où les clients se
servent exactement ce dont ils ont besoin. Cette flexibilité est la clé des applications modernes et complexes.

Nous avons maintenant exploré la surface et la profondeur de notre stack. Dans les modules suivants, nous allons revenir
sur certains sujets pour les approfondir, en commençant par des techniques avancées de gestion de base de données avec
Doctrine, pour garantir que notre "garde-manger" est non seulement bien rempli, mais aussi optimisé et capable de gérer
des structures de données complexes.

### Projets pour s'entraîner

* **Niveau Débutant : Ajouter des filtres**
    * **Objectif** : Pratiquer l'utilisation des filtres d'API Platform.
    * **Piste technique** : Ajoutez un `#[ApiFilter(SearchFilter::class, properties: ['category.name' => 'exact'])]` à
      votre entité `Article`. Cela permettra de filtrer les articles par le nom exact de leur catégorie (ex:
      `/api/articles?category.name=Technologie`). Testez ce nouveau filtre depuis votre navigateur.

* **Niveau Intermédiaire : Créer une opération personnalisée**
    * **Objectif** : Apprendre à ajouter une logique métier spécifique à une ressource.
    * **Piste technique** : Parfois, on a besoin d'une action qui n'est pas un CRUD. Créez une "opération personnalisée"
      sur votre ressource `Article` pour la publier. L'URL pourrait être `POST /api/articles/{id}/publish`. Vous devrez
      créer une classe de "Processor" qui contiendra la logique (mettre la date de publication et sauvegarder).
      Renseignez-vous sur les "Custom Operations and Processors" dans la documentation d'API Platform.

* **Niveau Avancé : Consommer l'API GraphQL**
    * **Objectif** : Mettre en pratique l'utilisation de GraphQL côté client.
    * **Piste technique** : Installez une librairie client GraphQL dans votre projet Next.js, comme **Apollo Client**.
      Configurez le client pour qu'il pointe vers votre endpoint `/api/graphql`. Remplacez vos appels `fetch` par des
      requêtes GraphQL en utilisant les hooks fournis par Apollo (`useQuery`). Essayez de construire une requête qui
      récupère un article et tous ses commentaires en un seul appel.