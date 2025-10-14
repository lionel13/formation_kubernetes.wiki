# 🔹 Informations générales
| Action | Commande |
|--------|-----------|
| Voir la version de `kubectl` | `kubectl version --client` |
| Voir la configuration active | `kubectl config view` |
| Lister les contexts | `kubectl config get-contexts` |
| Changer de contexte | `kubectl config use-context <nom>` |
| Voir les namespaces disponibles | `kubectl get namespaces` |
| Changer le namespace par défaut | `kubectl config set-context --current --namespace=<nom>` |

---

# 🔹 Pods
| Action | Commande |
|--------|-----------|
| Lister les pods | `kubectl get pods` |
| Détails sur un pod | `kubectl describe pod <nom>` |
| Voir les logs d’un pod | `kubectl logs <nom>` |
| Suivre les logs en temps réel | `kubectl logs -f <nom>` |
| Exécuter une commande dans un pod | `kubectl exec -it <nom> -- /bin/bash` |
| Supprimer un pod | `kubectl delete pod <nom>` |

---

# 🔹 Deployments
| Action | Commande |
|--------|-----------|
| Créer un deployment | `kubectl create deployment <nom> --image=<image>` |
| Lister les deployments | `kubectl get deployments` |
| Détails d’un deployment | `kubectl describe deployment <nom>` |
| Mettre à jour l’image | `kubectl set image deployment/<nom> <container>=<nouvelle_image>` |
| Vérifier les replicas | `kubectl get rs` |
| Supprimer un deployment | `kubectl delete deployment <nom>` |

---

# 🔹 Services
| Action | Commande |
|--------|-----------|
| Lister les services | `kubectl get svc` |
| Créer un service ClusterIP | `kubectl expose pod <nom> --port=80 --type=ClusterIP` |
| Créer un service NodePort | `kubectl expose deployment <nom> --type=NodePort --port=80` |
| Obtenir l’URL Minikube | `minikube service <nom> --url` |
| Supprimer un service | `kubectl delete svc <nom>` |

---

# 🔹 ConfigMaps & Secrets
| Action | Commande |
|--------|-----------|
| Créer un ConfigMap (simple) | `kubectl create configmap <nom> --from-literal=clé=valeur` |
| Créer un Secret (simple) | `kubectl create secret generic <nom> --from-literal=clé=valeur` |
| Lister ConfigMaps et Secrets | `kubectl get configmap,secret` |
| Décrire un ConfigMap/Secret | `kubectl describe configmap <nom>` |
| Supprimer un ConfigMap/Secret | `kubectl delete configmap <nom>` |

---

# 🔹 Namespace & contexte
| Action | Commande |
|--------|-----------|
| Créer un namespace | `kubectl create namespace <nom>` |
| Utiliser un namespace | `kubectl config set-context --current --namespace=<nom>` |
| Supprimer un namespace | `kubectl delete namespace <nom>` |

---

# 🔹 Ressources diverses
| Action | Commande |
|--------|-----------|
| Lister toutes les ressources d’un namespace | `kubectl get all -n <nom>` |
| Appliquer un fichier YAML | `kubectl apply -f <fichier>.yaml` |
| Supprimer via YAML | `kubectl delete -f <fichier>.yaml` |
| Voir l’état des composants | `kubectl get componentstatuses` |
| Obtenir les événements récents | `kubectl get events --sort-by=.metadata.creationTimestamp` |
