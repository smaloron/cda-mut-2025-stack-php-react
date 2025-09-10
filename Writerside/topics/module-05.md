# Module 5 : Redis : cache et sessions

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** le rôle de Redis en tant que système de cache en mémoire.
* **Configurer** votre application Symfony pour qu'elle communique avec un serveur Redis.
* **Mettre en cache** le résultat de requêtes coûteuses (comme des appels à la base de données) pour améliorer les
  performances.
* **Définir** une stratégie d'expiration et d'invalidation du cache.
* **Utiliser** Redis pour stocker les sessions utilisateurs (notion avancée).

### Introduction : La mise en place du chef

Retournons dans notre restaurant. Le plat du jour est un succès. Pour chaque commande, le chef doit hacher un oignon,
presser un ail et ciseler du persil. Il fait des dizaines d'allers-retours vers le garde-manger pour ces ingrédients de
base. C'est lent et répétitif.

Que fait un vrai chef pour s'organiser ? Il fait sa **"mise en place"**. Avant le service, il prépare tous ses
ingrédients courants dans de petits bols qu'il garde à portée de main sur son plan de travail. Quand une commande
arrive, il n'a plus qu'à piocher dedans. Le service est incroyablement plus rapide.

**Redis**, c'est exactement ça : la station de mise en place de votre application. C'est une base de données **en
mémoire**, ce qui la rend des milliers de fois plus rapide que PostgreSQL qui doit lire sur le disque dur. On va y
stocker les "plats" (les réponses JSON) déjà préparés pour les requêtes les plus fréquentes. Lorsqu'une de ces requêtes
arrivera, au lieu de tout recalculer et d'aller en base de données, Symfony servira directement le plat depuis le
comptoir Redis. Résultat : une application beaucoup plus réactive !

### L'essentiel : Mettre en cache notre liste d'articles

#### 1. Ajouter Redis à notre environnement Docker

Comme pour PostgreSQL, nous allons lancer Redis dans un conteneur Docker. C'est la manière la plus simple et la plus
propre de procéder.

Modifiez votre fichier `docker-compose.yml` pour y ajouter le service Redis :

```yaml
# docker-compose.yml
version: '3.8'

services:
  database:
    image: postgres:16-alpine
    # ... (la configuration de postgres ne change pas)
    environment:
    # ...
    ports:
      - "5432:5432"
    volumes:
      - db_data:/var/lib/postgresql/data

  # On ajoute notre service de cache
  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  db_data:
```

<procedure title="Lancer le service Redis">
    <step>
        Ouvrez votre terminal à la racine du projet. Si vos conteneurs tournent déjà, arrêtez-les avec <code>docker-compose down</code>.
    </step>
    <step>
        Relancez l'ensemble de vos services avec la nouvelle configuration :
        <code-block lang="bash">
        docker-compose up -d
        </code-block>
        Docker va démarrer PostgreSQL ET Redis. Votre "garde-manger" et votre "comptoir de service rapide" sont maintenant opérationnels.
    </step>
</procedure>

#### 2. Configurer Symfony pour utiliser Redis

Maintenant que le service Redis est disponible, nous devons dire à Symfony comment s'y connecter et comment l'utiliser.

1. **Installer les dépendances** : Nous avons besoin du composant `cache` de Symfony et d'une librairie PHP pour parler
   à Redis (nous utiliserons `predis`).
   ```bash
   composer require symfony/cache predis/predis
   ```

2. **Configurer le `.env.local`** : Ajoutez une variable d'environnement pour l'URL de connexion à Redis.
   ```dotenv
   # .env.local
   # ... autres variables

   ###> predis/predis ###
   REDIS_URL="redis://127.0.0.1:6379"
   ###< predis/predis ###
   ```
   Cette ligne dit à Symfony : "Le serveur Redis se trouve à l'adresse 127.0.0.1 (notre machine locale) sur le port
   6379".

3. **Configurer le pool de cache** : Nous devons dire à Symfony d'utiliser cette connexion Redis pour son système de
   cache. Symfony gère cela dans le fichier `config/packages/cache.yaml`.
   ```yaml
   # config/packages/cache.yaml
   framework:
       cache:
           # L'adaptateur de cache par défaut de notre application utilisera Redis
           app: cache.adapter.redis
           
           # Définition de la connexion à Redis
           pools:
               cache.app:
                   adapter: cache.adapter.redis
                   provider: '%env(REDIS_URL)%'
   ```

