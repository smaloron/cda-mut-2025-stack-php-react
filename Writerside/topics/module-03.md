# Module 3 : Symfony : routes et contrôleurs

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Créer** un contrôleur pour regrouper des logiques métier similaires.
* **Définir** des routes à l'aide des attributs PHP pour lier une URL à une méthode de contrôleur.
* **Manipuler** l'objet `Request` pour accéder aux informations de la requête entrante (paramètres d'URL).
* **Construire et retourner** des réponses au format JSON, le langage de notre future API.
* **Tester** vos nouvelles routes (endpoints) avec un client API comme Postman ou Insomnia.

### Introduction : Le GPS de votre application

Imaginez que vous êtes dans une grande ville et que vous voulez vous rendre à une adresse précise, disons le "Musée du
Louvre". Comment faites-vous ? Vous entrez l'adresse dans votre GPS. Le GPS calcule alors l'itinéraire le plus efficace
pour vous mener de votre position actuelle à votre destination. L'adresse est l'information clé qui déclenche tout le
processus.

Dans Symfony, le système de **routage** est le GPS de votre application.

* L'**URL** que l'utilisateur tape dans son navigateur (ex: `/articles/12`) est l'**adresse de destination**.
* Le **système de routage** est le **GPS** qui lit cette adresse.
* Le **contrôleur** est la **destination finale**, le lieu où l'action se passe (le musée où vous pouvez voir les
  œuvres).

Le contrôleur est la première brique de code que vous allez écrire. Il reçoit la "commande" (la requête) et décide de la
suite des opérations. Maîtriser ce duo route/contrôleur est la compétence fondamentale pour construire n'importe quelle
fonctionnalité dans Symfony.

### L'essentiel : De l'URL à la réponse JSON

#### 1. Le contrôleur : Le chef de poste en cuisine

Un contrôleur n'est, au final, qu'une simple classe PHP. Son rôle est de recevoir une requête et de retourner une
réponse. C'est l'orchestrateur.

* **Analogie** : Dans notre cuisine, c'est le chef de poste. Le poste "entrées froides" ne gère pas les grillades. De
  même, un `ArticleController` gérera tout ce qui touche aux articles, tandis qu'un `UserController` gérera les
  utilisateurs.

Créons notre premier contrôleur. Symfony fournit un outil en ligne de commande, `symfony console` (ou
`php bin/console`), qui est une véritable boîte à outils pour nous aider à générer du code.

<procedure title="Créer un nouveau contrôleur">
    <p>Ouvrez votre terminal à la racine de votre projet <code>bloggy</code>.</p>
    <step>
        Exécutez la commande suivante pour créer un contrôleur :
        <code-block lang="bash">
        symfony console make:controller Api/ArticleController
        </code-block>
        <ul>
            <li><code>make:controller</code> est la recette que nous demandons à la console.</li>
            <li><code>Api/ArticleController</code> est le nom que nous donnons à notre classe. Le préfixe `Api/` est une bonne pratique pour organiser nos contrôleurs d'API dans un sous-dossier.</li>
        </ul>
    </step>
    <step>
        Symfony a créé deux fichiers pour vous :
        <ul>
            <li><code>src/Controller/Api/ArticleController.php</code> : La classe de votre contrôleur.</li>
            <li><code>templates/api/article/index.html.twig</code> : Un template de vue associé. Nous n'en aurons pas besoin pour notre API, vous pouvez le supprimer.</li>
        </ul>
    </step>
</procedure>

Ouvrons le fichier `src/Controller/Api/ArticleController.php` :

```php
// src/Controller/Api/ArticleController.php
namespace App\Controller\Api;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class ArticleController extends AbstractController
{
    #[Route('/api/article', name: 'app_api_article')]
    public function index(): Response
    {
        return $this->render('api/article/index.html.twig', [
            'controller_name' => 'ArticleController',
        ]);
    }
}
```

Analysons ce code :

