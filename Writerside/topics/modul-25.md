# Module 25 : Microservices avec Symfony : architecture distribuée

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** les concepts d'une architecture microservices et ses avantages/inconvénients par rapport à un monolithe.
* **Identifier** les "Bounded Contexts" (contextes délimités) au sein d'une application pour la découper en services
  logiques.
* **Comprendre** les différents patrons de communication entre microservices (REST synchrone, Message Broker
  asynchrone).
* **Créer** deux services Symfony distincts qui communiquent entre eux via des appels API REST.
* **Aborder** les défis d'une architecture distribuée : découverte de services, résilience et configuration partagée.

### Introduction : De la cuisine unique à la chaîne de restaurants spécialisés

Jusqu'à présent, notre application est un **monolithe**. C'est une seule grande unité de code. C'est simple à développer
et à déployer au début. C'est notre restaurant unique qui fait tout.

Mais cette approche a ses limites quand l'application grandit :

* **Complexité** : L'immense cuisine devient un labyrinthe. Changer une recette de sauce risque de casser la préparation
  des desserts.
* **Scalabilité rigide** : S'il y a une forte demande de boissons, on doit agrandir et sur-staffer toute la cuisine, y
  compris les postes de grillades qui sont peut-être inactifs. On ne peut pas scaler une seule partie.
* **Fragilité** : Si le four à pizza tombe en panne, tout le restaurant ferme, même si les clients ne voulaient que des
  boissons.
* **Barrière technologique** : Toute la cuisine doit utiliser les mêmes technologies (PHP/Symfony). On ne peut pas avoir
  un poste spécialisé en pâtisserie qui utiliserait une technologie plus adaptée (ex: Python pour l'analyse de données).

L'architecture **microservices** propose de découper cette immense cuisine en petits restaurants spécialisés et
autonomes.

* Un service `User` gère les comptes clients.
* Un service `Order` gère les commandes.
* Un service `Product` gère le catalogue.

Chaque service a sa propre base de données, son propre cycle de déploiement, et peut être développé par une équipe
dédiée.

**Avantages :**

* **Scalabilité indépendante** : On peut ouvrir 10 "bars" (instances du service `User`) sans toucher aux "grills" (
  service `Product`).
* **Résilience** : Si la pâtisserie est fermée, le reste du restaurant continue de fonctionner.
* **Flexibilité technologique** : La pâtisserie peut utiliser la technologie de son choix.

**Inconvénients :**

* **Complexité opérationnelle** : Gérer une ville de petits restaurants est beaucoup plus complexe que de gérer un seul
  grand. La communication réseau, la découverte de services, la gestion des pannes... tout devient plus difficile. C'est
  le prix à payer pour la flexibilité.

### L'essentiel : Faire communiquer deux services Symfony

Le défi principal des microservices est la communication. Comment le service de Commandes demande-t-il des informations
sur un produit au service Catalogue ?

#### 1. Découper selon le domaine (Bounded Context)

Avant de coder, il faut réfléchir. La première étape est d'identifier les frontières logiques de votre application.
C'est un concept du **Domain-Driven Design (DDD)**. Un "Bounded Context" est un périmètre à l'intérieur duquel un modèle
de domaine (un ensemble de concepts métier) est cohérent.

Dans notre blog, on pourrait identifier :

* **Contexte de Publication** : Gère les `Articles`, `Catégories`, `Tags`. C'est le cœur du contenu.
* **Contexte d'Identité** : Gère les `Users`, l'authentification, les profils.
* **Contexte d'Interaction** : Gère les `Comments`, les `Likes`.

Chacun de ces contextes est un excellent candidat pour devenir un microservice.

#### 2. Communication synchrone : L'appel téléphonique (API REST)

La manière la plus simple de faire communiquer deux services est qu'ils s'appellent directement via des requêtes HTTP.
C'est comme un appel téléphonique : le service A appelle le service B et **attend** sa réponse.

**Scénario** : Le service `Interaction` veut afficher un commentaire avec le nom de son auteur.

1. Le service `Interaction` a l'ID de l'auteur.
2. Il fait une requête `GET` au service `Identité` sur l'endpoint `/api/users/{id}`.
3. Le service `Identité` renvoie les informations de l'utilisateur.
4. Le service `Interaction` combine les informations et renvoie la réponse finale.

Pour implémenter cela, on utilise le **Client HTTP de Symfony**.

```php
// Dans le service Interaction (ex: CommentService.php)
use Symfony\Contracts\HttpClient\HttpClientInterface;

class CommentService
{
    private HttpClientInterface $httpClient;
    private string $userServiceUrl;

    // On injecte le client HTTP et l'URL du service User via les variables d'env
    public function __construct(HttpClientInterface $httpClient, string $userServiceUrl)
    {
        $this->httpClient = $httpClient;
        $this->userServiceUrl = $userServiceUrl;
    }

    public function getCommentWithAuthor(int $commentId): array
    {
        $comment = $this->commentRepository->find($commentId);
        // ...
        $authorId = $comment->getAuthorId(); // Le service ne stocke que l'ID

        // On appelle le service User
        $response = $this->httpClient->request(
            'GET',
            $this->userServiceUrl . '/api/users/' . $authorId
        );

        if ($response->getStatusCode() !== 200) {
            // Gérer l'erreur : le service User est peut-être en panne !
            return ['comment' => $comment->getContent(), 'authorName' => 'Utilisateur inconnu'];
        }

        $authorData = $response->toArray();

        return ['comment' => $comment->getContent(), 'authorName' => $authorData['email']];
    }
}
```

**Inconvénient majeur** : Le **couplage fort**. Si le service `Identité` est en panne, le service `Interaction` ne peut
plus fonctionner correctement.

#### Exercice 1 : Identifier les services pour un site E-commerce

**Énoncé** : Vous devez concevoir l'architecture microservices d'un site e-commerce simple. Listez au moins 4 "Bounded
Contexts" qui pourraient devenir des microservices, et décrivez brièvement leur responsabilité principale.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

Voici une décomposition possible pour un site e-commerce :

1. **Service Catalogue (`Product`)** : Responsable de toute l'information sur les produits (description, prix, photos,
   stock). C'est la source de vérité pour ce qu'on vend.
