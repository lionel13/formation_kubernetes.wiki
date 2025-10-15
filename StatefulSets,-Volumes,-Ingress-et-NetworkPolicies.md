# 1️⃣ StatefulSets

## Définition
Un **StatefulSet** est un objet Kubernetes qui gère le déploiement et la mise à l’échelle de **Pods avec état** (stateful), contrairement aux Deployments qui gèrent des Pods éphémères (stateless).

## Caractéristiques principales
- **Identité stable des Pods** : chaque Pod a un nom stable et un identifiant unique.
- **Stockage persistant** : associé à un PersistentVolume pour chaque Pod.
- **Ordre de déploiement et de suppression** : les Pods sont créés et supprimés dans un ordre déterminé.
- **Rééchelonnement prévisible** : utile pour des bases de données ou applications distribuées.

## Exemple YAML minimal
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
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
        image: nginx:1.23
        ports:
        - containerPort: 80
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

## Utilisation
- Bases de données (MySQL, MongoDB, Cassandra)
- Services nécessitant des identifiants stables ou du stockage persistant.

---

# 2️⃣ Volumes

## 2.1 PersistentVolume (PV)
- Représente un **volume physique** dans le cluster (NFS, iSCSI, cloud, etc.).
- Objet **cluster-wide**.
- Décrit la capacité, le type de stockage et les politiques d’accès.

## 2.2 PersistentVolumeClaim (PVC)
- Représente **une demande de stockage** par un utilisateur ou un Pod.
- Se lie automatiquement à un PV disponible qui correspond aux critères.

## Exemple PV + PVC
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"

---

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

## Utilisation dans un Pod
```yaml
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - mountPath: "/usr/share/nginx/html"
      name: demo-volume
  volumes:
  - name: demo-volume
    persistentVolumeClaim:
      claimName: pvc-demo
```

---

# 3️⃣ Ingress

## Définition
Un **Ingress** est un objet qui gère l’accès HTTP/HTTPS externe vers des Services dans le cluster.

## Caractéristiques
- Routage basé sur **l’URL** ou le **nom d’hôte**.
- SSL/TLS pour sécuriser les communications.
- Peut être lié à des **Ingress Controllers** (Nginx, Traefik, etc.).

## Exemple minimal
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
spec:
  rules:
  - host: example.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-service
            port:
              number: 80
```

---

# 4️⃣ NetworkPolicies

## Définition
Une **NetworkPolicy** définit **les règles de communication réseau** entre les Pods.

## Concepts
- **PodSelector** : sélection des Pods concernés.
- **Ingress / Egress** : règles pour trafic entrant ou sortant.
- **NamespaceSelector** : limitation à certains namespaces.

## Exemple minimal
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: dev
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - protocol: TCP
      port: 80
```

## Utilisation
- Sécurisation des communications internes.
- Isolation de certains services pour respecter le principe du moindre privilège.
- Contrôle du trafic entre environnements (dev, staging, prod).

---

# Résumé

| Concept | Description | Usage principal |
|---------|-------------|----------------|
| StatefulSet | Pods avec état et identifiant stable | Bases de données, services stateful |
| PersistentVolume / PVC | Gestion du stockage persistant | Stockage de données critiques |
| Ingress | Routage HTTP/HTTPS externe vers Services | Exposition sécurisée d’applications |
| NetworkPolicy | Contrôle de trafic réseau entre Pods | Sécurité et isolation réseau |
