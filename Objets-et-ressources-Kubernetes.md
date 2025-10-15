# 1️⃣ Les Pods et leur gestion
- **Définition** : unité minimale d’exécution dans Kubernetes.
- **Création de pods** : via YAML ou commande directe :
  ```bash
  kubectl run nginx --image=nginx
  ```
- **Exécution de commandes dans un pod** :
  ```bash
  kubectl exec -it nginx -- /bin/bash
  ```
- **Visualiser les logs** :
  ```bash
  kubectl logs nginx
  ```
- **Cycle de vie d’un pod** :
  - Pending → Scheduling → Running → Succeeded / Failed.

---

# 2️⃣ ReplicaSets
- **Objectif** : garantir un nombre stable de pods identiques.
- **Exemple YAML** :
  ```yaml
  apiVersion: apps/v1
  kind: ReplicaSet
  metadata:
    name: nginx-rs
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
          image: nginx
  ```
- **Commandes clés** :
  ```bash
  kubectl apply -f replicaset.yaml
  kubectl get rs
  kubectl delete rs nginx-rs
  ```

---

# 3️⃣ Deployments
- **Objectif** : gérer des mises à jour déclaratives et contrôlées.
- **Exemple YAML** :
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: nginx-deploy
  spec:
    replicas: 2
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
          image: nginx:1.27
  ```
- **Commandes utiles** :
  ```bash
  kubectl apply -f deployment.yaml
  kubectl rollout status deployment/nginx-deploy
  kubectl rollout undo deployment/nginx-deploy
  kubectl scale deployment nginx-deploy --replicas=4
  ```

---

# 4️⃣ Services
- **But** : exposer les pods à l’intérieur ou à l’extérieur du cluster.
- **Types** :
  - ClusterIP (interne)
  - NodePort (externe via port du nœud)
  - LoadBalancer (externe via load balancer cloud)
- **Exemple** :
  ```bash
  kubectl expose deployment nginx-deploy --type=NodePort --port=80
  kubectl get svc
  minikube service nginx-deploy --url
  ```

---

# 5️⃣ ConfigMaps et Secrets
- **ConfigMap** : configuration non sensible.
- **Secret** : données sensibles (encodées en base64).

**Création :**
```bash
kubectl create configmap app-config --from-literal=mode=prod
kubectl create secret generic db-secret --from-literal=password=SuperSecret
```

**Injection dans un Pod :**
```yaml
env:
  - name: APP_MODE
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: mode
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

---

# 6️⃣ Namespaces
- **But** : isoler les ressources (ex : dev, test, prod).
- **Commandes** :
  ```bash
  kubectl create namespace dev
  kubectl get ns
  kubectl config set-context --current --namespace=dev
  ```

---

# 7️⃣ Exercices pratiques

## 🧩 Exercice 1 – Pod simple
- Crée un pod Nginx et exécute une commande à l’intérieur.
- Observe son état avec `kubectl describe pod <nom>`.

## 🧩 Exercice 2 – Deployment et scaling
- Crée un Deployment Nginx avec 2 replicas.
- Passe à 4 replicas et observe la montée en charge.

## 🧩 Exercice 3 – Service NodePort
- Expose le Deployment en NodePort.
- Accède-y via `minikube service nginx-deploy --url`.

### 🧩 Exercice 4 – ConfigMap et Secret
- Crée une ConfigMap et un Secret.
- Monte-les dans un pod et affiche leurs valeurs.

## 🧩 Exercice 5 – Namespaces
- Crée un namespace “test-env”.
- Déploie ton pod dans ce namespace et vérifie qu’il est isolé.

---

💡 **Astuce** : chaque ressource est déclarative — pense à la relation :
> **Deployment → ReplicaSet → Pods → Containers**