2. **Service Panier (`Cart`)** : Gère les paniers des utilisateurs (ajouter, supprimer un article, calculer le total).
   C'est un état temporaire.
3. **Service Commande (`Order`)** : Gère le processus de commande une fois le panier validé (adresse de livraison,
   paiement, historique des commandes).
4. **Service Identité (`User`)** : Gère les comptes clients, l'authentification et les adresses.
5. **(Bonus) Service Paiement (`Payment`)** : Isolé pour gérer la communication sensible avec les plateformes de
   paiement (Stripe, Paypal...).

</tab>
</tabs>

### Pour aller plus loin : Communication asynchrone avec un Message Broker

Pour réduire le couplage et améliorer la résilience, on utilise la communication asynchrone via un **Message Broker** (
un "bureau de poste") comme **RabbitMQ** ou **Kafka**.

* **Analogie : Le bureau de poste**
  Au lieu de s'appeler au téléphone, les services déposent des "lettres" (des messages) dans des boîtes aux lettres
  thématiques (des "queues" ou "exchanges"). D'autres services s'abonnent à ces boîtes aux lettres et traitent les
  messages quand ils ont le temps. Si le service de destination est en panne, la lettre reste simplement dans la boîte
  aux lettres et sera traitée plus tard.

**Scénario** : Un nouvel utilisateur s'inscrit.

1. Le client envoie une requête `POST /register` au service `Identité`.
2. Le service `Identité` crée l'utilisateur dans sa base de données.
3. Il publie ensuite un message `UserRegistered` sur le broker, contenant l'ID et l'email de l'utilisateur.
4. Le service `Notification` (abonné à cet événement) reçoit le message et envoie un email de bienvenue.
5. Le service `Analytics` (aussi abonné) reçoit le message et met à jour ses statistiques.

Le service `Identité` ne sait même pas que les services `Notification` et `Analytics` existent. Il n'a fait que crier "
Un utilisateur vient de s'inscrire !". C'est du **couplage faible**.

Dans Symfony, on utilise le composant **Messenger** pour interagir avec des brokers comme RabbitMQ.

### TP : Créer et faire communiquer deux microservices Symfony

**Énoncé :**

L'objectif est de créer deux applications Symfony distinctes, `UserService` et `ProductService`, et de faire en sorte
que `ProductService` appelle `UserService` pour obtenir des informations sur l'auteur d'un produit.

1. **Étape 1 : Créer les deux services.**
    * Créez deux projets Symfony neufs : `user_service` et `product_service`.
    * Dans `user_service`, créez une entité `User` simple (email, nom) et exposez-la via API Platform sur
      `GET /api/users/{id}`. Remplissez la base avec quelques utilisateurs via les fixtures.
    * Dans `product_service`, créez une entité `Product` (nom, description) avec une propriété `authorId` (un `integer`,
      pas une relation Doctrine).

