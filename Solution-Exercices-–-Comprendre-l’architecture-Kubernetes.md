
Exercice 1 – Explorer le Control Plane

Commandes utilisées :

minikube start

kubectl get pods -n kube-system

kubectl logs <nom_du_pod> -n kube-system

Explications :

minikube start démarre un cluster local avec un nœud unique. Il crée un environnement complet avec tous les composants du Control Plane et un nœud worker.

kubectl get pods -n kube-system affiche tous les pods système. Les principaux composants observés :

kube-apiserver : point d’entrée pour toutes les commandes API. C’est lui qui valide et applique la configuration.

kube-controller-manager : gère les contrôleurs, par exemple le nombre de replicas pour un Deployment.

kube-scheduler : décide sur quel nœud un pod doit être placé.

etcd : base de données clé/valeur qui stocke l’état du cluster.

coredns : service DNS interne, essentiel pour la résolution des noms dans le cluster.

kubectl logs <pod> permet de voir les logs des composants, utile pour comprendre leur activité.

Objectif atteint : comprendre que le Control Plane orchestre le cluster et que les pods kube-system représentent ses composants essentiels.

Exercice 2 – Découvrir les nœuds du cluster

Commandes utilisées :

kubectl get nodes -o wide

kubectl describe node <nom_du_nœud>

Explications :

kubectl get nodes -o wide liste tous les nœuds et fournit des informations détaillées comme l’adresse IP, l’OS, la version Kubelet, etc.

kubectl describe node montre les labels, les ressources disponibles (CPU, mémoire), et les pods actuellement planifiés sur ce nœud.

La colonne STATUS = Ready indique que le nœud est fonctionnel.

Le rôle control-plane ou worker indique s’il héberge seulement le Control Plane ou s’il exécute également les pods applicatifs.

Objectif atteint : relier la notion de nœuds physiques/virtuels à l’exécution réelle des pods.

Exercice 3 – Déployer un premier pod

Commandes utilisées :

kubectl run test-nginx --image=nginx

kubectl get pods

kubectl describe pod test-nginx

kubectl delete pod test-nginx

Explications :

kubectl run crée un pod avec l’image spécifiée. Ici nginx pour un serveur web simple.

kubectl get pods permet de vérifier le statut du pod (Pending → Running).

kubectl describe pod donne les détails sur l’état du conteneur, le nœud sur lequel il tourne, les events (événements) liés au pod.

kubectl delete pod supprime le pod, utile pour revenir à l’état initial.

Objectif atteint : relier le Control Plane (planification, création) aux pods exécutés sur les nœuds.

Exercice 4 – Observer la communication interne

Commandes utilisées :

kubectl expose pod test-nginx --type=ClusterIP --port=80

kubectl get svc

kubectl describe svc test-nginx

minikube service test-nginx --url

Explications :

Le Service ClusterIP crée une IP virtuelle pour le pod, utilisée par d’autres pods pour communiquer avec lui sans connaître son IP réelle.

kubectl get svc montre l’adresse ClusterIP et le port exposé.

kubectl describe svc détaille comment le service est lié aux pods via les labels.

minikube service … --url permet d’obtenir l’URL accessible depuis ton navigateur.

Objectif atteint : comprendre la couche réseau interne (DNS, services) et la manière dont Kubernetes expose les pods pour la communication interne.

Exercice 5 – Observer les ConfigMaps et Secrets

Commandes utilisées :

kubectl create configmap demo-config --from-literal=mode=test

kubectl create secret generic demo-secret --from-literal=password=12345

kubectl get configmap,secret

kubectl describe configmap demo-config

kubectl delete configmap demo-config

kubectl delete secret demo-secret

Explications :

ConfigMaps : stockent des données de configuration non sensibles (ex. mode=test). Les pods peuvent y accéder via volume ou variables d’environnement.

Secrets : stockent des informations sensibles (ex. mot de passe). Kubernetes encode la valeur en base64 et peut la monter dans les pods de manière sécurisée.

kubectl describe permet de vérifier le contenu et l’association à des pods ou labels.

Supprimer ces objets remet le cluster dans son état initial.

Objectif atteint : comprendre comment Kubernetes gère les configurations et les données sensibles de manière sécurisée.