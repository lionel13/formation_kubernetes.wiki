# Objectifs pédagogiques
- Comprendre le rôle de Helm dans la gestion d’applications Kubernetes
- Créer, personnaliser et maintenir des charts Helm complexes
- Maîtriser le templating avancé, les hooks, les tests et les dépendances
- Savoir intégrer Helm dans une pipeline CI/CD GitLab
- Gérer le versionnement, le packaging, et le partage de charts

---

# 1️⃣ Introduction à Helm
- Helm est un gestionnaire de paquets pour Kubernetes, comparable à `apt` ou `yum` mais pour des applications Kubernetes.
- Permet le déploiement reproductible et paramétrable d’applications complexes.
- **Architecture Helm v3** :
  - Helm Client : interface CLI pour gérer les releases
  - Kubernetes API Server : reçoit les manifests rendus
  - Chart Repository : héberge les packages Helm

---

# 2️⃣ Les Charts Helm
- **Structure d’un chart** :
```
monchart/
 ├─ Chart.yaml          # Métadonnées (nom, version, description)
 ├─ values.yaml         # Valeurs par défaut
 ├─ templates/          # Templates YAML Kubernetes
 ├─ charts/             # Dépendances (autres charts inclus)
 ├─ .helmignore         # Fichiers ignorés lors du packaging
 └─ README.md           # Documentation
```
- Exemple `Chart.yaml` :
```yaml
apiVersion: v2
name: myapp
description: Application web de démonstration
version: 1.0.0
appVersion: "1.0.0"
dependencies:
  - name: redis
    version: "17.3.2"
    repository: "https://charts.bitnami.com/bitnami"
```
- Dépendances et sous-charts : gestion de librairies réutilisables.

---

# 3️⃣ Installation et commandes de base
- Installation Helm (Linux/macOS/Windows)
- Commandes essentielles :
```bash
helm create mychart      # Crée un nouveau chart
helm lint ./mychart      # Vérifie la validité
helm install myapp ./mychart    # Installe une application
helm upgrade myapp ./mychart    # Met à jour une release
helm rollback myapp 1           # Revient à la révision 1
helm list                       # Liste les releases
helm uninstall myapp            # Supprime une release
helm dependency update           # Met à jour les dépendances
helm package .                   # Crée un .tgz du chart
```
- Gestion des dépôts : `helm repo add`, `helm repo update`

---

# 4️⃣ Templating avancé
- Helm utilise **Go Templates** pour générer les YAML Kubernetes.
- Fonctions utiles :
  - `{{ default "val" .Values.key }}`
  - `{{ include "nom_template" . }}`
  - `{{ toYaml . | indent 4 }}`
  - `{{ quote }}`
- `_helpers.tpl` : fonctions réutilisables
- Conditionnels et boucles (`if`, `range`)

Exemple `_helpers.tpl` :
```yaml
{{- define "mychart.fullname" -}}
{{ printf "%s-%s" .Release.Name .Chart.Name }}
{{- end -}}
```

---

# 5️⃣ Hooks Helm
- Hooks : actions à moments précis du cycle de vie (`pre-install`, `post-install`, `pre-upgrade`, etc.)
- Exemple : job pré-installation pour initialiser une DB
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: "{{ .Release.Name }}-db-init"
  annotations:
    "helm.sh/hook": pre-install
spec:
  template:
    spec:
      containers:
      - name: db-init
        image: alpine
        command: ["sh", "-c", "echo Initialisation de la base..."]
      restartPolicy: OnFailure
```

---

# 6️⃣ Gestion des valeurs
- `values.yaml` : valeurs par défaut
- Fichiers multi-environnements : `values-dev.yaml`, `values-prod.yaml`
- Commande : `--set key=value`
- Séparer les secrets et utiliser sous-charts pour la complexité

---

# 7️⃣ Packaging et partage
- `helm package mychart/` : crée un package `.tgz`
- Publication sur dépôt : GitHub Pages, GitLab Pages, ChartMuseum, Nexus
- Ajout d’un dépôt : `helm repo add myrepo URL`

---

# 8️⃣ Tests Helm
- Créer tests dans `templates/tests/`
- Exemple Pod test HTTP :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ .Release.Name }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
  - name: curl
    image: curlimages/curl
    command: ["curl", "-f", "http://myapp:80"]
  restartPolicy: Never
```
- Commande : `helm test myapp`

---

# 9️⃣ Helm dans CI/CD
- Exemple GitLab CI/CD :
```yaml
stages:
  - build
  - deploy

before_script:
  - curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

build_chart:
  stage: build
  script:
    - helm lint ./mychart
    - helm package ./mychart

deploy_chart:
  stage: deploy
  script:
    - helm upgrade --install myapp ./mychart -f values-prod.yaml
  environment: production
```
- Multi-environnements, rollback automatique, gestion des secrets

---

# 🔟 Bonnes pratiques
- Versionner les charts (`Chart.yaml`)
- Centraliser valeurs communes (`values-common.yaml`)
- Nommer releases par environnement (`myapp-dev`, `myapp-prod`)
- Linter avant déploiement : `helm lint`
- Tester templates localement : `helm template ./mychart`
- Dépôt privé pour charts internes

---

# 11️⃣ Ressources utiles
- [Documentation officielle Helm](https://helm.sh/docs/)
- [ArtifactHub.io](https://artifacthub.io)
- Livre : *Managing Kubernetes Applications with Helm*
- [ChartMuseum](https://chartmuseum.com)
- [Helm Best Practices](https://helm.sh/docs/chart_best_practices/)
