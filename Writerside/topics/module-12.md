# Module 12 : CI/CD : GitHub Actions, Jenkins

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** les concepts d'Intégration Continue (CI) et de Déploiement Continu (CD).
* **Décrire** les différentes étapes d'un pipeline de CI/CD (test, build, push, deploy).
* **Écrire** un workflow simple avec GitHub Actions pour automatiser l'exécution des tests.
* **Configurer** un workflow pour construire automatiquement vos images Docker et les pousser vers un registre (Docker
  Hub).
* **Comprendre** comment un pipeline CI/CD peut déclencher un déploiement sur un orchestrateur.

### Introduction : La chaîne de montage de la cuisine centrale

Les grandes chaînes de restaurants ne laissent pas chaque chef improviser. Elles ont une **cuisine centrale** où les
nouvelles recettes sont développées, testées et validées. C'est une véritable chaîne de montage :

1. **Soumission de la recette (le `git push`)** : Un chef soumet une nouvelle idée.
2. **Contrôle qualité (l'Intégration Continue - CI)** : La recette passe par une série de tests automatisés.
    * *Vérification de la syntaxe* : La recette est-elle écrite dans le bon format ? (Linting)
    * *Test des ingrédients* : Chaque composant de la recette est-il bon ? (Tests unitaires)
    * *Test d'assemblage* : Le plat final est-il cohérent ? (Tests d'intégration)
      Si un seul test échoue, la recette est rejetée et renvoyée au chef.
3. **Mise en production (le Déploiement Continu - CD)** : Si tous les tests passent, la recette est validée.
    * *Empaquetage* : La recette est scellée dans un kit-repas standard (l'image Docker est construite).
    * *Distribution* : Le kit est envoyé à l'entrepôt central (l'image est poussée sur un registre comme Docker Hub).
    * *Mise à jour des menus* : L'entrepôt notifie tous les restaurants qu'un nouveau plat est disponible et qu'ils
      doivent le mettre au menu (le cluster est notifié de déployer la nouvelle image).

Ce processus automatisé, c'est le **CI/CD**. Il garantit que chaque changement dans votre code est testé, validé et
déployé de manière rapide, fiable et reproductible, éliminant les erreurs humaines.

### L'essentiel : Automatiser notre flux de travail avec GitHub Actions

**GitHub Actions** est la cuisine centrale intégrée directement dans GitHub. C'est un outil qui nous permet de définir
nos chaînes de montage (appelées **workflows**) dans de simples fichiers YAML.

#### 1. Les concepts de GitHub Actions

* **Workflow** : Le plan complet de la chaîne de montage. Un fichier YAML dans le dossier `.github/workflows/`.
* **Event** : Le déclencheur qui démarre la chaîne (ex: un `push` sur la branche `main`, une `pull request`).
* **Job** : Une grande étape de la chaîne (ex: "tester le back-end", "construire l'image front-end"). Les jobs peuvent
  s'exécuter en parallèle ou en série.