2. **Étape 2 : Orchestrer avec Docker Compose.**
    * Créez un `docker-compose.yml` à la racine qui orchestre les deux services. Chaque service aura besoin de son
      propre conteneur PHP-FPM, de son conteneur Nginx, et de sa propre base de données PostgreSQL.
    * Assurez-vous que les services peuvent communiquer via le réseau Docker (ex: `user_service_nginx` est accessible
      depuis `product_service_php`).

3. **Étape 3 : Implémenter la communication synchrone.**
    * Dans `product_service`, installez le composant `symfony/http-client`.
    * Créez un service personnalisé, par exemple `AuthorInfoProvider`.
    * Injectez `HttpClientInterface` dans ce service.
    * Créez une méthode `getAuthorData(int $authorId)` qui fait un appel HTTP au `user_service` (
      `http://user_service_nginx/api/users/{id}`) pour récupérer les données de l'auteur.

4. **Étape 4 : Exposer les données combinées.**
    * Exposez l'entité `Product` via API Platform dans `product_service`.
    * Par défaut, API Platform ne saura pas comment afficher les données de l'auteur. Créez un "Data Transformer" ou
      un "Provider" personnalisé dans API Platform qui, après avoir chargé un produit, utilise votre
      `AuthorInfoProvider` pour enrichir l'objet `Product` avec un champ `authorData` avant de le sérialiser en JSON.

#### Correction TP : Créer et faire communiquer deux microservices {collapsible="true"}


Ce TP est très complexe et touche à de nombreux concepts. Voici des extraits de code clés pour guider la solution.

##### Étape 2 : Extrait du `docker-compose.yml`

```yaml
services:
  # --- User Service ---
  user_db:
  # ... config postgres pour le service user
  user_php:
    build: ./user_service
    # ...
  user_nginx:
  # ... config nginx qui pointe vers user_php

  # --- Product Service ---
  product_db:
  # ... config postgres pour le service product
  product_php:
    build: ./product_service
    environment:
      # On passe l'URL du service user
      USER_SERVICE_URL: http://user_nginx
    # ...
  product_nginx:
  # ... config nginx qui pointe vers product_php
```

##### Étape 3 : Le service client dans `product_service`

```php
// src/Service/AuthorInfoProvider.php (dans product_service)
namespace App\Service;

use Symfony\Contracts\HttpClient\HttpClientInterface;

class AuthorInfoProvider
{
    private HttpClientInterface $client;
    private string $userServiceUrl;

    public function __construct(HttpClientInterface $client, string $userServiceUrl)
    {
        $this->client = $client;
        $this->userServiceUrl = $userServiceUrl;
    }

    public function getAuthorData(int $authorId): ?array
    {
        try {
            $response = $this->client->request(
                'GET',
                $this->userServiceUrl . '/api/users/' . $authorId
            );
            return $response->toArray();
        } catch (\Exception $e) {
            // Logger l'erreur, le service est peut-être down
            return null;
        }
    }
}
```

##### Étape 4 : Enrichir la donnée (approche simple)

Une approche simple sans Data Transformer consiste à ne pas exposer l'entité directement, mais à créer un endpoint
personnalisé.

```php
// src/Controller/ProductController.php (dans product_service)
#[Route('/api/products/{id}', methods: ['GET'])]
public function getProductWithAuthor(Product $product, AuthorInfoProvider $authorProvider): JsonResponse
{
    $authorData = $authorProvider->getAuthorData($product->getAuthorId());
    
    $productData = [
        'id' => $product->getId(),
        'name' => $product->getName(),
        'author' => $authorData, // On ajoute les données de l'auteur
    ];
    
    return $this->json($productData);
}
```


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Lequel de ces énoncés est un inconvénient majeur de l'architecture microservices ?
    - Le code est plus difficile à tester unitairement.
    - La complexité opérationnelle (déploiement, monitoring, réseau) est bien plus élevée.
    - Il est impossible de scaler les services de manière indépendante.
    - Elle oblige toutes les équipes à utiliser la même technologie.

2. Le patron de communication où un service envoie un message et continue son travail sans attendre de réponse est
   appelé :
    - Synchrone
    - RPC (Remote Procedure Call)
    - Asynchrone
    - Monolithique

