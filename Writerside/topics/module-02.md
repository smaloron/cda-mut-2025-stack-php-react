# Module 2 : Symfony : structure et démarrage

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Installer** un nouveau projet Symfony en utilisant Composer.
* **Naviguer** dans l'arborescence des fichiers et dossiers d'un projet Symfony.
* **Expliquer** le rôle des répertoires les plus importants (`public`, `src`, `config`, `var`...).
* **Configurer** les variables d'environnement de base de votre application via le fichier `.env`.
* **Lancer** le serveur de développement local pour visualiser votre application.

### Introduction : Le plan de travail d'un artisan

Imaginez un ébéniste dans son atelier. Pour être efficace, il ne laisse pas ses outils traîner n'importe où. Les ciseaux
sont dans un tiroir, les scies accrochées au mur, les vis dans des casiers étiquetés. Chaque chose a sa place. Cette
organisation lui permet de trouver instantanément ce dont il a besoin et de se concentrer sur son art : la création de
meubles.

Un projet Symfony, c'est exactement comme cet atelier bien rangé. Symfony vous impose une structure de dossiers, un "
plan de travail" standardisé. Au début, cela peut sembler rigide, mais vous réaliserez très vite que c'est un gain de
temps phénoménal. Vous (et n'importe quel autre développeur Symfony dans le monde) saurez précisément où chercher un
contrôleur, où modifier une configuration, où se trouve un template.

Dans ce module, nous allons devenir les artisans de notre application. Nous allons d'abord créer notre atelier (le
projet Symfony), puis en faire le tour pour comprendre l'emplacement et l'utilité de chaque outil.

### L'essentiel : De la création à la première page

#### 1. Créer son premier projet Symfony

Comment passe-t-on d'une idée à un projet concret ? Dans le monde PHP, notre meilleur ami pour cela s'appelle **Composer
**.

* **Analogie : Composer, votre chef de chantier**
  Imaginez que vous construisiez une maison en kit. Composer est le chef de chantier qui lit la notice (votre demande),
  va chercher toutes les bonnes pièces préfabriquées (les "paquets" ou "dépendances") et les assemble pour vous livrer
  la structure de base de la maison.

Pour créer notre projet, nous allons utiliser une seule commande. Elle va dire à Composer de télécharger le "squelette"
d'une application web Symfony et de l'installer.

<procedure title="Installation d'un projet Symfony">
    <p>Ouvrez votre terminal, naviguez jusqu'au répertoire où vous stockez vos projets (par exemple <code>~/projects</code>) et exécutez la commande suivante :</p>
    <step>
        Exécutez la commande de création :
        <code-block lang="bash">
        composer create-project symfony/website-skeleton bloggy
        </code-block>
        <ul>
            <li><code>create-project</code> : C'est l'action que nous demandons à Composer.</li>
            <li><code>symfony/website-skeleton</code> : C'est le "kit" que nous voulons. Il contient Symfony ainsi qu'un ensemble de paquets utiles pour un site web traditionnel.</li>
            <li><code>bloggy</code> : C'est le nom du dossier que Composer va créer pour notre projet. Vous pouvez le changer !</li>
        </ul>
    </step>
    <step>
        Patientez pendant l'installation. Composer télécharge tous les paquets nécessaires et configure le projet. Cela peut prendre une minute ou deux.
    </step>
    <step>
        Une fois l'installation terminée, naviguez dans le nouveau répertoire :
        <code-block lang="bash">
        cd bloggy
        </code-block>
        <p>Félicitations, votre projet Symfony est créé !</p>
    </step>
</procedure>

#### 2. La carte de la ville : l'arborescence d'un projet Symfony

Maintenant que notre "atelier" est monté, explorons-le. Ouvrez le dossier `bloggy` dans votre éditeur de code préféré.
Vous y verrez plusieurs dossiers et fichiers. Ne soyez pas intimidé ! La plupart du temps, vous ne travaillerez que dans
2 ou 3 de ces dossiers.

Voici les plus importants à connaître :

* `public/` : La porte d'entrée de votre application.
    * **Analogie** : C'est le hall d'accueil de votre entreprise. C'est la seule partie directement accessible depuis l'
      extérieur (le web). Tous les fichiers qui doivent être accessibles publiquement (images, CSS, JavaScript) se
      trouvent ici. Il contient aussi le fichier le plus important : `index.php`, le contrôleur frontal qui intercepte *
      *toutes** les requêtes.
