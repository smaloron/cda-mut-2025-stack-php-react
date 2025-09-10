# Module 10 : Docker / Docker Compose : environnement local

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** ce qu'est un conteneur et les avantages de la conteneurisation avec Docker.
* **Rédiger** un `Dockerfile` pour créer une image personnalisée pour une application Symfony.
* **Rédiger** un `Dockerfile` pour créer une image personnalisée pour une application Next.js.
* **Orchestrer** l'ensemble de la stack (back-end, front-end, base de données, cache) avec un seul fichier
  `docker-compose.yml`.
* **Gérer** la persistance des données et le rechargement du code en direct à l'aide des volumes Docker.

### Introduction : La révolution du conteneur maritime

Avant les années 1960, charger un bateau était un cauchemar logistique. Des sacs de café à côté de caisses de vinyles et
de pièces de voiture... tout était en vrac. C'était lent, inefficace et coûteux. Puis est arrivé le **conteneur maritime
** : une boîte en métal standardisée. Peu importe ce qu'il y a dedans, le conteneur se manipule de la même manière
partout dans le monde. C'est cette standardisation qui a révolutionné le commerce mondial.

**Docker** est le conteneur maritime du développement logiciel. Au lieu de vous livrer des "sacs" de code, de
dépendances, et un manuel d'installation, Docker vous livre une "boîte" scellée et standardisée : un **conteneur**. Ce
conteneur contient TOUT ce dont votre application a besoin pour fonctionner : le code, le serveur web, les librairies,
les variables d'environnement... Vous pouvez prendre cette boîte et la faire tourner sur l'ordinateur de votre collègue,
sur un serveur de test ou en production, et elle fonctionnera **exactement de la même manière**.

**Docker Compose**, c'est le **capitaine du cargo**. Vous lui donnez le manifeste de la cargaison (
`docker-compose.yml`), et il s'occupe de charger tous les conteneurs (Symfony, Next.js, Postgres, Redis), de les
brancher les uns aux autres et de les faire fonctionner en harmonie.

### L'essentiel : Mettre toute notre application en boîtes

#### 1. Le `Dockerfile` : La notice de montage de notre conteneur

Un `Dockerfile` (sans extension) est un fichier texte qui contient la recette, étape par étape, pour construire une *
*image** Docker. Une image est un modèle, un "plan" pour nos conteneurs.

##### Le `Dockerfile` pour notre back-end Symfony

Créons un fichier `Dockerfile` à la racine de notre projet Symfony (`bloggy`).

```docker
# Dockerfile (dans le projet bloggy)

# Etape 1: On part d'une image de base officielle contenant PHP et Composer
FROM php:8.2-fpm-alpine AS symfony_base

# On installe quelques dépendances système nécessaires
RUN apk add --no-cache \
    icu-dev \
    libzip-dev \
    postgresql-dev

# On configure et installe les extensions PHP dont Symfony a besoin
RUN docker-php-ext-configure pgsql && \
    docker-php-ext-install \
    intl \
    pdo_pgsql \
    pgsql \
    zip

# On copie Composer depuis son image officielle
COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer

# On définit le répertoire de travail dans le conteneur
WORKDIR /app

# Etape 2: On gère les dépendances Composer
# On copie uniquement les fichiers de dépendances d'abord
COPY composer.json composer.lock ./
# On installe les dépendances. Si les fichiers n'ont pas changé,
# Docker utilisera le cache pour cette étape, c'est très rapide.
RUN composer install --prefer-dist --no-scripts --no-dev --no-autoloader

# Etape 3: On copie le reste de notre application
COPY . .

# On génère l'autoloader optimisé de Composer
RUN composer dump-autoload --optimize --classmap-authoritative --no-dev

# On exécute les scripts de fin d'installation de Symfony
RUN composer run-script post-install-cmd

# On change les permissions pour que le serveur web puisse écrire dans var/ et var/log
RUN chown -R www-data:www-data var

# L'image finale est une copie propre de notre build
FROM symfony_base AS symfony_app
COPY --from=symfony_base /app /app
# La commande par défaut du conteneur sera de lancer PHP-FPM
CMD ["php-fpm"]
```

Ce fichier semble complexe, mais il est très logique. Il prépare un environnement PHP parfait pour Symfony, installe les
dépendances, puis copie notre code.

#### 2. `docker-compose.yml` : Le manifeste de la cargaison

