# 🧭 Introduction
Les **Services** dans Kubernetes jouent un rôle essentiel : ils permettent d’exposer et de connecter les Pods entre eux ou vers l’extérieur du cluster.  
Sans eux, les Pods — dont les adresses IP sont éphémères — ne pourraient pas communiquer de manière fiable.

Un Service fournit une **abstraction réseau stable** qui regroupe un ensemble de Pods sélectionnés par des labels.

---

# 🎯 Objectif d’un Service
- Donner une **adresse IP stable** pour accéder à un ensemble de Pods.  
- Répartir la charge entre les Pods disponibles (**load balancing interne**).  
- Permettre la **découverte automatique** via le DNS interne de Kubernetes.  
- Exposer les Pods à l’intérieur ou à l’extérieur du cluster.

---

# ⚙️ Structure d’un Service YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

## 🔍 Explication des champs

| Champ | Description |
|-------|--------------|
| `apiVersion` | Version de l’API (ici `v1`). |
| `kind` | Type d’objet (`Service`). |
| `metadata.name` | Nom du service. |
| `spec.selector` | Labels utilisés pour cibler les Pods. |
| `spec.ports` | Définit les ports d’écoute du Service. |
| `port` | Port exposé par le Service. |
| `targetPort` | Port du conteneur cible dans le Pod. |
| `type` | Type de Service (`ClusterIP`, `NodePort`, `LoadBalancer`, etc.). |

---

# 🧩 Les différents types de Services

## 1️⃣ **ClusterIP** (par défaut)
- Rend le service accessible uniquement **à l’intérieur du cluster**.  
- Utilisé pour la communication inter-Pods.

```yaml
type: ClusterIP
```
Exemple : un backend accessible seulement par le frontend.

Accès :
```bash
kubectl exec -it <pod> -- curl http://my-service:80
```

---

## 2️⃣ **NodePort**
- Expose le service sur un port du **nœud (minikube, worker, etc.)**.  
- Accessible depuis l’extérieur via `http://<node_ip>:<node_port>`.

```yaml
type: NodePort
ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

> ⚠️ Plage de ports : 30000–32767 (modifiable dans la config du cluster).

Exemple :
```bash
minikube service my-service --url
```

---

## 3️⃣ **LoadBalancer**
- Expose le service via un **équilibreur de charge externe (cloud provider)**.  
- Typique dans les environnements managés (GKE, EKS, AKS).

```yaml
type: LoadBalancer
```

Sur Minikube :
```bash
minikube tunnel
```

---

## 4️⃣ **ExternalName**
- Redirige vers une **ressource externe** (par exemple une base de données externe).  
- Ne crée pas de proxy interne, uniquement une entrée DNS.

```yaml
type: ExternalName
externalName: db.mondomaine.com
```

Accès interne : `db-service.default.svc.cluster.local` → `db.mondomaine.com`.

---

# 🌐 Découverte de service et DNS interne

Kubernetes utilise **CoreDNS** pour permettre la découverte automatique.  
Chaque Service reçoit une **entrée DNS** au format :

```
<nom-service>.<namespace>.svc.cluster.local
```

Exemple :
```
backend.default.svc.cluster.local
```

Pour vérifier le DNS :
```bash
kubectl exec -it <pod> -- nslookup my-service
```

---

# 🔗 Endpoints

Les **Endpoints** représentent les adresses IP des Pods associés à un Service.  
Ils sont automatiquement créés et mis à jour selon les `selectors`.

```bash
kubectl get endpoints
kubectl describe endpoints my-service
```

Si aucun Pod ne correspond au sélecteur → aucun endpoint ne sera associé.

---

# 🧰 Commandes essentielles

## 🔹 Créer un Service
```bash
kubectl apply -f my-service.yaml
```

ou directement :
```bash
kubectl expose deployment nginx --port=80 --target-port=8080
```

## 🔹 Lister les services
```bash
kubectl get services
```

## 🔹 Voir les détails d’un service
```bash
kubectl describe svc my-service
```

## 🔹 Supprimer un service
```bash
kubectl delete svc my-service
```

## 🔹 Tester la connectivité
```bash
kubectl exec -it <pod> -- curl http://my-service:80
```

---

# 💡 Cas pratiques

## 🧱 Exposition d’une application web interne
```bash
kubectl expose deployment web --port=80 --target-port=8080 --type=ClusterIP
```

## 🌍 Exposition publique via NodePort
```bash
kubectl expose deployment web --port=80 --type=NodePort
minikube service web --url
```

## 🔗 Communication backend → base de données
```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

Le backend accède à la base via `db:5432`.

---

# 🧠 Bonnes pratiques

✅ Toujours utiliser des **labels cohérents** (`app`, `tier`, etc.).  
✅ Privilégier `ClusterIP` sauf besoin externe.  
✅ Utiliser `kubectl get endpoints` pour vérifier la correspondance Pods/Service.  
✅ Documenter les **ports exposés** dans vos YAML.  
✅ Coupler les Services avec **Ingress** pour la gestion fine du routage HTTP.

---

# 📈 Services vs Ingress

| Fonction | Service | Ingress |
|-----------|----------|----------|
| Niveau | Réseau (L4 TCP/UDP) | Application (L7 HTTP/HTTPS) |
| Objectif | Exposer des Pods | Gérer le routage HTTP/HTTPS |
| Support | NodePort, ClusterIP, LoadBalancer | Nécessite un Ingress Controller |
| Exemple | Expose une API interne | Gère plusieurs domaines/URLs |

---

# 🧩 Conclusion

Les **Services** sont la pierre angulaire du réseau Kubernetes.  
Ils permettent de :
- Connecter dynamiquement les Pods.  
- Exposer les applications au cluster ou à l’extérieur.  
- Fournir une abstraction stable sur des ressources éphémères.

> 💡 Sans Service, vos Pods seraient isolés les uns des autres.

---

📘 *Étape suivante : Les ConfigMaps et Secrets (gestion de la configuration et des credentials).*

