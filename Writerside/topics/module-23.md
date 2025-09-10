# Module 23 : Logging & monitoring en production

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** la différence et l'importance du logging (journaux) et du monitoring (surveillance).
* **Configurer** Monolog, le gestionnaire de logs de Symfony, pour écrire des logs dans différents formats et
  destinations.
* **Ajouter** des logs personnalisés dans votre code pour tracer des événements métier importants.
* **Comprendre** l'architecture d'une stack de monitoring moderne (ex: ELK Stack).
* **Intégrer** un service de suivi d'erreurs comme Sentry pour être alerté en temps réel des exceptions en production.

### Introduction : Le tableau de bord et la boîte noire de l'avion

Piloter un avion de ligne est une tâche complexe. Le pilote ne se contente pas de regarder par le cockpit. Il a devant
lui un immense tableau de bord.

1. **Le Monitoring (Le tableau de bord)** : C'est l'ensemble des cadrans qui donnent une vue d'ensemble de la santé de
   l'avion en temps réel. L'altitude, la vitesse, le niveau de carburant, la pression de la cabine... Ces indicateurs
   permettent de savoir si tout fonctionne nominalement (`OK`) ou si un paramètre dérive (`Alerte`). Le monitoring
   répond à la question : "**Comment va le système maintenant ?**".

2. **Le Logging (La boîte noire)** : En cas de problème, le tableau de bord ne suffit pas. Les enquêteurs vont chercher
   la boîte noire. Elle a enregistré, seconde par seconde, une chronique détaillée de tout ce qui s'est passé : chaque
   action du pilote, chaque communication radio, chaque paramètre de chaque moteur. Les logs sont cette chronique
   détaillée qui permet de reconstituer les événements après coup pour comprendre *pourquoi* un problème est survenu. Le
   logging répond à la question : "**Que s'est-il passé ?**".

Pour gérer une application en production, vous avez besoin des deux : un tableau de bord pour la surveillance en direct,
et une boîte noire pour l'analyse post-mortem.

### L'essentiel : Enregistrer les événements avec Monolog

Symfony est livré avec une des meilleures librairies de logging du monde PHP : **Monolog**. Elle est extrêmement
flexible et nous permet de gérer nos "boîtes noires".

#### 1. Configuration de base de Monolog

La configuration se trouve dans `config/packages/monolog.yaml`. Par défaut, en environnement de développement (`dev`),
Symfony logue beaucoup de choses dans le fichier `var/log/dev.log`. En production (`prod`), il est plus sélectif pour ne
pas remplir le disque dur.

Un log est composé de deux choses :

* Un **niveau de criticité** : `DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, `EMERGENCY`.
* Un **message** et un **contexte** (un tableau de données supplémentaires).

**Exemple de configuration :**

```yaml
# config/packages/prod/monolog.yaml
monolog:
  handlers:
    main:
      type: fingers_crossed
      action_level: error # N'écrit les logs que si une erreur (ou plus grave) se produit
      handler: nested
      buffer_size: 50
    nested:
      type: stream
      path: "%kernel.logs_dir%/%kernel.environment%.log"
      level: debug # Mais on garde en mémoire tous les logs à partir de debug
```

Cette configuration est très intelligente : elle ne va rien écrire dans le fichier de log tant que tout va bien. Mais
dès qu'une erreur (`ERROR`) se produit, elle "ouvre les vannes" et écrit dans le fichier non seulement l'erreur, mais
aussi les 50 messages de log précédents (`DEBUG`, `INFO`...), donnant ainsi un contexte précieux pour le débogage.

#### 2. Ajouter des logs personnalisés

Le vrai pouvoir du logging vient lorsque vous enregistrez vos propres événements métier. Pour cela, on injecte le
service `LoggerInterface`.

```php
// src/Service/PublicationManager.php
use Psr\Log\LoggerInterface;

class PublicationManager
{
    private EntityManagerInterface $entityManager;
    private LoggerInterface $logger; // On injecte le logger

    public function __construct(EntityManagerInterface $entityManager, LoggerInterface $logger)
    {
        $this->entityManager = $entityManager;
        $this->logger = $logger;
    }

