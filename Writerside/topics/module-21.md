# Module 21 : Profiling & tuning (Blackfire, Xdebug)

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** ce qu'est le profiling et pourquoi il est essentiel pour l'optimisation des performances.
* **Installer et configurer** un outil de profiling comme Xdebug ou Blackfire dans un environnement de développement
  Docker.
* **Générer** un profil de performance pour une requête spécifique de votre application Symfony.
* **Analyser** un graphe d'appels (call graph) pour identifier les fonctions les plus coûteuses en temps CPU et en
  mémoire.
* **Appliquer** des techniques d'optimisation ciblées basées sur les résultats du profiling.

### Introduction : La visite de l'expert en efficacité

Imaginez que la productivité de votre usine de fabrication de voitures a baissé. Vous pourriez essayer de deviner le
problème : "Changeons cette machine !", "Engageons plus d'ouvriers !". C'est ce qu'on appelle l'**optimisation
prématurée**, et c'est souvent une perte de temps et d'argent.

La bonne approche ? Vous engagez un **expert en efficacité**. Il ne devine pas. Il vient avec des chronomètres, des
caméras, et il **mesure** chaque étape du processus. Il va vous produire un rapport détaillé : "L'assemblage des portes
prend 30% du temps total. Et sur cette étape, c'est le serrage du boulon 7 qui prend 80% du temps de l'assemblage."
Maintenant, vous savez *exactement* où concentrer vos efforts pour obtenir le plus grand gain de performance.

Un **profileur** comme Blackfire ou Xdebug est cet expert en efficacité pour votre code. Il s'attache à votre
application et enregistre le parcours exact de chaque requête, en mesurant le temps passé et la mémoire consommée par
chaque fonction. Le rapport qu'il génère (le **graphe d'appels**) est la carte qui vous mènera directement au goulot
d'étranglement.

> "Premature optimization is the root of all evil." - Donald Knuth

### L'essentiel : Identifier les goulots d'étranglement avec Xdebug et la barre de débogage

Pour commencer, le profileur intégré de Symfony, qui s'appuie sur Xdebug, est un excellent point de départ et est plus
facile à mettre en place.

#### 1. Activer Xdebug dans notre environnement Docker

Nous devons modifier le `Dockerfile` de notre service `backend` pour installer et activer l'extension Xdebug.

<procedure title="Activer Xdebug pour le profiling">
    <step>
        <b>Installer Xdebug</b> : Ajoutez <code>xdebug</code> à la liste des extensions PHP installées dans le <code>Dockerfile</code> de Symfony.
        
<code-block lang="docker">
        # Dans Dockerfile du projet bloggy
        # ...
        RUN pecl install xdebug && docker-php-ext-enable xdebug
        # ...
        
</code-block>
    
</step>
    <step>
        <b>Configurer Xdebug</b> : Créez un fichier de configuration pour Xdebug. Créez un dossier <code>docker/php/</code> dans votre projet Symfony, et à l'intérieur, un fichier <code>xdebug.ini</code>.
        <code-block lang="ini">
        ; docker/php/xdebug.ini
        [xdebug]
        xdebug.mode = profile
        xdebug.output_dir = /app/var/xdebug
        xdebug.start_with_request = trigger
        </code-block>
        <ul>
            <li><code>mode=profile</code> : On active le mode profiling.</li>
            <li><code>output_dir</code> : Le dossier où Xdebug écrira les fichiers de profil.</li>
            <li><code>start_with_request=trigger</code> : Xdebug ne profilera pas toutes les requêtes (ce qui serait trop lent), mais seulement celles où on le lui demande.</li>
        </ul>
    </step>
    <step>
        <b>Monter la configuration dans le conteneur</b> : Modifiez le service <code>backend</code> dans votre <code>docker-compose.yml</code> pour monter ce fichier de configuration.
        <code-block lang="yaml">
        # docker-compose.yml
        # ...
        backend:
          build:
            context: ./bloggy
          volumes:
            - ./bloggy:/app
            # On ajoute le montage du fichier .ini
            - ./bloggy/docker/php/xdebug.ini:/usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini
          # ...
        </code-block>
    </step>
    <step>
        Reconstruisez et relancez vos conteneurs : <code>docker-compose up -d --build</code>. Xdebug est maintenant actif.
    </step>
