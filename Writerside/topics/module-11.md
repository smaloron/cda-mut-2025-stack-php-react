# Module 11 : Kubernetes / Swarm : déploiement conteneurisé

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer** le rôle d'un orchestrateur de conteneurs comme Docker Swarm ou Kubernetes.
* **Décrire** les concepts clés : scalabilité, haute disponibilité et auto-réparation (self-healing).
* **Initialiser** un cluster local Docker Swarm pour le développement et les tests.
* **Adapter** un fichier `docker-compose.yml` pour le déploiement en production sur Swarm en utilisant la clé `deploy`.
* **Déployer et inspecter** une stack de services sur un cluster Swarm.

### Introduction : De la gestion d'un cargo à celle d'un aéroport

Avec Docker Compose, vous êtes devenu le capitaine d'un cargo. Vous savez parfaitement comment charger tous vos
conteneurs, les organiser et les faire fonctionner ensemble sur votre navire. C'est un grand pouvoir. Mais que se
passe-t-il quand votre entreprise de logistique grandit ? Vous ne gérez plus un seul bateau, mais des centaines d'avions
qui atterrissent et décollent de plusieurs aéroports.

Un seul capitaine ne peut pas tout faire. Il vous faut une **tour de contrôle**. Un système central qui sait combien
d'avions (conteneurs) sont en vol, sur quelles pistes (serveurs/nœuds) ils peuvent atterrir, qui gère le trafic, qui
détourne les avions si une piste est fermée, et qui peut faire décoller plus d'avions si beaucoup de passagers arrivent.

Un **orchestrateur de conteneurs** comme Kubernetes ou Docker Swarm est la tour de contrôle de votre infrastructure.
Vous ne lui dites plus "Mets *ce* conteneur sur *cette* machine". Vous lui donnez votre "plan de vol" (vos fichiers de
configuration) et vous lui dites : "Voici mon application. Je veux qu'il y ait **toujours** 3 instances de mon back-end
qui tournent, 2 de mon front-end, et qu'elles puissent parler à la base de données. Débrouille-toi." L'orchestrateur s'
occupe de tout, 24h/24, 7j/7.

### L'essentiel : Docker Swarm, l'orchestration simplifiée

Kubernetes est le standard de l'industrie, mais il est notoirement complexe. Pour découvrir les concepts de
l'orchestration, nous allons commencer par son petit frère, beaucoup plus simple : **Docker Swarm**. La bonne nouvelle ?
Il comprend nativement les fichiers `docker-compose.yml` que nous connaissons déjà !

#### 1. Les concepts clés de l'orchestration

* **Scalabilité** : Votre site est populaire à midi ? L'orchestrateur peut automatiquement démarrer plus de conteneurs
  de votre application pour gérer la charge, puis les arrêter quand le trafic diminue. C'est le "scaling".
* **Haute Disponibilité** : Votre application tourne sur plusieurs serveurs (appelés **nœuds**). Si un serveur tombe en
  panne, l'orchestrateur le détecte et redémarre les conteneurs qui y tournaient sur d'autres nœuds sains. Le service
  n'est jamais (ou très peu) interrompu.
* **Auto-réparation (Self-Healing)** : Si un de vos conteneurs plante à cause d'un bug, l'orchestrateur le détecte et le
  redémarre automatiquement. Fini les appels à 3h du matin pour relancer un service !

```plantuml
@startuml
!theme vibrant

node "Manager Node (Tour de contrôle)" as Manager {
  [Orchestrator]
}

node "Worker Node 1" as Worker1 {
  [Backend Ctnr 1]
  [Frontend Ctnr 1]
}

node "Worker Node 2" as Worker2 {
  [Backend Ctnr 2]
  [Database Ctnr]
}

node "Worker Node 3 (En panne)" as Worker3 {
  component "Backend Ctnr 3 (Planté)" {
  }
}

Manager -> Worker1 : "Gère"
Manager -> Worker2 : "Gère"
Manager -> Worker3 : "Gère"

note on link of Manager
  Détecte la panne du Ctnr 3
  et la panne du Node 3
end note

Orchestrator ..> Worker1 : "Redémarre le Ctnr 3 ici !"
Worker1 -- [New Backend Ctnr 3]

@enduml
```

#### 2. Initialiser un cluster Swarm local

Pour tester, nous pouvons transformer notre machine locale en un mini-cluster Swarm d'un seul nœud. C'est incroyablement
simple.