Maintenant, nous allons orchestrer tous nos services. À la **racine de votre espace de travail** (c'est-à-dire au-dessus
de `bloggy` et `bloggy-next`), créez un fichier `docker-compose.yml`.

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Service de la base de données (on le connaît déjà)
  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-bloggy_db}
      POSTGRES_USER: ${POSTGRES_USER:-db_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-db_password}
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  # Service de cache (on le connaît aussi)
  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  # Notre service Back-end Symfony
  backend:
    # Au lieu de 'image', on utilise 'build' pour construire depuis notre Dockerfile
    build:
      context: ./bloggy # Le chemin vers le projet Symfony
      dockerfile: Dockerfile
    volumes:
      # On synchronise notre code local avec le code dans le conteneur
      # pour voir les changements en direct !
      - ./bloggy:/app
    depends_on:
      - database # On s'assure que la BDD démarre avant le back-end

  # On a besoin d'un serveur web (Nginx) pour servir notre application PHP
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "8000:80"
    volumes:
      # On monte notre code pour que Nginx y accède
      - ./bloggy:/app
      # On monte notre propre fichier de configuration Nginx
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - backend

volumes:
  db_data:
```

<warning title="Configuration de Nginx">
Ce `docker-compose.yml` nécessite un fichier de configuration pour Nginx. Créez un dossier `docker/nginx/` à la racine de votre espace de travail et mettez-y un fichier `default.conf` :
<code-block lang="nginx">
# docker/nginx/default.conf
server {
    listen 80;
    server_name localhost;
    root /app/public;

    location / {
        try_files $uri /index.php$is_args$args;
    }

    location ~ ^/index\.php(/|$) {
        fastcgi_pass backend:9000; # 'backend' est le nom de notre service Symfony !
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

}
</code-block>
</warning>

#### Exercice 1 : Dockeriser le front-end

**Énoncé** : En vous inspirant du `Dockerfile` du back-end, créez un `Dockerfile` à la racine de votre projet Next.js (
`bloggy-next`). Il doit :

1. Partir d'une image de base `node:20-alpine`.
2. Définir un répertoire de travail `/app`.
3. Copier `package.json` et `package-lock.json`.
4. Lancer `npm install`.
5. Copier le reste du code.
6. La commande finale pour lancer le serveur de développement doit être `npm run dev`.

##### Correction exercice 1 {collapsible='true'}

```docker
# Dockerfile (dans le projet bloggy-next)

# Etape 1: Image de base
FROM node:20-alpine AS base

# On définit le répertoire de travail
WORKDIR /app

# Etape 2: Installation des dépendances
COPY package*.json ./
RUN npm install

# Etape 3: Copie du code de l'application
COPY . .

# On expose le port 3000 (port par défaut de Next.js)
EXPOSE 3000

# Etape 4: Commande de démarrage
CMD ["npm", "run", "dev"]
```

### Pour aller plus loin : Communication et variables d'environnement

Maintenant que nous avons notre `Dockerfile` pour le front, ajoutons-le à `docker-compose.yml`.

```yaml
# docker-compose.yml (version finale)
# ... (services database, cache, backend, nginx)

# Notre service Front-end Next.js
frontend:
  build:
    context: ./bloggy-next # Le chemin vers le projet Next.js
    dockerfile: Dockerfile
  volumes:
    - ./bloggy-next:/app
    # On ignore node_modules pour utiliser celui du conteneur, plus performant
    - /app/node_modules
  ports:
    - "3000:3000"
  depends_on:
    - backend
```

**Le point crucial : comment les conteneurs communiquent ?**
Docker Compose crée un réseau privé virtuel pour tous les services de votre fichier. Chaque service est accessible via
son nom.

Cela signifie que dans notre code Next.js, l'URL de l'API Symfony ne sera plus `http://localhost:8000` mais
`http://nginx:80` ! (On appelle Nginx, pas le service PHP directement).

Pour gérer cela proprement, on utilise les variables d'environnement.

1. Dans `docker-compose.yml`, pour le service `frontend` :
   ```yaml
   frontend:
     # ...
     environment:
       # On définit une variable d'environnement pour le conteneur front
       NEXT_PUBLIC_API_URL: http://nginx # On utilise le nom du service nginx
   ```

2. Dans notre code Next.js, on utilise cette variable :
   ```js
   // Dans getServerSideProps
   const apiUrl = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000';
   const response = await fetch(`${apiUrl}/api/articles`);
   ```
   Le `|| 'http://localhost:8000'` sert de fallback si on lance Next.js sans Docker.

Même chose pour Symfony : il doit appeler la base de données sur l'hôte `database`, pas `127.0.0.1`.

