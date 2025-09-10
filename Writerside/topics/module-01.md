# Module 1 : Introduction au projet full-stack Symfony/React

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Décrire** l'architecture globale d'une application full-stack moderne.
* **Expliquer** le rôle de chaque technologie de notre stack : Symfony, React/Next.js, PostgreSQL et Redis.
* **Schématiser** le flux de données entre le front-end et le back-end via une API REST.
* **Installer et configurer** les outils de base nécessaires sur votre environnement de développement.

### Introduction : Construire une application, c'est comme monter un restaurant !

Imaginez que vous ouvrez un restaurant. Que vous faut-il ?

1. **Une cuisine (le back-end)** : C'est ici que la magie opère. Les chefs (le code) préparent les plats (les données)
   en suivant des recettes (la logique métier). Personne ne voit le désordre, seulement le résultat. Notre cuisine
   s'appellera **Symfony**.
2. **Une salle de restaurant avec des serveurs (le front-end)** : C'est la partie visible par les clients. La
   décoration, le menu, l'interaction avec les serveurs... Tout doit être impeccable pour offrir une belle expérience.
   Notre salle sera gérée par **React/Next.js**.
3. **Un garde-manger (la base de données)** : C'est là que vous stockez tous vos ingrédients à long terme de manière
   organisée. Notre garde-manger sera **PostgreSQL**.
4. **Un comptoir de service rapide (le cache)** : Pour les ingrédients que vous utilisez tout le temps (sel, poivre,
   huile...), vous ne retournez pas au garde-manger à chaque fois. Vous les gardez à portée de main pour aller plus
   vite. Ce sera le rôle de **Redis**.

Construire une application full-stack, c'est exactement ça : orchestrer ces différents éléments pour qu'ils communiquent
parfaitement et offrent un service rapide et fiable. Dans ce module, nous allons découvrir chaque recoin de notre "
restaurant" et apprendre comment le serveur prend les commandes et les transmet à la cuisine.

### L'essentiel : La stack technologique et son fonctionnement

#### 1. Présentation des acteurs principaux

Notre projet repose sur un ensemble de technologies choisies pour leur robustesse, leur popularité et leur efficacité.
C'est ce qu'on appelle une **stack technique**.

* **Symfony (Le Chef Cuisinier - Le Back-end)**
    * **Analogie** : C'est le cerveau de l'application, la cuisine de notre restaurant. Il reçoit les demandes, applique
      la logique métier (les "recettes"), interagit avec la base de données pour récupérer ou sauvegarder des
      informations, et prépare une réponse.
    * **Rôle technique** : C'est un framework PHP. Il fournit une structure solide et des outils pour construire la
      partie serveur de notre application. Il gère la sécurité, l'accès aux données, la logique complexe, etc.

* **React / Next.js (Le Maître d'Hôtel - Le Front-end)**
    * **Analogie** : C'est la vitrine de votre application, la salle du restaurant. C'est tout ce que l'utilisateur voit
      et avec quoi il interagit : les boutons, les formulaires, les animations. Son but est d'offrir une expérience
      utilisateur fluide et agréable.
    * **Rôle technique** : React est une bibliothèque JavaScript pour construire des interfaces utilisateur. Next.js est
      un framework basé sur React qui ajoute des fonctionnalités très puissantes, comme le rendu côté serveur (SSR), qui
      améliore les performances et le référencement.

* **PostgreSQL (Le Garde-Manger - La Base de Données)**
    * **Analogie** : Notre immense bibliothèque ou garde-manger. C'est ici que toutes les données importantes sont
      stockées de manière permanente et structurée : les utilisateurs, les produits, les commandes, etc.
    * **Rôle technique** : C'est un système de gestion de base de données relationnelle (SGBDR). Il est réputé pour sa
      fiabilité, sa robustesse et son respect des standards SQL.

* **Redis (Le Comptoir de Service Rapide - Le Cache)**
    * **Analogie** : La mémoire à court terme, ou le petit frigo à côté du chef contenant les ingrédients les plus
      utilisés. Il permet d'accéder très rapidement à des données fréquemment demandées sans avoir à faire un
      aller-retour coûteux au "garde-manger" (PostgreSQL).
    * **Rôle technique** : C'est une base de données en mémoire, extrêmement rapide. On l'utilise pour le cache (garder
      en mémoire des résultats de requêtes), pour gérer les sessions utilisateurs, ou encore comme file d'attente pour
      des tâches asynchrones.

#### 2. L'orchestration : comment tout cela fonctionne ensemble ?

Vous vous demandez peut-être : "Comment le serveur (React) parle-t-il à la cuisine (Symfony) ?". Excellente question !

Ils communiquent via un langage commun, un protocole bien défini : une **API REST** (Application Programming Interface -
REpresentational State Transfer).

* **L'API REST : Le menu du restaurant**
    * **Analogie** : L'API REST, c'est comme le menu que le serveur présente au client. Le menu liste tous les plats
      disponibles et ce qu'il faut demander pour les obtenir. Le client (l'application React) choisit un plat (une "
      route" ou "endpoint", par exemple `/api/products`), le serveur (le navigateur) passe la commande à la cuisine (
      Symfony), qui prépare le plat (les données au format JSON) et le renvoie.

