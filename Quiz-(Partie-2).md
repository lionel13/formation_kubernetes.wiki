# 1️⃣ Pods

**Question 1 :** Quel est le rôle principal d’un Pod dans Kubernetes ?  
a) Stocker des fichiers persistants  
b) Exécuter un ou plusieurs conteneurs partageant le même réseau et stockage  
c) Gérer la configuration d’un cluster  
d) Déployer automatiquement des applications

**Question 2 :** Quelle commande permet de lister tous les Pods dans le namespace "dev" ?  
a) kubectl get pods  
b) kubectl get pods -n dev  
c) kubectl describe pods  
d) kubectl get all -n dev

# 2️⃣ ReplicaSets

**Question 3 :** Que fait un ReplicaSet ?  
a) Il crée automatiquement des Services pour les Pods  
b) Il assure qu’un nombre défini de Pods identiques est toujours en fonctionnement  
c) Il supprime les Pods obsolètes  
d) Il gère uniquement les ConfigMaps

**Question 4 :** Quelle commande permet de changer le nombre de réplicas d’un ReplicaSet nommé "nginx-rs" ?  
a) kubectl scale rs nginx-rs --replicas=5  
b) kubectl set replicas nginx-rs 5  
c) kubectl edit rs nginx-rs  
d) kubectl update rs nginx-rs

# 3️⃣ Deployments

**Question 5 :** Quelle différence principale existe entre un Deployment et un ReplicaSet ?  
a) Deployment peut gérer les mises à jour progressives des Pods tandis qu’un ReplicaSet ne le fait pas  
b) Deployment est plus ancien que ReplicaSet  
c) ReplicaSet peut créer des Services automatiquement  
d) Deployment ne gère pas les Pods

**Question 6 :** Quelle commande permet de déployer un fichier YAML nommé "nginx-deploy.yaml" ?  
a) kubectl deploy -f nginx-deploy.yaml  
b) kubectl apply -f nginx-deploy.yaml  
c) kubectl create deployment nginx-deploy.yaml  
d) kubectl run -f nginx-deploy.yaml

# 4️⃣ Services

**Question 7 :** Quel type de Service permet d’exposer les Pods à l’extérieur du cluster via un port sur chaque nœud ?  
a) ClusterIP  
b) NodePort  
c) LoadBalancer  
d) ExternalName

**Question 8 :** Quelle commande permet d’afficher l’URL d’un Service exposé dans Minikube ?  
a) minikube service <nom-du-service> --url  
b) kubectl get service <nom-du-service> --url  
c) kubectl describe service <nom-du-service>  
d) minikube get service <nom-du-service> --ip

# 5️⃣ ConfigMaps et Secrets

**Question 9 :** Quelle est la différence principale entre un ConfigMap et un Secret ?  
a) ConfigMap est chiffré, Secret est en clair  
b) ConfigMap stocke la configuration, Secret stocke les informations sensibles de manière sécurisée  
c) ConfigMap est utilisé par le Deployment, Secret uniquement par le Service  
d) ConfigMap est global au cluster, Secret est lié à un Pod

**Question 10 :** Comment injecter une variable d’environnement depuis un ConfigMap dans un conteneur ?  
a) Via valueFrom -> configMapKeyRef dans le spec du conteneur  
b) En créant un Service associé  
c) En modifiant le ReplicaSet  
d) Via kubectl set env configmap

# 6️⃣ Namespaces

**Question 11 :** Pourquoi utiliser un Namespace dans Kubernetes ?  
a) Pour isoler et organiser les ressources, gérer les accès et éviter les collisions de noms  
b) Pour remplacer les Services  
c) Pour exécuter plusieurs clusters sur un même nœud  
d) Pour créer automatiquement des Deployments

**Question 12 :** Quelle commande permet de définir le namespace par défaut pour le contexte courant ?  
a) kubectl set-namespace <nom>  
b) kubectl config set-context --current --namespace=<nom>  
c) kubectl use namespace <nom>  
d) kubectl context namespace <nom>

# 7️⃣ Questions pratiques

**Question 13 :** Tu supprimes un Pod manuellement dans un ReplicaSet ou Deployment. Que se passe-t-il ?  
a) Rien, il ne sera pas recréé  
b) Il est recréé automatiquement pour maintenir le nombre de réplicas défini  
c) Le ReplicaSet est supprimé  
d) Le Service est recréé

**Question 14 :** Tu veux que ton application dispose de 3 Pods dans l’environnement "dev". Quelle approche est la meilleure ?  
a) Créer 3 Pods manuellement dans le namespace "dev"  
b) Créer un Deployment avec replicas: 3 dans le namespace "dev"  
c) Créer un Service avec type ClusterIP  
d) Créer un ConfigMap

**Question 15 :** Quel type de Service utiliserais-tu pour rendre ton application accessible uniquement à l’intérieur du cluster ?  
a) ClusterIP  
b) NodePort  
c) LoadBalancer  
d) ExternalName

---

# Réponses

1. b  
2. b  
3. b  
4. a  
5. a  
6. b  
7. b  
8. a  
9. b  
10. a  
11. a  
12. b  
13. b  
14. b  
15. a
