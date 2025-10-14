# Objectif
Observer les composants internes du cluster et comprendre leur rôle.

--- 

# Exercice 1 – Explorer le Control Plane

Démarre ton cluster local (ex. Minikube)

```bash
minikube start
```
Liste les pods système :
```bash
kubectl get pods -n kube-system
```

Identifie :

- kube-apiserver
- kube-controller-manager
- kube-scheduler
- etcd

Observe :

leurs statuts (Running)

les logs : 

```bash
kubectl logs <nom_du_pod> -n kube-system
```


et la présence d’un pod coredns

But : comprendre que ces pods sont le cœur du Control Plane.

--- 

# Exercice 2 – Découvrir les nœuds du cluster

Liste les nœuds :

```bash
kubectl get nodes -o wide
```

Vérifie leur état (Ready) et leur rôle (control-plane ou worker)

Récupère les labels d’un nœud :

```bash
kubectl describe node <nom_du_nœud>
```

Observe les capacités (CPU, mémoire, OS, runtime container)

But : comprendre que les nœuds exécutent les pods.

---

# Exercice 3 – Déployer un premier pod

Crée un pod simple :

```bash
kubectl run test-nginx --image=nginx
```

Vérifie :

```bash
kubectl get pods
```

Observe où il s’exécute :

```bash
kubectl describe pod test-nginx
```

Supprime-le ensuite :

```bash
kubectl delete pod test-nginx
```

But : relier le Control Plane (qui gère l’état) et les nœuds (qui exécutent).

---

# Exercice 4 – Observer la communication interne

Crée un Service :

```bash
kubectl expose pod test-nginx --type=ClusterIP --port=80
```

Vérifie :

```bash
kubectl get svc
```

Observe dans :

```bash
kubectl describe svc test-nginx
```

→ le clusterIP interne utilisé pour le routage.

Optionnel : utilise 

```bash
minikube service test-nginx --url
```
 pour accéder à Nginx depuis ton navigateur.

But : comprendre le rôle de la couche réseau Kubernetes (DNS + services virtuels).

--- 

# Exercice 5 – Observer les ConfigMaps et Secrets

Crée un ConfigMap :

```bash
kubectl create configmap demo-config --from-literal=mode=test
```

Crée un Secret :

```bash
kubectl create secret generic demo-secret --from-literal=password=12345
```

Liste et décris-les :

```bash
kubectl get configmap,secret
kubectl describe configmap demo-config
```

Supprime-les ensuite :

```bash
kubectl delete configmap demo-config
kubectl delete secret demo-secret
```

But : comprendre la configuration et la gestion sécurisée des données.