* `class ArticleController extends AbstractController` : Notre classe hérite de `AbstractController`, une classe de base
  de Symfony qui nous donne accès à des raccourcis utiles (comme `$this->render()`).
* La méthode `index()` est une **action**. C'est une méthode publique d'un contrôleur destinée à être appelée suite à
  une requête.
* `#[Route('/api/article', name: 'app_api_article')]` : C'est un **attribut PHP**. C'est la magie qui lie l'URL
  `/api/article` à cette méthode `index()`. C'est notre GPS !

#### 2. La réponse JSON : Le langage de notre API

Actuellement, notre contrôleur renvoie une réponse HTML. Mais notre front-end React n'a pas besoin de HTML, il a besoin
de **données brutes** pour les afficher lui-même. Le format standard pour échanger des données sur le web est le *
*JSON (JavaScript Object Notation)**.

Modifions notre méthode `index()` pour qu'elle renvoie du JSON. Pour cela, nous utiliserons la classe `JsonResponse` de
Symfony.

```php
// src/Controller/Api/ArticleController.php

// ... autres use
use Symfony\Component\HttpFoundation\JsonResponse;

class ArticleController extends AbstractController
{
    #[Route('/api/articles', name: 'api_articles_list')]
    public function list(): JsonResponse
    {
        // Pour l'instant, nous renvoyons des données "en dur".
        $articles = [
            [
                'id' => 1,
                'title' => 'Mon premier article',
                'slug' => 'mon-premier-article',
            ],
            [
                'id' => 2,
                'title' => 'Les bienfaits du télétravail',
                'slug' => 'les-bienfaits-du-teletravail',
            ],
        ];

        // new JsonResponse() prend un tableau PHP et le transforme en JSON.
        // Le code 200 (Response::HTTP_OK) est le code standard pour "tout s'est bien passé".
        return new JsonResponse($articles);
    }
}
```

<tip>
J'ai renommé la méthode `index` en `list` et modifié la route en `/api/articles` (au pluriel). C'est une convention REST : une URL représentant une collection de ressources doit être au pluriel.
</tip>

Maintenant, si vous lancez votre serveur (`symfony server:start`) et que vous allez sur
`http://127.0.0.1:8000/api/articles`, vous ne verrez plus une page HTML mais un texte brut au format JSON ! C'est
exactement ce que notre application React voudra consommer.

#### 3. Paramètres de route : Les adresses dynamiques

Notre GPS est super, mais pour l'instant il ne connaît qu'une seule adresse. Comment faire pour afficher un article
spécifique, par exemple celui avec l'ID `1` ? Nous avons besoin d'une URL dynamique comme `/api/articles/1`.

Pour cela, on utilise des **paramètres de route**, définis avec des accolades `{}`.

```php
// src/Controller/Api/ArticleController.php

// ...

class ArticleController extends AbstractController
{
    // ... (la méthode list() est toujours là)

    #[Route('/api/articles/{id}', name: 'api_article_show')]
    public function show(int $id): JsonResponse
    {
        // Nous simulons la recherche d'un article par son ID.
        $article = [
            'id' => $id, // On utilise l'ID passé dans l'URL
            'title' => 'Titre de l\'article ' . $id,
            'content' => 'Ceci est le contenu détaillé de l\'article.',
        ];

        return new JsonResponse($article);
    }
}
```

Le mécanisme est brillant de simplicité :

1. On définit un "placeholder" dans l'URL : `/{id}`.
2. On ajoute un argument à la méthode du contrôleur qui a **exactement le même nom** : `public function show(int $id)`.
3. Symfony fait le lien automatiquement ! Il extrait la valeur de l'URL et la passe à votre méthode. Le `int` devant
   `$id` permet même de s'assurer que l'ID est bien un entier.

Maintenant, si vous visitez `http://127.0.0.1:8000/api/articles/42`, vous obtiendrez le JSON de l'article avec l'ID 42.

#### Exercice 1 : Votre premier endpoint

