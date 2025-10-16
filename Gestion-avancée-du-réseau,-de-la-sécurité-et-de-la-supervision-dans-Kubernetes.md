# Objectifs pédagogiques
À la fin de cette partie, vous serez capable de :
- Gérer le trafic HTTP/HTTPS entrant avec **Ingress** ;
- Mettre en place des **politiques réseau** pour contrôler la communication entre Pods ;
- Configurer des permissions d’accès aux ressources Kubernetes via **RBAC** ;
- Mettre en place le **monitoring et le logging** pour observer et diagnostiquer votre cluster.

---

# 1️⃣ Ingress et gestion du trafic HTTP/HTTPS

## Qu’est-ce qu’un Ingress ?
Un **Ingress** est une ressource Kubernetes qui permet d’exposer des services HTTP/HTTPS à l’extérieur du cluster via un **Ingress Controller** (comme NGINX, Traefik, HAProxy…).

Il joue le rôle d’un **reverse proxy** intelligent :
- Il redirige le trafic vers différents services selon le **nom de domaine** ou le **chemin** demandé ;
- Il peut gérer les **certificats SSL/TLS** pour le HTTPS ;
- Il peut appliquer des règles de **réécriture d’URL** ou de **redirection**.

## Points clés
- Nécessite un **Ingress Controller** installé dans le cluster ;
- Fonctionne au **niveau Layer 7 (HTTP)** ;
- Peut être combiné avec des Services de type `ClusterIP`.

## Exemple simplifié
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
spec:
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
```

---

# 2️⃣ NetworkPolicies et sécurité réseau

## Rôle
Les **NetworkPolicies** permettent de **restreindre la communication réseau** entre Pods, en définissant quelles connexions sont autorisées.

Sans NetworkPolicy, **tout le monde peut parler à tout le monde** dans un Namespace.

## Concepts essentiels
- S’appliquent **par Namespace** ;
- Fonctionnent uniquement si un **plugin CNI compatible** (comme Calico, Cilium, Weave Net) est installé ;
- Peuvent filtrer sur :
  - Les **labels** des Pods ;
  - Le **namespace** d’origine ;
  - Les **ports** et **protocoles** utilisés.

## Exemple
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

➡️ Ici, seuls les Pods avec `app=frontend` peuvent contacter le backend sur le port 8080.

---

# 3️⃣ RBAC (Role-Based Access Control)

## Objectif
RBAC (Role-Based Access Control) gère **qui peut faire quoi** sur quelles ressources Kubernetes.

C’est la pierre angulaire de la **sécurité d’accès** au cluster.

## Les éléments principaux
- **Role** : définit les permissions au sein d’un **namespace** ;
- **ClusterRole** : définit les permissions **globales** au cluster ;
- **RoleBinding / ClusterRoleBinding** : associent un rôle à un **utilisateur**, un **groupe** ou un **service account**.

## Exemple
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: dev
subjects:
- kind: User
  name: alice
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

➡️ L’utilisateur `alice` peut lire les Pods dans le namespace `dev`.

---

# 4️⃣ Monitoring et Logging

## Objectif
Surveiller et comprendre le comportement du cluster et des applications.

## Outils de Monitoring
- **Metrics Server** → collecte les ressources CPU/RAM des Pods ;
- **Prometheus + Grafana** → monitoring avancé avec tableaux de bord ;
- **Kube-State-Metrics** → expose des métriques sur l’état des objets Kubernetes ;
- **Alertmanager** → gestion des alertes via Prometheus.

## Outils de Logging
- **kubectl logs** → consultation directe des logs d’un Pod ;
- **EFK Stack (Elasticsearch, Fluentd, Kibana)** → agrégation et visualisation centralisée ;
- **Loki + Promtail + Grafana** → alternative légère pour la collecte et l’analyse des logs.

---

# 🧠 À retenir

| Concept | Rôle principal | Niveau |
|----------|----------------|--------|
| **Ingress** | Gérer le trafic HTTP/HTTPS entrant | Réseau (L7) |
| **NetworkPolicy** | Restreindre les flux entre Pods | Sécurité réseau |
| **RBAC** | Gérer les permissions d’accès aux ressources | Sécurité |
| **Monitoring & Logging** | Observer et diagnostiquer le cluster | Supervision |

---

# 🚀 Prochaines étapes
- Pratiquer la mise en place d’un **Ingress Controller (NGINX)** ;
- Créer une **NetworkPolicy** simple entre deux namespaces ;
- Tester un **RoleBinding** sur un utilisateur de test ;
- Installer **Prometheus + Grafana** via Helm.

---
