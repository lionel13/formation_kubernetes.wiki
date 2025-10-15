# 1️⃣ Introduction

Les **ConfigMaps** et **Secrets** permettent de **séparer la configuration** du code des applications.  
Cela permet une gestion plus souple et plus sécurisée des paramètres, comme des URL, clés API, mots de passe, etc.

- 🔹 **ConfigMap** : stocke des données **non sensibles** (ex. : variables d’environnement, fichiers de config).  
- 🔹 **Secret** : stocke des données **sensibles** (ex. : mots de passe, tokens, certificats).

---

# 2️⃣ Les ConfigMaps

## 📘 Définition

Un **ConfigMap** est un objet Kubernetes qui contient des **paires clé/valeur** utilisées par les pods.  
Les applications peuvent y accéder via :
- des **variables d’environnement**
- des **fichiers montés** dans un volume
- ou directement via l’API Kubernetes.

## 📄 Exemple de création

### A. À partir d’un fichier
```bash
kubectl create configmap app-config --from-file=app.properties
````

### B. À partir de variables

```bash
kubectl create configmap app-config --from-literal=APP_MODE=production --from-literal=APP_PORT=8080
```

### C. En YAML

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_MODE: "production"
  APP_PORT: "8080"
```

## 📥 Utilisation dans un Pod

### Par variables d’environnement

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
spec:
  containers:
  - name: demo-container
    image: nginx
    envFrom:
      - configMapRef:
          name: app-config
```

### Par volume monté

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
spec:
  containers:
  - name: demo-container
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

📌 Résultat : les clés deviennent des fichiers dans `/etc/config/`.

---

# 3️⃣ Les Secrets

## 🔒 Définition

Un **Secret** ressemble à un ConfigMap, mais il est conçu pour **protéger des données sensibles** :

* Mots de passe
* Clés API
* Certificats SSL
* Tokens d’accès

Les valeurs sont encodées en **base64** (⚠️ pas chiffrées par défaut).

## 🧾 Création d’un Secret

### A. À partir de littéraux

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=SuperSecret123
```

### B. À partir de fichiers

```bash
kubectl create secret generic tls-secret \
  --from-file=cert.pem \
  --from-file=key.pem
```

### C. En YAML

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=     # "admin"
  password: U3VwZXJTZWNyZXQxMjM=   # "SuperSecret123"
```

---

# 4️⃣ Utilisation des Secrets

## 🔹 En variable d’environnement

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
  - name: demo
    image: nginx
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

## 🔹 En volume monté

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol-pod
spec:
  containers:
  - name: demo
    image: nginx
    volumeMounts:
    - name: secret-volume
      mountPath: "/etc/secret"
  volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
```

---

# 5️⃣ Comparaison ConfigMap vs Secret

| Aspect   | ConfigMap                          | Secret                                            |
| -------- | ---------------------------------- | ------------------------------------------------- |
| Objectif | Configurations non sensibles       | Données sensibles                                 |
| Encodage | Texte brut                         | Base64                                            |
| Type     | `ConfigMap`                        | `Secret`                                          |
| Sécurité | Aucune                             | Support pour gestion sécurisée (KMS, Vault, etc.) |
| Accès    | Variables d’environnement, volumes | Idem                                              |

---

# 6️⃣ Bonnes pratiques

✅ Séparer clairement ConfigMaps et Secrets.
✅ Ne pas versionner les Secrets dans Git.
✅ Utiliser des gestionnaires externes : HashiCorp Vault, Sealed Secrets, etc.
✅ Utiliser RBAC pour restreindre les accès.
✅ Automatiser les recharges via des Deployments (`envFrom`).

---

# 7️⃣ Commandes utiles

```bash
# Lister ConfigMaps et Secrets
kubectl get configmaps
kubectl get secrets

# Voir le contenu d’un ConfigMap
kubectl describe configmap app-config

# Voir le contenu d’un Secret (base64)
kubectl get secret db-secret -o yaml

# Décoder un secret
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 --decode
```

---

# 8️⃣ Exercice pratique

1️⃣ Crée un ConfigMap nommé `my-config` avec :

* `ENV=prod`
* `API_URL=https://api.demo.local`

2️⃣ Crée un Secret nommé `my-secret` avec :

* `USER=admin`
* `PASSWORD=admin123`

3️⃣ Crée un Pod `test-app` :

* image : `nginx`
* charge le ConfigMap en variables d’environnement
* charge le Secret comme un volume monté dans `/etc/secret`

4️⃣ Vérifie avec :

```bash
kubectl exec -it test-app -- env | grep ENV
kubectl exec -it test-app -- cat /etc/secret/PASSWORD
```

---

# 9️⃣ Résumé

| Élément         | Description                                         |
| --------------- | --------------------------------------------------- |
| **ConfigMap**   | Contient les données de configuration non sensibles |
| **Secret**      | Contient les données sensibles encodées             |
| **Utilisation** | Variables d’environnement ou volumes                |
| **Objectif**    | Séparer la config du code applicatif                |

---

# 🔚 En résumé

> Les **ConfigMaps** et **Secrets** sont des briques essentielles de la configuration déclarative dans Kubernetes.
> Ils permettent une gestion **souple, sécurisée et indépendante du code**, ce qui est fondamental pour toute application **cloud-native**.