C'est tout ! Symfony est maintenant configuré pour utiliser Redis comme système de cache principal.

#### 3. Mettre en cache la liste des articles

Nous allons modifier notre `ArticleController` pour mettre en cache la liste des articles. Le principe est le suivant :

1. On demande au cache : "As-tu un élément avec la clé 'articles_list' ?"
2. **Si oui (Cache Hit)** : On le récupère et on le retourne directement. C'est ultra rapide.
3. **Si non (Cache Miss)** : On exécute la logique normale (appel à la base de données), on stocke le résultat dans le
   cache pour la prochaine fois, et on le retourne.

Le composant Cache de Symfony rend cela incroyablement simple grâce à la méthode `get()`.

```php
// src/Controller/Api/ArticleController.php
// ...
use Symfony\Contracts\Cache\CacheInterface;
use Symfony\Contracts\Cache\ItemInterface;

#[Route('/api')]
class ArticleController extends AbstractController
{
    #[Route('/articles', name: 'api_articles_list', methods: ['GET'])]
    public function list(
        ArticleRepository $articleRepository, 
        CacheInterface $cache // 1. On injecte le service de cache
    ): JsonResponse
    {
        // 2. On utilise la méthode get() du cache
        $articlesData = $cache->get('articles_list', function (ItemInterface $item) use ($articleRepository) {
            // Cette fonction ne sera exécutée que si 'articles_list' n'est pas dans le cache
            
            // 3. On définit une durée de vie pour cet élément de cache
            $item->expiresAfter(3600); // 1 heure

            // 4. C'est notre logique habituelle pour récupérer et formater les données
            $articles = $articleRepository->findAll();
            $data = [];
            foreach ($articles as $article) {
                $data[] = [
                    'id' => $article->getId(),
                    'title' => $article->getTitle(),
                    // ... autres champs
                    'category' => $article->getCategory()->getName(),
                ];
            }
            return $data; // Le résultat est automatiquement mis en cache
        });

        return $this->json($articlesData);
    }
    // ...
}
```

La première fois que vous appellerez `/api/articles`, la réponse prendra un certain temps (disons 200ms). Les fois
suivantes, pendant une heure, la réponse sera quasi instantanée (peut-être 5ms) car elle viendra directement de Redis !

```plantuml
@startuml
!theme vibrant

participant "Controller" as C
participant "Cache (Redis)" as Cache
database "Database (PGSQL)" as DB

-> C : Requête GET /api/articles
C -> Cache : get('articles_list', ...)
alt Cache Hit
    Cache --> C : Renvoie les données en cache
else Cache Miss
    C -> DB : findAll()
    DB --> C : Renvoie les articles
    C -> C : Formate les données
    C -> Cache : Stocke le résultat
    Cache --> C : Renvoie les données fraîchement calculées
end
C -> : Réponse JSON

@enduml
```

#### Exercice 1 : Mettre en cache la vue d'un article

**Énoncé** : En vous inspirant de la méthode `list()`, modifiez la méthode `show(int $id, ...)` de votre
`ArticleController` pour mettre en cache chaque article individuellement. La clé de cache doit être dynamique et inclure
l'ID de l'article (par exemple, `article_show_{id}`).

##### Correction exercice 1 {collapsible='true'}

```php
// src/Controller/Api/ArticleController.php

// ...

#[Route('/articles/{id}', name: 'api_article_show', methods: ['GET'])]
public function show(
    int $id, 
    ArticleRepository $articleRepository,
    CacheInterface $cache // Ne pas oublier d'injecter le service
): JsonResponse
{
    // La clé est dynamique pour chaque article
    $cacheKey = "article_show_" . $id;

    $articleData = $cache->get($cacheKey, function (ItemInterface $item) use ($id, $articleRepository) {
        $item->expiresAfter(3600);

        $article = $articleRepository->find($id);

        if (!$article) {
            // Important : on ne met pas en cache une erreur "Not Found" de cette manière.
            // On pourrait retourner une valeur spéciale ou lever une exception.
            // Pour l'instant, on retourne null et on le gère à l'extérieur.
            return null;
        }

        // Transformation de l'objet en tableau
        return [
            'id' => $article->getId(),
            'title' => $article->getTitle(),
            'slug' => $article->getSlug(),
            'content' => $article->getContent(),
            'createdAt' => $article->getCreatedAt()->format('Y-m-d H:i:s'),
            'category' => $article->getCategory()->getName(),
        ];
    });

    if ($articleData === null) {
        return $this->json(
            ['message' => "L'article avec l'id $id n'a pas été trouvé."],
            Response::HTTP_NOT_FOUND
        );
    }

    return $this->json($articleData);
}
```

