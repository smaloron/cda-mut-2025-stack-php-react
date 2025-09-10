# Module 18 : Temps réel : WebSockets / SSE

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Différencier** les technologies temps réel : polling, WebSockets et Server-Sent Events (SSE).
* **Comprendre** le fonctionnement du protocole Mercure et son intégration dans Symfony.
* **Configurer** Symfony pour "pousser" des mises à jour vers les clients via le Hub Mercure.
* **Écouter** ces mises à jour en temps réel dans une application Next.js avec l'API `EventSource`.
* **Implémenter** une fonctionnalité simple de notification ou de mise à jour de données en direct.

### Introduction : La livraison de pizza

Imaginez que vous commandez une pizza en ligne. Comment suivez-vous l'état de votre commande ?

1. **Le Polling (L'appel téléphonique incessant)** : Vous appelez la pizzeria toutes les deux minutes pour demander "
   Est-ce que ma pizza est prête ?". C'est agaçant pour vous et pour la pizzeria. En termes web, c'est le client qui
   envoie des requêtes HTTP à intervalle régulier pour demander au serveur s'il y a du nouveau. C'est simple, mais très
   inefficace.

2. **Les WebSockets (Le talkie-walkie)** : On vous donne un talkie-walkie connecté directement à la pizzeria. Le
   pizzaiolo peut vous dire "La pizza est dans le four !" et vous pouvez lui répondre "Super, n'oubliez pas la sauce
   piquante !". La communication est **bidirectionnelle** et instantanée. C'est puissant, mais peut être complexe à
   mettre en place (il faut gérer la connexion, les reconnexions...).

3. **Les Server-Sent Events (SSE) (Le système de notification du livreur)** : La pizzeria vous envoie des SMS à chaque
   étape : "Commande reçue", "Pizza en préparation", "Livreur en route". La communication est **unidirectionnelle** : le
   serveur vous "pousse" des informations, mais vous ne pouvez pas lui répondre par le même canal. C'est beaucoup plus
   simple que les WebSockets et parfait pour des fonctionnalités comme les notifications, les fils d'actualité ou le
   suivi de statut.

Dans ce module, nous allons nous concentrer sur une implémentation très élégante des SSE, parfaitement intégrée à
Symfony : **Mercure**.

### L'essentiel : Des notifications en temps réel avec Symfony et Mercure

Mercure est un protocole et un serveur open-source qui permet de pousser des informations du serveur vers les clients de
manière simple et efficace. Il est basé sur les Server-Sent Events (SSE).

**Le flux de travail :**

1. Un client (notre app Next.js) s'abonne à un "topic" (un canal, comme une chaîne de radio) auprès du Hub Mercure.
2. Un événement se produit dans notre application Symfony (ex: un nouvel article est créé).
3. Symfony envoie une "mise à jour" au Hub Mercure, en précisant le topic et les données à envoyer.
4. Le Hub Mercure diffuse cette mise à jour à tous les clients qui écoutent ce topic.

```plantuml
@startuml
!theme vibrant

participant "Client (Next.js)" as Client
participant "Hub Mercure" as Hub
participant "Serveur Symfony" as Server
database "Base de Données" as DB

Client -> Hub : 1. S'abonne au topic\n"articles/updates"
note right of Client: Connexion SSE établie

Server -> DB : 2. Un admin crée un article
DB --> Server: L'article est enregistré

Server -> Hub : 3. Publie une mise à jour\nsur le topic "articles/updates"\n(avec les données du nouvel article)

Hub -> Client : 4. Pousse la mise à jour\nau client abonné

Client -> Client: 5. Met à jour l'interface\npour afficher le nouvel article
@enduml
```

#### 1. Mettre en place le Hub Mercure

Le plus simple est d'ajouter le Hub Mercure à notre `docker-compose.yml`.

<procedure title="Ajouter et configurer Mercure">
    <step>
        <b>Modifier le <code>docker-compose.yml</code></b> :
        
<code-block lang="yaml">
        # docker-compose.yml
        # ... autres services

        mercure:
          image: dunglas/mercure
          environment:
            # Le token utilisé par Symfony pour s'authentifier auprès du Hub
            MERCURE_JWT_SECRET: '!ChangeMeInAPerfectWorld!'
            # Autorise les clients anonymes à s'abonner
            MERCURE_ALLOW_ANONYMOUS: 1
            # Active le mode de souscription via les en-têtes Link (pour les navigateurs)
            MERCURE_EXTRA_DIRECTIVES: |
              cors_origins *
          ports:
            # On expose un port pour le Hub
            - "9090:80"
        
</code-block>
    
</step>
    <step>
        <b>Installer le composant Mercure dans Symfony</b> :
        <code-block lang="bash">
        composer require symfony/mercure-bundle
        </code-block>
    </step>
    
<step>
        <b>Configurer Symfony</b> : Ajoutez les variables d'environnement dans le <code>.env.local</code> de Symfony.
        
<code-block lang="dotenv">
        # .env.local de Symfony
        MERCURE_PUBLISH_URL=http://mercure/.well-known/mercure # 'mercure' est le nom du service docker
        MERCURE_JWT_SECRET="!ChangeMeInAPerfectWorld!" # Doit correspondre à celui du docker-compose
        
</code-block>
    
</step>
    <step>
        Redémarrez votre stack Docker : <code>docker-compose up -d --force-recreate</code>.
    </step>

</procedure>

#### 2. Pousser une mise à jour depuis Symfony

Envoyer une mise à jour est aussi simple que de dispatcher un objet. Modifions notre `ArticleController` pour qu'il
envoie une notification à chaque création d'article.

```php
// src/Controller/Api/ArticleController.php
use Symfony\Component\Mercure\HubInterface;
use Symfony\Component\Mercure\Update;

// ...

class ArticleController extends AbstractController
{
    #[Route('/api/articles', name: 'api_article_create', methods: ['POST'])]
    #[IsGranted('ROLE_ADMIN')]
    public function create(
        Request $request,
        EntityManagerInterface $em,
        SerializerInterface $serializer,
        HubInterface $hub // On injecte le Hub Mercure
    ): JsonResponse
    {
        // ... (logique de désérialisation et de persistance de l'article)
        // Supposons que $newArticle a été créé et persisté
        $em->flush();

        // On sérialise le nouvel article en JSON pour l'envoyer
        $jsonArticle = $serializer->serialize($newArticle, 'json', ['groups' => 'article:read']);

        // On crée la mise à jour Mercure
        $update = new Update(
            'http://blog.localhost/articles', // Le topic est une URL, c'est une convention
            $jsonArticle, // Les données à envoyer
            true // Rendre la mise à jour privée (on verra plus tard)
        );

        // On publie la mise à jour sur le Hub
        $hub->publish($update);
        
        return $this->json($newArticle, Response::HTTP_CREATED, [], ['groups' => 'article:read']);
    }
}
```

#### 3. Écouter les mises à jour côté client

Côté Next.js, on utilise l'API native `EventSource` du navigateur pour écouter les SSE.

```jsx
// src/components/RealTimeArticleList.jsx
import {useState, useEffect} from 'react';

function RealTimeArticleList({initialArticles}) {
    const [articles, setArticles] = useState(initialArticles);

    useEffect(() => {
        // L'URL du topic auquel on veut s'abonner
        const topicUrl = 'http://blog.localhost/articles';
        // L'URL du Hub Mercure, avec le paramètre 'topic'
        const hubUrl = new URL('http://localhost:9090/.well-known/mercure');
        hubUrl.searchParams.append('topic', topicUrl);

        // On crée une instance EventSource
        const eventSource = new EventSource(hubUrl);

        // On définit ce qui se passe quand un message arrive
        eventSource.onmessage = (event) => {
            console.log('Nouvelle mise à jour reçue !', event.data);
            const newArticle = JSON.parse(event.data);
            // On ajoute le nouvel article à notre liste (en évitant les doublons)
            setArticles(prevArticles => [newArticle, ...prevArticles]);
        };

        // On nettoie la connexion quand le composant est démonté
        return () => {
            eventSource.close();
        };
    }, []); // Le tableau vide assure que l'effet ne s'exécute qu'une fois

    return (
        <ul>
            {articles.map(article => <li key={article.id}>{article.title}</li>)}
        </ul>
    );
}
```

#### Exercice 1 : Notifier la suppression d'un article

**Énoncé** : Modifiez votre `ArticleController` pour que, lors de la suppression d'un article (
`DELETE /api/articles/{id}`), il publie une mise à jour sur un autre topic (`http://blog.localhost/articles/deleted`).
La donnée envoyée doit être un simple JSON contenant l'ID de l'article supprimé, par exemple `{"id": 123}`.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

