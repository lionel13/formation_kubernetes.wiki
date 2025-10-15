# Introduction

Un Namespace dans Kubernetes permet d'isoler et d'organiser les ressources d'un cluster.  
Il sert à regrouper logiquement des objets (Pods, Services, Deployments, etc.) afin de :

- Séparer des environnements (dev, staging, prod)
- Gérer les droits d'accès via RBAC
- Appliquer des politiques réseau ou de ressources
- Éviter les collisions de noms

Un cluster Kubernetes peut contenir plusieurs Namespaces. Par défaut, certains existent déjà.

# Les Namespaces par défaut

| Nom | Rôle |
|------|------|
| default | Namespace par défaut où sont créées les ressources si aucun namespace n’est spécifié |
| kube-system | Contient les composants système de Kubernetes (scheduler, controller-manager, etc.) |
| kube-public | Contient des ressources accessibles publiquement, notamment le cluster-info |
| kube-node-lease | Gère les heartbeats envoyés par les nœuds pour indiquer qu’ils sont actifs |

# Créer et gérer un Namespace

## Création via CLI
kubectl create namespace dev

## Création via YAML
apiVersion: v1
kind: Namespace
metadata:
  name: dev

Appliquer le YAML :
kubectl apply -f namespace-dev.yaml

Lister les Namespaces :
kubectl get namespaces

Supprimer un Namespace :
kubectl delete namespace dev
> Attention : supprimer un Namespace supprime toutes les ressources qu’il contient.

# Utiliser un Namespace

Créer une ressource dans un Namespace :
kubectl create deployment nginx --image=nginx -n dev

Lister les Pods d’un Namespace :
kubectl get pods -n dev

Voir à quel Namespace une ressource appartient :
kubectl get pods --all-namespaces

# Changer le Namespace par défaut

kubectl config set-context --current --namespace=dev

# Ressources portées par un Namespace

Les Namespaces affectent certaines ressources :
- Pods, Services, Deployments/ReplicaSets
- ConfigMaps/Secrets
- Ingress / NetworkPolicies

Ressources globales (non liées à un Namespace) :
- Nodes, PersistentVolumes
- ClusterRoles / ClusterRoleBindings
- StorageClasses, Namespaces

# Cas d’usage typiques

- Séparation par environnement : dev, staging, prod
- Séparation par équipe : team-a, team-b
- Isolation et sécurité via RBAC et NetworkPolicies
- Gestion des ressources via ResourceQuotas et LimitRanges

# Exemples pratiques

Créer deux namespaces et déployer un service dans chacun :
kubectl create namespace frontend
kubectl create namespace backend

kubectl run nginx-frontend --image=nginx -n frontend
kubectl run nginx-backend --image=nginx -n backend

kubectl get pods --all-namespaces

Appliquer un quota à un Namespace :
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-resources
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    requests.memory: 1Gi
    limits.cpu: "4"
    limits.memory: 2Gi

Appliquer :
kubectl apply -f quota.yaml

# Commandes utiles

kubectl get ns
kubectl describe ns dev
kubectl get all -n dev
kubectl config set-context --current --namespace=dev

# Résumé

| Concept | Description |
|----------|--------------|
| Namespace | Espace logique d’isolation dans le cluster |
| Objectif | Séparer, organiser et sécuriser les ressources |
| Par défaut | default, kube-system, kube-public, kube-node-lease |
| Commandes clés | kubectl create ns, kubectl get ns, kubectl config set-context |
| Usages principaux | Séparation par environnement, équipe ou projet |

# En résumé

Les Namespaces permettent une gestion fine et segmentée des ressources dans Kubernetes.  
Ils sont indispensables pour structurer un cluster multi-projets ou multi-environnements.