3. Dans le Domain-Driven Design (DDD), un "Bounded Context" représente :
    - Une limite physique entre deux serveurs.
    - Un périmètre métier à l'intérieur duquel un modèle de langage et de concepts est cohérent.
    - La taille maximale d'une base de données.
    - Un type de test d'intégration.

**Questions ouvertes**

4. Qu'est-ce que le "couplage fort" entre deux services et pourquoi la communication synchrone (API REST directe) y
   contribue-t-elle ?
5. Citez deux défis qui apparaissent dans une architecture microservices mais qui sont quasi-inexistants dans un
   monolithe.

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** La complexité opérationnelle (déploiement, monitoring, réseau) est bien plus élevée.
2. **Réponse correcte :** Asynchrone
3. **Réponse correcte :** Un périmètre métier à l'intérieur duquel un modèle de langage et de concepts est cohérent.

**Réponses aux questions ouvertes**

4. Le "couplage fort" signifie que deux services sont très dépendants l'un de l'autre. Si l'un des deux tombe en panne
   ou change son API, l'autre est immédiatement impacté. La communication synchrone y contribue car le service appelant
   doit **attendre** la réponse du service appelé. Si le service appelé est lent ou en panne, le service appelant est
   bloqué, ce qui peut provoquer une cascade de pannes dans tout le système.

5. Deux défis majeurs des microservices :
    * **La communication réseau :** Les appels entre services se font via le réseau, qui est par nature non fiable (
      latence, pannes...). Il faut implémenter des stratégies de résilience (retries, circuit breakers).
    * **La cohérence des données (Data Consistency) :** Chaque service ayant sa propre base de données, maintenir la
      cohérence des données à travers tout le système devient un défi complexe. Par exemple, si un produit est supprimé
      dans le service Catalogue, comment s'assurer qu'il est aussi retiré des paniers dans le service Panier ? Cela
      nécessite des stratégies avancées comme le "Saga Pattern".
    * (Autres réponses valides : découverte de services, monitoring distribué, tests d'intégration complexes).

</tab>
</tabs>

### Conclusion

Vous avez fait un grand pas en avant, passant de la conception d'applications à la conception de **systèmes distribués
**. Vous comprenez maintenant les compromis fondamentaux entre l'architecture monolithique et les microservices. Vous
savez comment identifier les frontières logiques de votre domaine et comment implémenter la communication, qu'elle soit
synchrone ou asynchrone.

Construire des microservices est un défi, mais la flexibilité, la scalabilité et la résilience qu'ils offrent sont
souvent nécessaires pour les applications à grande échelle. C'est un domaine complexe et passionnant de l'ingénierie
logicielle.

Notre tour d'horizon des architectures est presque complet. Dans les prochains modules, nous allons nous pencher sur des
aspects de sécurité encore plus avancés, comme la gestion des identités via des protocoles standards tels qu'OAuth2, qui
sont cruciaux dans un monde de services distribués.

### Projets pour s'entraîner

* **Niveau Débutant : Ajouter un service de "ping"**
    * **Objectif** : Pratiquer la communication inter-services.
    * **Piste technique** : Dans votre `ProductService`, créez un endpoint de "santé" (`/health`) qui, en plus de
      renvoyer "OK", tente de faire un appel à un endpoint similaire sur le `UserService`. Si l'appel réussit, il
      renvoie un statut global "HEALTHY". Si l'appel échoue, il renvoie "DEGRADED".

* **Niveau Intermédiaire : Implémenter le "Circuit Breaker Pattern"**
    * **Objectif** : Améliorer la résilience de la communication synchrone.
    * **Piste technique** : Installez le composant `symfony/http-client` avec le "circuit breaker". Configurez-le pour
      que si votre `AuthorInfoProvider` échoue à contacter le `UserService` 3 fois de suite, le "disjoncteur s'ouvre" :
      les appels suivants échoueront immédiatement pendant 30 secondes sans même tenter de contacter le service, évitant
      ainsi de surcharger un service déjà en difficulté.

* **Niveau Avancé : Communication asynchrone avec Symfony Messenger**
    * **Objectif** : Mettre en pratique la communication par événements.
    * **Piste technique** : (Projet complexe) Ajoutez RabbitMQ à votre `docker-compose.yml`. Configurez le composant
      Messenger dans `UserService` pour dispatcher un message `UserCreatedEvent` lorsqu'un utilisateur est créé.
      Configurez le composant Messenger dans un nouveau `NotificationService` pour consommer les messages de cette file
      d'attente et écrire un log "Sending welcome email to...".