```php
// src/Controller/Api/ArticleController.php
// ...

#[Route('/api/articles/{id}', name: 'api_article_delete', methods: ['DELETE'])]
#[IsGranted('ROLE_ADMIN')]
public function delete(Article $article, EntityManagerInterface $em, HubInterface $hub): JsonResponse
{
    $articleId = $article->getId(); // On sauvegarde l'ID avant la suppression

    $em->remove($article);
    $em->flush();

    // On crée la mise à jour pour la suppression
    $update = new Update(
        'http://blog.localhost/articles/deleted',
        json_encode(['id' => $articleId]) // On envoie l'ID de l'article supprimé
    );

    // On publie
    $hub->publish($update);

    return new JsonResponse(null, Response::HTTP_NO_CONTENT);
}
```

Côté client, un autre `useEffect` pourrait écouter ce topic et mettre à jour l'état en retirant l'article de la liste.

</tab>
</tabs>

### Pour aller plus loin : Mises à jour privées

Pour l'instant, n'importe qui peut écouter nos topics. Mercure gère les mises à jour privées de manière très élégante,
en utilisant les mêmes JWT que pour notre authentification API.

1. **Côté Symfony** : Quand on publie une mise à jour, on peut spécifier qu'elle est privée.
   `$update = new Update(..., ..., true);` (le troisième argument).