* **Step** : Une action individuelle à l'intérieur d'un job (ex: "cloner le code", "lancer les tests", "se connecter à
  Docker Hub").
* **Action** : Une commande réutilisable, souvent issue de la marketplace (ex: `actions/checkout@v3` pour cloner le
  code).

#### 2. Notre premier workflow : L'Intégration Continue (CI)

Créons un workflow qui exécute automatiquement les tests de notre back-end Symfony à chaque fois que quelqu'un pousse du
code.

<procedure title="Créer un workflow de CI">
    <step>
        Dans votre projet Symfony (<code>bloggy</code>), créez la structure de dossiers suivante :
        <code-block lang="text">
        .github/workflows/
        </code-block>
    </step>
    <step>
        À l'intérieur de <code>workflows</code>, créez un fichier <code>ci.yml</code>.
    </step>
    <step>
        Collez-y le contenu suivant :

<code-block lang="yaml">
        # .github/workflows/ci.yml
        name: Backend CI # Le nom du workflow

        # Déclencheurs : sur chaque push vers la branche main,
        # ou sur chaque ouverture/modification de Pull Request
        on:
          push:
            branches: [ "main" ]
          pull_request:
            branches: [ "main" ]
        
        jobs:
          # Le nom de notre job de test
          test-backend:
            # La machine virtuelle sur laquelle le job va tourner
            runs-on: ubuntu-latest
        
            steps:
              # Etape 1: Cloner le code du dépôt
              - name: Checkout code
                uses: actions/checkout@v3
        
              # Etape 2: Installer les dépendances PHP avec Composer
              - name: Install dependencies
                run: composer install --prefer-dist --no-progress
        
              # Etape 3: Lancer la suite de tests PHPUnit
              - name: Run tests
                run: ./bin/phpunit
</code-block>

</step>
    
<step>
        Commitez et poussez ce fichier sur votre dépôt GitHub. Allez dans l'onglet "Actions" de votre dépôt : vous verrez votre workflow s'exécuter !
    
</step>

</procedure>

Ce workflow simple est un filet de sécurité extraordinaire. Plus aucun code ne pourra être fusionné dans `main` sans que
les tests ne soient passés.

```plantuml
@startuml
!theme vibrant

actor Developer
participant "GitHub Repo" as Repo
participant "GitHub Actions" as GA

Developer -> Repo : git push
Repo -> GA : Déclenche le workflow "Backend CI"

box "Job: test-backend on Ubuntu VM" #LightBlue
    GA -> GA : Step 1: Checkout code
    GA -> GA : Step 2: composer install
    GA -> GA : Step 3: ./bin/phpunit
end box

alt Tests réussis
    GA --> Developer : Notifie succès (coche verte)
else Tests échoués
    GA --> Developer : Notifie échec (croix rouge)
end

@enduml
```

#### Exercice 1 : Ajouter un linter de code

**Énoncé** : Le "linting" est une analyse statique du code qui vérifie le respect des standards de style. C'est une
étape de CI très courante. Ajoutez une nouvelle étape à votre job `test-backend` qui lance un linter. Pour Symfony, on
peut utiliser `php-cs-fixer` ou simplement `symfony lint:yaml config/` pour vérifier les fichiers YAML.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

Il suffit d'ajouter une nouvelle étape (`- name: ...`) dans la section `steps` de votre job.

```yaml
# .github/workflows/ci.yml
# ... (début du fichier identique)
steps:
  - name: Checkout code
    uses: actions/checkout@v3

  - name: Install dependencies
    run: composer install --prefer-dist --no-progress

  # Nouvelle étape ajoutée ici
  - name: Lint YAML files
    run: symfony lint:yaml config/

  - name: Run tests
    run: ./bin/phpunit
```

Cette étape vérifiera la syntaxe de vos fichiers de configuration avant même de lancer les tests, ce qui peut faire
gagner du temps.

</tab>
</tabs>

### Pour aller plus loin : Construire et Pousser nos images Docker

Une fois que les tests sont passés, l'étape suivante de la chaîne est de "mettre en boîte" notre application,
c'est-à-dire de construire l'image Docker. Cette image sera ensuite stockée dans un **registre de conteneurs** (comme
Docker Hub, GitHub Container Registry, etc.), prête à être déployée.

Pour cela, nous allons créer un second workflow (ou un second job) qui s'exécutute uniquement lorsque le code est poussé
sur la branche `main`.

**Gestion des secrets** : Pour nous connecter à Docker Hub, nous avons besoin d'un nom d'utilisateur et d'un mot de
passe. Il ne faut **jamais** les écrire en clair dans le fichier de workflow ! On utilise les **Secrets** de GitHub.

1. Allez dans votre dépôt GitHub > Settings > Secrets and variables > Actions.
2. Créez deux secrets :
    * `DOCKERHUB_USERNAME`: votre nom d'utilisateur Docker Hub.
    * `DOCKERHUB_TOKEN`: un token d'accès que vous pouvez générer dans les paramètres de votre compte Docker Hub.

**Le workflow de déploiement (CD)** :

```yaml
# .github/workflows/cd.yml
name: Backend CD

on:
  push:
    branches: [ "main" ] # Ne se déclenche que sur la branche principale

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      # Etape pour se connecter à Docker Hub avec les secrets
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      # Etape qui build l'image et la pousse sur le registre
      - name: Build and push backend image
        uses: docker/build-push-action@v4
        with:
          context: ./bloggy # Contexte de build (le dossier de l'app)
          push: true
          # Le nom de l'image sur Docker Hub
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/bloggy-backend:latest
```

Ce workflow, à chaque push sur `main`, mettra à jour l'image `latest` de votre application sur Docker Hub. Votre cluster
n'aura plus qu'à "tirer" (pull) cette nouvelle image pour se mettre à jour.

### TP : Mettre en place un pipeline CI/CD complet

**Énoncé :**

L'objectif est de créer un pipeline complet pour notre projet. Nous allons créer un seul workflow qui conditionne
l'étape de CD à la réussite de l'étape de CI.

1. **Étape 1 : Préparation.**
    * Assurez-vous d'avoir un compte Docker Hub et de créer les secrets `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN` dans
      votre dépôt GitHub.
    * Le code des projets `bloggy` et `bloggy-next` doit être dans le même dépôt pour ce TP (structure monorepo simple).

2. **Étape 2 : Créer un workflow unifié.**
    * Créez un fichier `.github/workflows/main.yml`.
    * Ce workflow doit se déclencher sur les `push` et `pull_request` vers la branche `main`.

3. **Étape 3 : Créer le job de CI.**
    * Créez un premier job nommé `test`.
    * Ce job doit avoir deux "matrices" pour s'exécuter en parallèle pour le front et le back :
      `strategy: matrix: app: [backend, frontend]`.
    * Utilisez des `if` conditionnels dans les étapes pour lancer `composer install` et `phpunit` si
      `matrix.app == 'backend'`, et `npm install` et `npm test` (commande de test par défaut de Next.js) si
      `matrix.app == 'frontend'`.

4. **Étape 4 : Créer le job de CD.**
    * Créez un second job nommé `build-and-push`.
    * Ce job doit **dépendre** du job de test : `needs: test`.
    * Il ne doit s'exécuter **que si** on est sur la branche `main` : `if: github.ref == 'refs/heads/main'`.
    * Ce job doit contenir les étapes pour se connecter à Docker Hub, puis deux étapes pour builder et pusher les images
      du back-end et du front-end, en leur donnant des tags appropriés (ex: `votre-user/bloggy-backend:latest`).

#### Correction TP : Mettre en place un pipeline CI/CD complet {collapsible="true"}


Voici le fichier `.github/workflows/main.yml` complet :

```yaml
# .github/workflows/main.yml
name: Main CI/CD Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  # Job de CI qui teste les deux applications en parallèle
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        app: [ backend, frontend ] # On définit les deux "contextes"

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      # --- Backend Steps ---
      - name: Install backend dependencies
        if: matrix.app == 'backend' # Condition d'exécution
        working-directory: ./bloggy # On se place dans le bon dossier
        run: composer install --prefer-dist

      - name: Run backend tests
        if: matrix.app == 'backend'
        working-directory: ./bloggy
        run: ./bin/phpunit

      # --- Frontend Steps ---
      - name: Install frontend dependencies
        if: matrix.app == 'frontend'
        working-directory: ./bloggy-next
        run: npm install

      - name: Run frontend tests
        if: matrix.app == 'frontend'
        working-directory: ./bloggy-next
        run: npm test

  # Job de CD qui ne s'exécute qu'après la réussite des tests sur la branche main
  build-and-push:
    runs-on: ubuntu-latest
    needs: test # Dépend du job "test"
    if: github.ref == 'refs/heads/main' # Ne s'exécute que pour les push sur main

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push backend image
        uses: docker/build-push-action@v4
        with:
          context: ./bloggy
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/bloggy-backend:latest

      - name: Build and push frontend image
        uses: docker/build-push-action@v4
        with:
          context: ./bloggy-next
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/bloggy-frontend:latest
```

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est l'objectif principal de l'Intégration Continue (CI) ?
    - Déployer automatiquement chaque commit en production.
    - Remplacer les développeurs par des robots.
    - Fusionner et tester le code fréquemment pour détecter les erreurs d'intégration le plus tôt possible.
    - Gérer les factures des serveurs cloud.

2. Dans un workflow GitHub Actions, quelle clé est utilisée pour définir ce qui déclenche le workflow ?
    - `trigger:`
    - `when:`
    - `on:`
    - `event:`

3. Pour faire en sorte qu'un `job-B` ne démarre qu'après la réussite d'un `job-A`, quelle syntaxe utiliseriez-vous dans
   la définition de `job-B` ?
    - `depends_on: job-A`
    - `after: job-A`
    - `requires: job-A`
    - `needs: job-A`

**Questions ouvertes**

4. Expliquez la différence entre `Continuous Delivery` et `Continuous Deployment` (deux variantes de "CD").
5. Pourquoi est-il crucial de stocker des identifiants (comme un mot de passe de base de données ou un token Docker Hub)
   dans les "Secrets" plutôt qu'en clair dans le fichier de workflow ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Fusionner et tester le code fréquemment pour détecter les erreurs d'intégration le plus tôt
   possible.
2. **Réponse correcte :** `on:`
3. **Réponse correcte :** `needs: job-A`

**Réponses aux questions ouvertes**

4. La différence est subtile mais importante. Le **Continuous Delivery** (Livraison Continue) signifie que chaque
   changement qui passe tous les tests est automatiquement préparé pour la production (ex: l'image Docker est buildée et
   poussée). Cependant, le déploiement final en production nécessite une validation manuelle (un clic sur un bouton). Le
   **Continuous Deployment** (Déploiement Continu) va plus loin : si toutes les étapes automatisées réussissent, le code
   est déployé en production **sans aucune intervention humaine**. C'est le Graal de l'automatisation, mais il nécessite
   une confiance absolue dans sa suite de tests.

5. Stocker des identifiants en clair dans un fichier de workflow est une faille de sécurité majeure. Le code des
   dépôts (y compris les workflows) est souvent visible par de nombreuses personnes. Les "Secrets" de GitHub sont des
   variables d'environnement chiffrées. Elles ne sont jamais affichées dans les logs et ne sont accessibles qu'aux
   actions qui s'exécutent. Cela garantit que même si quelqu'un a accès au code, il ne peut pas voir vos mots de passe,
   clés d'API ou tokens, protégeant ainsi l'accès à vos infrastructures.

</tab>
</tabs>

### Conclusion

Vous venez d'ajouter le pilote automatique à votre chaîne de production. Vous n'êtes plus un artisan qui fabrique et
livre chaque plat à la main ; vous êtes l'ingénieur qui conçoit et supervise une chaîne de montage entièrement
automatisée. Vous savez comment transformer un simple `git push` en une série d'actions fiables et reproductibles :
tester, valider, empaqueter et préparer pour la livraison. Cette compétence est fondamentale pour travailler dans des
équipes professionnelles et sur des projets d'envergure.

Notre chaîne de montage est incroyablement efficace, mais est-elle sécurisée ? Pour l'instant, n'importe qui peut
accéder à n'importe quelle page de notre application. Comment s'assurer que seuls les administrateurs peuvent créer des
articles ? Comment gérer les comptes utilisateurs ? Dans le prochain module, nous allons ajouter des portes blindées et
des badges d'accès à notre restaurant en nous plongeant dans l'authentification et les autorisations.

### Projets pour s'entraîner

* **Niveau Débutant : Ajouter des notifications**
    * **Objectif** : Apprendre à utiliser des actions de la marketplace.
    * **Piste technique** : Trouvez une action sur la marketplace GitHub pour envoyer une notification Slack ou Discord.
      Modifiez votre workflow pour qu'il envoie un message dans un canal de votre choix si le job `test` échoue.

* **Niveau Intermédiaire : Mise en cache des dépendances**
    * **Objectif** : Optimiser la vitesse de votre pipeline.
    * **Piste technique** : `composer install` et `npm install` peuvent être lents. Utilisez l'action officielle
      `actions/cache` pour mettre en cache les dossiers `vendor` et `node_modules`. Le workflow ne retéléchargera les
      dépendances que si `composer.lock` ou `package-lock.json` ont changé, rendant les exécutions beaucoup plus
      rapides.

* **Niveau Avancé : Déploiement sur un vrai serveur**
    * **Objectif** : Mettre en place un déploiement réel.
    * **Piste technique** : (Nécessite un petit serveur VPS). Configurez un accès SSH sans mot de passe à votre serveur
      en utilisant les secrets GitHub. Ajoutez un dernier job à votre pipeline qui, après le `build-and-push`, se
      connecte en SSH au serveur et exécute la commande `docker stack deploy` ou
      `docker-compose pull && docker-compose up -d` pour mettre à jour l'application avec les nouvelles images.