### Pour aller plus loin : Invalidation du cache

Mettre des données en cache, c'est bien. Savoir quand les supprimer, c'est le plus difficile.

> "Il n'y a que deux choses difficiles en informatique : l'invalidation de cache et nommer les choses." — Phil Karlton

**Le problème** : Imaginez que vous créez un nouvel article. Votre liste d'articles en cache (`articles_list`) est
maintenant obsolète ! Elle ne contient pas le nouvel article. Elle restera incorrecte jusqu'à son expiration (dans une
heure).

**La solution** : L'invalidation. Quand un événement se produit (création, modification, suppression d'un article), nous
devons explicitement dire au cache de supprimer les clés qui ne sont plus valides.

```php
// Dans ArticleController.php

// ...
use Symfony\Contracts\Cache\CacheInterface; // CacheInterface standard
use Symfony\Contracts\Cache\TagAwareCacheInterface; // Interface pour le cache avec tags

#[Route('/api')]
class ArticleController
{
    // ...

    #[Route('/articles', name: 'api_article_create', methods: ['POST'])]
    public function create(
        // ... autres services
        TagAwareCacheInterface $cache // On utilise l'interface TagAware
    ): JsonResponse
    {
        // ... (Logique pour créer un nouvel article avec Doctrine)
        // $entityManager->persist($newArticle);
        // $entityManager->flush();

        // Une fois l'article créé, on invalide le cache de la liste
        $cache->invalidateTags(['articles_list_cache']);

        // ... (Retourner la réponse JSON 201 Created)
    }
}
```

Pour que cela fonctionne, il faut associer un "tag" (une étiquette) à notre élément de cache :

```php
// Dans la méthode list()

$articlesData = $cache->get('articles_list', function (ItemInterface $item) use ($articleRepository) {
    // ...
    $item->tag('articles_list_cache'); // On attache une étiquette
    // ...
    return $data;
});
```

Maintenant, à chaque fois qu'on crée un article, on demande au cache de supprimer tous les éléments qui portent
l'étiquette `articles_list_cache`. Au prochain appel à `list()`, le cache sera vide, les données seront re-calculées,
puis remises en cache.

### TP : Intégration complète du cache avec invalidation

**Énoncé :**

1. **Étape 1 : Préparation.**
   Assurez-vous que votre projet est correctement configuré pour Redis (docker-compose, .env, cache.yaml) et que
   `predis/predis` est installé.
2. **Étape 2 : Mettre en cache la liste des catégories.**
    * Créez un `Api/CategoryController` avec une méthode `list()`.
    * Ce endpoint `GET /api/categories` doit récupérer toutes les catégories depuis la base de données.
    * Mettez en cache le résultat de cette requête avec la clé `categories_list` et une durée de vie d'une heure.
3. **Étape 3 : Ajouter des tags au cache.**
    * Modifiez le cache de `ArticleController::list()` et `CategoryController::list()` pour utiliser un
      `TagAwareCacheInterface`.
    * Ajoutez le tag `articles_cache` à la liste des articles.
    * Ajoutez le tag `categories_cache` à la liste des catégories.
4. **Étape 4 : Implémenter l'invalidation.**
    * Dans `ArticleController`, créez (ou adaptez) une méthode `create()` qui répond à `POST /api/articles`.
    * Pour l'instant, cette méthode n'a pas besoin de créer un article en base. Son seul but sera d'invalider le cache.
    * Dans cette méthode, injectez `TagAwareCacheInterface` et appelez `invalidateTags(['articles_cache'])`.
    * Retournez une réponse JSON de succès.
    * **Testez** : Appelez `/api/articles` une première fois, puis une deuxième (devrait être rapide). Appelez
      `POST /api/articles` avec Postman/Insomnia. Rappelez `/api/articles` (devrait être lent à nouveau).