2. **Côté Next.js** : Pour s'abonner à des topics privés, le client doit présenter un JWT au Hub Mercure. Ce JWT doit
   être signé par Symfony et contenir les "claims" (autorisations) Mercure, indiquant à quels topics l'utilisateur a le
   droit de s'abonner. Le client récupère ce "JWT Mercure" auprès de Symfony et le passe au Hub via un cookie.

Ce mécanisme permet des cas d'usage très fins, comme des notifications spécifiques à un utilisateur (
`/users/{id}/notifications`).

### TP : Un fil de commentaires en temps réel

**Énoncé :**

L'objectif est d'implémenter une section de commentaires sous un article, où les nouveaux commentaires apparaissent en
temps réel pour tous les utilisateurs qui regardent la page, sans avoir besoin de la rafraîchir.

1. **Étape 1 : Préparation du back-end.**
    * Assurez-vous d'avoir une entité `Comment` liée à votre entité `Article`.
    * Créez un endpoint `POST /api/articles/{id}/comments` qui permet à un utilisateur authentifié de poster un nouveau
      commentaire.
    * Dans ce endpoint, après avoir persisté le commentaire, utilisez le `HubInterface` pour publier le nouveau
      commentaire (sérialisé en JSON) sur un topic dynamique, spécifique à l'article, par exemple :
      `http://blog.localhost/articles/{id}/comments`.

2. **Étape 2 : Créer le composant front-end.**
    * Créez un composant `CommentsSection.jsx` dans votre projet Next.js.
    * Ce composant doit accepter l'`articleId` en prop.
    * Il doit faire un premier fetch "classique" pour récupérer les commentaires déjà existants.

3. **Étape 3 : Écouter les mises à jour.**
    * Dans `CommentsSection.jsx`, utilisez un `useEffect` pour vous abonner au topic Mercure dynamique
      `http://blog.localhost/articles/{articleId}/comments`.
    * Lorsque vous recevez un nouveau commentaire via `eventSource.onmessage`, mettez à jour votre état local pour
      ajouter ce nouveau commentaire à la liste.