<procedure title="Initialiser Docker Swarm">
    <step>
        Ouvrez votre terminal. Assurez-vous que Docker est en cours d'exécution.
    </step>
    <step>
        Exécutez la commande :
        <code-block lang="bash">
        docker swarm init
        </code-block>
        C'est tout ! Votre machine est maintenant à la fois le manager et le seul worker de votre cluster. Docker vous affichera une commande pour joindre d'autres workers au swarm, mais nous n'en avons pas besoin pour l'instant.
    </step>
    <step>
        Pour vérifier que cela a fonctionné, tapez :
        <code-block lang="bash">
        docker node ls
        </code-block>
        Vous devriez voir votre machine listée avec le statut `Ready` et le rôle `Leader`.
    </step>
</procedure>

#### 3. Adapter `docker-compose.yml` pour la production

Notre `docker-compose.yml` actuel est parfait pour le développement, notamment grâce aux `volumes` qui synchronisent
notre code. En production, c'est une mauvaise idée. Le code doit être "cuit" dans l'image.

De plus, nous devons donner des instructions à l'orchestrateur. Pour cela, on utilise la clé `deploy`.

Voici une version de notre `docker-compose.yml` adaptée pour Swarm. Renommez-la `docker-stack.yml` par convention.

```yaml
# docker-stack.yml
version: '3.8'

services:
  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-bloggy_db}
      # ... autres variables
    volumes:
      # Pour la base de données, on garde un volume pour que les données persistent !
      - db_data:/var/lib/postgresql/data

  cache:
    image: redis:7-alpine

  backend:
    # IMPORTANT: On utilise une image qu'on a préalablement "build" et poussée
    # sur un registre (comme Docker Hub). Pour le test local, Swarm peut la build.
    image: mon-registre/bloggy-backend:latest
    build: ./bloggy
    environment:
      DATABASE_URL: "postgresql://db_user:db_password@database:5432/bloggy_db"
      # ...
    depends_on:
      - database
    deploy: # Instructions pour l'orchestrateur
      replicas: 2 # On veut 2 instances de notre backend
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  nginx:
    image: nginx:1.25-alpine
    ports:
      - "8000:80"
    volumes:
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - backend

  frontend:
    image: mon-registre/bloggy-frontend:latest
    build: ./bloggy-next
    environment:
      NEXT_PUBLIC_API_URL: http://nginx # Le nom du service nginx
    ports:
      - "3000:3000"
    depends_on:
      - backend
    deploy:
      replicas: 1

volumes:
  db_data:
```

**Changements clés :**

* On a retiré les volumes qui liaient notre code source (`./bloggy:/app`). Le code est maintenant supposé être dans
  l'image.
* On a ajouté la clé `deploy` pour les services `backend` et `frontend`. Pour le `backend`, on demande à Swarm de
  s'assurer qu'il y a toujours **2 réplicas** (instances) qui tournent.

#### Exercice 1 : Déployer la stack sur Swarm

**Énoncé** : En utilisant le fichier `docker-stack.yml` ci-dessus et votre Swarm local, déployez l'application en tant
que "stack" (un groupe de services).

##### Correction exercice 1 {collapsible="true"}

La commande pour déployer une stack sur Docker Swarm est `docker stack deploy`.

1. Assurez-vous d'être à la racine de votre projet (là où se trouve le `docker-stack.yml`).
2. Exécutez la commande :
   ```bash
   docker stack deploy -c docker-stack.yml bloggy_stack
   ```
    - `-c` spécifie le fichier compose à utiliser.
    - `bloggy_stack` est le nom que nous donnons à notre pile d'applications.

3. Pour vérifier que les services démarrent, utilisez :
   ```bash
   docker service ls
   ```
   Vous verrez la liste de vos services avec le nombre de réplicas souhaité et le nombre de réplicas actuellement en
   cours d'exécution (ex: `1/1` ou `2/2`).


### Pour aller plus loin : Introduction à Kubernetes (K8s)

Docker Swarm est génial pour débuter, mais **Kubernetes** est le roi incontesté de l'orchestration en production. Il est
beaucoup plus puissant, plus flexible, mais aussi plus complexe. Il ne lit pas les fichiers `docker-compose` directement
et possède son propre vocabulaire.

**Traduction des concepts Swarm vers Kubernetes :**

| Concept Docker Swarm | Concept Kubernetes (équivalent) | Description |
| -------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Conteneur            | **Pod**                         | La plus petite unité de déploiement. C'est un ou plusieurs conteneurs qui partagent le même réseau.       |
| Service              | **Deployment**                  | Décrit l'état désiré de votre application. "Je veux 3 pods de mon image backend". Gère le scaling et les màj. |
| Réseau               | **Service**                     | Crée un point d'accès réseau stable (une "IP interne") pour un groupe de pods.                  |
| Exposition de port   | **Ingress**                     | Gère le trafic entrant depuis l'extérieur du cluster vers vos services (le routage HTTP).             |