Le flux de données typique pour afficher une liste de produits serait le suivant :

1. **L'utilisateur** navigue sur la page des produits dans son navigateur.
2. **React** (le front-end) se rend compte qu'il a besoin de la liste des produits.
3. Il envoie une **requête HTTP GET** à l'API de Symfony, sur une URL spécifique comme
   `https://mon-api.com/api/products`.
4. **Symfony** (le back-end) reçoit la requête.
5. Le contrôleur de Symfony demande à **Doctrine** (l'outil qui parle à la base de données) de récupérer tous les
   produits dans **PostgreSQL**.
    * *Optimisation* : Symfony pourrait d'abord vérifier si la liste des produits n'est pas déjà dans **Redis** (le
      cache) pour répondre plus vite !
6. Symfony reçoit les données, les formate en **JSON** (un format texte léger et universel) et les renvoie dans la
   réponse HTTP.
7. **React** reçoit la réponse JSON.
8. Il met à jour son "état" avec ces nouvelles données, ce qui provoque le rafraîchissement de l'interface pour *
   *afficher la liste des produits** à l'utilisateur.

Voici une représentation visuelle de ce flux :

```plantuml
@startuml
!theme vibrant

actor Utilisateur
participant "Navigateur (React)" as Front
participant "Serveur (Symfony)" as Back
database "PostgreSQL" as DB
database "Redis" as Cache

autonumber

Utilisateur -> Front: Demande la page des produits
Front -> Back: GET /api/products
group Logique Back-end
    Back -> Cache: La liste est-elle en cache ?
    alt Liste en cache
        Cache --> Back: Renvoie la liste
    else Liste non cachée
        Back -> DB: Récupère tous les produits
        DB --> Back: Renvoie la liste des produits
        Back -> Cache: Met la liste en cache pour la prochaine fois
    end
    Back --> Front: Réponse 200 OK avec les produits (JSON)
end
Front -> Utilisateur: Affiche la liste des produits

@enduml
```

#### 3. Préparation de votre poste de travail

Pour commencer à construire notre restaurant, nous avons besoin des bons outils. Votre ordinateur est votre plan de
travail, assurons-nous qu'il est bien équipé.

<procedure title="Installation de l'environnement de développement">
    <p>Pour suivre cette formation, vous aurez besoin des outils suivants. Prenez le temps de les installer si ce n'est pas déjà fait.</p>
    <step>
        <b>PHP 8.1 ou supérieur</b> : Le langage de notre back-end.
        <br/>
        <i>Vérification : ouvrez un terminal et tapez <code>php -v</code>.</i>
    </step>
    <step>
        <b>Composer</b> : Le gestionnaire de dépendances pour PHP. C'est lui qui ira chercher Symfony et ses composants.
        <br/>
        <i>Vérification : tapez <code>composer --version</code>.</i>
    </step>
    <step>
        <b>Node.js et npm/yarn</b> : L'environnement d'exécution et le gestionnaire de paquets pour JavaScript, nécessaires pour React.
        <br/>
        <i>Vérification : tapez <code>node -v</code> et <code>npm -v</code>.</i>
    </step>
    <step>
        <b>Docker et Docker Compose</b> : L'outil magique qui nous permettra de lancer notre base de données (PostgreSQL) et notre cache (Redis) sans avoir à les installer directement sur notre machine. C'est comme avoir des cuisines portables prêtes à l'emploi ! Nous verrons cela en détail plus tard.
        <br/>
        <i>Vérification : tapez <code>docker --version</code> et <code>docker-compose --version</code>.</i>
    </step>
    <step>
        <b>Un client API</b> : Un outil comme <a href="https://www.postman.com/">Postman</a> ou <a href="https://insomnia.rest/">Insomnia</a>. Il nous permettra de tester notre API Symfony directement, sans avoir besoin du front-end. C'est comme si le chef goûtait ses plats avant de les envoyer en salle.
    </step>
</procedure>

<tip>
Si vous êtes sous Windows, je vous recommande chaudement d'utiliser WSL 2 (Windows Subsystem for Linux). Cela vous fournira un environnement Linux directement intégré à Windows, ce qui simplifie grandement le développement web moderne.
</tip>

#### Exercice 1 : Schématiser le flux d'inscription

**Énoncé** : En vous basant sur le diagramme d'exemple, créez un diagramme de séquence PlantUML qui décrit le flux de
données pour l'inscription d'un nouvel utilisateur. L'utilisateur remplit un formulaire (email, mot de passe) et clique
sur "S'inscrire".

##### Correction exercice 1 {collapsible='true'}

Voici une solution possible pour le diagramme. L'important est d'avoir identifié les étapes clés : la requête POST du
front, le traitement par le back, l'insertion en base de données et la réponse.

```plantuml
@startuml
!theme vibrant

actor Utilisateur
participant "Navigateur (React)" as Front
participant "Serveur (Symfony)" as Back
database "PostgreSQL" as DB

autonumber

Utilisateur -> Front: Remplit le formulaire et clique sur "S'inscrire"
Front -> Back: POST /api/users (avec email, password)
group Logique Back-end
    Back -> Back: Valide les données (ex: email valide, mdp assez fort)
    alt Données invalides
        Back --> Front: Réponse 400 Bad Request (avec erreurs)
    else Données valides
        Back -> Back: Hash le mot de passe
        Back -> DB: Insère le nouvel utilisateur
        DB --> Back: Confirme l'insertion (ex: renvoie l'ID)
        Back --> Front: Réponse 201 Created (avec l'utilisateur créé)
    end
end
alt Inscription réussie
    Front -> Utilisateur: Affiche "Inscription réussie !" et redirige
else Échec de l'inscription
    Front -> Utilisateur: Affiche les messages d'erreur
end

@enduml
```

### Pour aller plus loin : Pourquoi cette architecture ?

Vous pourriez vous demander : "Pourquoi ne pas tout faire avec Symfony et son moteur de templates Twig ? Ou tout en
JavaScript avec Node.js ?". C'est une excellente question de concepteur !

L'architecture que nous étudions, dite **découplée** ou "headless", présente plusieurs avantages majeurs dans le
contexte actuel :

* **Spécialisation des technologies** : Chaque outil fait ce qu'il fait de mieux. Symfony est excellent pour la logique
  métier et la gestion de données complexes. React est imbattable pour créer des interfaces utilisateur interactives et
  rapides.
* **Flexibilité des clients** : Votre back-end Symfony expose une API. Cette API peut être consommée par votre site web
  en React, mais aussi par une application mobile (iOS, Android), une application de bureau, ou même un autre service.
  Votre "cuisine" peut servir plusieurs "salles de restaurant" différentes !
* **Travail d'équipe facilité** : Les équipes front-end et back-end peuvent travailler en parallèle et de manière plus
  indépendante. Une fois que le "contrat" de l'API (le "menu") est défini, l'équipe front-end peut même travailler avec
  une fausse API (un "mock") en attendant que la vraie soit prête.
* **Scalabilité** : Il est plus facile de faire évoluer les différentes parties de l'application indépendamment. Si
  votre site a soudainement besoin de plus de puissance côté serveur, vous pouvez augmenter les ressources du back-end
  sans toucher au front-end, et vice-versa.

Cette approche demande un peu plus de configuration au départ, mais la flexibilité et la puissance qu'elle offre sont un
atout considérable pour les projets ambitieux.

### TP : Architecturer une mini-application de blog

Mettons en pratique notre vision d'architecte ! Imaginez que nous devons créer un blog simple. Avant d'écrire la moindre
ligne de code, concevons son architecture.

**Énoncé :**

1. **Étape 1 : Identifier les besoins.** Listez les principales fonctionnalités du blog. Qui sont les utilisateurs (
   les "acteurs") et que peuvent-ils faire ? (ex: un visiteur peut lire des articles, un administrateur peut en écrire).
2. **Étape 2 : Définir les flux de données.** Pour deux fonctionnalités clés de votre choix (par exemple, "afficher un
   article" et "poster un commentaire"), décrivez le dialogue entre le front-end et le back-end, comme nous l'avons fait
   précédemment. Quelles informations sont échangées ?
3. **Étape 3 : Créer le diagramme d'architecture.** Créez un diagramme de composants PlantUML qui montre les 4 briques
   de notre stack (Front-end, Back-end, Base de données, Cache) et comment elles interagissent pour le blog.

#### Correction TP : Architecturer une mini-application de blog {collapsible="true"}

##### Étape 1 : Identifier les besoins

* **Acteurs :**
    * `Visiteur` : Non authentifié.
    * `Administrateur` : Authentifié avec des droits spéciaux.
* **Fonctionnalités (Cas d'utilisation) :**
    * Un `Visiteur` peut lister tous les articles.
    * Un `Visiteur` peut lire le contenu d'un article spécifique.
    * Un `Visiteur` peut lire les commentaires d'un article.
    * Un `Administrateur` peut s'authentifier.
    * Un `Administrateur` peut créer un nouvel article.
    * Un `Administrateur` peut modifier un article existant.
    * Un `Administrateur` peut supprimer un article.

##### Étape 2 : Définir les flux de données

1. **Flux "Afficher un article" :**
    * **Action utilisateur :** Le visiteur clique sur le titre d'un article dans la liste.
    * **Front-end (React) :**
        1. Récupère l'identifiant (slug ou ID) de l'article depuis l'URL.
        2. Envoie une requête `GET /api/articles/{id}` au back-end.
    * **Back-end (Symfony) :**
        1. Reçoit la requête.
        2. Vérifie si l'article `{id}` est en cache (Redis).
        3. Si non, interroge la base de données (PostgreSQL) pour trouver l'article.
        4. Met l'article trouvé en cache.
        5. Renvoie l'article (titre, contenu, auteur, date) au format JSON avec un code 200.
    * **Front-end (React) :**
        1. Reçoit les données JSON.
        2. Met à jour l'interface pour afficher le contenu de l'article.

2. **Flux "Créer un article" :**
    * **Action utilisateur :** L'administrateur remplit un formulaire (titre, contenu) et clique sur "Publier".
    * **Front-end (React) :**
        1. Récupère le jeton d'authentification de l'administrateur.
        2. Rassemble les données du formulaire.
        3. Envoie une requête `POST /api/articles` au back-end, avec les données dans le corps de la requête et le jeton
           dans les en-têtes.
    * **Back-end (Symfony) :**
        1. Reçoit la requête.
        2. Vérifie que le jeton d'authentification est valide et que l'utilisateur a le rôle `Administrateur`.
        3. Valide les données (ex: le titre ne doit pas être vide).
        4. Enregistre le nouvel article dans la base de données (PostgreSQL).
        5. **Important :** Invalide le cache de la liste des articles (car elle a changé).
        6. Renvoie le nouvel article créé au format JSON avec un code 201 Created.
    * **Front-end (React) :**
        1. Reçoit la confirmation.
        2. Redirige l'administrateur vers la page du nouvel article ou la liste des articles.

##### Étape 3 : Créer le diagramme d'architecture

```plantuml
@startuml
!theme vibrant

package "Client" {
  [Navigateur Web\n(React / Next.js)] as Front
}

package "Serveur" {
  [API Blog\n(Symfony)] as Back
  database "Données Blog\n(PostgreSQL)" as DB
  database "Cache\n(Redis)" as Cache
}

Front ..> Back : Requêtes HTTP\n(API REST en JSON)

Back --> DB : Lit/Écrit les articles,\nutilisateurs, commentaires
Back ..> Cache : Cache les requêtes fréquentes\n(ex: liste d'articles)

@enduml
```

### Auto-évaluation

Testez vos connaissances ! C'est un excellent moyen de vous assurer que les concepts clés sont bien en place avant de
passer à la suite.

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Dans notre architecture, quel est le rôle principal de Symfony ?
   a) Gérer l'affichage des pages web et les interactions utilisateur.
   b) Fournir une API REST pour exposer la logique métier et les données.
   c) Stocker les données de manière permanente.
   d) Accélérer les requêtes en gardant les données en mémoire.