* `src/` : Le cœur de votre logique, votre code.
    * **Analogie** : Ce sont les bureaux et les ateliers de production. C'est ici que vous passerez 90% de votre temps.
      Votre code métier (contrôleurs, entités, services...) vit ici. C'est la zone "privée" de l'application.
* `config/` : Le panneau de contrôle.
    * **Analogie** : C'est la salle des machines. C'est ici que vous configurez le comportement de votre application et
      de ses composants (les "bundles"). On y définit les routes, la sécurité, l'accès à la base de données, etc.
* `templates/` : L'atelier de décoration.
    * **Analogie** : C'est le studio de design où sont créées les maquettes visuelles. Ce dossier contient les fichiers
      HTML (généralement avec le moteur de templates Twig) qui seront utilisés pour rendre l'interface de votre
      application. Dans notre cas, comme React gérera le front, ce dossier sera moins utilisé, mais il reste important.
* `var/` : L'entrepôt temporaire.
    * **Analogie** : C'est la zone de stockage temporaire de l'atelier. Symfony y écrit ses fichiers de cache (
      `var/cache`) et ses journaux d'événements (`var/log`). Vous n'avez quasiment jamais besoin de modifier quoi que ce
      soit ici, mais c'est utile pour le débogage.

Voici comment une requête arrive et est traitée par cette structure :

```plantuml
@startuml
!theme vibrant

package "Structure du Projet Symfony" {
    folder "public" {
        [index.php] as Index
    }
    folder "src" {
        [Controller]
    }
    folder "config" {
        [routes.yaml]
    }
}

cloud "Internet" as Web
actor "Utilisateur" as User

User -> Web
Web -> Index : Requête HTTP (ex: /accueil)

group "Traitement par Symfony"
    Index -> [routes.yaml] : "Qui gère la route /accueil ?"
    [routes.yaml] --> Controller : "C'est la méthode `home()` de `AccueilController` !"
    Controller -> Controller : Exécute la logique métier
    Controller --> Index : Renvoie une Réponse HTTP
end

Index --> Web : Réponse HTTP
Web -> User : Affiche la page

@enduml
```

##### Exercice 1 : Ranger les outils

**Énoncé** : Pour chacun des fichiers suivants, indiquez dans quel dossier principal (`public`, `src`, `config`,
`templates`, `var`) vous vous attendriez à le trouver.