#### Correction TP : Intégration complète du cache avec invalidation {collapsible="true"}

##### Étape 2 : Mettre en cache la liste des catégories

1. Créer le contrôleur : `symfony console make:controller Api/CategoryController`
2. Adapter le code :

```php
// src/Controller/Api/CategoryController.php
namespace App\Controller\Api;

use App\Repository\CategoryRepository;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Contracts\Cache\CacheInterface;
use Symfony\Contracts\Cache\ItemInterface;

#[Route('/api/categories')]
class CategoryController extends AbstractController
{
    #[Route('', name: 'api_categories_list', methods: ['GET'])]
    public function list(CategoryRepository $categoryRepository, CacheInterface $cache): JsonResponse
    {
        $categoriesData = $cache->get('categories_list', function (ItemInterface $item) use ($categoryRepository) {
            $item->expiresAfter(3600);

            $categories = $categoryRepository->findAll();
            $data = [];
            foreach ($categories as $category) {
                $data[] = ['id' => $category->getId(), 'name' => $category->getName()];
            }
            return $data;
        });

        return $this->json($categoriesData);
    }
}
```

##### Étape 3 : Ajouter des tags

Il faut modifier les deux contrôleurs pour injecter `TagAwareCacheInterface` au lieu de `CacheInterface` et ajouter le
tag.

```php
// Dans CategoryController::list()
public function list(CategoryRepository $categoryRepository, TagAwareCacheInterface $cache): JsonResponse
{
    $categoriesData = $cache->get('categories_list', function (ItemInterface $item) use ($categoryRepository) {
        $item->expiresAfter(3600);
        $item->tag('categories_cache'); // Ajout du tag
        // ...
    });
    // ...
}
```

```php
// Dans ArticleController::list()
public function list(ArticleRepository $articleRepository, TagAwareCacheInterface $cache): JsonResponse
{
    $articlesData = $cache->get('articles_list', function (ItemInterface $item) use ($articleRepository) {
        $item->expiresAfter(3600);
        $item->tag('articles_cache'); // Ajout du tag
        // ...
    });
    // ...
}
```

##### Étape 4 : Implémenter l'invalidation

```php
// Dans src/Controller/Api/ArticleController.php

// ...
use Symfony\Contracts\Cache\TagAwareCacheInterface;

class ArticleController extends AbstractController
{
    // ... autres méthodes (list, show)

    #[Route('/articles', name: 'api_article_create_and_invalidate', methods: ['POST'])]
    public function create(TagAwareCacheInterface $cache): JsonResponse
    {
        // Ici, il y aurait la logique de création de l'article avec Doctrine
        // ...

        // On invalide le cache de la liste des articles
        $cache->invalidateTags(['articles_cache']);

        return $this->json(
            ['status' => 'Article created', 'cache_invalidated' => true],
            Response::HTTP_CREATED
        );
    }
}
```

Ce TP démontre le cycle de vie complet du cache : le mettre en place, l'étiqueter pour le gérer en groupe, et le
détruire quand les données sous-jacentes changent.

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la caractéristique principale de Redis qui le rend si rapide pour le cache ?
   a) Il utilise le langage SQL, qui est très optimisé.
   b) Il stocke les données en mémoire vive (RAM) plutôt que sur un disque dur.
   c) Il compresse automatiquement toutes les données.
   d) Il est écrit en PHP, ce qui s'intègre bien avec Symfony.

2. Dans Symfony, quelle est la meilleure façon de gérer une logique qui ne doit s'exécuter que si une donnée n'est pas
   en cache ?
   a) `if (!$cache->has('key')) { ... $cache->set('key', $value); }`
   b) `try { $cache->get('key'); } catch (Exception $e) { ... }`
   c) En utilisant la méthode `$cache->get('key', function(ItemInterface $item) { ... })`.
   d) En utilisant la méthode `$cache->compute('key')`.

3. Qu'est-ce que "l'invalidation de cache" ?
   a) Le processus de mise en cache d'une donnée pour la première fois.
   b) La suppression manuelle ou automatique d'un élément du cache car il est devenu obsolète.
   c) L'expiration automatique d'un élément de cache après un certain temps.
   d) La vérification qu'une clé de cache est bien formatée.