2. Comment le front-end (React) et le back-end (Symfony) communiquent-ils ?
   a) En accédant directement à la même base de données.
   b) En s'échangeant des fichiers sur le serveur.
   c) Via des requêtes HTTP vers une API REST, en utilisant le format JSON.
   d) Via le cache Redis.

3. Quel est l'avantage principal d'utiliser Redis dans notre stack ?
   a) Garantir la sécurité des mots de passe.
   b) Stocker de grandes quantités de données de manière fiable.
   c) Améliorer les performances en réduisant le temps de réponse pour les données fréquemment consultées.
   d) Construire l'interface utilisateur.

**Questions ouvertes**

4. Avec vos propres mots, réexpliquez l'analogie du restaurant pour décrire l'architecture full-stack. Qui est le
   client, le serveur, la cuisine, le garde-manger et le comptoir rapide ?
5. Pourquoi est-il intéressant d'avoir une architecture "découplée" ? Citez au moins deux avantages.

</tab>
<tab title="Réponses">

1.  **b) Fournir une API REST pour exposer la logique métier et les données.** Symfony est notre back-end, sa mission est de traiter les demandes et de préparer les données.
2.  **c) Via des requêtes HTTP vers une API REST, en utilisant le format JSON.** C'est le "langage commun" que nous avons défini.
3.  **c) Améliorer les performances en réduisant le temps de réponse pour les données fréquemment consultées.** Redis est notre solution de cache pour la rapidité.
4.  Le **client** est le consommateur dans le restaurant. Le **serveur** (au sens de "waiter") est le front-end **React** qui prend la commande. La **cuisine** est le back-end **Symfony** qui prépare le plat. Le **garde-manger** est la base de données **PostgreSQL** où sont stockés les ingrédients. Le **comptoir rapide** est le cache **Redis** pour les ingrédients les plus courants.
5.  Deux avantages d'une architecture découplée :
    *   **Flexibilité** : L'API peut servir différents types de clients (web, mobile...).
    *   **Collaboration** : Les équipes front-end et back-end peuvent travailler en parallèle plus facilement.
    *   (Autres réponses valides : spécialisation des technologies, scalabilité indépendante des composants).

