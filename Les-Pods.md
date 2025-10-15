# 🌱 1. Introduction au concept de Pod

Un **Pod** est **l’unité d’exécution minimale** dans Kubernetes.  
C’est **le plus petit objet déployable** que tu peux créer ou gérer dans un cluster.

## 🔍 Définition
> Un pod représente **une instance unique d’un processus en cours d’exécution** dans ton cluster.

- Un Pod encapsule **un ou plusieurs conteneurs** (souvent un seul).
- Ces conteneurs **partagent le même réseau et le même stockage**.
- Ils fonctionnent **comme une seule unité logique**.

## 🧠 Pourquoi ne pas déployer directement les conteneurs ?
Parce que Kubernetes ne gère pas les conteneurs seuls :  
il les orchestre via les Pods, qui servent de couche d’abstraction entre le conteneur et le cluster.

---

# ⚙️ 2. Structure interne d’un Pod

Un Pod contient :
1. **Un ou plusieurs conteneurs** (exécutés ensemble sur le même nœud).  
2. **Un espace réseau partagé** :  
   - Tous les conteneurs du Pod utilisent **la même IP et le même port namespace**.  
3. **Un espace de stockage partagé** (volumes).  
4. **Des métadonnées** : labels, annotations, etc.

Exemple de Pod simple :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

---

# 🚀 3. Cycle de vie d’un Pod

| Phase | Description |
|-------|--------------|
| **Pending** | Le Pod est accepté par le scheduler, mais les conteneurs ne sont pas encore créés. |
| **Running** | Tous les conteneurs sont créés et au moins un est en exécution. |
| **Succeeded** | Tous les conteneurs se sont terminés avec succès. |
| **Failed** | Tous les conteneurs sont terminés, mais au moins un a échoué. |
| **Unknown** | L’état du Pod ne peut pas être déterminé (problème de communication). |

Commandes utiles :
```bash
kubectl get pods
kubectl describe pod <nom-du-pod>
```

---

# 🧰 4. Commandes principales

| Action | Commande | Exemple |
|--------|-----------|----------|
| Créer un pod | `kubectl run` | `kubectl run nginx --image=nginx` |
| Lister les pods | `kubectl get pods` | |
| Détails complets | `kubectl describe pod nginx` | |
| Supprimer un pod | `kubectl delete pod nginx` | |
| Exécuter une commande à l’intérieur | `kubectl exec -it <pod> -- bash` | |
| Voir les logs | `kubectl logs <pod>` | |
| Appliquer un YAML | `kubectl apply -f monpod.yaml` | |

---

# 🧩 5. Pod avec plusieurs conteneurs (Sidecar)

Il est possible d’avoir plusieurs conteneurs dans un même Pod — on appelle cela des **sidecar containers**.

Exemple : Pod avec un conteneur principal + un sidecar de logs

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-with-sidecar
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
    - name: log-agent
      image: busybox
      command: ["sh", "-c", "tail -f /var/log/nginx/access.log"]
```

Les deux conteneurs :
- partagent le **même réseau**
- peuvent partager un **volume** pour échanger des fichiers

---

# 🧱 6. Volumes et persistance

Les **volumes** permettent de stocker des données **persistantes** dans un Pod.

Exemple :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-with-volume
spec:
  volumes:
    - name: shared-data
      emptyDir: {}
  containers:
    - name: writer
      image: busybox
      command: ["/bin/sh", "-c", "echo 'Hello' > /data/hello.txt && sleep 3600"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
    - name: reader
      image: busybox
      command: ["/bin/sh", "-c", "cat /data/hello.txt && sleep 3600"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
```

➡️ Les deux conteneurs utilisent un répertoire partagé `/data`.

---

# 🧠 7. Labels et selectors

Les **labels** sont des métadonnées attachées aux objets (Pods, Services, Deployments…).

Exemple :
```yaml
metadata:
  labels:
    app: nginx
    env: dev
```

On les utilise pour :
- filtrer : `kubectl get pods -l app=nginx`
- lier des ressources entre elles : un Service ou ReplicaSet utilise un **selector** basé sur ces labels.

---

# 🔄 8. Gestion du redémarrage

Le champ `restartPolicy` contrôle le comportement de redémarrage du Pod :
- `Always` (par défaut)
- `OnFailure`
- `Never`

Exemple :
```yaml
spec:
  restartPolicy: OnFailure
```

> ⚠️ Ce champ n’a **pas d’effet** si le Pod est géré par un **Deployment** ou **ReplicaSet**, car ces derniers gèrent eux-mêmes les redémarrages.

---

# 🔍 9. Debug et observation

Quelques commandes essentielles :

```bash
kubectl get pods -o wide            # plus d’infos sur les nœuds
kubectl logs <pod> --tail=50        # afficher les 50 dernières lignes
kubectl exec -it <pod> -- bash      # accéder au shell
kubectl describe pod <pod>          # voir les events, l’état et les erreurs
kubectl logs <pod> --previous       # afficher les logs du conteneur précédent
```

---

# 🧭 10. Bonnes pratiques

✅ Utilise des Pods **éphémères** (ne pas stocker de données locales).  
✅ N’exécute **qu’un seul conteneur principal** par Pod (les sidecars sont exceptionnels).  
✅ Gère les Pods via **Deployments** ou **ReplicaSets**, pas directement.  
✅ Utilise des **labels cohérents** (app, tier, env…).  
✅ Surveille tes Pods via `kubectl get pods -A` et `kubectl top pod`.

---
