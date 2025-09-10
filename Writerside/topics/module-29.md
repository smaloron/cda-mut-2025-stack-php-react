# Module 29 : Multi-environnement, multi-tenant

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Différencier** les environnements de développement (dev), de pré-production (staging) et de production (prod).
* **Mettre en place** une gestion de la configuration par environnement en utilisant les fichiers `.env` de Symfony et
  Next.js.
* **Expliquer** le concept d'une architecture multi-tenant et ses cas d'usage.
* **Comparer** les différentes stratégies d'implémentation du multi-tenant (base de données séparées, schémas séparés,
  colonne partagée).
* **Comprendre** comment adapter une application Symfony pour supporter une stratégie multi-tenant simple (colonne
  partagée).

### Introduction : La chaîne de restaurants et ses cuisines

Imaginez que notre chaîne de restaurants est en pleine expansion. La gestion ne se limite plus à un seul restaurant.

1. **Les différents environnements (Les différentes cuisines)**
    * **La Cuisine de Test (Environnement de Développement)** : C'est le laboratoire du chef. C'est ici qu'il
      expérimente de nouvelles recettes, fait des erreurs, mélange des ingrédients. Le désordre est permis. C'est votre
      machine locale (`APP_ENV=dev`).
    * **Le Restaurant Pilote (Environnement de Staging/Pré-production)** : C'est un vrai restaurant, ouvert à un public
      restreint (les employés, quelques clients fidèles). On y sert les nouvelles recettes validées par le chef pour
      voir comment elles sont accueillies en conditions quasi-réelles, avant de les proposer à tout le monde. C'est un
      serveur qui est une copie conforme de la production.
    * **Tous les Restaurants de la Chaîne (Environnement de Production)** : Ce sont les restaurants ouverts au grand
      public. Tout doit y être parfait, testé et validé. Les erreurs sont coûteuses. C'est votre application en ligne (
      `APP_ENV=prod`).

