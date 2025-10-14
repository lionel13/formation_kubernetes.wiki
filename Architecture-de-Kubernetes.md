# Architecture de Kubernetes

## 1️⃣ Introduction
Kubernetes est un **système open-source d’orchestration de conteneurs**. Il permet de déployer, gérer et mettre à l’échelle des applications conteneurisées de manière automatique et fiable.  

**Objectifs principaux :**
- Automatiser le déploiement et la mise à l’échelle des applications.
- Garantir la haute disponibilité et la résilience.
- Fournir une abstraction uniforme sur différents environnements (local, cloud, hybride).

---

## 2️⃣ Architecture générale

Kubernetes fonctionne sur le principe d’un **cluster**, qui est composé de deux types principaux de nœuds :  

### 2.1 Control Plane (plan de contrôle)
Le Control Plane orchestre le cluster. Il est responsable de la gestion de l’état désiré, de la planification et de la surveillance.

**Composants principaux :**
1. **API Server (`kube-apiserver`)**  
   - Point d’entrée unique pour toutes les commandes (kubectl, Helm, API internes).  
   - Valide et applique les configurations du cluster.  
   - Communique avec tous les autres composants.

2. **Scheduler (`kube-scheduler`)**  
   - Détermine sur quel nœud chaque pod doit s’exécuter.  
   - Prend en compte les ressources disponibles, les affinités et contraintes de placement.

3. **Controller Manager (`kube-controller-manager`)**  
   - Gère les boucles de contrôle pour s’assurer que l’état réel correspond à l’état désiré.  
   - Exemples de controllers : ReplicaSet, Deployment, Node Controller.

4. **Etcd**  
   - Base de données clé-valeur distribuée qui stocke toute la configuration du cluster et l’état des ressources.  
   - Critique pour la cohérence et la récupération après panne.

---

### 2.2 Worker Nodes (nœuds de travail)
Les worker nodes exécutent les applications (pods) et communiquent avec le Control Plane.  

**Composants principaux :**
1. **Kubelet**  
   - Agent qui tourne sur chaque nœud.  
   - Veille à ce que les conteneurs définis dans les pods soient lancés et en bon état.  

2. **Kube-proxy**  
   - Gère le réseau et le routage vers les pods.  
   - Permet la communication entre pods et services.  

3. **Container Runtime**  
   - Logiciel qui exécute les conteneurs (Docker, containerd, CRI-O).  

---

## 3️⃣ Concepts clés

### 3.1 Pods
- Un **pod** est la plus petite unité déployable de Kubernetes.  
- Contient un ou plusieurs conteneurs partageant **le même réseau et stockage**.  
- Les conteneurs d’un pod peuvent communiquer entre eux via `localhost`.  

### 3.2 Deployments
- Permettent de **gérer le cycle de vie des pods**.  
- Garantissent qu’un certain nombre de replicas sont toujours actifs.  
- Supportent le **rolling update** et le **rollback**.  

### 3.3 Services
- Permettent d’exposer les pods pour qu’ils puissent communiquer.  
- Types principaux :
  - **ClusterIP** : accès interne au cluster.
  - **NodePort** : accès externe via un port fixe sur chaque nœud.
  - **LoadBalancer** : accès externe via un load balancer (souvent cloud).
  - **Ingress** : routage HTTP(S) avec règles avancées.  

### 3.4 ConfigMaps et Secrets
- **ConfigMap** : stocke la configuration non sensible.
- **Secret** : stocke les informations sensibles (mots de passe, clés API).  
- Injectables dans les pods via variables d’environnement ou fichiers montés.

### 3.5 Namespaces
- Permettent d’isoler des ressources dans un cluster.  
- Utile pour séparer **environnements**, **équipes**, ou **applications**.  

---

## 4️⃣ Fonctionnement global
1. L’utilisateur soumet une configuration via `kubectl apply -f deployment.yaml`.
2. L’**API Server** reçoit la demande et la stocke dans **etcd**.
3. Le **Scheduler** décide sur quel nœud placer les pods.
4. Le **Controller Manager** crée les pods via le **Kubelet** sur les nœuds sélectionnés.
5. Les **Kube-proxy et services** assurent la communication.
6. Les **Pods** s’exécutent et le Control Plane surveille leur état pour maintenir l’état désiré.

---

## 5️⃣ Schéma simplifié
[Utilisateur/CLI] --> [API Server] --> [Scheduler] --> [Controller Manager] --> [Etcd]

Worker Node:
+-----------------------+
| Kubelet               |
| Kube-proxy            |
| Container Runtime     |
| Pod -> Conteneurs     |
+-----------------------+


---

## 6️⃣ Résumé
- Kubernetes = orchestration + abstraction des conteneurs.
- **Control Plane** = cerveau du cluster.
- **Worker Nodes** = exécutent les applications.
- **Pods, Deployments, Services** = éléments de base pour gérer les apps.
- **ConfigMaps, Secrets, Namespaces** = config et isolation.