1. `ProductController.php` (une classe qui gère l'affichage des produits)
2. `logo.svg` (le logo de votre site)
3. `doctrine.yaml` (le fichier de configuration de la base de données)
4. `homepage.html.twig` (le template de la page d'accueil)
5. `dev.log` (un fichier qui trace les erreurs en environnement de développement)

###### Correction exercice 1 {collapsible='true'}

1. `ProductController.php` -> `src/` (dans un sous-dossier `Controller`). C'est du code PHP qui contient la logique de
   l'application.
2. `logo.svg` -> `public/`. C'est un fichier image qui doit être directement accessible par le navigateur.
3. `doctrine.yaml` -> `config/`. C'est un fichier de configuration pour un bundle (Doctrine).
4. `homepage.html.twig` -> `templates/`. C'est un fichier de template pour l'affichage.
5. `dev.log` -> `var/`. C'est un fichier de log, généré par l'application.

#### 3. Le cœur de la configuration : le fichier `.env`

Dans le dossier racine de votre projet, vous trouverez un fichier très spécial : `.env`.

* **Analogie : Le tableau de bord de votre voiture**
  Le fichier `.env` est comme le tableau de bord de votre application. Il contient des "boutons" et des "cadrans" qui
  vous permettent de modifier rapidement les réglages de base sans avoir à plonger dans le moteur. Par exemple : les
  identifiants de la base de données, la clé secrète de l'application, l'adresse du serveur mail, etc.

Ces variables sont spécifiques à l'environnement sur lequel l'application tourne (votre machine, le serveur de test, la
production...). C'est pourquoi le fichier qui les contient réellement, `.env.local`, ne doit **jamais** être envoyé sur
un dépôt Git.

<warning title="Bonne pratique de sécurité">
Le fichier <code>.env</code> sert de modèle. Lorsque vous démarrez un projet, vous devez le copier en <code>.env.local</code> pour y mettre vos propres valeurs (identifiants de base de données, clés d'API...). Le fichier <code>.gitignore</code> de Symfony est déjà configuré pour ignorer <code>.env.local</code>. Ne le modifiez jamais !
</warning>

Voici un extrait du fichier `.env` par défaut :

```dotenv
# .env

# In all environments, the following files are loaded if they exist,
# the latter taking precedence over the former:
#
#  * .env                contains default values for the environment variables
#  * .env.local          uncommitted file with local overrides
#  * .env.$APP_ENV       committed environment-specific defaults
#  * .env.$APP_ENV.local uncommitted environment-specific overrides
#
# Real environment variables win over .env files.
#
# DO NOT DEFINE PRODUCTION SECRETS IN THIS FILE NOR IN ANY OTHER COMMITTED FILES.

###> symfony/framework-bundle ###
APP_ENV=dev
APP_SECRET=b715a31a7374b33b762512117562a0d9
###< symfony/framework-bundle ###

###> doctrine/doctrine-bundle ###
# Format described at https://www.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html#connecting-using-a-url
# IMPORTANT: You MUST configure your server version, either here or in config/packages/doctrine.yaml
DATABASE_URL="postgresql://app:!ChangeMe!@127.0.0.1:5432/app?serverVersion=16&charset=utf8"
###< doctrine/doctrine-bundle ###
```

#### 4. Allumage ! Lancer le serveur de développement

Notre atelier est prêt, il est temps de mettre le courant. Symfony est livré avec son propre serveur web local, optimisé
pour le développement. C'est extrêmement pratique pour tester votre application rapidement.

Pour le lancer, vous avez besoin du binaire `symfony`. Il est recommandé de l'installer globalement sur votre machine,
mais le projet `website-skeleton` en contient une version dans le dossier `bin/`.

<procedure title="Démarrer le serveur local">
    <step>
        Assurez-vous d'être dans le dossier racine de votre projet (`bloggy`).
    </step>
    <step>
        Exécutez la commande suivante. Si vous n'avez pas installé le CLI Symfony globalement, utilisez <code>php bin/console ...</code>. Le plus simple reste d'installer le <a href="https://symfony.com/download">CLI Symfony</a>.
        <code-block lang="bash">
        symfony server:start
        </code-block>
    </step>
    <step>
        Le terminal devrait vous afficher un message de succès, vous indiquant l'adresse sur laquelle le serveur est accessible, généralement <a href="http://127.0.0.1:8000">http://127.0.0.1:8000</a>.
        <code-block lang="text">
         [OK] Server listening on http://127.0.0.1:8000
        </code-block>
    </step>
    <step>
        Ouvrez cette adresse dans votre navigateur. Vous devriez voir la page d'accueil par défaut de Symfony. C'est la preuve que tout est correctement installé !
    </step>
    <step>
        Pour arrêter le serveur, retournez dans votre terminal et pressez <code>Ctrl+C</code> ou utilisez la commande <code>symfony server:stop</code>.
    </step>
</procedure>

### Pour aller plus loin : Le Modèle-Vue-Contrôleur (MVC)

La structure de dossiers de Symfony n'a pas été choisie au hasard. Elle est conçue pour implémenter un "design
pattern" (un modèle de conception) très célèbre et éprouvé : le **MVC (Modèle-Vue-Contrôleur)**.

* **Analogie : Le trio gagnant du restaurant**
  Revenons à notre restaurant. Le processus de commande peut se décomposer en trois rôles distincts :
    1. **Le Contrôleur (Controller)** : C'est le **maître d'hôtel**. Il reçoit la demande du client (`Request`), la
       comprend et la transmet aux bonnes personnes. Il ne cuisine pas et ne décore pas l'assiette. Il orchestre.
    2. **Le Modèle (Model)** : C'est le **chef cuisinier avec son livre de recettes**. Il contient toute la logique et
       l'accès aux "ingrédients" (les données). Il sait comment créer un "plat" (un objet `User` ou `Product`), comment
       le modifier, comment le récupérer dans le garde-manger (la base de données).
    3. **La Vue (View)** : C'est le **décorateur qui dresse l'assiette**. Il prend les données préparées par le Modèle
       et les met en forme pour qu'elles soient présentables au client. Il ne se préoccupe pas de la recette, seulement
       de l'apparence finale.

Dans Symfony, cela se traduit ainsi :

* **Controller** -> Les classes dans `src/Controller/`.
* **Model** -> Principalement les entités Doctrine dans `src/Entity/` et les services dans `src/Service/` ou
  `src/Repository/`.
* **View** -> Les fichiers de templates dans `templates/`.

```plantuml
@startuml
!theme vibrant

rectangle "Navigateur" as Browser
rectangle "Symfony" {
    rectangle "Controller" as C
    rectangle "Model\n(Entity, Repository)" as M
    rectangle "View\n(Template Twig)" as V
}
database "Base de données" as DB

Browser -> C : 1. Requête HTTP
C -> M : 2. Demande les données
M -> DB : 3. Interroge la BDD
DB --> M : 4. Renvoie les données brutes
M --> C : 5. Renvoie les objets (ex: liste de produits)
C -> V : 6. Passe les objets au template
V --> C : 7. Génère le HTML
C --> Browser : 8. Réponse HTTP (avec le HTML)

@enduml
```

Même si nous utiliserons React pour la Vue, le back-end Symfony suivra toujours cette logique. La seule différence est
qu'au lieu de renvoyer du HTML (étape 8), notre contrôleur renverra... du JSON !

### TP : Initialisation du projet "Bloggy"

Mettons en pratique tout ce que nous venons de voir en préparant le terrain pour notre future application de blog.

**Énoncé :**

1. **Étape 1 : Création du projet.**
   Créez un nouveau projet Symfony nommé `bloggy` en utilisant la commande Composer appropriée.
2. **Étape 2 : Exploration.**
   Une fois le projet créé, ouvrez-le et naviguez dans les dossiers. Trouvez et ouvrez les fichiers suivants pour vous
   familiariser avec leur contenu :
    * `public/index.php`
    * `config/routes.yaml`
    * `src/Controller/DefaultController.php` (ce fichier peut ne pas exister dans les versions récentes, ce n'est pas
      grave, l'idée est d'explorer `src/Controller/`)
    * `.env`
3. **Étape 3 : Configuration locale.**
   Créez une copie du fichier `.env` et nommez-la `.env.local`. Ouvrez `.env.local` et modifiez la ligne `DATABASE_URL`
   pour qu'elle corresponde à notre future base de données PostgreSQL. Même si nous ne l'utilisons pas encore, c'est une
   bonne habitude. Mettez la valeur suivante :
   `DATABASE_URL="postgresql://db_user:db_password@127.0.0.1:5432/bloggy_db?serverVersion=16&charset=utf8"`
4. **Étape 4 : Lancement.**
   Lancez le serveur de développement Symfony et vérifiez que vous pouvez accéder à la page d'accueil dans votre
   navigateur.

#### Correction TP : Initialisation du projet "Bloggy" {collapsible="true"}

##### Étape 1 : Création du projet

Dans votre terminal, vous deviez exécuter :

```bash
composer create-project symfony/website-skeleton bloggy
```

Puis, pour vous placer dans le bon dossier :

```bash
cd bloggy
```

##### Étape 2 : Exploration

Cette étape consistait simplement à ouvrir les fichiers pour voir à quoi ils ressemblent. Vous avez dû remarquer :

* `public/index.php` : Contient du code PHP qui "démarre" le noyau Symfony (le Kernel).
* `config/routes.yaml` : Peut être vide ou contenir une configuration pour les contrôleurs. Il montre comment les routes
  sont chargées.
* `src/Controller/...` : Vous y trouverez probablement un contrôleur d'exemple avec une route définie via un attribut
  PHP 8 (`#[Route('/')]`).
* `.env` : Contient toutes les variables de configuration par défaut.

##### Étape 3 : Configuration locale

1. Copiez le fichier `.env` et collez-le dans le même répertoire.
2. Renommez la copie en `.env.local`.
3. Ouvrez `.env.local` avec votre éditeur.
4. Trouvez la ligne commençant par `DATABASE_URL=`.
5. Remplacez toute la ligne par :
   ```dotenv
   DATABASE_URL="postgresql://db_user:db_password@127.0.0.1:5432/bloggy_db?serverVersion=16&charset=utf8"
   ```
   Cela prépare notre application à se connecter à une base de données PostgreSQL nommée `bloggy_db` avec l'utilisateur
   `db_user`.

##### Étape 4 : Lancement

Dans le terminal, à la racine du projet `bloggy`, lancez :

```bash
symfony server:start
```

Ouvrez l'URL fournie (ex: `http://127.0.0.1:8000`) dans votre navigateur. La page d'accueil de Symfony doit s'afficher,
confirmant que votre installation est un succès !

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle commande Composer utiliser pour créer un nouveau projet web Symfony nommé "my-project" ?
   a) `composer new symfony/skeleton my-project`
   b) `composer install symfony my-project`
   c) `composer create-project symfony/website-skeleton my-project`
   d) `symfony new my-project --full`