</procedure>

#### 2. Générer et analyser un profil

Grâce au profileur Symfony, c'est très simple.

1. Naviguez sur une page de votre application Symfony (ex: la documentation API à `/api`).
2. Dans la barre de débogage en bas, vous verrez une nouvelle icône pour Xdebug.
3. Cliquez sur le lien "Profiler" à côté de cette icône. Symfony va recharger la page en ajoutant le déclencheur
   nécessaire pour que Xdebug enregistre un profil.
4. Vous serez redirigé vers la page du profileur Symfony, sur l'onglet "Performance".

Vous y verrez un **flamegraph**. C'est une visualisation du graphe d'appels. Chaque barre représente un appel de
fonction.

* **La largeur de la barre** représente le temps total passé dans cette fonction (y compris les fonctions qu'elle
  appelle).
* **L'axe Y** représente la pile d'appels (les fonctions en bas appellent celles qui sont au-dessus).

En survolant les barres les plus larges en haut du graphe, vous identifierez immédiatement les fonctions qui consomment
le plus de temps.

#### Exercice 1 : Profiler une requête API

**Énoncé** :

1. Assurez-vous que Xdebug est bien configuré.
2. Utilisez votre client API (Postman/Insomnia) pour faire une requête `GET /api/articles`.
3. Dans la barre de débogage de Symfony (accessible via le lien dans les en-têtes de la réponse, ou en allant sur
   `/_profiler`), trouvez le profil de cette requête.
4. Générez un profil de performance pour cette requête.
5. Analysez le graphe : quelle partie du code semble prendre le plus de temps ? (Ex: la connexion à la base de données,
   la sérialisation, etc.).

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">
L'analyse du graphe est subjective, mais vous devriez observer un schéma typique :

1. Une grande partie du temps est passée dans le **Kernel de Symfony** qui gère la requête.
2. Une autre partie significative sera dans les appels à **Doctrine**, notamment `findAll()` et l'**hydratation** (la
   transformation des données brutes de la BDD en objets Entité).
3. Enfin, une partie sera consacrée au **Serializer** de Symfony, qui transforme les objets Entité en JSON.

Cette analyse vous montre que pour une simple liste, les goulots d'étranglement potentiels sont l'accès à la base de
données et le traitement des objets. Si la requête est lente, c'est sur ces points qu'il faudra travailler (ex: ajouter
un cache, optimiser la requête Doctrine, utiliser des groupes de sérialisation plus légers).
</tab>
</tabs>

### Pour aller plus loin : Blackfire, le profiling de production

Xdebug est fantastique pour le développement, mais il est trop lourd pour être utilisé en production. **Blackfire** est
un service de profiling conçu pour être léger et utilisable sur des serveurs de production.

Il fonctionne différemment :

* C'est un service SaaS (Software as a Service).
* On installe une petite "sonde" (agent) sur le serveur.
* On utilise une extension de navigateur pour déclencher un profilage.
* Le rapport est envoyé à blackfire.io et présente des visualisations beaucoup plus riches et des recommandations
  automatiques.

Blackfire peut comparer des profils, exécuter des scénarios de test de performance, et s'intégrer à votre CI/CD pour
éviter les régressions de performance. C'est l'outil de choix pour l'optimisation professionnelle.

### TP : Identifier et corriger une boucle lente

**Énoncé :**

L'objectif est de simuler un problème de performance courant (la fameuse "boucle N+1") et de le résoudre en s'aidant du
profileur.

1. **Étape 1 : Créer le problème.**
    * Dans votre `ArticleRepository`, créez une méthode `findAllWithCategoryName()`.
    * À l'intérieur, *ne faites pas de jointure*. Faites un `findAll()` classique.
    * Dans votre contrôleur (ou une commande), bouclez sur les articles et, **à l'intérieur de la boucle**, appelez
      `$article->getCategory()->getName()`.
    * Créez un endpoint d'API qui utilise cette logique pour retourner la liste des articles avec le nom de leur
      catégorie.
    * **Le problème** : Pour 20 articles, vous ferez 1 requête pour lister les articles, puis 20 requêtes pour récupérer
      chaque catégorie une par une. C'est le problème N+1.