1. Dans `docker-compose.yml`, pour le service `backend` :
   ```yaml
   backend:
     # ...
     environment:
       DATABASE_URL: "postgresql://${POSTGRES_USER:-db_user}:${POSTGRES_PASSWORD:-db_password}@database:5432/${POSTGRES_DB:-bloggy_db}?serverVersion=16&charset=utf8"
       REDIS_URL: "redis://cache:6379"
   ```
   On a remplacé `127.0.0.1` par `database` et `cache`.

### TP : Orchestrer l'application complète

**Énoncé :**

C'est le moment de tout assembler.

1. **Étape 1 : Préparation des fichiers.**
    * Placez vos projets `bloggy` et `bloggy-next` dans un même dossier parent.
    * Créez le `Dockerfile` pour `bloggy` (back-end).
    * Créez le `Dockerfile` pour `bloggy-next` (front-end).
    * À la racine (au-dessus des deux projets), créez le dossier `docker/nginx/default.conf` avec le contenu fourni.

2. **Étape 2 : Création du `docker-compose.yml`.**
    * À la racine, créez le fichier `docker-compose.yml`.
    * Déclarez les 5 services : `database`, `cache`, `backend`, `nginx`, `frontend`.
    * Utilisez la configuration complète vue dans ce module.

3. **Étape 3 : Adaptation des variables d'environnement.**
    * Dans le projet Symfony (`bloggy`), modifiez le fichier `.env` pour que `DATABASE_URL` et `REDIS_URL` pointent vers
      les noms de service (`database`, `cache`). Docker Compose surchargera ces valeurs avec celles de `environment`,
      mais c'est une bonne pratique de les aligner.
    * Dans le projet Next.js, modifiez vos appels `fetch` pour utiliser une variable d'environnement
      `NEXT_PUBLIC_API_URL` comme montré précédemment.

4. **Étape 4 : Lancement et test.**
    * Depuis la racine de votre espace de travail, lancez la commande `docker-compose up --build -d`. L'option `--build`
      force la reconstruction des images.
    * Attendez que tout démarre. Utilisez `docker-compose logs -f` pour voir les journaux.
    * Accédez à `http://localhost:3000`. Votre application Next.js devrait s'afficher.
    * Naviguez vers la page des articles. Les données devraient être chargées depuis votre API Symfony, elle-même
      conteneurisée !

#### Correction TP : Orchestrer l'application complète {collapsible="true"}

Ce TP consiste à créer l'architecture de fichiers et les fichiers de configuration décrits tout au long de ce module. Si
vous avez suivi chaque étape, vous avez déjà la solution !

**Structure de fichiers finale :**

```
mon-super-projet/
├── bloggy/
│   ├── src/
│   ├── ...
│   └── Dockerfile
├── bloggy-next/
│   ├── src/
│   ├── ...
│   └── Dockerfile
├── docker/
│   └── nginx/
│       └── default.conf
└── docker-compose.yml
```

**Points de vérification clés :**

* Le `context` dans le `docker-compose.yml` pointe bien vers les bons dossiers (`./bloggy`, `./bloggy-next`).
* Les volumes sont correctement configurés pour le live-reloading.
* Les variables d'environnement dans le `docker-compose.yml` utilisent les noms de service (`database`, `cache`,
  `nginx`) pour la communication inter-conteneurs.
* Vos fichiers `.env` (ou votre code) dans les applications respectives sont prêts à utiliser ces nouvelles URLs.
* La commande `docker-compose up --build` est lancée depuis le dossier `mon-super-projet/`.

Si tout fonctionne, vous avez réussi à créer un environnement de développement full-stack, portable, reproductible et
isolé. C'est une compétence extrêmement recherchée !

### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la commande pour construire et démarrer tous les services définis dans un `docker-compose.yml` en
   arrière-plan ?
   - a) `docker run -d .`
   - b) `docker-compose start --build`
   - c) `docker-compose up -d --build`
   - d) `docker build -c docker-compose.yml`

2. Dans un `docker-compose.yml`, comment un conteneur "frontend" peut-il envoyer une requête à un conteneur "backend" ?
   - a) En utilisant l'adresse IP `127.0.0.1` et le port exposé sur la machine hôte.
   - b) En utilisant le nom du service comme nom d'hôte (ex: `http://backend`).
   - c) Docker ne permet pas aux conteneurs de communiquer entre eux.
   - d) En utilisant l'ID du conteneur "backend".

