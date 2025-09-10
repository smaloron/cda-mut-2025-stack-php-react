# Module 27 : Container scanning & sécurité Docker

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Comprendre** les principaux vecteurs d'attaque liés aux conteneurs Docker.
* **Utiliser** un outil de scan de vulnérabilités comme Trivy pour analyser vos images Docker.
* **Interpréter** les résultats d'un scan et prendre des décisions sur la manière de corriger les vulnérabilités.
* **Appliquer** les meilleures pratiques pour créer des images Docker plus petites et plus sécurisées (images minimales,
  builds multi-étapes, utilisateur non-root).
* **Intégrer** le scan de vulnérabilités dans un pipeline de CI/CD pour automatiser la surveillance de la sécurité.

### Introduction : L'inspection sanitaire de votre cuisine

Vous avez construit le restaurant le plus sécurisé au monde, avec des gardes à l'entrée et des coffres-forts pour les
recettes. Mais un jour, un inspecteur sanitaire arrive. Il ne s'intéresse pas à vos gardes, il regarde à l'intérieur de
votre cuisine. Il découvre que la farine que vous utilisez (une **dépendance système** comme `OpenSSL`) contient une
bactérie dangereuse (une **vulnérabilité CVE**). Il remarque aussi que vous laissez la porte de derrière grande ouverte
la nuit (vous exécutez vos processus en tant que `root`). Votre sécurité externe est parfaite, mais votre sécurité *
*interne** est pleine de trous.

La **sécurité des conteneurs** consiste à faire cette inspection sanitaire. Une image Docker n'est pas une boîte
magique. Elle est construite sur une image de base (ex: `php:8.2-fpm-alpine`), qui est elle-même basée sur un système
d'exploitation (Alpine Linux), qui contient des centaines de paquets système. Chacun de ces paquets peut avoir des
vulnérabilités connues. Le **scan de conteneurs** est le processus automatisé qui inspecte toutes les couches de votre
image et les compare à des bases de données de vulnérabilités connues (les CVE - Common Vulnerabilities and Exposures).

### L'essentiel : Scanner nos images avec Trivy

**Trivy** est un scanner de vulnérabilités open-source, très simple à utiliser et très rapide. Il peut analyser des
images Docker, des systèmes de fichiers, des dépôts Git, etc.

#### 1. Installer et utiliser Trivy

<procedure title="Scanner une image Docker avec Trivy">
    <step>
        <b>Installer Trivy</b> : Suivez les instructions d'installation pour votre système d'exploitation sur le <a href="https://github.com/aquasecurity/trivy">dépôt GitHub officiel</a>. Sur macOS avec Homebrew, c'est <code>brew install trivy</code>.
    </step>
    <step>
        <b>Construire une image à scanner</b> : Assurez-vous d'avoir une image Docker construite localement. Par exemple, pour notre back-end :
        <code-block lang="bash">
        # Dans le dossier bloggy
        docker build -t bloggy-backend:dev .
        </code-block>
    </step>
    <step>
        <b>Lancer le scan</b> :
        <code-block lang="bash">
        trivy image bloggy-backend:dev
        </code-block>
    </step>
    <step>
        <b>Analyser les résultats</b> : Trivy va télécharger sa base de données de vulnérabilités et vous présenter un tableau des résultats, classés par niveau de sévérité (LOW, MEDIUM, HIGH, CRITICAL).
        
<code-block lang="text">
        bloggy-backend:dev (alpine 3.18.4)
        ===================================
        Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 1, HIGH: 0, CRITICAL: 0)

        ┌──────────┬────────────────┬──────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────┐
        │ Library  │ Vulnerability  │ Severity │ Installed Version │ Fixed Version │                          Title                           │
        ├──────────┼────────────────┼──────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────┤
        │ libcrypto3 │ CVE-2023-5678  │ MEDIUM   │ 3.1.4-r0          │ 3.1.4-r1      │ openssl: incorrect cipher key and IV length processing   │
        └──────────┴────────────────┴──────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────┘
        
