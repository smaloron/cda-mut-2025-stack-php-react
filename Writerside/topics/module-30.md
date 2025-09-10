Félicitations ! Vous êtes arrivés au bout de ce long et intense voyage. Vous avez assemblé, pièce par pièce, toutes les
compétences nécessaires pour devenir un Concepteur Développeur d'Applications moderne. De la base de données au
navigateur, de la première ligne de code au déploiement dans le cloud, vous avez touché à toutes les facettes de la
création d'une application web full-stack. Il est maintenant temps de rassembler tout ce que vous avez appris, de mettre
vos compétences à l'épreuve et de construire quelque chose de complet, de cohérent et de professionnel.

---

# Module 30 : Projet final d’intégration & présentation

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Appliquer** l'ensemble des concepts appris durant la formation (Symfony, Next.js, Doctrine, Docker, CI/CD, etc.)
  pour réaliser un projet complet de A à Z.
* **Architecturer** une application full-stack en partant d'un cahier des charges fonctionnel.
* **Organiser** votre travail de manière autonome et résoudre les problèmes rencontrés.
* **Présenter** votre projet de manière professionnelle, en justifiant vos choix techniques et architecturaux.
* **Démontrer** la fonctionnalité de votre application et la robustesse de votre processus de développement.

### Introduction : La construction du restaurant signature

Tout au long de cette formation, nous avons utilisé l'analogie du restaurant. Nous avons appris à construire la
cuisine (le back-end), à aménager la salle (le front-end), à gérer le stock (la base de données), à optimiser le
service (le cache), à mettre en place un contrôle qualité (les tests) et même à planifier une expansion en franchise (
les microservices).

Maintenant, c'est à vous de jouer. Vous n'êtes plus un apprenti qui suit les recettes. Vous êtes le **Chef Exécutif et
l'Architecte**. On vous donne un terrain vague, un concept, et un budget. Votre mission : concevoir et construire votre
propre restaurant signature, de la première brique à l'inauguration. Ce projet final n'est pas juste un exercice. C'est
la synthèse de votre savoir-faire, la preuve tangible de votre transformation en un concepteur développeur compétent et
autonome.

### Le projet : "Rate My Spot" - une plateforme de notation de lieux

L'objectif est de créer une application web permettant aux utilisateurs de s'inscrire, de soumettre des "spots" (lieux,
comme des restaurants, des parcs, des cafés...) et de les noter.

#### Cahier des charges fonctionnel

**Utilisateurs non authentifiés :**

* Peuvent voir la liste de tous les spots.
* Peuvent voir la page de détail d'un spot, y compris sa note moyenne et les avis des autres utilisateurs.
* Peuvent filtrer les spots par catégorie.
* Peuvent s'inscrire.

**Utilisateurs authentifiés (`ROLE_USER`) :**

* Peuvent faire tout ce qu'un utilisateur non authentifié peut faire.
* Peuvent soumettre un nouvel avis (une note de 1 à 5 et un commentaire) pour un spot.
* Ne peuvent soumettre qu'un seul avis par spot.
* Peuvent modifier ou supprimer leurs propres avis.

**Administrateurs (`ROLE_ADMIN`) :**

* Peuvent faire tout ce qu'un utilisateur authentifié peut faire.
* Peuvent créer, modifier et supprimer n'importe quel spot.
* Peuvent créer et gérer les catégories de spots.
* Peuvent supprimer n'importe quel avis.

#### Contraintes techniques (la stack imposée)

