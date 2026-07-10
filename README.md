# JuriBook - Manifestes Kubernetes

Manifestes, déployables sur n'importe quel cluster K8s (Minikube, Kind, ou cloud managé). Reproduisent l'architecture du `docker-compose.yml` local : Kafka KRaft, 5 bases PostgreSQL, 6 microservices, MailHog, exposés via un unique Ingress sur `api-gateway`.

## Structure

```
k8s/
├── 00-namespace.yaml               # namespace "juribook"
├── 01-secrets.yaml                 # credentials Postgres + JWT_SECRET (placeholders)
├── 02-configmap.yaml               # URLs inter-services, config Kafka/MailHog
├── kafka.yaml                      # StatefulSet Kafka KRaft + Service headless
├── kafka-init-job.yaml             # Job one-shot : provisionne les 8 topics
├── mailhog.yaml                    # Deployment + Service MailHog
├── ingress.yaml                    # Ingress public (api-gateway uniquement)
├── postgres/
│   ├── 00-init-scripts-configmaps.yaml   # les 5 scripts SQL en ConfigMap
│   ├── postgres-auth.yaml                # PVC + Deployment + Service authdb
│   ├── postgres-lawyer.yaml              # idem lawyerdb
│   ├── postgres-booking.yaml             # idem bookingdb
│   ├── postgres-notification.yaml        # idem notificationdb
│   └── postgres-audit.yaml               # idem auditdb
└── services/
    ├── auth-service.yaml
    ├── lawyer-service.yaml
    ├── booking-service.yaml
    ├── notification-service.yaml
    ├── audit-service.yaml
    └── api-gateway.yaml
```

## ⚠️ Prérequis avant d'appliquer

### 1. Les images doivent être accessibles au cluster

Contrairement à Docker Compose, K8s ne build pas les images, il faut qu'elles existent déjà quelque part que le cluster peut atteindre.

**Cluster local (Minikube) :**
```bash
# Depuis chaque repo de service (ex: juribook-auth-service/)
docker build -t docker-auth-service:latest .
minikube image load docker-auth-service:latest
# Répéter pour lawyer, booking, notification, audit, api-gateway
```

**Cluster local (Kind) :**
```bash
kind load docker-image docker-auth-service:latest
```

**Cluster distant (cloud managé — GKE/EKS/AKS) :**
Il faut pousser vers un registre et adapter le champ `image:` dans chaque `services/*.yaml` :
```bash
docker tag docker-auth-service:latest ghcr.io/matfen2/juribook-auth-service:latest
docker push ghcr.io/matfen2/juribook-auth-service:latest
```
Puis remplacer `image: docker-auth-service:latest` par `image: ghcr.io/matfen2/juribook-auth-service:latest` dans le manifeste.

### 2. Un Ingress Controller doit être installé

```bash
# Minikube
minikube addons enable ingress

# Kind / cluster générique
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

### 3. Le script `kafka-init-job.yaml` est reconstruit, pas copié

Je n'avais pas le contenu exact de ton `kafka-init/create-topics.sh` local, le ConfigMap dans `kafka-init-job.yaml` recrée les 8 topics à partir du cahier des charges avec des valeurs de partitions/rétention par défaut. **Remplace son contenu par ton script réel** avant d'appliquer, pour garder une config strictement identique à ton environnement Docker Compose.

### 4. Secrets : ne jamais committer `01-secrets.yaml` avec de vraies valeurs

Le fichier contient des placeholders en base64 (`juribook` / un JWT de dev). Voir les commentaires en tête du fichier pour créer les vrais secrets en CLI plutôt que dans un fichier versionné.

---

## Ordre d'application

```bash
cd k8s/

# 1. Namespace, secrets, config
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-secrets.yaml
kubectl apply -f 02-configmap.yaml

# 2. Infrastructure (Postgres, Kafka, MailHog)
kubectl apply -f postgres/00-init-scripts-configmaps.yaml
kubectl apply -f postgres/
kubectl apply -f kafka.yaml

# Attendre que Kafka soit prêt avant le provisioning des topics
kubectl wait --for=condition=ready pod -l app=kafka -n juribook --timeout=120s
kubectl apply -f kafka-init-job.yaml
kubectl wait --for=condition=complete job/kafka-init -n juribook --timeout=60s

kubectl apply -f mailhog.yaml

# 3. Microservices (les initContainers gèrent l'attente des dépendances)
kubectl apply -f services/

# 4. Exposition publique
kubectl apply -f ingress.yaml
```

## Vérifier le déploiement

```bash
kubectl get pods -n juribook
kubectl get svc -n juribook
kubectl get ingress -n juribook

# Logs d'un service
kubectl logs -f deployment/auth-service -n juribook

# Accès direct à un service sans passer par l'Ingress (debug)
kubectl port-forward svc/auth-service 8081:8081 -n juribook
curl http://localhost:8081/actuator/health

# UI MailHog
kubectl port-forward svc/mailhog 8025:8025 -n juribook
# puis ouvrir http://localhost:8025
```

## Différences volontaires par rapport au docker-compose.yml

| Aspect | Docker Compose | Kubernetes |
|---|---|---|
| Ordonnancement du démarrage | `depends_on` + `condition: service_healthy` | `initContainers` qui bloquent jusqu'à ce que la dépendance TCP/HTTP réponde |
| Kafka | conteneur simple | `StatefulSet` (identité de stockage stable du broker) |
| Provisioning des topics | conteneur one-shot `kafka-init` | `Job` Kubernetes (mêmes garanties : tourne une fois, `restartPolicy: OnFailure`) |
| Exposition | tous les ports mappés sur l'hôte | seul `api-gateway` exposé via `Ingress` ; le reste reste interne (`ClusterIP`) |
| Persistance | volumes Docker nommés | `PersistentVolumeClaim` par base de données |
| Secrets | fichier `.env` | `Secret` K8s (à créer en CLI en prod, jamais versionné) |

## Limite connue

Les `initContainers` qui attendent Kafka ne vérifient que la disponibilité TCP du broker (`nc -z kafka 29092`), pas la complétion du `Job kafka-init` qui crée les topics. Si un service tente de publier sur un topic avant que `kafka-init` ait fini (rare mais possible sur un cluster lent), Spring Kafka retentera automatiquement grâce à sa configuration de retry par défaut, mais si tu veux une garantie stricte, exécute `kafka-init` et attends sa complétion (`kubectl wait --for=condition=complete job/kafka-init`) avant d'appliquer `services/`, comme indiqué dans l'ordre d'application ci-dessus.