    public function publish(Article $article): bool
    {
        if ($article->isPublished()) {
            // On logue un avertissement si on essaie de publier un article déjà publié
            $this->logger->warning('Attempted to publish an already published article.', [
                'article_id' => $article->getId(),
                'user_id' => $this->security->getUser()->getId(), // Si on a le service Security
            ]);
            return false;
        }

        $article->setPublishedAt(new \DateTimeImmutable());
        $this->entityManager->flush();

        // On logue une information de succès
        $this->logger->info('Article published successfully.', [
            'article_id' => $article->getId(),
            'article_title' => $article->getTitle(),
        ]);

        return true;
    }
}
```

Ces logs sont inestimables. Si un jour un client vous dit "J'ai essayé de publier mon article et ça n'a pas marché",
vous pourrez aller voir dans vos logs et peut-être trouver l'avertissement qui vous expliquera exactement pourquoi.

#### Exercice 1 : Logger les tentatives de connexion échouées

**Énoncé** : Pour des raisons de sécurité, il est très important de surveiller les tentatives de connexion échouées.
Modifiez la configuration de Symfony pour écouter l'événement d'échec d'authentification et logger une notice à chaque
fois.
**Indice** : Vous devrez créer un "Event Subscriber" qui écoute l'événement
`Symfony\Component\Security\Http\Event\LoginFailureEvent`.

##### Correction exercice 1 {collapsible="true"}

<tabs>
<tab title="Réponse">

1. **Créer le Subscriber**
   ```bash
   symfony console make:subscriber AuthenticationSubscriber
   ```

2. **Implémenter la logique dans `src/EventSubscriber/AuthenticationSubscriber.php`**
   ```php
   namespace App\EventSubscriber;
   
   use Psr\Log\LoggerInterface;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;
   use Symfony\Component\Security\Http\Event\LoginFailureEvent;
   
   class AuthenticationSubscriber implements EventSubscriberInterface
   {
       private LoggerInterface $logger;
   
       public function __construct(LoggerInterface $logger)
       {
           $this->logger = $logger;
       }
   
       public static function getSubscribedEvents(): array
       {
           return [
               LoginFailureEvent::class => 'onLoginFailure',
           ];
       }
   
       public function onLoginFailure(LoginFailureEvent $event): void
       {
           // On récupère l'email entré par l'utilisateur depuis la requête
           $email = $event->getRequest()->request->get('username'); // 'username' est la clé par défaut
           $ipAddress = $event->getRequest()->getClientIp();
   
           $this->logger->notice('Login failure.', [
               'email' => $email,
               'ip_address' => $ipAddress,
           ]);
       }
   }
   ```
   Désormais, chaque tentative de connexion ratée laissera une trace dans vos logs, vous permettant de détecter
   d'éventuelles attaques par force brute.

</tab>
</tabs>

### Pour aller plus loin : Monitoring centralisé et suivi d'erreurs

Écrire dans des fichiers sur le disque, c'est bien, mais en production, vous aurez plusieurs serveurs. Consulter les
fichiers de log un par un est impossible.

#### La Stack ELK

La solution standard pour la centralisation de logs est la **Stack ELK** (ou maintenant Elastic Stack) :

* **Elasticsearch** : Un moteur de recherche et d'analyse de données extrêmement puissant. C'est là que tous les logs
  sont stockés.
* **Logstash** (ou Fluentd/Filebeat) : L'agent qui tourne sur vos serveurs, lit les fichiers de log, les parse, et les
  envoie à Elasticsearch.
* **Kibana** : L'interface web (le "tableau de bord") qui vous permet de rechercher, visualiser et créer des graphiques
  à partir de vos logs dans Elasticsearch.

Monolog peut être configuré pour envoyer les logs directement à Logstash ou Elasticsearch, en format JSON structuré, ce
qui rend l'analyse encore plus puissante.

#### Sentry : Le suivi d'erreurs en temps réel

Les logs sont parfaits pour l'analyse a posteriori. Mais si une erreur `CRITICAL` se produit en production, vous voulez
le savoir **maintenant**, pas en lisant les logs demain matin. C'est le rôle des services de suivi d'erreurs comme *
*Sentry** ou Bugsnag.

1. Vous installez leur SDK dans votre application (Symfony et Next.js).
2. Quand une exception non interceptée se produit, le SDK la capture.
3. Il l'envoie au service Sentry avec un maximum de contexte : la pile d'appels, les données de l'utilisateur, la
   version du code, etc.
4. Sentry regroupe les erreurs similaires, vous alerte (par email, Slack...) et vous donne une interface complète pour
   analyser et déboguer l'erreur.

L'intégration dans Symfony est très simple avec le `sentry/sentry-symfony` bundle.

### TP : Intégrer Sentry pour le suivi d'erreurs

**Énoncé :**

L'objectif est de configurer Sentry sur vos projets back-end et front-end pour capturer automatiquement les erreurs.

1. **Étape 1 : Créer un compte Sentry.**
    * Allez sur [sentry.io](https://sentry.io/) et créez un compte gratuit.
    * Créez deux projets : un de type "Symfony" et un de type "Next.js". Sentry vous donnera une clé unique pour chaque
      projet, appelée **DSN**.

2. **Étape 2 : Intégrer Sentry dans Symfony.**
    * Installez le bundle : `composer require sentry/sentry-symfony`.
    * La recette va créer un fichier `config/packages/sentry.yaml`.
    * Configurez votre DSN dans le fichier `.env.local` de Symfony : `SENTRY_DSN=https://...`.
    * Créez une route de test qui lève volontairement une exception (ex:
      `throw new \Exception("Ceci est une erreur de test Sentry !");`).
    * Visitez cette route. Vous ne devriez rien voir de spécial, mais quelques instants plus tard, l'erreur devrait
      apparaître dans votre tableau de bord Sentry !

