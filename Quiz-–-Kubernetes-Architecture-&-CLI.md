Teste tes connaissances sur les concepts vus et la manipulation avec `kubectl`.

---

# 1. Control Plane

**Q1:** Quel composant du Control Plane reçoit et valide toutes les requêtes API ?  
- a) kubelet  
- b) kube-apiserver  
- c) kube-controller-manager  
- d) etcd  

**Q2:** Quel composant du Control Plane décide sur quel nœud un pod doit être exécuté ?  
- a) kube-scheduler  
- b) kube-proxy  
- c) kube-apiserver  
- d) CoreDNS  

**Q3:** Que stocke `etcd` dans Kubernetes ?  
- a) Les images Docker des conteneurs  
- b) L’état complet du cluster  
- c) Les logs des pods  
- d) Les services DNS  

---

# 2. Nodes et Pods

**Q4:** Quelle commande permet de lister tous les pods d’un namespace spécifique ?  
- a) `kubectl get pods`  
- b) `kubectl get pods -n <namespace>`  
- c) `kubectl describe pods`  
- d) `kubectl get nodes`  

**Q5:** Quelle commande permet de supprimer un pod nommé `test-nginx` ?  
- a) `kubectl delete pod test-nginx`  
- b) `kubectl remove pod test-nginx`  
- c) `kubectl stop pod test-nginx`  
- d) `kubectl destroy pod test-nginx`  

---

# 3. Services et réseau

**Q6:** Quel type de service expose un pod uniquement à l’intérieur du cluster ?  
- a) NodePort  
- b) ClusterIP  
- c) LoadBalancer  
- d) ExternalName  

**Q7:** Quelle commande permet d’obtenir l’URL d’un service exposé via Minikube ?  
- a) `minikube url <service>`  
- b) `kubectl service <service> --url`  
- c) `minikube service <service> --url`  
- d) `kubectl get service <service>`  

---

# 4. ConfigMaps et Secrets

**Q8:** Quelle commande permet de créer un ConfigMap avec une clé `mode` et la valeur `test` ?  
- a) `kubectl create configmap demo --from-literal=mode=test`  
- b) `kubectl create secret demo --from-literal=mode=test`  
- c) `kubectl configmap create demo mode=test`  
- d) `kubectl config create demo --mode test`  

**Q9:** Quelle commande permet de supprimer un Secret nommé `demo-secret` ?  
- a) `kubectl remove secret demo-secret`  
- b) `kubectl delete secret demo-secret`  
- c) `kubectl destroy secret demo-secret`  
- d) `kubectl purge secret demo-secret`  

---

# 5. Namespace & contexte

**Q10:** Quelle commande change le namespace par défaut pour les commandes `kubectl` ?  
- a) `kubectl set namespace <nom>`  
- b) `kubectl config set-context --current --namespace=<nom>`  
- c) `kubectl use namespace <nom>`  
- d) `kubectl change namespace <nom>`  

---

# ✅ Réponses

1. b  
2. a  
3. b  
4. b  
5. a  
6. b  
7. c  
8. a  
9. b  
10. b
