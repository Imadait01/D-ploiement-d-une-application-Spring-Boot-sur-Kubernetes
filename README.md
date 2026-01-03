# Demo Spring Boot sur Kubernetes

Ce projet démontre le déploiement d'une application Spring Boot sur Kubernetes avec Minikube.

## Prérequis

- Java 17
- Maven
- Docker
- Minikube
- kubectl

## Démarrage Rapide

### 1. Build et déploiement

```bash
# Construction du JAR
./mvnw clean package -DskipTests

# Construction de l'image Docker
docker build -t demo-k8s:1.0.0 .

# Démarrage de Minikube
minikube start --driver=docker

# Chargement de l'image
minikube image load demo-k8s:1.0.0

# Création du namespace
kubectl create namespace lab-k8s

# Déploiement
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### 2. Vérification

```bash
kubectl get pods -n lab-k8s
kubectl get svc -n lab-k8s
```

## Test de l'Application

**Via port-forward :**
```bash
kubectl port-forward -n lab-k8s svc/demo-k8s-service 9090:8080
```
Puis accéder à : `http://localhost:9090/api/hello`

**Via minikube service :**
```bash
minikube service demo-k8s-service -n lab-k8s --url
```

**Réponse attendue :**
```json
{
  "message": "Hello from ConfigMap in Kubernetes",
  "status": "OK"
}
```

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

## Commandes Utiles

```bash
# Voir les logs
kubectl logs -f <pod-name> -n lab-k8s

# Redémarrer le deployment
kubectl rollout restart deployment/demo-k8s-deployment -n lab-k8s

# Dashboard Minikube
minikube dashboard
```

## Nettoyage

```bash
kubectl delete -f k8s/
kubectl delete namespace lab-k8s
minikube stop
```