Voici à quoi pourrait ressembler la définition de notre service back-end en YAML pour Kubernetes. Ne cherchez pas à tout
comprendre, mais observez la structure.

```yaml
# Fichier de Deployment (backend-deployment.yaml)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 2 # Comme dans Swarm, on demande 2 instances
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: mon-registre/bloggy-backend:latest
          ports:
            - containerPort: 9000

---
# Fichier de Service (backend-service.yaml)
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 9000
      targetPort: 9000
```

Comme vous pouvez le voir, c'est plus verbeux. Mais cette verbosité apporte une granularité et une puissance de
configuration bien supérieures à celles de Swarm.

### TP : Déployer, Scaler et Mettre à jour sur Docker Swarm

**Énoncé :**

Ce TP vous fera manipuler un déploiement réel sur votre Swarm local.

1. **Étape 1 : Déploiement initial.**
    * Utilisez votre fichier `docker-stack.yml` et déployez la `bloggy_stack` si ce n'est pas déjà fait.
    * Utilisez `docker service ls` pour vérifier que tous les services sont démarrés et que `backend` a bien 2 réplicas.
    * Utilisez `docker service ps bloggy_stack_backend` pour voir sur quel "nœud" (votre machine) les deux conteneurs
      tournent.

2. **Étape 2 : Scalabilité à la demande.**
    * Imaginez un pic de trafic ! Vous devez augmenter le nombre d'instances de votre back-end à 4.
    * Utilisez la commande `docker service scale` pour mettre à jour le service `bloggy_stack_backend` à 4 réplicas.
    * Vérifiez avec `docker service ls` que le changement a bien été pris en compte.

3. **Étape 3 : Simuler une panne (auto-réparation).**
    * Listez tous les conteneurs qui tournent avec `docker ps`. Repérez l'ID d'un des conteneurs du service `backend`.
    * Tuez ce conteneur brutalement : `docker rm -f <ID_DU_CONTENEUR>`.
    * Très rapidement après, relancez `docker service ps bloggy_stack_backend`. Vous devriez voir que Swarm a détecté
      la "panne" et a immédiatement démarré un nouveau conteneur pour maintenir le nombre de réplicas désiré.

4. **Étape 4 : Nettoyage.**
    * Pour supprimer toute la stack, utilisez la commande `docker stack rm bloggy_stack`.
    * Pour quitter le mode Swarm, tapez `docker swarm leave --force`.

#### Correction TP : Déployer, Scaler et Mettre à jour sur Docker Swarm {collapsible="true"}


##### Étape 1 : Déploiement initial

```bash
# Déploiement
docker stack deploy -c docker-stack.yml bloggy_stack

# Vérification des services
docker service ls
# NAME                    MODE         REPLICAS   IMAGE                                 PORTS
# bloggy_stack_backend    replicated   2/2        mon-registre/bloggy-backend:latest
# ...

# Vérification des conteneurs d'un service
docker service ps bloggy_stack_backend
# ID             NAME                        IMAGE                                 NODE      DESIRED STATE   CURRENT STATE
# xyz...         bloggy_stack_backend.1      mon-registre/bloggy-backend:latest    docker-desktop  Running         Running 2 minutes ago
# abc...         bloggy_stack_backend.2      mon-registre/bloggy-backend:latest    docker-desktop  Running         Running 2 minutes ago
```

##### Étape 2 : Scalabilité

```bash
# Mise à l'échelle du service backend
docker service scale bloggy_stack_backend=4

# Vérification
docker service ls
# NAME                    MODE         REPLICAS   IMAGE                                 PORTS
# bloggy_stack_backend    replicated   4/4        mon-registre/bloggy-backend:latest
```

##### Étape 3 : Simuler une panne

```bash
# Lister les conteneurs (pour trouver un ID)
docker ps

# Tuer un conteneur (remplacez l'ID)
docker rm -f xyz...

# Observer la magie (à faire vite !)
docker service ps bloggy_stack_backend
# Vous verrez une ligne pour l'ancien conteneur avec un état "Shutdown",
# et une nouvelle ligne pour un nouveau conteneur en train de démarrer.
```


##### Étape 4 : Nettoyage

```bash
# Supprimer la stack
docker stack rm bloggy_stack

# Quitter le mode Swarm
docker swarm leave --force
```


### Auto-évaluation

<tabs>
<tab title="Questions">

**Questions à choix multiple (une seule réponse correcte)**

1. Quel est le principal rôle d'un orchestrateur de conteneurs ?
    - Gérer la facturation des serveurs dans le cloud.
    - Écrire le code de l'application à votre place.
    - Automatiser le déploiement, la mise à l'échelle et la gestion des applications conteneurisées.
    - Analyser les performances de la base de données.

