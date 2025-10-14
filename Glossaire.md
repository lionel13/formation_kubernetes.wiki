# 🧩 Concepts de base

## **Cluster**
Un ensemble de machines (physiques ou virtuelles) travaillant ensemble pour exécuter des applications conteneurisées.  
Le cluster est composé :
- du **Control Plane** (le cerveau)
- et des **Worker Nodes** (les exécutants).

---

## **Node**
Machine (physique ou virtuelle) sur laquelle Kubernetes exécute des tâches.  
- **Control Plane Node** : gère le cluster.  
- **Worker Node** : exécute les pods (les applications).

---

## **Pod**
La plus petite unité déployable de Kubernetes.  
Un pod contient un ou plusieurs conteneurs partageant :
- le même **réseau** (même IP),
- le même **stockage** (volumes).

Les conteneurs d’un pod sont étroitement liés et s’exécutent ensemble.

---

## **Container Runtime**
Logiciel responsable de l’exécution des conteneurs (par ex. **containerd**, **CRI-O**, **Docker**).  
C’est lui qui télécharge les images, crée les conteneurs et les exécute.

---

## **Deployment**
Objet Kubernetes qui gère le **cycle de vie des pods**.  
Il garantit :
- qu’un nombre fixe de pods est toujours en cours d’exécution,
- la mise à jour progressive (rolling update),
- la possibilité de rollback.

---

## **ReplicaSet**
Objet géré par un Deployment.  
Assure qu’un certain nombre de copies identiques d’un pod soient toujours disponibles.

---

## **Service**
Objet qui expose des pods à l’intérieur ou à l’extérieur du cluster.  
Types principaux :
- **ClusterIP** : communication interne (par défaut).  
- **NodePort** : accessible depuis l’extérieur via un port sur chaque nœud.  
- **LoadBalancer** : accessible depuis l’extérieur via un load balancer (cloud).  
- **ExternalName** : mappe un nom DNS vers une ressource externe.

---

## **Ingress**
Objet qui gère le **routage HTTP/HTTPS** vers les services du cluster.  
Permet d’exposer plusieurs services derrière un seul point d’entrée, souvent via un nom de domaine.

---

## **Namespace**
Espace logique d’isolation à l’intérieur d’un cluster.  
Permet de séparer :
- les environnements (dev, staging, prod),
- les équipes ou projets,
- les ressources.

---

## **Label**
Paire clé-valeur attachée à une ressource.  
Utilisé pour identifier, filtrer et sélectionner des objets.

Exemple :
```yaml
labels:
  app: frontend
  env: prod
```

---

## **Selector**
Critère utilisé pour cibler des ressources à partir de leurs labels.  
Exemple : un Service cible les Pods dont `app=frontend`.

---

## **ConfigMap**
Objet qui stocke des données de configuration non sensibles (fichiers, variables d’environnement).

---

## **Secret**
Objet qui stocke des données **sensibles** (mots de passe, clés API, certificats).  
Les données sont encodées en Base64.

---

## **Volume**
Espace de stockage attaché à un pod.  
Permet de conserver des données même si le conteneur redémarre.

---

## **PersistentVolume (PV) / PersistentVolumeClaim (PVC)**
- **PV** : ressource de stockage gérée par le cluster.  
- **PVC** : requête faite par un utilisateur pour obtenir du stockage.  
Permettent une gestion dynamique du stockage persistant.

---

## **Kubelet**
Agent qui tourne sur chaque nœud.  
Il s’assure que :
- les conteneurs décrits dans les pods sont bien exécutés,
- et que leur état est conforme à ce que le Control Plane attend.

---

## **Kube-proxy**
Composant qui gère le **routage réseau** entre les pods et les services.  
Il configure les règles iptables ou IPVS sur le nœud.

---

## **API Server (`kube-apiserver`)**
Composant central du Control Plane.  
Il expose l’**API REST** de Kubernetes.  
Toutes les commandes `kubectl` passent par lui.

---

## **Scheduler (`kube-scheduler`)**
Décide sur quel nœud chaque pod doit être exécuté, en fonction :
- des ressources disponibles,
- des affinités,
- des contraintes.

---

## **Controller Manager (`kube-controller-manager`)**
Supervise le cluster à travers des **boucles de contrôle**.  
Exemples de contrôleurs :
- **ReplicationController** : maintien du nombre de pods.
- **NodeController** : surveillance des nœuds.
- **JobController** : exécution de tâches ponctuelles.

---

## **Etcd**
Base de données clé-valeur **distribuée** qui stocke :
- la configuration du cluster,
- et l’état de toutes les ressources Kubernetes.

C’est le **registre central** du cluster.

---

## **kubectl**
Ligne de commande officielle pour interagir avec l’API Kubernetes.  
Exemples :
```bash
kubectl get pods
kubectl describe pod mypod
kubectl apply -f deployment.yaml
```

---

## **Manifest**
Fichier YAML décrivant l’état désiré d’une ressource Kubernetes.  
Exemples : Pod, Deployment, Service, ConfigMap, etc.  

Kubernetes lit ces fichiers et ajuste automatiquement l’état réel du cluster pour correspondre à l’état désiré.

---

## **Control Plane**
L’ensemble des composants qui **pilotent le cluster** :
- API Server
- Scheduler
- Controller Manager
- Etcd

---

## **Worker Node**
Machine qui **exécute les applications** (les pods).  
Chaque nœud possède :
- un **Kubelet**,
- un **Kube-proxy**,
- un **Container Runtime**.

---

## **Rolling Update / Rollback**
Mécanisme de mise à jour progressive des pods (sans interruption).  
- **Rolling update** : remplacement progressif des anciens pods par les nouveaux.  
- **Rollback** : retour à la version précédente en cas d’échec.

---

## **Helm**
Gestionnaire de packages pour Kubernetes.  
Permet de déployer des applications complètes via des **charts** (modèles de manifests YAML).  
Equivalent de `apt` ou `yum` mais pour Kubernetes.

---

## **Chart**
Paquet Helm contenant :
- des fichiers YAML (templates),
- un fichier de configuration (`values.yaml`),
- et des métadonnées (`Chart.yaml`).

---

## **Release**
Instance déployée d’un chart Helm sur un cluster.

---

# ⚙️ Commandes kubectl de base

| Commande | Description |
|-----------|-------------|
| `kubectl get pods` | Liste les pods |
| `kubectl describe pod <nom>` | Affiche les détails d’un pod |
| `kubectl apply -f fichier.yaml` | Applique une configuration |
| `kubectl delete -f fichier.yaml` | Supprime une ressource |
| `kubectl get all` | Liste toutes les ressources principales |
| `kubectl logs <pod>` | Affiche les logs d’un pod |
| `kubectl exec -it <pod> -- bash` | Ouvre un shell dans un conteneur |
| `kubectl get nodes` | Liste les nœuds du cluster |
| `kubectl get services` | Liste les services |
| `kubectl rollout undo deployment/<nom>` | Annule une mise à jour |

---

# 💡 À retenir
- Kubernetes repose sur le principe de **désir d’état** : tu déclares ce que tu veux, le cluster s’adapte.  
- Le **Control Plane** orchestre, les **Worker Nodes** exécutent.  
- Tout passe par l’**API Server**.  
- Les objets comme **Pods**, **Services**, **Deployments** sont décrits en YAML et appliqués avec `kubectl`.