2. Dans quel répertoire devez-vous placer une classe PHP `OrderService` qui contient la logique métier pour gérer les
   commandes ?
   a) `config/`
   b) `public/`
   c) `src/`
   d) `var/`

3. Quel est le but du fichier `.env.local` ?
   a) Il contient les configurations pour l'environnement de production uniquement.
   b) Il surcharge les variables du fichier `.env` avec des valeurs spécifiques à votre machine locale et ne doit pas
   être versionné (commit).
   c) C'est une sauvegarde du fichier `.env`.
   d) Il liste toutes les dépendances du projet.

**Questions ouvertes**

4. Expliquez le rôle du dossier `public/` et pourquoi il est le seul dossier qui devrait être accessible directement
   depuis le web.
5. Décrivez avec vos propres mots le pattern MVC et comment il s'applique à la structure des dossiers de Symfony (quels
   dossiers correspondent à M, V et C).

</tab>
<tab title="Réponses">

1.  **c) `composer create-project symfony/website-skeleton my-project`**. C'est la commande standard pour démarrer avec le squelette web.
2.  **c) `src/`**. Tout votre code PHP (services, contrôleurs, entités...) va dans le dossier `src`.
3.  **b) Il surcharge les variables du fichier `.env` avec des valeurs spécifiques à votre machine locale et ne doit pas être versionné (commit).** C'est la clé pour gérer des configurations différentes entre développeurs et environnements.
4.  Le dossier `public/` est le "point d'entrée" de l'application. Il contient le contrôleur frontal (`index.php`) qui amorce Symfony, ainsi que les ressources publiques (CSS, JS, images). Il doit être le seul dossier accessible pour des raisons de sécurité : cela empêche les visiteurs d'accéder directement aux fichiers de configuration, au code source ou aux fichiers temporaires, qui sont situés en dehors de ce répertoire.
5.  Le pattern MVC (Modèle-Vue-Contrôleur) sépare les responsabilités d'une application en trois parties :
    *   **Modèle** : Gère les données et la logique métier. Dans Symfony, cela correspond principalement aux classes dans `src/Entity/` et `src/Repository/`.
    *   **Vue** : Gère la présentation des données à l'utilisateur. Dans Symfony, ce sont les fichiers dans `templates/`.
    *   **Contrôleur** : Fait le lien entre le Modèle et la Vue. Il reçoit les requêtes, demande les données au Modèle et les envoie à la Vue pour affichage. Dans Symfony, ce sont les classes dans `src/Controller/`.