3. **Étape 3 : Intégrer Sentry dans Next.js.**
    * Installez le SDK : `npm install --save @sentry/nextjs`.
    * Lancez l'assistant d'intégration : `npx @sentry/wizard -i nextjs`. Il va créer plusieurs fichiers de configuration
      pour vous (`sentry.client.config.js`, `sentry.server.config.js`...) et modifier `next.config.js`.
    * Ajoutez votre DSN pour le projet Next.js dans un fichier `.env.local` à la racine du projet front.
    * Créez une page de test avec un bouton qui, au clic, déclenche une erreur (
      `throw new Error("Erreur de test côté client !");`).
    * Cliquez sur le bouton. L'erreur devrait apparaître dans votre projet Sentry Next.js.

#### Correction TP : Intégrer Sentry {collapsible="true"}



Ce TP consiste principalement à suivre les instructions d'installation des bundles/packages respectifs, qui sont très
bien documentées.

##### Étape 2 : Symfony

Après `composer require sentry/sentry-symfony` et l'ajout de la variable `SENTRY_DSN` dans le `.env.local`, le bundle
est automatiquement configuré pour capturer les exceptions. La route de test est triviale :

```php
#[Route('/test-sentry')]
public function testSentry(): void
{
    throw new \Exception("Test Sentry depuis Symfony le " . date('Y-m-d H:i:s'));
}
```

##### Étape 3 : Next.js

L'assistant `npx @sentry/wizard` fait 99% du travail. Il suffit de lui fournir le DSN quand il le demande. Le composant
de test ressemblerait à :

```jsx
// src/pages/test-sentry.js
export default function TestSentryPage() {
    const triggerError = () => {
        throw new Error("Erreur de test côté client Sentry !");
    };

    return (
        <div>
            <h1>Page de test Sentry</h1>
            <button onClick={triggerError}>
                Déclencher une erreur
            </button>
        </div>
    );
}
```

Si vous suivez ces étapes, vous aurez un système de reporting d'erreurs de calibre professionnel, qui vous donnera une
visibilité incroyable sur la santé de votre application en production.



### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quelle est la principale fonction du logging ?
    - Alerter les développeurs en temps réel d'une panne serveur.
    - Surveiller l'utilisation du CPU et de la RAM.
    - Enregistrer une chronique détaillée des événements pour une analyse et un débogage a posteriori.
    - Afficher des messages d'erreur à l'utilisateur final.

2. Dans Monolog, le niveau de log `INFO` est considéré comme...
    - Plus critique que `WARNING`.
    - Moins critique que `DEBUG`.
    - Plus critique que `DEBUG` mais moins critique que `WARNING`.
    - Le niveau le plus critique.

3. Un service comme Sentry est principalement utilisé pour :
    - La centralisation et l'analyse de logs de performance.
    - Le déploiement continu d'applications.
    - La capture, l'agrégation et l'alerte en temps réel des exceptions et erreurs applicatives.
    - La gestion de la facturation des utilisateurs.

**Questions ouvertes**

4. Expliquez ce qu'est un "log structuré" (ex: en format JSON) et pourquoi il est plus puissant qu'un simple log textuel
   pour l'analyse.
5. Donnez un exemple de métrique que vous voudriez "monitorer" (surveiller) pour votre API Symfony et un exemple pour
   votre application Next.js.

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Enregistrer une chronique détaillée des événements pour une analyse et un débogage a
   posteriori.