</code-block>
        
Ici, Trivy nous dit que notre image contient une vulnérabilité de sévérité `MEDIUM` dans la librairie `libcrypto3` (qui fait partie d'OpenSSL). Il nous dit aussi que la version installée est la `3.1.4-r0` et qu'un correctif est disponible dans la version `3.1.4-r1`.
    
</step>

</procedure>

#### 2. Corriger les vulnérabilités

Comment corriger cette vulnérabilité ? Souvent, la solution la plus simple est de **reconstruire notre image en
s'assurant que l'image de base est à jour**.

Dans notre `Dockerfile` Symfony, on peut mettre à jour les paquets Alpine avant d'installer les nôtres :

```docker
FROM php:8.2-fpm-alpine

# On met à jour les paquets de l'image de base
RUN apk update && apk upgrade

# ... reste du Dockerfile
```

En reconstruisant l'image, le gestionnaire de paquets `apk` devrait installer la version corrigée de `libcrypto3`, et un
nouveau scan Trivy ne montrerait plus cette vulnérabilité.

#### Exercice 1 : Scanner et analyser l'image front-end

**Énoncé** :

1. Construisez l'image Docker de votre projet Next.js (`bloggy-next`).
2. Lancez un scan Trivy sur cette image.
3. Analysez les résultats. Trivy trouvera-t-il des vulnérabilités dans les paquets du système d'exploitation (Alpine) ou
   dans les dépendances applicatives (paquets `npm`) ?

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. **Construire l'image :**
   ```bash
   # Dans le dossier bloggy-next
   docker build -t bloggy-frontend:dev .
   ```
2. **Lancer le scan :**
   ```bash
   trivy image bloggy-frontend:dev
   ```
3. **Analyse :** Trivy est capable de scanner les deux ! La sortie sera divisée en sections. Vous verrez d'abord une
   section pour les vulnérabilités du système d'exploitation (comme `Alpine`), puis une section `npm` qui listera les
   vulnérabilités trouvées dans votre fichier `package-lock.json` et les dépendances JavaScript. C'est extrêmement
   puissant car cela couvre toute votre stack. Pour corriger les vulnérabilités `npm`, la commande est souvent
   `npm audit fix` ou la mise à jour manuelle des paquets concernés.

</tab>
</tabs>

### Pour aller plus loin : Les meilleures pratiques de sécurité pour Docker

Scanner, c'est bien. Construire des images sécurisées dès le départ, c'est mieux.

#### 1. Utiliser des images de base minimales

N'utilisez pas `ubuntu` ou `php:latest` si vous n'en avez pas besoin. Chaque paquet supplémentaire est une surface
d'attaque potentielle.

* **Préférez les images `alpine`** : Alpine Linux est une distribution extrêmement légère (environ 5 Mo) qui contient le
  strict minimum. Moins de paquets = moins de vulnérabilités possibles.
* **Utilisez des images spécifiques** : Au lieu de `node:20`, utilisez `node:20-alpine` ou `node:20-slim`.

#### 2. Les builds multi-étapes (Multi-stage builds)

C'est l'une des techniques les plus importantes pour réduire la taille et la surface d'attaque de vos images de
production.

* **Analogie : La cuisine et la salle de restaurant**
  Pour préparer un plat, vous avez besoin de plein d'outils de cuisine (couteaux, mixeurs, planches à découper...).
  C'est votre **environnement de build**. Mais une fois que le plat est prêt, vous ne le servez pas avec le mixeur et
  les couteaux. Vous le mettez sur une assiette propre. C'est votre **environnement de production**.

Un build multi-étapes sépare ces deux phases dans le `Dockerfile`.

**Exemple pour notre application Next.js :**

```docker
# --- Etape 1: L'environnement de "build" (la cuisine) ---
FROM node:20-alpine AS builder

WORKDIR /app

# On copie les dépendances et on les installe (y compris les devDependencies)
COPY package*.json ./
RUN npm install

# On copie le reste du code
COPY . .

# On lance le build de production de Next.js
# Cela génère un dossier optimisé `.next`
RUN npm run build

# --- Etape 2: L'environnement de "production" (l'assiette) ---
FROM node:20-alpine AS runner

WORKDIR /app

# On ne copie que ce qui est strictement nécessaire depuis l'étape "builder"
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

# On expose le port
EXPOSE 3000

# La commande pour lancer le serveur de production
CMD ["npm", "start"]
```

**Résultat :** L'image finale (`runner`) ne contient pas les `devDependencies`, le code source original, ou les outils
de build. Elle est beaucoup plus petite et plus sécurisée.

#### 3. Exécuter en tant qu'utilisateur non-root

Par défaut, les processus dans un conteneur s'exécutent en tant qu'utilisateur `root`. C'est une mauvaise pratique de
sécurité. Si un attaquant parvenait à s'échapper du processus, il aurait les pleins pouvoirs dans le conteneur.

Il faut toujours créer un utilisateur dédié et basculer sur cet utilisateur.

```docker
# À la fin de l'étape de production
# ...

# On crée un groupe et un utilisateur système sans shell
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# On donne la propriété des fichiers à notre nouvel utilisateur
RUN chown -R appuser:appgroup /app

# On bascule sur cet utilisateur pour toutes les commandes suivantes
USER appuser

EXPOSE 3000
CMD ["npm", "start"]
```

### TP : Sécuriser et optimiser l'image Docker de Symfony

**Énoncé :**

L'objectif est d'appliquer les meilleures pratiques de sécurité à notre `Dockerfile` Symfony.

1. **Étape 1 : Mettre en place un build multi-étapes.**
    * Séparez votre `Dockerfile` en deux étapes : une étape `builder` et une étape finale `app`.
    * L'étape `builder` fera tout le travail lourd : installation des dépendances système, des extensions PHP, et
      surtout `composer install`.
    * L'étape finale `app` partira de la même image de base (`php:8.2-fpm-alpine`), n'installera que les dépendances
      système *strictement nécessaires à l'exécution* (pas les `-dev` packages), et copiera le dossier `/app` complet
      depuis l'étape `builder`.

2. **Étape 2 : Exécuter en tant qu'utilisateur non-root.**
    * Le serveur PHP-FPM tourne par défaut avec l'utilisateur `www-data`. C'est déjà un utilisateur non-root, mais
      vérifions que les permissions sont correctes.
    * Dans l'étape finale, assurez-vous que les dossiers `var/` et `public/` (si vous avez des uploads) sont bien
      propriété de `www-data`. La commande est `chown -R www-data:www-data var public`.

3. **Étape 3 : Intégrer le scan dans GitHub Actions.**
    * Modifiez votre workflow de CI/CD (`.github/workflows/main.yml`).
    * Ajoutez un nouveau job, `scan-images`, qui dépend du job `build-and-push`.
    * Ce job doit utiliser une action de la marketplace comme `aquasecurity/trivy-action`.
    * Configurez l'action pour qu'elle scanne les images que vous venez de pousser sur Docker Hub (ex:
      `votre-user/bloggy-backend:latest`).
    * Faites en sorte que le workflow échoue si Trivy découvre au moins une vulnérabilité `CRITICAL`. (
      `--exit-code 1 --severity CRITICAL`).

#### Correction TP : Sécuriser et optimiser l'image Docker de Symfony {collapsible="true"}



##### Étape 1 & 2 : Le Dockerfile multi-étapes optimisé

```docker
# ---- Builder Stage ----
FROM php:8.2-fpm-alpine AS builder

# Installation des dépendances de build
RUN apk add --no-cache \
    $PHPIZE_DEPS \ # Outils de compilation
    icu-dev \
    libzip-dev \
    postgresql-dev

RUN docker-php-ext-install intl pdo_pgsql pgsql zip

COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer

WORKDIR /app

COPY composer.json composer.lock ./
# On installe toutes les dépendances, y compris les dev, pour les tests etc. si besoin
RUN composer install --prefer-dist --no-scripts --no-autoloader

COPY . .
RUN composer dump-autoload --optimize --classmap-authoritative
RUN composer run-script post-install-cmd

# ---- Final App Stage ----
FROM php:8.2-fpm-alpine AS app

# On ne copie que les dépendances d'exécution nécessaires
RUN apk add --no-cache icu-libs libzip pq

# On active les extensions, mais on n'installe pas les -dev packages
RUN docker-php-ext-install intl pdo_pgsql pgsql zip

WORKDIR /app

# On copie le code et les vendors depuis l'étape de build
COPY --from=builder /app .

# On s'assure que www-data peut écrire dans les dossiers nécessaires
RUN chown -R www-data:www-data var

# La commande par défaut du conteneur
CMD ["php-fpm"]
```

##### Étape 3 : Le job GitHub Actions

```yaml
# Dans .github/workflows/main.yml

# ... (jobs test et build-and-push)

scan-images:
  runs-on: ubuntu-latest
  needs: build-and-push # Dépend du job précédent

  steps:
    - name: Run Trivy vulnerability scanner on backend
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: '${{ secrets.DOCKERHUB_USERNAME }}/bloggy-backend:latest'
        format: 'table'
        exit-code: '1' # Fait échouer le build si des vulnérabilités sont trouvées
        ignore-unfixed: true
        severity: 'CRITICAL,HIGH' # On échoue pour les vulnérabilités critiques et hautes
```

Ce job agira comme un garde-fou : aucune image avec des vulnérabilités critiques connues ne pourra être considérée
comme "déployable".



### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est l'objectif principal d'un outil de scan de conteneurs comme Trivy ?
    - Optimiser la taille de l'image Docker.
    - Vérifier que le code de l'application respecte les standards de style.
    - Identifier les vulnérabilités de sécurité connues (CVE) dans les paquets du système d'exploitation et les
      dépendances de l'application.
    - Lancer les tests unitaires à l'intérieur du conteneur.

2. Quelle est la meilleure pratique pour réduire la surface d'attaque d'une image Docker de production ?
    - Utiliser une image de base `ubuntu:latest` car elle est très complète.
    - Copier tout le code source, y compris l'historique `.git`, dans l'image.
    - Utiliser un build multi-étapes pour ne conserver que les artefacts de production nécessaires et exécuter les
      processus en tant qu'utilisateur non-root.
    - Exposer tous les ports du conteneur.

3. Dans un build Docker multi-étapes, comment copie-t-on un fichier ou un dossier d'une étape précédente (`builder`)
   vers l'étape finale ?
    - `COPY /builder/app /app`
    - `COPY --from=builder /app /app`
    - `MOVE --from=builder /app /app`
    - Il faut utiliser un volume partagé.

**Questions ouvertes**

4. Vous lancez un scan Trivy et il vous signale une vulnérabilité `HIGH` dans un paquet. Cependant, en lisant le
   rapport, vous voyez qu'il n'y a pas encore de "Fixed Version". Quelle est la bonne démarche à suivre ?
5. Pourquoi est-il important d'exécuter les processus dans un conteneur en tant qu'utilisateur non-`root` ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Identifier les vulnérabilités de sécurité connues (CVE) dans les paquets du système
   d'exploitation et les dépendances de l'application.
2. **Réponse correcte :** Utiliser un build multi-étapes pour ne conserver que les artefacts de production nécessaires
   et exécuter les processus en tant qu'utilisateur non-root.
3. **Réponse correcte :** `COPY --from=builder /app /app`

**Réponses aux questions ouvertes**

4. Lorsqu'une vulnérabilité est "unfixed", cela signifie que les mainteneurs du paquet n'ont pas encore publié de
   correctif. La démarche est la suivante :
    1. **Évaluer le risque :** Lire la description de la CVE. Est-ce que cette vulnérabilité nous affecte réellement ? (
       Par exemple, une faille dans le serveur FTP d'un paquet n'est pas un risque si nous n'utilisons pas le FTP).
    2. **Atténuation :** Peut-on désactiver la fonctionnalité vulnérable si on ne l'utilise pas ?
    3. **Acceptation du risque :** Si le risque est faible et inexploitable dans notre contexte, on peut décider de
       l'ignorer temporairement en ajoutant la CVE à un fichier d'ignore pour Trivy (`.trivyignore`) pour ne pas faire
       échouer le build, tout en documentant cette décision.
    4. **Surveillance :** Mettre en place une veille pour appliquer le correctif dès qu'il sera disponible.

5. C'est le **principe de moindre privilège**. Exécuter en tant que `root` donne au processus les pleins pouvoirs à
   l'intérieur du conteneur. Si un attaquant trouve une faille dans votre application et parvient à exécuter du code, il
   pourra faire ce qu'il veut : installer des logiciels malveillants, modifier des fichiers système, etc. Si
   l'application tourne en tant qu'utilisateur non privilégié, les permissions de l'attaquant seront limitées à celles
   de cet utilisateur, réduisant considérablement les dommages potentiels. C'est une couche de défense en profondeur
   essentielle.

</tab>
</tabs>

### Conclusion

La sécurité est une préoccupation à tous les niveaux, et vous venez de renforcer les fondations mêmes de votre
application. Vous ne vous contentez plus de faire confiance aux images que vous utilisez, vous les vérifiez. Vous savez
comment analyser vos conteneurs à la recherche de failles, mais surtout, comment concevoir des `Dockerfile`s en suivant
les meilleures pratiques de l'industrie pour créer des images plus petites, plus rapides et intrinsèquement plus sûres.
Intégrer ces pratiques dans votre pipeline CI/CD est la marque d'un processus de développement mature et professionnel.

Nous arrivons au terme de notre exploration des fondamentaux. Dans les derniers modules, nous allons nous concentrer sur
l'amélioration de l'expérience utilisateur finale, en abordant des sujets comme l'optimisation pour les moteurs de
recherche (SEO) et la gestion de projets complexes avec plusieurs environnements.

### Projets pour s'entraîner

* **Niveau Débutant : Créer un fichier `.dockerignore`**
    * **Objectif** : Empêcher des fichiers inutiles et sensibles d'être copiés dans l'image.
    * **Piste technique** : Créez un fichier `.dockerignore` à la racine de vos projets Symfony et Next.js. Ajoutez-y
      les dossiers et fichiers qui ne devraient jamais faire partie de l'image, comme `.git`, `.idea`/`.vscode`,
      `node_modules` (si vous faites le `npm install` dans le Dockerfile), et les fichiers locaux comme `.env.local`.

* **Niveau Intermédiaire : Scanner un dépôt Git**
    * **Objectif** : Utiliser Trivy pour trouver des secrets hardcodés.
    * **Piste technique** : Trivy peut aussi scanner un système de fichiers ou un dépôt. Lancez la commande `trivy fs .`
      à la racine de votre projet. Trivy va scanner vos fichiers et, en plus des vulnérabilités, il cherchera des "
      secrets" (clés d'API, mots de passe) qui auraient été accidentellement commités en clair.

* **Niveau Avancé : Utiliser des images "distroless"**
    * **Objectif** : Créer l'image la plus minimale possible.
    * **Piste technique** : Pour des applications compilées (comme en Go ou Rust), on peut utiliser des images "
      distroless" de Google, qui ne contiennent **que** l'application et ses dépendances, sans shell, ni gestionnaire de
      paquets. Essayez de créer un `Dockerfile` multi-étapes pour une application Node.js où l'étape finale part de
      `gcr.io/distroless/nodejs20-debian12` et ne copie que le dossier `node_modules` et les fichiers JS nécessaires.
      Comparez la taille de l'image finale.