</tab>
</tabs>

### Conclusion

Excellent travail ! Vous avez posé les fondations de votre première application Symfony. Vous n'avez pas encore écrit de
code métier, mais vous avez accompli des étapes cruciales : vous savez comment créer un projet, vous comprenez sa
structure, et vous êtes capable de lancer un serveur local. Vous avez maintenant une carte pour vous repérer dans la "
ville" Symfony.

Cette connaissance de la structure est ce qui distingue un développeur débutant d'un développeur qui commence à être à
l'aise avec un framework. C'est la base sur laquelle nous allons construire tout le reste.

Dans le prochain module, nous allons enfin commencer à créer quelque chose de visible. Nous allons allumer les fourneaux
de notre cuisine en créant nos premières routes et nos premiers contrôleurs. Préparez-vous à dire "Bonjour le monde" à
la manière de Symfony !

### Projets pour s'entraîner

* **Niveau Débutant : Répétition**
    * **Objectif** : Maîtriser la création de projet.
    * **Piste technique** : Supprimez le dossier `bloggy` et refaites le TP depuis le début. Essayez de le faire sans
      regarder la correction. La répétition est la clé de la maîtrise pour les commandes de base.

* **Niveau Intermédiaire : Variables d'environnement personnalisées**
    * **Objectif** : Comprendre le fonctionnement des variables d'environnement.
    * **Piste technique** : Dans un nouveau projet, ouvrez le fichier `.env` et ajoutez une nouvelle variable :
      `APP_AUTHOR="Votre Nom"`. Créez le fichier `.env.local` et surchargez cette variable avec
      `APP_AUTHOR="Mon Nom Local"`. Nous n'allons pas encore l'afficher, mais cet exercice vous habitue à manipuler la
      configuration.

* **Niveau Avancé : Exploration de la configuration**
    * **Objectif** : Se familiariser avec les fichiers de configuration.
    * **Piste technique** : Explorez le contenu du dossier `config/`. Ouvrez des fichiers comme `services.yaml`,
      `packages/framework.yaml`. Ne cherchez pas à tout comprendre, mais essayez de lire les commentaires et de deviner
      à quoi peuvent servir certaines de ces configurations. C'est un excellent moyen de développer votre curiosité.