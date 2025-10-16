# Objectifs pédagogiques
- Comprendre le rôle de Helm dans la gestion d’applications Kubernetes
- Créer, personnaliser et maintenir des charts Helm complexes
- Maîtriser le templating avancé, les hooks, les tests et les dépendances
- Savoir intégrer Helm dans une pipeline CI/CD GitLab
- Gérer le versionnement, le packaging, et le partage de charts

# 1️⃣ Introduction à Helm
Helm est un gestionnaire de paquets pour Kubernetes.
- Déploiement rapide et reproductible
- Paramétrage dynamique via templates
- Gestion des mises à jour et rollbacks

## Architecture Helm v3
- Helm Client
- Kubernetes API Server
- Chart Repository

# 2️⃣ Structure d’un Chart Helm
```
monchart/
 ├─ Chart.yaml
 ├─ values.yaml
 ├─ templates/
 ├─ charts/
 ├─ .helmignore
 └─ README.md
```
## Exemple Chart.yaml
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

# 3️⃣ Commandes essentielles
| Commande | Description |
|-----------|-------------|
| helm create mychart | Crée un nouveau chart |
| helm lint | Vérifie la validité du chart |
| helm install myapp ./mychart | Installe une application |
| helm upgrade myapp ./mychart | Met à jour une release |
| helm rollback myapp 1 | Revient à la révision 1 |
| helm list | Liste les releases |
| helm uninstall myapp | Supprime une release |
| helm dependency update | Met à jour les dépendances |
| helm package . | Crée un `.tgz` du chart |

# 4️⃣ Le templating avancé
- Utilisation des Go Templates
- Fonctions utiles : `default`, `include`, `toYaml`, `quote`
- `_helpers.tpl` pour fonctions réutilisables

# 5️⃣ Hooks Helm
- `pre-install`, `post-install`, `pre-upgrade`, etc.
- Exemple de hook pour initialiser une base de données

# 6️⃣ Dépendances
- Définies dans Chart.yaml
- Installées via `helm dependency update`

# 7️⃣ Tests Helm
- Fichier `templates/tests/`
- Exemple : Pod test de connexion HTTP
- Commande : `helm test myapp`

# 8️⃣ Multi-environnements
- Fichiers `values-dev.yaml`, `values-prod.yaml`
- Déploiement : `helm install -f values-dev.yaml`
- Séparer les secrets, utiliser sous-charts

# 9️⃣ Packaging et partage
- `helm package mychart/`
- Dépôt : GitHub Pages, GitLab Pages, Nexus, ChartMuseum
- Ajouter un repo : `helm repo add myrepo URL`

# 🔟 Intégration CI/CD GitLab
- Exemple `.gitlab-ci.yml` avec build et deploy
- Utilisation de Helm dans la pipeline

# 11️⃣ Bonnes pratiques
- Versionner les charts
- Centraliser valeurs communes
- Nommer les releases par environnement
- Linter avant déploiement
- Dépôt privé pour charts internes
- Tester templates localement avec `helm template`

# 12️⃣ Ressources utiles
- [Documentation officielle Helm](https://helm.sh/docs/)
- [ArtifactHub.io](https://artifacthub.io)
- Livre : *Managing Kubernetes Applications with Helm*
- [ChartMuseum](https://chartmuseum.com)
- [Helm Best Practices](https://helm.sh/docs/chart_best_practices/)
