# 🧭 Introduction
Les **Deployments** sont l’un des objets les plus puissants et les plus utilisés dans Kubernetes.  
Ils permettent de gérer **le déploiement, la mise à jour, la montée en charge et la restauration automatique** d’un ensemble de Pods à travers un ReplicaSet.

---

# 🎯 Objectif d’un Deployment
Le Deployment automatise :
- La création et la gestion d’un ReplicaSet.
- Les **mises à jour progressives** (Rolling Updates) sans interruption de service.
- La **restauration automatique** (rollback) en cas d’erreur.
- Le **scaling** (augmentation ou diminution du nombre de Pods).

Un Deployment agit comme une **surcouche au ReplicaSet**, offrant une gestion plus souple et évolutive.

---

# ⚙️ Structure d’un Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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

## 🔍 Explication des champs
| Champ | Description |
|-------|--------------|
| `apiVersion` | Indique la version de l’API utilisée (`apps/v1` pour les Deployments). |
| `kind` | Type de ressource Kubernetes (`Deployment`). |
| `metadata.name` | Nom du Deployment. |
| `spec.replicas` | Nombre de Pods souhaités. |
| `spec.selector` | Définit les labels utilisés pour identifier les Pods gérés. |
| `spec.template` | Spécifie le modèle (template) du Pod à créer. |

---

# 🧩 Relation Deployment – ReplicaSet – Pods

```
Deployment
   │
   └── ReplicaSet (auto-généré)
           │
           └── Pods
```

Un **Deployment** gère **un ou plusieurs ReplicaSets** selon les versions déployées :  
- Lors d’une mise à jour, un **nouveau ReplicaSet** est créé avec la nouvelle image.  
- L’ancien ReplicaSet est progressivement réduit pendant que le nouveau monte en charge.

---

# 🚀 Commandes essentielles

## 🔹 Créer un Deployment
```bash
kubectl apply -f nginx-deployment.yaml
```
ou directement :
```bash
kubectl create deployment nginx --image=nginx:1.27
```

## 🔹 Vérifier le statut
```bash
kubectl get deployments
kubectl describe deployment nginx
```

## 🔹 Voir les ReplicaSets associés
```bash
kubectl get rs
```

## 🔹 Mettre à jour l’image du Deployment
```bash
kubectl set image deployment/nginx nginx=nginx:1.28 --record
```

## 🔹 Suivre la mise à jour
```bash
kubectl rollout status deployment/nginx
```

## 🔹 Annuler une mise à jour (rollback)
```bash
kubectl rollout undo deployment/nginx
```

## 🔹 Mettre en pause / reprendre un déploiement
```bash
kubectl rollout pause deployment/nginx
kubectl rollout resume deployment/nginx
```

## 🔹 Supprimer un Deployment
```bash
kubectl delete deployment nginx
```

---

# 🔁 Stratégies de déploiement

## 1️⃣ Rolling Update (par défaut)
- Déploie la nouvelle version progressivement.  
- Pas d’interruption de service.  
- Contrôlé via `maxSurge` et `maxUnavailable`.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 1
```

## 2️⃣ Recreate
- Supprime tous les anciens Pods avant d’en créer de nouveaux.  
- Risque d’interruption de service.

```yaml
strategy:
  type: Recreate
```

---

# 📈 Scaling (mise à l’échelle)

## Manuelle
```bash
kubectl scale deployment nginx --replicas=5
```

## Automatique (Horizontal Pod Autoscaler)
```bash
kubectl autoscale deployment nginx --min=2 --max=10 --cpu-percent=75
```

---

# 🧠 Bonnes pratiques

✅ Utiliser des **labels cohérents** pour faciliter la sélection.  
✅ Surveiller les **rollouts** avec `kubectl rollout status`.  
✅ Toujours versionner vos fichiers YAML.  
✅ Tester les **rollbacks** avant une mise en production.  
✅ Coupler avec un **Service** pour exposer vos Pods.

---

# 🔍 Exemple de mise à jour continue

1. Création initiale :  
   ```bash
   kubectl create deployment web --image=nginx:1.27
   ```

2. Mise à jour vers une nouvelle version :  
   ```bash
   kubectl set image deployment/web nginx=nginx:1.28
   ```

3. Vérification :  
   ```bash
   kubectl rollout history deployment/web
   kubectl rollout status deployment/web
   ```

4. Annulation si problème :  
   ```bash
   kubectl rollout undo deployment/web
   ```

---

# 🧩 Conclusion

Les **Deployments** sont essentiels pour gérer des applications stateless dans Kubernetes.  
Ils assurent la **stabilité**, la **scalabilité**, et la **flexibilité** des mises à jour applicatives.

**En résumé :**
- Deployment = gestionnaire de versions de ReplicaSets.  
- Rolling updates = déploiement sans interruption.  
- Rollback = retour rapide à une version stable.

---

📘 *Étape suivante : Services et exposition des Pods.*