**Énoncé** : Créez un nouveau contrôleur `Api/UserController`. Dans ce contrôleur, créez une méthode `getProfile` qui
répond à l'URL `/api/me`. Cette méthode doit retourner un objet JSON statique représentant votre profil, avec les clés
`firstName`, `lastName` et `email`.

##### Correction exercice 1 {collapsible='true'}

1. **Créer le contrôleur** :
   ```bash
   symfony console make:controller Api/UserController
   ```

2. **Modifier le fichier `src/Controller/Api/UserController.php`** :

   ```php
   // src/Controller/Api/UserController.php
   namespace App\Controller\Api;

   use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
   use Symfony\Component\HttpFoundation\JsonResponse;
   use Symfony\Component\Routing\Annotation\Route;

   class UserController extends AbstractController
   {
       #[Route('/api/me', name: 'api_user_profile')]
       public function getProfile(): JsonResponse
       {
           $userProfile = [
               'firstName' => 'Jean', // Remplacez par votre prénom
               'lastName' => 'Dupont', // Remplacez par votre nom
               'email' => 'jean.dupont@email.com',
           ];

           return new JsonResponse($userProfile);
       }
   }
   ```
   Après avoir lancé votre serveur, visitez `http://127.0.0.1:8000/api/me` pour voir le résultat.

### Pour aller plus loin : Méthodes HTTP et l'objet Request

Pour une API REST, l'URL ne fait pas tout. La **méthode HTTP** utilisée est tout aussi importante. Elle indique l'*
*intention** de la requête.

* `GET` : Lire des données (ex: `GET /api/articles` pour lister les articles).
* `POST` : Créer une nouvelle ressource (ex: `POST /api/articles` pour créer un nouvel article).
* `PUT` / `PATCH` : Mettre à jour une ressource existante.
* `DELETE` : Supprimer une ressource.

Par défaut, une route Symfony répond à toutes les méthodes. On peut (et on doit) la restreindre.

```php
// Dans ArticleController.php

#[Route(
    '/api/articles/{id}',
    name: 'api_article_delete',
    methods: ['DELETE'] // On accepte uniquement la méthode DELETE
)]
public function delete(int $id): JsonResponse
{
    // Logique pour supprimer l'article $id...
    // Pour l'instant on simule.
    return new JsonResponse(
        null, // Pas de contenu à renvoyer
        JsonResponse::HTTP_NO_CONTENT // Le code 204 est parfait pour une suppression réussie
    );
}
```

<warning title="Tester les méthodes autres que GET">
Vous ne pouvez pas tester une route `POST` ou `DELETE` simplement en tapant l'URL dans votre navigateur (qui fait toujours un `GET`). C'est là que des outils comme **Postman** ou **Insomnia** deviennent indispensables. Ils vous permettent de forger des requêtes HTTP avec la méthode, les en-têtes et le corps que vous voulez.
</warning>

### TP : Créer les endpoints de base pour les articles

Il est temps de construire le squelette de notre API pour les articles.

**Énoncé :**

Dans votre `Api/ArticleController`, mettez en place les 4 endpoints suivants. Pour l'instant, toutes les données seront
statiques (fausses données dans des tableaux), nous n'avons pas encore de base de données.

1. **Étape 1 : Lister les articles**
    * **URL** : `/api/articles`
    * **Méthode HTTP** : `GET`
    * **Action** : Retourner un tableau JSON de 2 ou 3 articles (avec `id`, `title`, `slug`).
    * **Code de retour** : 200 OK.
    * *Vous avez déjà fait 90% du travail pour celui-ci !*

2. **Étape 2 : Afficher un article**
    * **URL** : `/api/articles/{id}`
    * **Méthode HTTP** : `GET`
    * **Action** : Retourner un seul objet JSON représentant l'article correspondant à l' `{id}`. Si l'ID demandé n'
      existe pas dans votre tableau statique, retournez une réponse JSON avec un message d'erreur et un code 404 Not
      Found.
    * **Code de retour** : 200 OK si trouvé, 404 Not Found sinon.

