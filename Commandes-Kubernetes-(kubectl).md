Ce document rassemble les **commandes kubectl les plus utilisées**, classées par catégorie, avec leurs **explications** et **exemples pratiques**.

---

# 🧩 1. Informations générales sur le cluster

## 🔹 Voir les nœuds du cluster
```bash
kubectl get nodes
```
Affiche la liste des nœuds et leur statut (Ready, NotReady, etc.).

## 🔹 Détails d’un nœud
```bash
kubectl describe node <nom-du-noeud>
```
Affiche des informations détaillées sur le nœud : ressources, labels, pods en cours, etc.

## 🔹 Version de Kubernetes
```bash
kubectl version --short
```
Affiche les versions du client (`kubectl`) et du serveur Kubernetes.

## 🔹 Informations générales du cluster
```bash
kubectl cluster-info
```
Indique les adresses des principaux composants du cluster (API Server, DNS, etc.).

---

# 🧱 2. Gestion des namespaces

## 🔹 Lister les namespaces
```bash
kubectl get namespaces
```
## 🔹 Créer un namespace
```bash
kubectl create namespace dev
```
## 🔹 Changer le namespace par défaut pour kubectl
```bash
kubectl config set-context --current --namespace=dev
```

---

# 📦 3. Gestion des pods

## 🔹 Lister les pods
```bash
kubectl get pods
```
Ajoute `-A` pour tous les namespaces :
```bash
kubectl get pods -A
```

## 🔹 Détails d’un pod
```bash
kubectl describe pod <nom-du-pod>
```
Permet de voir les événements récents et l’état des conteneurs.

## 🔹 Logs d’un pod
```bash
kubectl logs <nom-du-pod>
```
Ou pour un pod avec plusieurs conteneurs :
```bash
kubectl logs <nom-du-pod> -c <nom-du-conteneur>
```

## 🔹 Exécuter une commande dans un pod
```bash
kubectl exec -it <nom-du-pod> -- bash
```
Ouvre un shell interactif (`bash` ou `sh`).

## 🔹 Supprimer un pod
```bash
kubectl delete pod <nom-du-pod>
```

---

# 🧰 4. Deployments & ReplicaSets

## 🔹 Lister les Deployments
```bash
kubectl get deployments
```

## 🔹 Créer un Deployment
```bash
kubectl create deployment nginx --image=nginx
```

## 🔹 Voir les détails d’un Deployment
```bash
kubectl describe deployment nginx
```

## 🔹 Mettre à jour l’image d’un Deployment
```bash
kubectl set image deployment/nginx nginx=nginx:1.27
```

## 🔹 Vérifier la mise à jour
```bash
kubectl rollout status deployment/nginx
```

## 🔹 Annuler la dernière mise à jour
```bash
kubectl rollout undo deployment/nginx
```

## 🔹 Supprimer un Deployment
```bash
kubectl delete deployment nginx
```

---

# 🌐 5. Services et Ingress

## 🔹 Lister les Services
```bash
kubectl get services
```

## 🔹 Créer un Service exposant un Deployment
```bash
kubectl expose deployment nginx --port=80 --type=NodePort
```
Expose l’application sur un port accessible depuis l’extérieur.

## 🔹 Détails d’un Service
```bash
kubectl describe service nginx
```

## 🔹 Lister les Ingress
```bash
kubectl get ingress
```

---

# 🧩 6. ConfigMaps et Secrets

## 🔹 Créer un ConfigMap depuis un fichier
```bash
kubectl create configmap app-config --from-file=application.properties
```

## 🔹 Créer un Secret depuis une clé/valeur
```bash
kubectl create secret generic my-secret --from-literal=password=1234
```

## 🔹 Voir les ConfigMaps
```bash
kubectl get configmaps
```

## 🔹 Voir les Secrets
```bash
kubectl get secrets
```

---

# 🧱 7. Manifests YAML

## 🔹 Appliquer un fichier YAML
```bash
kubectl apply -f deployment.yaml
```

## 🔹 Supprimer les ressources définies dans un fichier YAML
```bash
kubectl delete -f deployment.yaml
```

## 🔹 Vérifier les objets créés
```bash
kubectl get all
```

---

# 🔎 8. Debug et dépannage

## 🔹 Voir les événements récents
```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 🔹 Décrire le cluster complet (utile pour diagnostiquer)
```bash
kubectl cluster-info dump > cluster_dump.txt
```

## 🔹 Vérifier la configuration actuelle de kubectl
```bash
kubectl config view
```

## 🔹 Tester l’accès à l’API Kubernetes
```bash
kubectl get --raw /healthz
```

---

# 🧪 9. Commandes avancées et pratiques

## 🔹 Mettre à l’échelle un Deployment
```bash
kubectl scale deployment nginx --replicas=3
```

## 🔹 Supprimer toutes les ressources d’un namespace
```bash
kubectl delete all --all -n dev
```

## 🔹 Obtenir les ressources avec des labels spécifiques
```bash
kubectl get pods -l app=frontend
```

## 🔹 Exécuter une commande sur un pod ciblé par label
```bash
kubectl exec -it $(kubectl get pod -l app=frontend -o jsonpath='{.items[0].metadata.name}') -- bash
```

---

# 📘 10. Commandes utiles pour Helm (aperçu)

## 🔹 Lister les releases installées
```bash
helm list
```

## 🔹 Installer un chart
```bash
helm install myapp ./chart/
```

## 🔹 Supprimer une release
```bash
helm uninstall myapp
```

## 🔹 Voir les valeurs utilisées
```bash
helm get values myapp
```

---

# 💡 À retenir

- `kubectl get` : lister des ressources.  
- `kubectl describe` : détails complets d’une ressource.  
- `kubectl apply -f` : appliquer un fichier YAML (déclaratif).  
- `kubectl delete -f` : supprimer les ressources décrites dans un fichier.  
- `kubectl logs` et `kubectl exec` : observer et dépanner.  

---

🧭 **Astuce :** Pour découvrir toutes les commandes disponibles :  
```bash
kubectl --help
kubectl <sous-commande> --help
```
