# 1️⃣ Introduction

Un **ReplicaSet** est un objet Kubernetes dont le rôle principal est de **garantir qu’un nombre défini de Pods identiques sont en cours d’exécution à tout moment**.

Si un Pod meurt ou est supprimé, le ReplicaSet crée automatiquement un nouveau Pod pour maintenir le nombre désiré.  
Inversement, s’il y a trop de Pods, il en supprime.

## Différences entre Pod, ReplicaSet et Deployment

| Ressource | Rôle principal |
|------------|----------------|
| **Pod** | Unité de déploiement de base : contient un ou plusieurs conteneurs. |
| **ReplicaSet** | Garantit un nombre fixe de Pods identiques et surveille leur état. |
| **Deployment** | Surcouche plus haut niveau qui gère les ReplicaSets, permet les mises à jour, rollback, etc. |

> 💡 En pratique, on crée rarement un ReplicaSet directement. On utilise plutôt un **Deployment**, qui le gère automatiquement.

---

# 2️⃣ Structure d’un ReplicaSet

Un ReplicaSet est défini par un manifeste YAML avec les champs suivants :

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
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
        image: nginx:1.27
        ports:
        - containerPort: 80
```

## Champs importants :

- **replicas** : nombre de Pods à maintenir.
- **selector** : définit les labels des Pods à gérer.
- **template** : décrit le modèle des Pods à créer (identique à un Pod classique).

> ⚠️ Le `selector.matchLabels` **doit correspondre exactement** aux labels définis dans le `template.metadata.labels`, sinon le ReplicaSet ne gérera aucun Pod.

---

# 3️⃣ Fonctionnement interne

Le ReplicaSet surveille en permanence les Pods correspondant à son `selector`.  
S’il en manque, il en recrée ; s’il y en a trop, il en supprime.

- 🔁 **Auto-guérison** : recrée un Pod supprimé ou crashé.  
- ⚖️ **Scaling** : ajustement du nombre de Pods selon le champ `replicas`.  
- 📡 **Scheduler** : le ReplicaSet ne décide pas où placer les Pods — c’est le scheduler du cluster qui le fait.

---

# 4️⃣ Commandes principales

## Créer le ReplicaSet
```bash
kubectl apply -f nginx-replicaset.yaml
```

## Vérifier les ReplicaSets
```bash
kubectl get rs
kubectl describe rs nginx-replicaset
```

## Vérifier les Pods créés
```bash
kubectl get pods -l app=nginx
```

## Modifier le nombre de réplicas
```bash
kubectl scale rs nginx-replicaset --replicas=5
```

## Supprimer un Pod (et voir la recréation automatique)
```bash
kubectl delete pod <nom-du-pod>
```

## Supprimer le ReplicaSet
```bash
kubectl delete rs nginx-replicaset
```

---

# 5️⃣ Exemple complet commenté

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs-demo
  labels:
    tier: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
      - name: nginx-demo
        image: nginx:1.27
        ports:
        - containerPort: 80
```

## Explications :

- `replicas: 3` → Trois Pods identiques seront toujours actifs.  
- `selector.matchLabels` et `template.metadata.labels` → lient les Pods au ReplicaSet.  
- `image: nginx:1.27` → version du conteneur.  
- Si l’un des Pods est supprimé, le ReplicaSet en recrée un automatiquement.

---

# 6️⃣ Bonnes pratiques

✅ Toujours bien aligner les `labels` et `selectors`.  
✅ Utiliser des labels explicites (ex : `app`, `tier`, `env`).  
✅ Préférer un **Deployment** pour gérer les mises à jour.  
⚠️ Ne pas modifier directement les Pods créés par un ReplicaSet : ils seront recréés à l’identique.

---

# 7️⃣ Exercice pratique

1. Crée un fichier `rs-nginx.yaml` avec le manifeste suivant :  
   ```yaml
   apiVersion: apps/v1
   kind: ReplicaSet
   metadata:
     name: rs-nginx
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: rs-nginx
     template:
       metadata:
         labels:
           app: rs-nginx
       spec:
         containers:
         - name: nginx
           image: nginx:latest
           ports:
           - containerPort: 80
   ```

2. Applique le manifeste :  
   ```bash
   kubectl apply -f rs-nginx.yaml
   ```

3. Vérifie la création :  
   ```bash
   kubectl get pods
   ```

4. Supprime un Pod :  
   ```bash
   kubectl delete pod <nom_du_pod>
   ```

5. Observe la recréation automatique du Pod.

---

# 8️⃣ Pour aller plus loin

- **ReplicaSet vs ReplicationController** : le ReplicaSet est la version améliorée, utilisant des sélecteurs avancés.  
- **Deployment** : gère plusieurs ReplicaSets pour les mises à jour continues.  
- Commandes utiles :
  ```bash
  kubectl get rs
  kubectl describe rs
  kubectl get pods --show-labels
  ```

> 🧠 Le ReplicaSet est le "gardien" de la disponibilité de tes Pods.

---

## 🎯 À retenir

| Concept | Description |
|----------|--------------|
| **Objectif** | Maintenir un nombre fixe de Pods identiques |
| **Création** | Définie via YAML (`spec.replicas`, `spec.selector`, `spec.template`) |
| **Auto-healing** | Oui, recrée les Pods supprimés |
| **Scaling** | Manuel ou automatique (via HPA) |
| **Utilisation typique** | Géré automatiquement par un Deployment |