3. À quoi sert la directive `volumes` dans un service Docker Compose ?
   - a) À définir la taille maximale du conteneur.
   - b) À installer des logiciels supplémentaires dans le conteneur.
   - c) À lier un dossier de la machine hôte à un dossier à l'intérieur du conteneur, pour la persistance des données et
   le rechargement du code à chaud.
   - d) À contrôler le niveau sonore du ventilateur de l'ordinateur.

**Questions ouvertes**

4. Expliquez la différence entre une image Docker et un conteneur Docker en utilisant l'analogie de la programmation
   orientée objet.
5. Pourquoi est-il souvent préférable de monter le code source en tant que volume (`./mon-projet:/app`) plutôt que de le
   copier avec `COPY` dans le `Dockerfile` pendant le développement ?

</tab>
<tab title="Réponses">

1.  **c) `docker-compose up -d --build`**. `up` démarre (et crée si besoin), `-d` pour le mode détaché (arrière-plan), et `--build` pour forcer la reconstruction des images.
2.  **b) En utilisant le nom du service comme nom d'hôte (ex: `http://backend`)**. Docker Compose configure automatiquement un réseau interne où les services sont résolus par leur nom.
3.  **c) À lier un dossier de la machine hôte à un dossier à l'intérieur du conteneur, pour la persistance des données et le rechargement du code à chaud.** C'est la fonction essentielle des volumes "bind mount".
4.  Dans l'analogie de la POO, une **Image** Docker est une **Classe**. C'est un modèle, un plan, un blueprint. Il est en lecture seule. Un **Conteneur** Docker est une **Instance** de cette classe (un Objet). C'est une exécution vivante de l'image, avec son propre état et son propre cycle de vie. On peut créer de nombreux conteneurs (instances) à partir d'une seule image (classe).
5.  En développement, on modifie le code en permanence. Si on utilise `COPY`, chaque changement de code nous obligerait à **reconstruire l'image Docker** (`docker-compose build`), ce qui est lent. En montant le code en tant que **volume**, le conteneur voit les modifications du code sur la machine hôte **instantanément**. Les outils de rechargement à chaud (comme ceux de Next.js ou de Symfony avec `server:watch`) fonctionnent alors parfaitement, ce qui accélère considérablement le cycle de développement.

</tab>
</tabs>

### Conclusion

Vous venez de maîtriser l'un des outils les plus transformateurs de la décennie dans le monde du développement. Fini les
environnements de développement fragiles et les "ça marche sur ma machine". Avec Docker et Docker Compose, vous savez
maintenant comment encapsuler et orchestrer des applications complexes pour garantir une reproductibilité parfaite. Vous
avez créé un véritable "restaurant en kit", prêt à être déployé n'importe où.

Justement, le "n'importe où" est notre prochaine destination. Avoir un environnement local portable, c'est fantastique.
Mais le but ultime est de mettre notre application en ligne, à la disposition de millions d'utilisateurs, et de la faire
tourner de manière fiable et scalable. Dans le prochain module, nous allons explorer comment déployer nos conteneurs sur
des plateformes d'orchestration de production comme Kubernetes ou Docker Swarm.

### Projets pour s'entraîner

* **Niveau Débutant : Dockeriser une application existante**
    * **Objectif** : S'entraîner à écrire un `Dockerfile`.
    * **Piste technique** : Prenez une petite application que vous avez déjà faite (un petit projet en PHP, Python, ou
      Node.js) et écrivez un `Dockerfile` pour elle. Essayez de construire l'image et de la lancer.

* **Niveau Intermédiaire : Ajouter un service à la stack**
    * **Objectif** : Maîtriser l'ajout de services dans Docker Compose.
    * **Piste technique** : Ajoutez un service Adminer (un outil de gestion de base de données web) à votre
      `docker-compose.yml` existant. L'image est `adminer` sur Docker Hub. Vous devrez le lier au service `database` et
      lui exposer un port (ex: `8080`).

* **Niveau Avancé : Optimiser les images Docker pour la production**
    * **Objectif** : Comprendre la construction d'images multi-étapes.
    * **Piste technique** : Renseignez-vous sur les "multi-stage builds" dans Docker. Modifiez vos `Dockerfile`s (
      surtout celui de Next.js) pour avoir une étape de "build" qui génère les fichiers statiques de production (
      `npm run build`), puis une étape finale qui part d'une image Nginx minimale et ne fait que copier ces fichiers
      statiques. Le but est d'avoir une image finale beaucoup plus petite et plus sécurisée, sans les dépendances de
      développement.