* **Back-end** : Symfony, avec API Platform pour exposer les ressources.
* **Front-end** : Next.js, avec rendu côté serveur (SSR/SSG) lorsque c'est pertinent.
* **Base de données** : PostgreSQL.
* **Cache** : Redis.
* **Authentification** : Basée sur JWT.
* **Tests** : Tests unitaires (PHPUnit) pour la logique métier critique, et tests E2E (Cypress) pour le parcours
  utilisateur principal (connexion, ajout d'un avis).
* **Développement local** : L'ensemble de la stack doit être orchestré avec Docker Compose.
* **CI/CD** : Un pipeline GitHub Actions doit au minimum lancer les tests et le linting à chaque push.

### Les grandes étapes du projet

Ce projet est un marathon, pas un sprint. Décomposez-le en étapes logiques.

<procedure title="Plan de développement suggéré">
    <step id="architecture">
        <b>1. Architecture et Modélisation (1 jour)</b>
        
<div>
Ne codez pas ! Prenez une feuille de papier ou un outil de modélisation.
        <ul>
            <li>Définissez vos entités Doctrine : <code>User</code>, <code>Spot</code>, <code>Category</code>, <code>Review</code>.</li>
            <li>Dessinez les relations entre elles (OneToMany, ManyToOne, etc.).</li>
            <li>Définissez les endpoints API dont vous aurez besoin et les données qu'ils devront exposer (pensez aux groupes de sérialisation).</li>
            <li>Esquissez les principales pages de votre interface Next.js.</li>
        </ul>
</div>
    
</step>
    <step id="backend">
        <b>2. Construction du Back-end (3-4 jours)</b>
        <div>
        <ul>
            <li>Initialisez le projet Symfony.</li>
            <li>Créez les entités et les migrations.</li>
            <li>Mettez en place API Platform et exposez vos ressources avec les bons groupes de sérialisation.</li>
            <li>Implémentez le système d'authentification JWT et la sécurité des routes.</li>
            <li>Écrivez les fixtures pour avoir des données de test.</li>
            <li>Écrivez quelques tests unitaires pour votre logique métier (ex: le calcul de la note moyenne d'un spot).</li>
        </ul>
</div>
    </step>
    <step id="docker">
        <b>3. Mise en place de l'environnement Docker (1 jour)</b>
        <div>
        <ul>
            <li>Créez les <code>Dockerfile</code>s pour le back-end et le front-end.</li>
            <li>Écrivez le <code>docker-compose.yml</code> pour orchestrer toute la stack (Nginx, Symfony, Next.js, Postgres, Redis, Mercure si besoin).</li>
            <li>Validez que tous les services démarrent et communiquent correctement.</li>
        </ul>
</div>
    </step>
    <step id="frontend">
        <b>4. Construction du Front-end (3-4 jours)</b>
        <div>
        <ul>
            <li>Initialisez le projet Next.js.</li>
            <li>Créez les pages statiques (Accueil, Liste des spots).</li>
            <li>Implémentez la consommation de l'API avec <code>getServerSideProps</code> ou <code>getStaticProps</code>.</li>
            <li>Mettez en place la gestion de l'authentification (Contexte, page de login, routes protégées).</li>
            <li>Créez les formulaires pour ajouter un avis et/ou un spot.</li>
        </ul>
</div>
    </step>
    <step id="tests-ci">
        <b>5. Tests d'intégration et CI/CD (2 jours)</b>
        <div>
        <ul>
            <li>Configurez Cypress.</li>
            <li>Écrivez 2-3 scénarios E2E critiques (ex: inscription, connexion, ajout d'un avis).</li>
            <li>Mettez en place votre pipeline GitHub Actions pour lancer les tests PHPUnit et Cypress.</li>
            <li>(Bonus) Ajoutez une étape de build & push des images Docker.</li>
        </ul
></div>
    </step>
    <step id="presentation">
        <b>6. Préparation de la soutenance (1 jour)</b>
        <div>
        <ul>
            <li>Préparez un support de présentation (slides).</li>
            <li>Rédigez une documentation simple (README.md) expliquant comment lancer le projet.</li>
            <li>Répétez votre démonstration.</li>
        </ul>
</div>
    </step>
</procedure>

### La soutenance : Présenter votre travail

La soutenance est aussi importante que le code lui-même. C'est votre chance de démontrer non seulement *ce que* vous
avez fait, mais aussi *pourquoi* vous l'avez fait.

**Structure type d'une présentation :**

1. **Introduction (2 min)**
    * Présentez-vous.
    * Décrivez le projet "Rate My Spot" et ses objectifs.
    * Annoncez le plan de votre présentation.
2. **Architecture et Choix Techniques (5 min)**
    * Présentez votre diagramme d'entités.
    * Expliquez pourquoi vous avez choisi cette stack (Symfony/API Platform, Next.js...). Justifiez les avantages.
    * Montrez votre `docker-compose.yml` et expliquez le rôle de chaque service.
3. **Démonstration Live (10-15 min)**
    * Montrez les parcours utilisateurs clés.
        * Parcours visiteur : voir la liste, voir un détail.
        * Parcours utilisateur connecté : se connecter, ajouter/modifier un avis.
        * Parcours admin : se connecter en tant qu'admin, supprimer un avis ou un spot.
    * Montrez le code d'une fonctionnalité intéressante (ex: la gestion du contexte d'authentification, une requête DQL
      complexe, la configuration d'un test E2E).
    * Montrez que vos tests passent (`./bin/phpunit`, `npx cypress run`).
    * Montrez votre pipeline GitHub Actions (une exécution réussie).
4. **Défis et Améliorations (3 min)**
    * Parlez d'une difficulté technique que vous avez rencontrée et comment vous l'avez surmontée.
    * Proposez des pistes pour de futures améliorations (ex: "J'aimerais ajouter des notifications en temps réel avec
      Mercure", "Je pourrais optimiser cette page en SSG avec revalidation").
5. **Conclusion et Questions/Réponses (5 min)**
    * Résumez ce que vous avez accompli.
    * Ouvrez la session de questions.

### Critères d'évaluation

* **Complétude fonctionnelle** : Est-ce que l'application respecte le cahier des charges ?
* **Qualité du code** : Le code est-il propre, lisible, bien structuré et commenté ?
* **Maîtrise de la stack** : L'utilisation de Symfony, Next.js, Docker, etc. est-elle correcte et pertinente ?
* **Robustesse** : L'application est-elle testée ? Gère-t-elle les cas d'erreur ?
* **Architecture** : Les choix d'architecture (modèle de données, API...) sont-ils judicieux et bien justifiés ?
* **Qualité de la présentation** : La présentation est-elle claire, structurée ? La communication est-elle
  professionnelle ?

### Conclusion finale de la formation

Ce projet final est le point culminant de votre parcours. C'est l'occasion de prouver, à vous-même et aux autres, que
vous avez acquis les compétences, la méthodologie et l'autonomie d'un véritable Concepteur Développeur d'Applications.

Le chemin a été long et exigeant. Vous avez appris non pas un, mais deux frameworks majeurs. Vous avez jonglé avec des
bases de données, des caches, des conteneurs, des pipelines d'automatisation. Vous avez appris à penser comme un
développeur back-end, un développeur front-end, un architecte système et un ingénieur DevOps.

Le monde du développement web évolue à une vitesse folle, mais les fondations que vous avez posées ici sont solides et
durables. Les principes de séparation des responsabilités, de testabilité, de performance et de sécurité que vous avez
appris vous serviront tout au long de votre carrière, quelles que soient les technologies de demain.

Je suis incroyablement fier du chemin que vous avez parcouru. Maintenant, lancez-vous dans ce projet final avec
confiance et créativité. Construisez quelque chose dont vous serez fier. L'aventure ne fait que commencer. Bonne chance 