3. **Étape 3 : Créer un article**
    * **URL** : `/api/articles`
    * **Méthode HTTP** : `POST`
    * **Action** : Simulez la création. Retournez un objet JSON de l'article qui "vient d'être créé" (vous pouvez lui
      donner un ID aléatoire).
    * **Code de retour** : 201 Created.

4. **Étape 4 : Tester avec Insomnia/Postman**
    * Utilisez un client API pour tester chacune de vos 3 routes. Vérifiez que les méthodes HTTP et les codes de retour
      sont corrects.

#### Correction TP : Créer les endpoints de base pour les articles {collapsible="true'}

Voici le fichier `src/Controller/Api/ArticleController.php` complet :

```php
// src/Controller/Api/ArticleController.php
namespace App\Controller\Api;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Component\HttpFoundation\Response;

#[Route('/api')] // On peut préfixer toutes les routes de la classe
class ArticleController extends AbstractController
{
    // Notre "fausse" base de données
    private array $articles = [
        1 => ['id' => 1, 'title' => 'Mon premier article', 'slug' => 'mon-premier-article', 'content' => 'Contenu du premier article.'],
        2 => ['id' => 2, 'title' => 'Les bienfaits du télétravail', 'slug' => 'les-bienfaits-du-teletravail', 'content' => 'Le télétravail c\'est super !'],
        3 => ['id' => 3, 'title' => 'Symfony vs Laravel', 'slug' => 'symfony-vs-laravel', 'content' => 'Le débat éternel...']
    ];

    /**
     * Etape 1: Lister les articles
     */
    #[Route('/articles', name: 'api_articles_list', methods: ['GET'])]
    public function list(): JsonResponse
    {
        return $this->json($this->articles); // $this->json() est un raccourci pour new JsonResponse()
    }

    /**
     * Etape 2: Afficher un article
     */
    #[Route('/articles/{id}', name: 'api_article_show', methods: ['GET'])]
    public function show(int $id): JsonResponse
    {
        if (!array_key_exists($id, $this->articles)) {
            return $this->json(
                ['message' => "L'article avec l'id $id n'a pas été trouvé."],
                Response::HTTP_NOT_FOUND // Code 404
            );
        }

        return $this->json($this->articles[$id]);
    }

    /**
     * Etape 3: Créer un article
     */
    #[Route('/articles', name: 'api_article_create', methods: ['POST'])]
    public function create(): JsonResponse
    {
        // Dans la vraie vie, on lirait les données de la requête POST
        // $request->getContent()
        
        $newArticle = [
            'id' => random_int(10, 100), // ID aléatoire pour la simulation
            'title' => 'Un nouvel article créé',
            'slug' => 'un-nouvel-article-cree',
            'content' => 'Contenu généré dynamiquement.'
        ];

        // On renvoie l'objet créé avec le code 201
        return $this->json($newArticle, Response::HTTP_CREATED);
    }
}
```

**Pour l'étape 4 :**
Avec Insomnia ou Postman, vous devriez :

* Faire un `GET http://127.0.0.1:8000/api/articles` -> Doit renvoyer la liste et un code 200.
* Faire un `GET http://127.0.0.1:8000/api/articles/2` -> Doit renvoyer l'article 2 et un code 200.
* Faire un `GET http://127.0.0.1:8000/api/articles/99` -> Doit renvoyer l'erreur JSON et un code 404.
* Faire un `POST http://127.0.0.1:8000/api/articles` -> Doit renvoyer le nouvel article et un code 201.

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la syntaxe correcte pour définir une route qui capture un identifiant numérique dans l'URL ?
   a) `#[Route('/api/post?id=')]`
   b) `#[Route('/api/post/{id}')]`
   c) `#[Route('/api/post[id]')]`
   d) `#[Route('/api/post/{id?}')]`

2. Pour renvoyer une réponse au format JSON depuis un contrôleur héritant de `AbstractController`, quelle est la méthode
   la plus concise ?
   a) `return json_encode($data);`
   b) `return new Response(json_encode($data));`
   c) `return new JsonResponse($data);`
   d) `return $this->json($data);`

