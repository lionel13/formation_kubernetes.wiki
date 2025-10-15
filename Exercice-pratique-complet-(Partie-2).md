# Objectif
- Créer un environnement isolé avec un Namespace
- Déployer des Pods via un Deployment (et donc un ReplicaSet)
- Exposer les Pods via un Service
- Utiliser ConfigMaps et Secrets pour la configuration et les informations sensibles
- Observer le fonctionnement global

---

# 1️⃣ Créer un Namespace

kubectl create namespace exercice2
kubectl get ns

---

# 2️⃣ Créer un ConfigMap et un Secret

**ConfigMap** :

kubectl create configmap app-config   --from-literal=APP_MODE=production   -n exercice2

**Secret** :

kubectl create secret generic app-secret   --from-literal=DB_USER=admin   --from-literal=DB_PASSWORD=SuperSecret123   -n exercice2

Vérifier :

kubectl get configmap -n exercice2
kubectl get secret -n exercice2

---

# 3️⃣ Déployer un Deployment (avec ReplicaSet)

Fichier nginx-deploy.yaml :

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
  namespace: exercice2
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.23
        ports:
        - containerPort: 80
        env:
        - name: APP_MODE
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_MODE
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_USER

Appliquer le Deployment :

kubectl apply -f nginx-deploy.yaml
kubectl get deployments -n exercice2
kubectl get pods -n exercice2
kubectl describe deployment nginx-deploy -n exercice2

---

# 4️⃣ Exposer le Deployment via un Service

kubectl expose deployment nginx-deploy   --type=NodePort   --port=80   --name=nginx-service   -n exercice2

Vérifier :

kubectl get svc -n exercice2
kubectl describe svc nginx-service -n exercice2

Minikube :

minikube service nginx-service -n exercice2 --url

---

# 5️⃣ Manipuler les ressources

- Supprimer un Pod et observer le ReplicaSet :

kubectl get pods -n exercice2
kubectl delete pod <nom-du-pod> -n exercice2
kubectl get pods -n exercice2

- Modifier le nombre de réplicas du Deployment :

kubectl scale deployment nginx-deploy --replicas=5 -n exercice2
kubectl get pods -n exercice2

---

# 6️⃣ Nettoyage (optionnel)

kubectl delete namespace exercice2

---

# Questions de réflexion

1. Quel est le rôle du Deployment dans la gestion des Pods et ReplicaSets ?  
2. Comment ConfigMaps et Secrets permettent-ils de séparer la configuration et les informations sensibles du code ?  
3. Que se passe-t-il lorsque tu supprimes manuellement un Pod ?  
4. Comment le Service permet-il d’accéder aux Pods ?  
5. Pourquoi un Namespace est-il utile dans cet exercice ?