2. **Le Multi-Tenant (La franchise)**
   Maintenant, imaginez que vous vendez votre concept de restaurant en franchise. Chaque franchisé (un **tenant** ou "
   locataire") a son propre restaurant. Ils utilisent tous le même menu de base, les mêmes processus, la même
   application de caisse (votre **codebase**), mais les données de chaque restaurant (leurs employés, leurs ventes,
   leurs stocks) doivent être **strictement séparées**. C'est ça, le **multi-tenant** : une seule instance de
   l'application qui sert plusieurs clients de manière isolée.

### L'essentiel : Gérer la configuration par environnement

La clé pour gérer plusieurs environnements est de séparer le **code** (qui est le même partout) de la **configuration
** (qui change pour chaque environnement).

#### 1. La puissance des fichiers `.env`

Nous les utilisons depuis le début, mais il est temps de comprendre toute leur puissance. Symfony et Next.js ont un
système de surcharge sophistiqué. Pour un environnement de `staging`, Symfony chargera les fichiers dans cet ordre (le
dernier surcharge les précédents) :

1. `.env` (valeurs par défaut, commitées sur Git)
2. `.env.local` (vos secrets locaux, non commité)
3. `.env.staging` (valeurs par défaut pour la pré-production, commitées)
4. `.env.staging.local` (secrets pour la pré-production, non commité, spécifique au serveur)

**Exemple de cas d'usage :**

* **URL de l'API** :
    * Dans `.env.development.local` (Next.js) : `NEXT_PUBLIC_API_URL=http://localhost:8000`
    * Dans les variables d'environnement du serveur de staging : `NEXT_PUBLIC_API_URL=https://api.staging.monsite.com`
    * Dans les variables d'environnement du serveur de prod : `NEXT_PUBLIC_API_URL=https://api.monsite.com`
* **Clés d'API tierces (Stripe, etc.)** :
    * Vous utiliserez les clés de test (sandbox) en dev et staging.
    * Vous utiliserez les clés de production (live) uniquement en prod.

Cette approche permet d'utiliser le même code et de le déployer dans n'importe quel environnement, en changeant
simplement la configuration.

#### Exercice 1 : Configurer un environnement de test

**Énoncé** : Votre application Symfony utilise un service externe pour envoyer des emails. En production, vous utilisez
une vraie clé API. En test, vous voulez utiliser un service "fake" qui n'envoie pas de vrais emails. Configurez vos
fichiers de service pour que le bon service soit injecté en fonction de l'environnement.

##### Correction exercice 1 {collapsible="true"}

On peut utiliser la configuration conditionnelle des services dans Symfony.

1. **Définir les deux services dans `config/services.yaml`**
   ```yaml
   # config/services.yaml
   services:
       _defaults:
           autowire: true
           autoconfigure: true

       # ...
       
       # Le vrai service
       App\Service\RealEmailSender: ~
       
       # Le faux service
       App\Service\FakeEmailSender: ~
       
       # On définit un alias. Par défaut, il pointe vers le vrai service.
       App\Service\EmailSenderInterface: '@App\Service\RealEmailSender'
   ```
   (Les deux classes doivent implémenter la même interface `EmailSenderInterface`).

2. **Surcharger l'alias pour l'environnement de test**
   Créez un fichier `config/packages/test/services.yaml` (ou modifiez-le s'il existe).
   ```yaml
   # config/packages/test/services.yaml
   services:
       # Pour l'environnement de test, on change la cible de l'alias.
       App\Service\EmailSenderInterface: '@App\Service\FakeEmailSender'
   ```
   Maintenant, quand vous injecterez `EmailSenderInterface` dans vos services, Symfony injectera `RealEmailSender` en
   `dev` et `prod`, mais `FakeEmailSender` en `test`.


### Pour aller plus loin : Introduction à l'architecture Multi-Tenant

Le multi-tenant est une architecture où une seule instance de l'application dessert plusieurs "tenants". Un tenant est
un groupe d'utilisateurs qui partagent un accès commun avec des privilèges spécifiques à des données (ex: une entreprise
cliente, une franchise...).

#### 1. Stratégies d'isolation des données

Comment s'assurer que le franchisé A ne voit jamais les données du franchisé B ?

* **Base de données séparée** : Chaque tenant a sa propre base de données. C'est l'isolation la plus forte et la plus
  sécurisée. C'est aussi la plus complexe à gérer et la plus coûteuse.
* **Schéma séparé** : Dans les SGBD qui le supportent (comme PostgreSQL), chaque tenant a son propre "schéma" à
  l'intérieur d'une même base de données. C'est un bon compromis entre isolation et coût.
* **Table partagée avec une colonne discriminante** : C'est l'approche la plus simple à mettre en œuvre. Toutes les
  données de tous les tenants sont dans les mêmes tables. Une colonne `tenant_id` sur chaque table permet de filtrer les
  données pour ne montrer que celles du tenant courant. C'est la moins isolée, mais souvent suffisante et la plus facile
  à scaler.

```plantuml
@startuml
!theme vibrant

package "Stratégie : Base de données séparée" {
    database "DB Tenant A"
    database "DB Tenant B"
}

package "Stratégie : Schéma séparé" {
    database "DB Commune" {
        schema "Schema A"
        schema "Schema B"
    }
}

package "Stratégie : Table partagée" {
    database "DB Commune" {
        table "Invoices" as T {
          id
          amount
          tenant_id
        }
    }
}
@enduml
```

#### 2. Implémenter le Multi-Tenant avec une colonne `tenant_id`

C'est l'approche la plus courante pour commencer.

1. **Identifier le tenant courant** : La première étape est de savoir pour quel tenant la requête est faite. Souvent,
   c'est basé sur le sous-domaine (`tenant-a.monsite.com`), ou sur l'utilisateur qui est connecté (chaque utilisateur
   appartient à un tenant).

2. **Ajouter `tenant_id` aux entités** : Ajoutez une relation `ManyToOne` vers une entité `Tenant` sur toutes les
   entités qui doivent être isolées (Articles, Catégories, etc.).

3. **Filtrer automatiquement les requêtes** : C'est la partie magique. On ne veut pas ajouter
   `->andWhere('entity.tenant = :current_tenant')` à chaque requête Doctrine. C'est fastidieux et source d'erreurs. On
   utilise un **Filtre Doctrine**. C'est une classe qui ajoute automatiquement cette condition `WHERE` à **toutes** les
   requêtes SQL que Doctrine exécute.

Un `Event Listener` de Symfony peut identifier le tenant au début de chaque requête et activer le filtre Doctrine avec
le bon ID de tenant.

### TP : Mettre en place une gestion d'environnement pour les clés d'API

**Énoncé :**

L'objectif est de configurer notre application Next.js pour qu'elle utilise une clé d'API différente pour un service
externe (par exemple, un service de cartographie) en fonction de l'environnement.

1. **Étape 1 : Créer les fichiers d'environnement.**
    * Dans votre projet Next.js, créez deux fichiers (s'ils n'existent pas) :
        * `.env.development` (pour l'environnement de développement)
        * `.env.production` (pour l'environnement de production)
    * Ces fichiers ne doivent **pas** être commités. Utilisez `.env.development.local` et `.env.production.local` dans
      un vrai projet.

2. **Étape 2 : Définir les variables.**
    * Dans `.env.development`, ajoutez : `NEXT_PUBLIC_MAPS_API_KEY=key_dev_12345`
    * Dans `.env.production`, ajoutez : `NEXT_PUBLIC_MAPS_API_KEY=key_prod_ABCDE`
    * Le préfixe `NEXT_PUBLIC_` est nécessaire pour que la variable soit accessible dans le code du navigateur.

3. **Étape 3 : Utiliser la variable dans le code.**
    * Créez un composant ou une page de test.
    * Affichez la valeur de la clé d'API en utilisant `process.env.NEXT_PUBLIC_MAPS_API_KEY`.

4. **Étape 4 : Tester les différents environnements.**
    * Lancez votre application en mode développement (`npm run dev`). Vérifiez que la clé affichée est `key_dev_12345`.
    * Arrêtez le serveur. Buildez et lancez l'application en mode production (`npm run build` puis `npm run start`).
      Vérifiez que la clé affichée est maintenant `key_prod_ABCDE`.

#### Correction TP : Mettre en place une gestion d'environnement {collapsible="true"}



##### Étape 1 & 2 : Les fichiers `.env`

Fichier `.env.development`:

```dotenv
NEXT_PUBLIC_MAPS_API_KEY=key_dev_12345
```

Fichier `.env.production`:

```dotenv
NEXT_PUBLIC_MAPS_API_KEY=key_prod_ABCDE
```

##### Étape 3 : Le composant

```jsx
// src/pages/maps.js
export default function MapsPage() {
    // Next.js remplace cette variable au moment du build
    const apiKey = process.env.NEXT_PUBLIC_MAPS_API_KEY;

    return (
        <div>
            <h1>Page de test de la carte</h1>
            <p>
                La clé d'API utilisée pour cet environnement est :
                <strong>{apiKey}</strong>
            </p>
        </div>
    );
}
```

##### Étape 4 : Le test

* `npm run dev` : En visitant `/maps`, la page affichera `key_dev_12345`.
* `npm run build && npm run start` : En visitant `/maps`, la page affichera `key_prod_ABCDE`.

Next.js a bien "injecté" la bonne variable d'environnement au moment du build pour chaque environnement, vous permettant
d'utiliser le même code partout.


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le but principal d'un environnement de "staging" (pré-production) ?
    - Permettre aux développeurs d'expérimenter librement.
    - Tester la dernière version du code dans un environnement identique à la production avant le déploiement final.
    - Exécuter les tests unitaires et d'intégration.
    - Servir le trafic des utilisateurs finaux.

2. Dans une architecture multi-tenant avec une stratégie de "table partagée", comment les données d'un client sont-elles
   isolées de celles d'un autre ?
    - Chaque client a sa propre base de données.
    - Par une colonne `tenant_id` sur chaque table partagée, utilisée pour filtrer toutes les requêtes.
    - Par un chiffrement des données spécifique à chaque client.
    - Les données ne sont pas vraiment isolées.

3. Dans Next.js, pour qu'une variable d'environnement définie dans un fichier `.env` soit accessible dans le code du
   navigateur, que doit-elle avoir comme préfixe ?
    - `REACT_APP_`
    - `NODE_`
    - `NEXT_PUBLIC_`
    - `PUBLIC_`

**Questions ouvertes**

4. Pourquoi est-il crucial de ne jamais commiter sur Git des fichiers comme `.env.local` ou `.env.production` ?
5. Citez un avantage et un inconvénient de la stratégie multi-tenant "une base de données par tenant".

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Tester la dernière version du code dans un environnement identique à la production avant le
   déploiement final.
2. **Réponse correcte :** Par une colonne `tenant_id` sur chaque table partagée, utilisée pour filtrer toutes les
   requêtes.
3. **Réponse correcte :** `NEXT_PUBLIC_`

**Réponses aux questions ouvertes**

4. Ces fichiers contiennent des informations sensibles et spécifiques à un environnement, comme des secrets, des clés
   d'API, des mots de passe de base de données. Les commiter sur Git les exposerait à toutes les personnes ayant accès
   au dépôt de code. C'est une faille de sécurité majeure. La configuration de production, en particulier, doit être
   gérée via des mécanismes sécurisés sur le serveur de déploiement (variables d'environnement du système, gestionnaires
   de secrets cloud), jamais via Git.

5.
    * **Avantage :** **Isolation et sécurité maximales**. Les données d'un tenant sont physiquement séparées des autres.
      Une erreur de code ou une attaque sur la base de données d'un tenant ne peut pas affecter les autres. La
      restauration d'un seul tenant est également plus simple.

* **Inconvénient :** **Coût et complexité de maintenance**. Gérer des centaines ou des milliers de bases de données est
  une charge opérationnelle énorme (mises à jour de schéma, sauvegardes, monitoring). Le coût des ressources (chaque
  base de données consomme de la RAM/CPU) est également beaucoup plus élevé.

</tab>
</tabs>

### Conclusion

Vous avez maintenant ajouté à votre panoplie d'architecte la capacité de penser au-delà d'une seule application et d'un
seul environnement. Vous savez comment structurer votre configuration pour déployer votre code de manière fiable en
développement, en pré-production et en production. Vous comprenez également les enjeux et les stratégies des
architectures multi-tenant, qui sont la clé pour construire des applications SaaS (Software as a Service) scalables.

Nous arrivons à la fin de notre parcours d'apprentissage. Vous avez voyagé de la conception d'une simple route Symfony à
l'orchestration d'une application full-stack complexe dans le cloud. Le dernier module sera l'occasion de rassembler
toutes ces connaissances pour réaliser un projet final d'intégration, une véritable soutenance de vos compétences de
Concepteur Développeur d'Applications.

### Projets pour s'entraîner

* **Niveau Débutant : Gérer les "feature flags"**
    * **Objectif** : Apprendre à déployer du code désactivé.
    * **Piste technique** : Un "feature flag" est une variable d'environnement qui active/désactive une nouvelle
      fonctionnalité. Dans votre code Next.js, ajoutez une variable `NEXT_PUBLIC_FEATURE_NEW_DESIGN_ENABLED=false`. Dans
      votre composant, affichez l'ancien design ou le nouveau en fonction de la valeur de cette variable. Cela permet de
      déployer le code en production en toute sécurité et de n'activer la fonctionnalité que lorsque vous êtes prêt.

* **Niveau Intermédiaire : Implémenter un filtre Doctrine**
    * **Objectif** : Mettre en pratique la stratégie multi-tenant "colonne partagée".
    * **Piste technique** : (Projet complexe) Suivez la documentation de Symfony sur les "Filtres Doctrine". Créez une
      entité `Tenant` et une entité `User` liée à un `Tenant`. Ajoutez une relation `ManyToOne` vers `Tenant` sur votre
      entité `Article`. Créez un filtre SQL (`TenantFilter`) qui ajoute la condition `tenant_id = ?` à toutes les
      requêtes sur `Article`. Créez un `EventListener` qui, après l'authentification, récupère le tenant de
      l'utilisateur connecté et active le filtre avec le bon ID.

* **Niveau Avancé : Découvrir une plateforme de gestion de configuration**
    * **Objectif** : Comprendre comment les secrets sont gérés dans les grandes entreprises.
    * **Piste technique** : Renseignez-vous sur des outils comme HashiCorp Vault ou AWS Secrets Manager. Installez Vault
      localement en mode `dev`. Apprenez à y stocker un secret (comme une clé d'API) et à le lire via son API HTTP.
      Modifiez votre application Symfony pour qu'elle récupère ses secrets depuis Vault au démarrage, plutôt que depuis
      des fichiers `.env`. C'est une compétence très recherchée en DevOps.