**Questions ouvertes**

4. Expliquez avec l'analogie du restaurant pourquoi on utiliserait à la fois PostgreSQL et Redis, et non pas seulement
   l'un des deux.
5. À quoi servent les "tags" dans le système de cache de Symfony ? Donnez un exemple concret.

</tab>
<tab title="Réponses">

1.  **b) Il stocke les données en mémoire vive (RAM) plutôt que sur un disque dur.** C'est ce qui lui confère sa vitesse exceptionnelle.
2.  **c) En utilisant la méthode `$cache->get('key', function(ItemInterface $item) { ... })`.** C'est le "cache-aside pattern", qui gère de manière atomique la vérification, le calcul et la sauvegarde.
3.  **b) La suppression manuelle ou automatique d'un élément du cache car il est devenu obsolète.** L'expiration est une forme d'invalidation, mais l'invalidation est un concept plus large qui inclut la suppression active.
4.  PostgreSQL est le grand **garde-manger** : il stocke toutes les données de manière fiable, permanente et structurée. Redis est la **station de mise en place** du chef : il stocke une petite quantité de données fréquemment utilisées pour un accès quasi instantané. On a besoin des deux : la fiabilité et la complétude du premier, et la vitesse fulgurante du second pour les tâches répétitives.
5.  Les tags servent à **regrouper des éléments de cache**. Par exemple, on peut mettre le tag `user_profile_7` sur toutes les données en cache liées à l'utilisateur 7 (son nom, ses commandes, ses préférences). Si cet utilisateur modifie son nom, au lieu de devoir deviner toutes les clés de cache à supprimer, on peut simplement dire au cache : "Invalide tout ce qui porte le tag `user_profile_7`".

</tab>
</tabs>

### Conclusion

Vous venez d'ajouter un turbocompresseur à votre application ! En intégrant Redis, vous avez fait un pas de géant en
termes de performance et de scalabilité. Vous comprenez maintenant que la vitesse d'une application ne dépend pas
seulement de la base de données, mais aussi d'une stratégie de cache intelligente. Vous savez comment mettre en place un
cache, comment l'utiliser simplement avec le composant de Symfony, et surtout, vous avez abordé le point le plus
crucial : comment l'invalider pour garantir la fraîcheur de vos données.

Notre restaurant est maintenant rapide, efficace et bien organisé. Mais comment être sûr que nos recettes sont toujours
parfaites ? Comment s'assurer qu'une modification dans la cuisine ne va pas accidentellement mettre du sel dans un
dessert ? Dans le prochain module, nous allons nous équiper d'une panoplie d'outils de dégustation et de contrôle
qualité : les tests automatisés avec PHPUnit.

### Projets pour s'entraîner

* **Niveau Débutant : Cache de la météo**
    * **Objectif** : Mettre en cache la réponse d'une API externe.
    * **Piste technique** : Créez un service qui appelle une API météo gratuite (ex: OpenWeatherMap). Dans un
      contrôleur, appelez ce service et mettez en cache la réponse pour 15 minutes. C'est un cas d'usage très courant
      pour ne pas surcharger les services externes.

* **Niveau Intermédiaire : Cache des statistiques**
    * **Objectif** : Mettre en cache un calcul potentiellement lourd.
    * **Piste technique** : Créez un endpoint `GET /api/stats`. Dans la méthode, faites des calculs (fictifs ou réels) :
      nombre total d'articles, nombre de catégories, article le plus récent... Mettez le résultat de ces calculs en
      cache avec un tag `stats_cache`. Créez d'autres endpoints qui invalident ce tag (ex: à la création d'un article).

* **Niveau Avancé : Cache fragmenté avec ESI**
    * **Objectif** : Découvrir une autre stratégie de cache plus orientée front-end.
    * **Piste technique** : (Cette approche est plus utile avec Twig, mais le concept est intéressant). Renseignez-vous
      sur le concept de cache HTTP avec les `Edge Side Includes` (ESI) dans Symfony. Essayez de créer une page (avec
      Twig cette fois) où une partie (ex: le corps de l'article) est mise en cache pour une longue durée, mais une autre
      partie (ex: un bloc "articles similaires") a une durée de vie plus courte. Cela vous introduira au cache HTTP
      Gateway.