</tab>
</tabs>

### Conclusion

Félicitations ! Vous avez terminé ce premier module. Ce n'était peut-être que de la théorie, mais une théorie absolument
fondamentale. Vous avez maintenant une vision claire du "pourquoi" et du "comment" de notre projet.

Vous avez compris que construire une application moderne, c'est assembler des briques spécialisées et les faire
communiquer intelligemment. Vous savez que Symfony sera notre puissante cuisine, React notre élégante salle de
restaurant, et que l'API REST sera notre langage commun pour que tout fonctionne en harmonie.

Dans le prochain module, nous allons retrousser nos manches et commencer à construire la cuisine. Nous allons installer
Symfony, découvrir sa structure et préparer le terrain pour la suite. La théorie c'est bien, mais le code, c'est encore
mieux !

### Projets pour s'entraîner

Même sans coder, vous pouvez déjà vous entraîner à penser comme un architecte.

* **Niveau Débutant : La To-Do List**
    * **Objectif** : Dessinez l'architecture d'une simple application de To-Do List.
    * **Piste technique** : Listez les actions possibles (créer une tâche, la marquer comme faite, la supprimer). Pour
      chaque action, décrivez la requête API qui serait envoyée (ex: `POST /api/tasks`, `DELETE /api/tasks/{id}`).

* **Niveau Intermédiaire : Le Carnet de Contacts**
    * **Objectif** : Concevez l'architecture d'un carnet de contacts (nom, prénom, email, téléphone).
    * **Piste technique** : Pensez aux relations. Un contact peut avoir plusieurs numéros de téléphone. Comment
      représenteriez-vous cela dans votre API ? Dessinez le diagramme de séquence pour l'ajout d'un nouveau contact.

* **Niveau Avancé : Le Mini Site E-commerce**
    * **Objectif** : Élaborez l'architecture d'un site e-commerce très simple avec des produits et un panier.
    * **Piste technique** : Pensez aux différents flux : afficher les produits, ajouter un produit au panier, voir le
      panier. Comment gérer le panier ? Est-ce qu'il doit être stocké en base de données tout de suite ou peut-il être
      géré côté front-end ou dans Redis ? Justifiez votre choix. Créez un diagramme de composants et un diagramme de
      séquence pour le flux "ajouter au panier".