2. Dans Docker Swarm, si vous voulez vous assurer qu'un service a toujours 3 instances en cours d'exécution, quelle
   option utilisez-vous dans votre fichier compose ?
    - `instances: 3`
    - `scale: 3`
    - `count: 3`
    - `deploy: replicas: 3`

3. Dans l'écosystème Kubernetes, quelle est la plus petite unité de déploiement qui encapsule un ou plusieurs
   conteneurs ?
    - Un Service
    - Un Pod
    - Un Deployment
    - Un Node

**Questions ouvertes**

4. Expliquez le concept d'"auto-réparation" (self-healing) avec l'analogie du restaurant.
5. Pourquoi est-il important de ne pas utiliser de volumes liant le code source local (`./mon-projet:/app`) dans un
   environnement de production conteneurisé ?

</tab>
<tab title="Réponses">

**Réponses aux questions à choix multiple**

1. **Réponse correcte :** Automatiser le déploiement, la mise à l'échelle et la gestion des applications conteneurisées.
2. **Réponse correcte :** `deploy: replicas: 3`
3. **Réponse correcte :** Un Pod

**Réponses aux questions ouvertes**

4. L'auto-réparation, c'est comme si le directeur des opérations de notre chaîne de restaurants avait un système de
   surveillance. Si un cuisinier dans un restaurant fait une erreur et met le feu à sa poêle (le conteneur plante), le
   système le détecte immédiatement. Il met le cuisinier "en pause" (arrête le conteneur défaillant) et appelle
   instantanément un autre cuisinier de la réserve (démarre un nouveau conteneur) pour prendre sa place. Le service pour
   les clients n'est quasiment pas impacté.

5. Lier le code source local en production pose deux problèmes majeurs :
    * **Dépendance et Portabilité :** L'application ne peut fonctionner que si le code source est présent sur la machine
      hôte. Cela va à l'encontre du principe de portabilité de Docker, où l'image doit être une boîte autonome contenant
      tout ce dont elle a besoin.
    * **Cohérence et Fiabilité :** Cela crée un risque qu'une modification non intentionnelle sur le serveur hôte (un
      `git pull` accidentel, une modification de fichier) affecte directement l'application en production sans passer
      par un processus de build et de test. Le code en production doit être immuable et provenir d'une image testée et
      validée.

</tab>
</tabs>

### Conclusion

Vous avez fait un pas immense, passant du statut de développeur d'applications à celui d'architecte de systèmes
distribués. Vous comprenez maintenant les principes fondamentaux qui font tourner l'internet moderne : la scalabilité,
la résilience et l'automatisation. Vous avez mis en pratique ces concepts avec Docker Swarm, transformant votre simple
`docker-compose.yml` en un plan de déploiement pour un cluster. Vous avez même eu un aperçu du géant qu'est Kubernetes.

Notre "restaurant" n'est plus un simple bâtiment, c'est une franchise prête à s'étendre dans le monde entier. Mais
comment s'assurer que chaque nouveau restaurant est construit et mis à jour de manière rapide, fiable et sans erreur
humaine ? Comment automatiser le processus qui va de la modification du code dans votre éditeur au déploiement de la
nouvelle version sur votre cluster ? C'est le rôle de l'Intégration Continue et du Déploiement Continu (CI/CD), que nous
aborderons dans le prochain module.

### Projets pour s'entraîner

* **Niveau Débutant : Déployer une application simple**
    * **Objectif** : Se familiariser avec le déploiement de stack.
    * **Piste technique** : Prenez une application simple (comme une application "Hello World" en Node.js avec son
      `Dockerfile`) et déployez-la sur votre Swarm local avec un fichier `docker-stack.yml`. Entraînez-vous à la scaler
      et à la supprimer.

* **Niveau Intermédiaire : Mettre en place un reverse proxy global**
    * **Objectif** : Comprendre le routage dans un cluster.
    * **Piste technique** : Ajoutez un service Traefik ou Nginx Proxy Manager à votre stack. Configurez-le pour qu'il
      agisse comme point d'entrée unique pour votre cluster. Faites en sorte que `frontend.mondomaine.com` pointe vers
      le service `frontend` et `api.mondomaine.com` vers le service `nginx` (qui sert Symfony).

* **Niveau Avancé : Découvrir Kubernetes localement**
    * **Objectif** : Faire ses premiers pas avec Kubernetes.
    * **Piste technique** : Installez un cluster Kubernetes local (avec Docker Desktop, Minikube ou k3d). Essayez de
      traduire votre `docker-stack.yml` en fichiers de manifeste Kubernetes (`Deployment` et `Service`) pour un seul
      service, par exemple Redis. Utilisez l'outil `kubectl` pour déployer et inspecter votre application. C'est un
      défi, mais extrêmement formateur.