2. **Étape 2 : Profiler et identifier.**
    * Profilez ce nouvel endpoint avec Xdebug/Symfony Profiler.
    * Allez dans l'onglet "Doctrine" du profileur. Vous devriez voir un avertissement et la liste des 21 requêtes SQL
      exécutées.
    * Dans le flamegraph de l'onglet "Performance", vous devriez voir que beaucoup de temps est passé dans des appels
      répétés à la base de données.

3. **Étape 3 : Corriger le problème.**
    * Modifiez votre méthode `findAllWithCategoryName()` dans `ArticleRepository`.
    * Utilisez le Query Builder pour ajouter une jointure et un `addSelect` afin que Doctrine récupère les catégories en
      une seule requête.
    * La requête devrait ressembler à : `->createQueryBuilder('a')->addSelect('c')->join('a.category', 'c')`.

4. **Étape 4 : Valider la correction.** {collapsible="true"}
    * Reprofilez le même endpoint.
    * Vérifiez dans l'onglet "Doctrine" qu'il n'y a plus qu'une seule requête SQL.
    * Comparez le temps d'exécution total dans le profileur. Il devrait être significativement plus bas.

#### Correction TP : Identifier et corriger une boucle lente {collapsible="true"}


##### Étape 1 : Le code problématique

```php
// Dans un contrôleur de test
#[Route('/api/articles-slow')]
public function listSlow(ArticleRepository $articleRepository): JsonResponse
{
    $articles = $articleRepository->findAll(); // Pas de jointure !
    $data = [];
    foreach ($articles as $article) {
        $data[] = [
            'title' => $article->getTitle(),
            // Ceci déclenche une requête SQL pour chaque article !
            'category' => $article->getCategory()->getName(), 
        ];
    }
    return $this->json($data);
}
```

##### Étape 2 : L'analyse

En profilant cette route, l'onglet Doctrine du profileur Symfony affichera quelque chose comme :

```
21 total queries
SELECT ... FROM article
SELECT ... FROM category WHERE id = ?
SELECT ... FROM category WHERE id = ?
... (x20)
```

##### Étape 3 : Le code corrigé

```php
// src/Repository/ArticleRepository.php
public function findAllWithCategoryName(): array
{
    return $this->createQueryBuilder('a')
        ->addSelect('c') // On dit à Doctrine de charger aussi l'objet Catégorie
        ->join('a.category', 'c')
        ->getQuery()
        ->getResult();
}
```

**Le contrôleur utilise maintenant la nouvelle méthode :**

```php
#[Route('/api/articles-fast')]
public function listFast(ArticleRepository $articleRepository): JsonResponse
{
    $articles = $articleRepository->findAllWithCategoryName(); // Requête optimisée
    $data = [];
    foreach ($articles as $article) {
        $data[] = [
            'title' => $article->getTitle(),
            // Ne déclenche plus de requête, la catégorie est déjà chargée
            'category' => $article->getCategory()->getName(),
        ];
    }
    return $this->json($data);
}
```

##### Étape 4 : La validation

Le profileur pour la route `/api/articles-fast` montrera maintenant :

```
1 total query
SELECT ... FROM article ... JOIN category ...
```

Le temps d'exécution sera drastiquement réduit. Vous venez de faire une optimisation basée sur des données, et non sur
des suppositions !


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Qu'est-ce qu'un "goulot d'étranglement" (bottleneck) en performance applicative ?
    - Un bug qui fait planter l'application.
    - Une faille de sécurité.
    - La partie du code qui consomme de manière disproportionnée les ressources (temps CPU, mémoire) et ralentit
      l'ensemble du processus.
    - Une mauvaise indentation du code.

2. Le problème de performance "N+1" dans un ORM comme Doctrine se produit lorsque :
    - On fait une requête qui retourne N+1 résultats.
    - On fait 1 requête pour lister N entités, puis N requêtes supplémentaires pour charger une relation pour chacune de
      ces entités.
    - Le serveur met N+1 secondes à répondre.
    - Il faut N+1 développeurs pour corriger un bug.