2. **Réponse correcte :** Plus critique que `DEBUG` mais moins critique que `WARNING`. (L'ordre est : DEBUG < INFO <
   NOTICE < WARNING < ERROR < CRITICAL...).
3. **Réponse correcte :** La capture, l'agrégation et l'alerte en temps réel des exceptions et erreurs applicatives.

**Réponses aux questions ouvertes**

4. Un log textuel est une simple chaîne de caractères, par exemple :
   `[2024-01-10] ERROR: User login failed for user@example.com from IP 1.2.3.4`. Pour extraire l'adresse IP, il faut
   utiliser des expressions régulières complexes. Un log structuré en JSON contient les mêmes informations sous forme de
   paires clé-valeur :
   `{"timestamp": "2024-01-10", "level": "ERROR", "message": "User login failed", "context": {"email": "user@example.com", "ip": "1.2.3.4"}}`.
   C'est plus puissant car on peut facilement filtrer, rechercher et agréger les données dans un outil comme Kibana (
   ex: "Montre-moi toutes les erreurs pour l'IP 1.2.3.4" ou "Fais un graphique du nombre de `Login failure` par heure").

5.
    * **Pour l'API Symfony (Monitoring Back-end) :**
    * **Le temps de réponse moyen des endpoints** : Pour détecter les ralentissements.
    * **Le taux d'erreur HTTP (5xx)** : Pour être alerté de pannes.
    * **Le nombre de requêtes par minute** : Pour suivre la charge.

* **Pour l'application Next.js (Monitoring Front-end / Real User Monitoring) :**
    * **Le temps de chargement de la page (ex: Largest Contentful Paint - LCP)** : Pour mesurer la performance perçue
      par l'utilisateur.
    * **Le taux d'erreurs JavaScript côté client** : Pour détecter les bugs front-end.
    * **Le parcours utilisateur le plus fréquent** : Pour comprendre comment les utilisateurs interagissent avec le
      site.

</tab>
</tabs>

### Conclusion

Votre application n'est plus une boîte noire. Vous l'avez équipée d'un système nerveux complet, capable de vous dire ce
qu'elle fait (logging) et comment elle se sent (monitoring). Vous savez comment enregistrer des informations cruciales
avec Monolog et, plus important encore, comment être notifié proactivement des problèmes avec des outils comme Sentry.
Gérer une application en production n'est plus un acte de foi, c'est une science basée sur des données et des alertes.

Nous avons maintenant couvert l'ensemble du cycle de vie d'une application, de sa conception à sa surveillance en
production. Mais comment mettre notre belle application, avec sa base de données, son cache et ses services, sur un vrai
serveur dans le cloud, accessible au monde entier ? Dans le prochain module, nous aborderons les stratégies de
déploiement sur des plateformes Cloud comme AWS, Heroku ou Azure.

### Projets pour s'entraîner

* **Niveau Débutant : Créer un canal de log dédié**
    * **Objectif** : S'entraîner avec la configuration de Monolog.
    * **Piste technique** : Dans `monolog.yaml`, créez un nouveau "handler" qui écrit tous les logs liés à la sécurité (
      ceux avec le niveau `NOTICE` de notre `AuthenticationSubscriber`, par exemple) dans un fichier séparé
      `var/log/security.log`. Vous devrez définir un nouveau "channel" et l'utiliser lors de l'injection du
      `LoggerInterface`.

* **Niveau Intermédiaire : Envoyer des logs à un service externe**
    * **Objectif** : Pratiquer la centralisation de logs.
    * **Piste technique** : Créez un compte sur un service de gestion de logs comme Logtail ou Papertrail. Configurez
      Monolog pour qu'il envoie les logs de production à ce service en plus (ou à la place) de les écrire dans un
      fichier. Vous devrez probablement utiliser un "handler" spécifique (ex: `socket` ou `syslog`).

* **Niveau Avancé : Mettre en place une stack ELK locale**
    * **Objectif** : Comprendre le fonctionnement d'une stack de monitoring complète.
    * **Piste technique** : (C'est un gros projet !) Trouvez un projet `docker-compose.yml` pré-configuré pour la stack
      ELK sur GitHub. Lancez-le localement. Configurez Filebeat pour qu'il lise les fichiers de log générés par vos
      conteneurs Symfony et Nginx. Configurez Monolog pour qu'il écrive en format JSON. Allez dans Kibana et essayez de
      créer votre premier tableau de bord visualisant les erreurs 404 de Nginx.