4. **Étape 4 : Intégration et test.**
    * Intégrez votre `CommentsSection` dans la page de détail d'un article (`[id].js`).
    * Ouvrez la même page d'article dans deux fenêtres de navigateur différentes.
    * Utilisez Postman/Insomnia (ou un formulaire dans l'interface) pour poster un nouveau commentaire via l'API.
    * Observez comment le nouveau commentaire apparaît **instantanément** dans les deux fenêtres, sans rechargement.

#### Correction TP : Un fil de commentaires en temps réel {collapsible="true"}



##### Étape 1 : Le contrôleur Symfony

```php
// src/Controller/Api/CommentController.php (exemple)

#[Route('/api/articles/{id}/comments', name: 'api_comment_create', methods: ['POST'])]
#[IsGranted('ROLE_USER')]
public function create(
    Article $article,
    Request $request,
    EntityManagerInterface $em,
    SerializerInterface $serializer,
    HubInterface $hub
): JsonResponse
{
    $comment = $serializer->deserialize($request->getContent(), Comment::class, 'json');
    $comment->setArticle($article);
    $comment->setAuthor($this->getUser()); // Associe l'utilisateur connecté
    
    $em->persist($comment);
    $em->flush();
    
    $jsonComment = $serializer->serialize($comment, 'json', ['groups' => 'comment:read']);
    
    $topic = 'http://blog.localhost/articles/' . $article->getId() . '/comments';
    $update = new Update($topic, $jsonComment);
    $hub->publish($update);
    
    return $this->json($comment, Response::HTTP_CREATED, [], ['groups' => 'comment:read']);
}
```

##### Étape 2 & 3 : Le composant React

```jsx
// src/components/CommentsSection.jsx
import {useState, useEffect} from 'react';

function CommentsSection({articleId, initialComments = []}) {
    const [comments, setComments] = useState(initialComments);

    useEffect(() => {
        // Le topic est dynamique et dépend de l'ID de l'article
        const topicUrl = `http://blog.localhost/articles/${articleId}/comments`;
        const hubUrl = new URL('http://localhost:9090/.well-known/mercure');
        hubUrl.searchParams.append('topic', topicUrl);

        const eventSource = new EventSource(hubUrl);

        eventSource.onmessage = (event) => {
            const newComment = JSON.parse(event.data);
            // On met à jour l'état en ajoutant le nouveau commentaire à la liste
            setComments(currentComments => [...currentComments, newComment]);
        };

        return () => {
            eventSource.close();
        };
    }, [articleId]); // On se réabonne si l'ID de l'article change

    return (
        <div>
            <h3>Commentaires</h3>
            <ul>
                {comments.map(comment => (
                    <li key={comment.id}>
                        <strong>{comment.author.email}:</strong> {comment.content}
                    </li>
                ))}
            </ul>
        </div>
    );
}
```

L'intégration (Étape 4) consiste à appeler ce composant dans `pages/articles/[id].js` en lui passant l'ID de l'article
et, idéalement, les commentaires initiaux récupérés via `getServerSideProps`.


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle technologie temps réel établit une connexion **bidirectionnelle** persistante entre le client et le serveur ?
    - Polling
    - Server-Sent Events (SSE)
    - WebSockets
    - HTTP/2 Push

2. Dans l'architecture Mercure, quel est le rôle du "Hub" ?
    - C'est un composant Symfony qui génère les mises à jour.
    - C'est un serveur intermédiaire qui reçoit les mises à jour de l'application back-end et les diffuse aux clients
      abonnés.
    - C'est une librairie JavaScript côté client pour écouter les événements.
    - C'est un autre nom pour la base de données.

3. Côté client, quelle API de navigateur est utilisée pour s'abonner à un flux Server-Sent Events ?
    - `fetch()`
    - `WebSocket()`
    - `XMLHttpRequest()`
    - `EventSource()`

**Questions ouvertes**

4. Décrivez un cas d'usage où les WebSockets seraient plus appropriés que les SSE/Mercure.
5. Dans notre TP, pourquoi le "topic" Mercure est-il une URL comme `http://blog.localhost/articles/{id}/comments` ?
   Quels sont les avantages de cette convention ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** WebSockets