3. Quelle méthode HTTP est conventionnellement utilisée pour demander la suppression d'une ressource ?
   a) `GET`
   b) `POST`
   c) `UPDATE`
   d) `DELETE`

**Questions ouvertes**

4. Expliquez avec vos propres mots la relation entre une URL, une route et une action de contrôleur.
5. Pourquoi est-il important de spécifier la méthode HTTP (comme `methods: ['GET']`) dans la définition d'une route pour
   une API REST ?

</tab>
<tab title="Réponses">

1.  **b) `#[Route('/api/post/{id}')]`.** Les accolades définissent un paramètre de route dynamique.
2.  **d) `return $this->json($data);`**. La classe `AbstractController` fournit ce raccourci très pratique qui fait la même chose que `new JsonResponse($data)`.
3.  **d) `DELETE`**. C'est la convention REST pour la suppression.
4.  L'**URL** est l'adresse tapée par le client. Le système de **routage** de Symfony analyse cette URL et la compare à la liste des **routes** déclarées dans l'application. Si une route correspond, Symfony exécute la méthode associée, appelée **action de contrôleur**. La route est donc le pont entre l'URL et le code à exécuter.
5.  Spécifier la méthode HTTP permet de respecter les principes de l'architecture REST. Cela rend l'API prévisible et claire. Par exemple, une même URL `/api/articles` peut servir à deux actions différentes : lister les articles (avec `GET`) et en créer un nouveau (avec `POST`). Sans la restriction de méthode, il y aurait une ambiguïté. C'est aussi une question de sécurité et de bonnes pratiques.

</tab>
</tabs>

### Conclusion

Félicitations ! Vous avez écrit vos premières lignes de code utiles dans Symfony et créé les fondations de votre API.
Vous êtes maintenant capable de "brancher" une URL sur un morceau de code, de manipuler des données (même si elles sont
fausses pour l'instant) et de les renvoyer dans un format propre et structuré.

Vous avez mis en place le passe-plat entre la salle et la cuisine. Les commandes arrivent à la bonne personne, et cette
personne sait comment préparer une réponse. Le problème, c'est que pour l'instant, notre chef puise ses ingrédients dans
un petit carton à côté de lui. Si le restaurant ferme et rouvre, le carton est vide !

Dans le prochain module, nous allons connecter notre cuisine à un vrai garde-manger professionnel et durable : la base
de données PostgreSQL, via l'incroyable outil qu'est Doctrine. Préparez-vous à manipuler de vraies données !

### Projets pour s'entraîner

* **Niveau Débutant : API de Citations**
    * **Objectif** : Créer un `QuoteController` avec un endpoint.
    * **Piste technique** : Créez une route `GET /api/quote/random`. À l'intérieur, ayez un tableau de 5 citations. La
      méthode doit en choisir une au hasard (`array_rand()`) et la retourner en JSON.

* **Niveau Intermédiaire : API de Tâches**
    * **Objectif** : Créer un `TaskController` gérant un semblant de CRUD.
    * **Piste technique** : Implémentez les routes `GET /api/tasks`, `GET /api/tasks/{id}`, `POST /api/tasks`. Gérez les
      données dans un tableau statique au sein du contrôleur, comme dans le TP. Pour le `POST`, simulez simplement la
      création sans réellement ajouter la tâche au tableau.

* **Niveau Avancé : API de Dictionnaire**
    * **Objectif** : Créer un `DictionaryController` avec une logique un peu plus poussée.
    * **Piste technique** : Créez un tableau associatif de mots et leurs définitions (ex:
      `['symfony' => 'Un framework PHP...', 'react' => 'Une librairie JS...']`). Créez un endpoint
      `GET /api/definitions/{word}`. Si le mot existe dans le tableau, retournez sa définition avec un code 200. S'il n'
      existe pas, retournez une erreur avec un code 404. Utilisez `strtolower()` pour rendre la recherche insensible à
      la casse.