3. Dans un "flamegraph" généré par un profileur, une barre très large signifie généralement que la fonction
   correspondante...
    - Contient beaucoup de lignes de code.
    - Est la fonction qui a été appelée en premier.
    - A consommé beaucoup de temps (directement ou via les fonctions qu'elle a appelées).
    - A été écrite par un développeur senior.

**Questions ouvertes**

4. Pourquoi est-il généralement déconseillé de profiler en permanence en environnement de développement ?
5. Vous avez identifié une fonction lente grâce à un profileur. Quelle devrait être votre toute première étape avant de
   commencer à la modifier pour l'optimiser ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** La partie du code qui consomme de manière disproportionnée les ressources (temps CPU, mémoire)
   et ralentit l'ensemble du processus.
2. **Réponse correcte :** On fait 1 requête pour lister N entités, puis N requêtes supplémentaires pour charger une
   relation pour chacune de ces entités.
3. **Réponse correcte :** A consommé beaucoup de temps (directement ou via les fonctions qu'elle a appelées).

**Réponses aux questions ouvertes**

4. Le profiling a un coût de performance non négligeable. Des outils comme Xdebug en mode profiling ralentissent
   considérablement l'exécution de chaque requête car ils doivent enregistrer chaque appel de fonction. L'activer en
   permanence rendrait l'environnement de développement très lent et frustrant. C'est pourquoi on l'active "à la
   demande" (`start_with_request=trigger`) uniquement lorsqu'on souhaite analyser une requête spécifique.

5. La toute première étape est d'**écrire un test (unitaire ou d'intégration) qui mesure la performance actuelle de
   cette fonction**. Ce test servira de "benchmark". Il vous permettra de valider objectivement que vos modifications
   apportent bien un gain de performance et, surtout, qu'elles n'ont pas introduit de régression fonctionnelle (
   c'est-à-dire qu'elles n'ont pas cassé la logique de la fonction).

</tab>
</tabs>

### Conclusion

Vous êtes maintenant équipé de lunettes à rayons X pour voir à l'intérieur de votre application. Vous ne vous contentez
plus d'écrire du code qui fonctionne, vous écrivez du code dont vous pouvez **prouver** l'efficacité. Le profiling est
la compétence qui sépare l'artisanat de l'ingénierie. Vous savez comment chasser les goulots d'étranglement, comment
optimiser vos requêtes de base de données, et comment prendre des décisions d'optimisation basées sur des données
concrètes.

Notre application est maintenant rapide, et nous savons pourquoi elle l'est. Mais est-ce que notre approche des tests
est la plus efficace ? Les tests unitaires sont excellents, les tests E2E sont puissants, mais il existe une autre
philosophie qui peut transformer la manière dont nous concevons nos fonctionnalités : le Behavior-Driven Development (
BDD). Dans le prochain module, nous allons explorer comment décrire le comportement de notre application en langage
quasi naturel avec Behat.

### Projets pour s'entraîner

* **Niveau Débutant : Profiler le front-end**
    * **Objectif** : Se familiariser avec les outils de profiling du navigateur.
    * **Piste technique** : Dans votre application Next.js, ouvrez les outils de développement Chrome et allez dans
      l'onglet "Performance". Cliquez sur "Record" et interagissez avec votre page (clics, etc.). Arrêtez
      l'enregistrement. Analysez le "flame chart" pour voir où le navigateur passe le plus de temps (scripting,
      rendering, painting...).

* **Niveau Intermédiaire : Optimiser la sérialisation**
    * **Objectif** : Comprendre l'impact de la sérialisation sur la performance.
    * **Piste technique** : Créez un endpoint API Platform qui retourne une entité avec de nombreuses relations
      complexes, sans utiliser de groupes de sérialisation. Profilez-le. Ensuite, ajoutez des groupes de sérialisation
      très stricts pour n'exposer que le strict minimum. Reprofilez et comparez le temps passé dans le `Serializer` de
      Symfony. La différence devrait être notable.

* **Niveau Avancé : Utiliser le cache de second niveau de Doctrine**
    * **Objectif** : Découvrir une technique de cache avancée.
    * **Piste technique** : Certaines données (comme les catégories) changent très rarement. Renseignez-vous sur le "
      Second Level Cache" (SLC) de Doctrine. Configurez-le pour mettre en cache les requêtes pour l'entité `Category` en
      utilisant Redis. Profilez une requête qui récupère un article et sa catégorie. La première fois, vous verrez un
      appel SQL pour la catégorie. Les fois suivantes, Doctrine devrait récupérer la catégorie directement depuis le
      cache (Redis), sans toucher à la base de données.