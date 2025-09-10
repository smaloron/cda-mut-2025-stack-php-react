# Module 24 : Déploiement Cloud (AWS, Heroku, Azure)

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Comparer** les différents modèles de service Cloud : IaaS, PaaS et SaaS.
* **Décrire** les avantages et les inconvénients des principaux fournisseurs Cloud (AWS, Azure, Google Cloud) et des
  plateformes PaaS (Heroku, Platform.sh).
* **Déployer** une application conteneurisée sur une plateforme de type PaaS comme Heroku.
* **Gérer** la configuration de l'application en production (variables d'environnement, secrets).
* **Provisionner et lier** des services managés, comme une base de données PostgreSQL, à votre application.

### Introduction : Où construire votre restaurant ?

Vous avez les plans parfaits pour votre restaurant. Maintenant, où allez-vous le construire ?

1. **Le Terrain Vierge (Infrastructure as a Service - IaaS)** : Vous achetez un terrain nu. Vous devez tout faire
   vous-même : creuser les fondations (installer l'OS), tirer l'électricité (configurer le réseau), construire les
   murs (installer les serveurs web, les bases de données...). C'est le contrôle total, mais c'est énormément de
   travail. C'est l'approche des services comme **Amazon EC2**, **Google Compute Engine** ou **Azure VMs**.

2. **Le Parc d'Activités Viabilisé (Platform as a Service - PaaS)** : Vous louez un emplacement dans un parc
   d'activités. Le terrain est déjà prêt, avec l'eau, l'électricité et les routes déjà construites. Vous n'avez qu'à
   poser votre bâtiment préfabriqué (votre code ou vos conteneurs) et le brancher. La plateforme s'occupe de la
   maintenance de l'infrastructure sous-jacente. C'est beaucoup plus rapide et simple, avec un peu moins de contrôle.
   C'est l'approche de services comme **Heroku**, **Platform.sh**, ou **AWS Elastic Beanstalk**.

3. **Le Restaurant Clé en Main (Software as a Service - SaaS)** : Vous ne construisez rien du tout. Vous utilisez un
   service de restauration existant. Vous configurez le menu et la décoration, mais vous ne gérez ni la cuisine, ni les
   serveurs. C'est ce que vous faites quand vous utilisez Gmail, Salesforce ou Trello.

Pour les développeurs d'applications, le choix se situe souvent entre IaaS et PaaS. Pour un premier déploiement, le *
*PaaS est imbattable en termes de simplicité et de rapidité**. Nous allons nous concentrer sur cette approche en
utilisant **Heroku**, l'un des pionniers du PaaS.

### L'essentiel : Déployer notre stack sur Heroku

Heroku est une plateforme qui simplifie le déploiement. L'idée est simple : vous `git push` votre code vers Heroku, et
la plateforme s'occupe de tout le reste (build, déploiement, routage). Avec les conteneurs, c'est encore plus puissant.

#### 1. Prérequis : Préparer notre application pour Heroku

Heroku a quelques spécificités. Il ne lit pas directement notre `docker-compose.yml` multi-services. Nous devons le
décomposer en plusieurs "applications" Heroku qui communiqueront entre elles. Nous allons déployer :

* Une application pour notre **back-end Symfony**.
* Une application pour notre **front-end Next.js**.
* Un "add-on" pour la base de données **PostgreSQL**.
* Un "add-on" pour **Redis**.

Le point clé est que Heroku ne permet d'exposer qu'**un seul port par application** et qu'il ne lance qu'**une seule
commande**. Notre back-end qui nécessite Nginx + PHP-FPM pose un petit défi. La solution la plus simple est de tout
regrouper dans une seule image Docker.

#### 2. Déployer le Back-end Symfony

<procedure title="Déploiement du back-end sur Heroku">
    <step>
        <b>Installer le CLI Heroku</b> : Suivez les instructions sur le <a href="https://devcenter.heroku.com/articles/heroku-cli">site officiel</a> pour installer le CLI et vous connecter (<code>heroku login</code>).
    </step>
    <step>
        <b>Adapter le Dockerfile pour la production</b> : Nous avons besoin d'un Dockerfile qui lance à la fois Nginx et PHP-FPM. C'est un cas d'usage avancé qui nécessite un "script d'entrée".
        <warning>Pour simplifier ce module, nous allons utiliser une approche plus directe où nous utilisons le serveur web intégré de Symfony. Ce n'est <b>pas recommandé pour la haute production</b>, mais c'est parfait pour démarrer.</warning>
        Créez un fichier <code>heroku.yml</code> à la racine de votre projet Symfony.
        <code-block lang="yaml">
        # bloggy/heroku.yml
        build:
          docker:
            web: Dockerfile
        run:
          web: composer run-script post-install-cmd && vendor/bin/heroku-php-apache2 public/
        </code-block>
        (Heroku fournit un script `heroku-php-apache2` qui lance un serveur Apache prêt pour Symfony).
    </step>
    <step>
        <b>Créer l'application sur Heroku</b> :
        <code-block lang="bash">
        cd bloggy
        heroku create bloggy-backend-unique # Choisissez un nom unique
        </code-block>
    </step>
    <step>
        <b>Provisionner les add-ons</b> :
        <code-block lang="bash">
        heroku addons:create heroku-postgresql:essential-0 --as DATABASE
        heroku addons:create heroku-redis:essential-0 --as REDIS
        </code-block>
        Heroku va automatiquement créer les bases de données et ajouter les variables d'environnement <code>DATABASE_URL</code> et <code>REDIS_URL</code> à notre application. Magique !
    </step>
    <step>
        <b>Configurer les variables d'environnement</b> : Nous avons besoin de notre <code>APP_SECRET</code>.
        <code-block lang="bash">
        # Générez une clé de production
        php -r 'echo bin2hex(random_bytes(16));'
        # Configurez-la sur Heroku
        heroku config:set APP_SECRET=votre_cle_generee
        heroku config:set APP_ENV=prod
        </code-block>
    </step>
    <step>
        <b>Déployer</b> : Heroku utilise Git pour le déploiement.
        <code-block lang="bash">
        # Assurez-vous que votre code est commité
        git push heroku main # Pousse votre code vers la "remote" Heroku
        </code-block>
        Heroku va détecter le fichier <code>heroku.yml</code>, construire votre image Docker, la lancer, et votre API sera en ligne ! Vous pouvez voir les logs avec <code>heroku logs --tail</code>.
    </step>
</procedure>

#### 3. Déployer le Front-end Next.js

Le processus est très similaire pour le front-end.

1. **Créer l'application** : `cd ../bloggy-next && heroku create bloggy-frontend-unique`.
2. **Configurer les variables d'environnement** : La plus importante est l'URL de notre API back-end.
   ```bash
   # Récupérez l'URL de votre app back-end (heroku info -s | grep web_url)
   heroku config:set NEXT_PUBLIC_API_URL=https://bloggy-backend-unique.herokuapp.com
   ```
3. **Déployer** : Next.js est supporté nativement. Heroku détectera le `package.json` et saura comment builder et lancer
   l'application.
   ```bash
   git push heroku main
   ```

Votre application full-stack est maintenant en ligne, accessible au monde entier !

#### Exercice 1 : Mettre à jour la configuration CORS

**Énoncé** : Votre déploiement a fonctionné, mais votre application Next.js se plaint d'erreurs CORS. Pourquoi ? Comment
corriger cela ?

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

**Pourquoi ?**
Notre configuration CORS dans Symfony (`.env.local`) n'autorisait que `localhost`. L'URL de notre front-end en
production est maintenant `https://bloggy-frontend-unique.herokuapp.com`. Le back-end ne la reconnaît pas et bloque les
requêtes.

**Comment corriger ?**
Nous devons mettre à jour la variable d'environnement `CORS_ALLOW_ORIGIN` sur notre application Heroku **back-end**.

1. Allez dans le dossier du projet back-end (`bloggy`).
2. Exécutez la commande Heroku pour mettre à jour la configuration :
   ```bash
   heroku config:set CORS_ALLOW_ORIGIN='^https://bloggy-frontend-unique\.herokuapp\.com$'
   ```
   (Notez qu'on échappe le `.` car c'est une expression régulière).
   Heroku va redémarrer l'application avec la nouvelle configuration. Le problème CORS devrait être résolu.

</tab>
</tabs>

### Pour aller plus loin : AWS et l'approche IaaS/CaaS

Heroku est fantastique pour sa simplicité. Mais pour un contrôle total, une meilleure performance et souvent des coûts
plus bas à grande échelle, les entreprises se tournent vers les grands fournisseurs Cloud comme **AWS (Amazon Web
Services)**.

Déployer notre stack sur AWS serait un cours en soi, mais voici à quoi ressemblerait une architecture typique utilisant
des conteneurs :

* **Amazon ECS (Elastic Container Service) ou EKS (Elastic Kubernetes Service)** : C'est l'orchestrateur de conteneurs
  d'AWS (équivalent à Swarm/Kubernetes). C'est lui qui gérera nos conteneurs back-end et front-end.
* **Amazon RDS (Relational Database Service)** : Un service de base de données managé. On y créerait notre instance
  PostgreSQL.
* **Amazon ElastiCache** : Le service managé pour Redis.
* **Amazon ECR (Elastic Container Registry)** : Le registre où nous pousserions nos images Docker depuis notre CI/CD.
* **Application Load Balancer** : Pour distribuer le trafic entre nos différents conteneurs front-end et back-end.

Cette approche (appelée **Containers as a Service - CaaS**) est un juste milieu entre la simplicité du PaaS et le
contrôle total de l'IaaS.

### TP : Déployer une application complète sur Heroku

**Énoncé :**

Ce TP est l'aboutissement de nombreux modules. L'objectif est de prendre notre stack Docker locale et de la déployer
entièrement sur Heroku.

1. **Étape 1 : Préparer les dépôts Git.**
    * Heroku fonctionne mieux avec un dépôt Git par application. Séparez vos projets `bloggy` et `bloggy-next` dans deux
      dépôts Git distincts.

2. **Étape 2 : Déployer le back-end (Symfony).**
    * Suivez la procédure vue dans ce module : créer l'app, créer les add-ons (Postgres, Redis), configurer `APP_SECRET`
      et `APP_ENV`.
    * **Important** : Une fois l'application déployée, vous devez lancer les migrations de base de données ! Heroku
      permet d'exécuter une commande à distance :
      `heroku run php bin/console doctrine:migrations:migrate`
    * Vous pouvez aussi charger vos fixtures : `heroku run php bin/console doctrine:fixtures:load`.

3. **Étape 3 : Déployer le front-end (Next.js).**
    * Suivez la procédure pour créer l'application Next.js sur Heroku.
    * Configurez la variable d'environnement `NEXT_PUBLIC_API_URL` pour qu'elle pointe vers l'URL de votre application
      back-end Heroku.

4. **Étape 4 : Mettre à jour la configuration CORS et tester.**
    * Appliquez la correction de l'exercice 1 pour autoriser votre front-end à communiquer avec votre back-end. {collapsible="true"}
    * Visitez l'URL de votre application front-end. Naviguez, créez des articles. Tout devrait fonctionner comme en
      local, mais cette fois, c'est en ligne !

#### Correction TP : Déployer une application complète sur Heroku {collapsible="true"}



Ce TP est un processus qui combine les commandes et configurations vues tout au long du module. Il n'y a pas un seul
bloc de code final, mais une séquence d'actions.

**Points de succès critiques :**

* Les deux applications Heroku sont créées.
* Les add-ons Postgres et Redis sont correctement attachés à l'application back-end. Heroku gère automatiquement les
  `DATABASE_URL` et `REDIS_URL`.
* La variable `APP_SECRET` est définie sur le back-end.
* Les migrations ont été exécutées manuellement sur le back-end après le premier déploiement.
* La variable `NEXT_PUBLIC_API_URL` sur le front-end pointe bien vers l'URL `...herokuapp.com` du back-end.
* La variable `CORS_ALLOW_ORIGIN` sur le back-end est configurée pour autoriser l'URL du front-end.
* Chaque projet est poussé sur sa "remote" Heroku respective (`git push heroku main`).

Si vous arrivez au bout, félicitations, vous avez déployé une application full-stack moderne dans le cloud !



### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel modèle de service Cloud vous donne le plus de contrôle sur l'infrastructure (OS, réseau, etc.), mais aussi le
   plus de responsabilités de gestion ?
    - SaaS (Software as a Service)
    - PaaS (Platform as a Service)
    - IaaS (Infrastructure as a Service)
    - CaaS (Containers as a Service)

2. Heroku est un exemple de :
    - IaaS
    - PaaS
    - Service de base de données
    - Registre de conteneurs

3. Lorsque vous déployez une application Symfony sur Heroku, comment la plateforme sait-elle à quelle base de données se
   connecter ?
    - Il faut coder en dur l'URL de la base de données dans `doctrine.yaml`.
    - Heroku lit le fichier `.env.local` et l'utilise.
    - Quand on provisionne l'add-on PostgreSQL, Heroku injecte automatiquement une variable d'environnement
      `DATABASE_URL` dans l'application.
    - Il faut se connecter en SSH pour configurer la connexion manuellement.

**Questions ouvertes**

4. Pourquoi le déploiement sur une plateforme PaaS comme Heroku est-il généralement plus rapide et plus simple qu'un
   déploiement sur une IaaS comme Amazon EC2 ?
5. Après avoir poussé une nouvelle version de votre code Symfony qui contient une nouvelle migration de base de données,
   que devez-vous faire manuellement sur Heroku pour que le changement soit appliqué ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** IaaS (Infrastructure as a Service)
2. **Réponse correcte :** PaaS (Platform as a Service)
3. **Réponse correcte :** Quand on provisionne l'add-on PostgreSQL, Heroku injecte automatiquement une variable
   d'environnement `DATABASE_URL` dans l'application.

**Réponses aux questions ouvertes**

4. Une plateforme PaaS abstrait toute la complexité de la gestion de l'infrastructure sous-jacente. Le développeur n'a
   pas à se soucier de l'installation et de la maintenance de l'OS, du serveur web (Apache/Nginx), des runtimes (PHP,
   Node.js), de la configuration du réseau ou de la sécurité de bas niveau. Il se concentre uniquement sur le
   déploiement de son code. Sur une IaaS, le développeur est responsable de toutes ces tâches, ce qui demande beaucoup
   plus de temps, d'expertise et de maintenance.

5. Vous devez vous connecter à l'application via le CLI Heroku et lancer la commande de migration manuellement. La
   commande est : `heroku run php bin/console doctrine:migrations:migrate`. Le `git push` déploie uniquement le code, il
   n'exécute pas automatiquement les migrations sur la base de données.

</tab>
</tabs>

### Conclusion

Vous avez atteint le sommet ! Vous avez pris votre application locale et l'avez propulsée sur la scène mondiale. Vous
comprenez maintenant les différentes philosophies de déploiement Cloud et vous avez mis en pratique l'une des approches
les plus productives avec le PaaS. Vous savez comment gérer la configuration, provisionner des services externes et
connecter les différentes briques de votre application dans un environnement de production.

Le voyage du concepteur développeur d'applications est un cycle continu. De la conception à la production, puis de
l'analyse en production à la conception de la prochaine fonctionnalité. Vous avez maintenant une vue d'ensemble de ce
cycle complet. Les modules qui suivent vont nous permettre d'approfondir des sujets spécifiques et d'ajouter encore plus
de cordes à votre arc.

### Projets pour s'entraîner

* **Niveau Débutant : Utiliser les "Review Apps" de Heroku**
    * **Objectif** : Apprendre à créer des environnements de test automatiques.
    * **Piste technique** : Explorez la fonctionnalité "Review Apps" de Heroku. Configurez-la pour que, à chaque fois
      qu'une Pull Request est ouverte sur votre dépôt GitHub, Heroku déploie automatiquement une nouvelle instance
      éphémère de votre application avec le code de cette PR. C'est un outil incroyablement puissant pour la revue de
      code.

* **Niveau Intermédiaire : Déployer sur Platform.sh**
    * **Objectif** : Découvrir une autre plateforme PaaS.
    * **Piste technique** : Créez un compte sur Platform.sh, un autre PaaS très puissant, particulièrement bien adapté à
      Symfony. Suivez leur documentation pour configurer les fichiers `.platform/services.yaml` et `.platform.app.yaml`.
      Découvrez leur approche basée sur les branches Git pour créer des environnements de développement à la volée.

* **Niveau Avancé : Déploiement sur AWS avec Elastic Beanstalk**
    * **Objectif** : Faire ses premiers pas sur une plateforme IaaS/CaaS majeure.
    * **Piste technique** : Créez un compte AWS (ils ont une offre gratuite). Explorez le service Elastic Beanstalk.
      Essayez de déployer l'une de vos applications (back-end ou front-end) en utilisant leur CLI. Vous devrez "
      dockeriser" votre application et fournir la configuration à Elastic Beanstalk. C'est plus complexe qu'Heroku, mais
      c'est une compétence très valorisée.