2. **Réponse correcte :** C'est un serveur intermédiaire qui reçoit les mises à jour de l'application back-end et les
   diffuse aux clients abonnés.
3. **Réponse correcte :** `EventSource()`

**Réponses aux questions ouvertes**

4. Les WebSockets sont plus appropriés lorsque la communication doit être **bidirectionnelle** en temps réel. Un exemple
   typique est une **application de chat** : le client doit pouvoir envoyer des messages au serveur (
   `client -> serveur`) et recevoir les messages des autres utilisateurs (`serveur -> client`) instantanément sur le
   même canal. Un autre exemple est un **jeu multijoueur en ligne**, où les actions du joueur doivent être envoyées au
   serveur et l'état du jeu mis à jour en permanence.

5. La convention d'utiliser des URLs comme topics est une des forces de Mercure. Elle permet de lier une ressource web (
   un article, une collection d'articles) à son canal de mise à jour. L'avantage est qu'on peut réutiliser les
   mécanismes d'autorisation existants. Par exemple, si un utilisateur a le droit de voir la page `/articles/12`, il est
   logique qu'il ait aussi le droit de s'abonner aux mises à jour de cette ressource sur le topic `/articles/12`. Cela
   simplifie la gestion des droits d'accès aux flux temps réel.

</tab>
</tabs>

### Conclusion

Votre application est passée d'une communication statique à un dialogue dynamique et vivant. Vous avez découvert la
puissance des technologies temps réel et implémenté une solution moderne et élégante avec Symfony et Mercure. Vous savez
maintenant comment "pousser" des informations à vos utilisateurs, créant des expériences plus engageantes et réactives,
que ce soit pour des notifications, des tableaux de bord en direct ou des fonctionnalités collaboratives.

Nous avons couvert une gamme incroyablement large de technologies et de concepts, constituant le socle d'un développeur
full-stack moderne. Mais comment aller encore plus loin dans la manière dont nous concevons nos API ? Dans le prochain
module, nous explorerons des alternatives à l'architecture REST traditionnelle, comme GraphQL ou API Platform, qui
offrent plus de flexibilité et de puissance tant pour le client que pour le serveur.

### Projets pour s'entraîner

* **Niveau Débutant : Notification "Un utilisateur tape..."**
    * **Objectif** : Pratiquer l'envoi d'événements depuis le front-end.
    * **Piste technique** : Dans une page de chat ou de formulaire, créez un endpoint `POST /api/typing-indicator` dans
      Symfony. Côté client, à chaque fois que l'utilisateur tape une touche (`onKeyDown`), appelez cet endpoint. Le
      contrôleur Symfony publie alors un événement sur un topic Mercure. Les autres clients écoutent ce topic et
      affichent un message "Utilisateur X est en train d'écrire..." pendant quelques secondes.

* **Niveau Intermédiaire : Suivi de progression d'une tâche longue**
    * **Objectif** : Simuler une tâche de fond et notifier sa progression.
    * **Piste technique** : Créez un endpoint dans Symfony qui lance une tâche longue (ex: une boucle avec des
      `sleep()`). À chaque étape de la boucle (ex: 10%, 20%...), publiez une mise à jour sur un topic Mercure avec le
      pourcentage de progression. Côté client, affichez une barre de progression qui se met à jour en temps réel en
      écoutant ce topic.

* **Niveau Avancé : Introduction aux WebSockets avec Ratchet**
    * **Objectif** : Explorer la communication bidirectionnelle.
    * **Piste technique** : (C'est un défi !) Installez la librairie Ratchet dans Symfony pour créer un serveur
      WebSocket. Créez un chat basique : quand un client se connecte, il est ajouté à une liste. Quand il envoie un
      message, le serveur le rediffuse à tous les autres clients connectés. Côté client, utilisez l'API `WebSocket` du
      navigateur pour vous connecter et gérer l'envoi/réception de messages.