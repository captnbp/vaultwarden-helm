# AGENTS.md — vaultwarden-helm

Chart Helm pour déployer [Vaultwarden](https://github.com/dani-garcia/vaultwarden) (serveur Bitwarden compatible écrit en Rust) sur Kubernetes, avec PostgreSQL via CloudNativePG.

## Projet

- **Image** : `docker.io/vaultwarden/server` (tag actuel : `1.37.5-alpine`)
- **Port applicatif** : `8080` (Rocket / Actix)
- **Admin panel** : `/admin` (protégé par `adminToken`)
- **Version du chart** : `1.2.8` (voir `Chart.yaml`)
- **Mainteneur** : Benoît Pourre (@captnbp)

## Structure du dépôt

```
vaultwarden-helm/
├── Chart.yaml                  # Métadonnées du chart, dépendance common (Bitnami)
├── Chart.lock                  # Lock de la dépendance common
├── values.yaml                 # Valeurs par défaut (34K, documenté avec @param Bitnami)
├── README.md                   # Documentation utilisateur (générée partiellement via readme-generator)
├── CONTRIBUTING.md             # Guide de contribution
├── renovate.json               # Config Renovate (mise à jour auto de l'image)
├── .gitlab-ci.yml              # CI GitLab (template externe doca/gitlab-ci-lib, pipeline helm.yaml)
├── .forgejo/
│   └── workflows/
│       ├── helm-test.yaml      # Lint + test sur les PR (réutilisable doca/workflows)
│       └── helm-publish.yaml   # Lint → build → publish OCI (Docker Hub) → sign (cosign/Vault) sur main
├── templates/
│   ├── _helpers.tpl            # Helpers Helm (noms, images, CNPG)
│   ├── statefulset.yaml        # Déploiement principal Vaultwarden (StatefulSet + PVC)
│   ├── service.yaml            # Service ClusterIP
│   ├── ingress.yaml            # Ingress (standard Kubernetes)
│   ├── ingressroute.yaml       # IngressRoute (Traefik CRD, mutually exclusive with ingress)
│   ├── middleware.yaml         # Traefik Middleware (security-headers, optionnel)
│   ├── configmap.yaml          # ConfigMap (variables d'environnement Vaultwarden)
│   ├── secrets.yaml            # Secrets (admin token, DB credentials, etc.)
│   ├── externaldb-secret.yaml  # Secret pour base de données externe (optionnel)
│   ├── cnpg-cluster.yaml       # Cluster PostgreSQL CloudNativePG
│   ├── cnpg-secret.yaml        # Credentials CNPG
│   ├── cnpg-certificate.yaml   # Certificat TLS pour CNPG
│   ├── cnpg-networkpolicy.yaml # NetworkPolicy pour CNPG
│   ├── certificate.yaml        # Certificat TLS applicatif (cert-manager)
│   ├── ca-issuer.yaml          # Issuer CA interne (optionnel)
│   ├── networkpolicy.yaml      # NetworkPolicy applicative
│   ├── serverstransport.yaml   # ServersTransport (Traefik, optionnel)
│   ├── serviceaccount.yaml     # ServiceAccount
│   └── NOTES.txt               # Notes post-install
├── charts/                     # Dépendance common (Bitnami) — ne pas éditer
└── plan-netpols.md             # Plan de conception des NetworkPolicies
```

## Upgrade de Vaultwarden (demande manuelle)

Quand on demande explicitement d'upgrader Vaultwarden, suivre ce processus :

### 1. Récupérer la dernière release stable

Aller chercher la dernière release stable sur <https://github.com/dani-garcia/vaultwarden/releases/> (ignorer les pre-releases). Noter le numéro de version (ex. `1.38.0`).

### 2. Lire les release notes

Lire attentivement les release notes de la version cible sur GitHub. Identifier :

- **Breaking changes** : changements incompatibles (variables d'environnement renommées/supprimées, comportements par défaut modifiés, prérequis système changés, etc.)
- **Nouvelles options** : nouvelles variables d'environnement ou fonctionnalités ajoutées
- **Corrections** : bugs corrigés (informatif)

### 3. Analyser l'impact sur le chart

#### S'il y a des breaking changes

- Proposer une implémentation dans le chart pour gérer le changement (ex. migration de clé de valeur, nouveau comportement par défaut, ajout d'une valeur de compatibilité).
- Documenter le breaking change dans le commit et éventuellement dans le README.
- **Bump de version mineure du chart** (`x.Y+1.0`).

#### S'il y a de nouvelles options

- Les ajouter dans `values.yaml` avec les annotations Bitnami (`## @param`, `## @section`) appropriées.
- Les rendre configurables via le ConfigMap ou les variables d'environnement du StatefuSet (`templates/configmap.yaml`, `templates/statefulset.yaml`).
- Mettre à jour `README.md` (tableau des paramètres généré via readme-generator).
- **Bump de version mineure du chart** (`x.Y+1.0`).

#### S'il n'y a ni breaking change ni nouvelle option

- Simple bump de l'image : mettre à jour `image.tag` dans `values.yaml`, `appVersion` et l'annotation `artifacthub.io/images` dans `Chart.yaml`.
- **Bump de version patch du chart** (`x.y.Z+1`).

### 4. Appliquer les changements

1. Mettre à jour `image.tag` dans `values.yaml` avec le nouveau tag (ex. `1.38.0-alpine`).
2. Mettre à jour `appVersion` dans `Chart.yaml`.
3. Mettre à jour l'annotation `artifacthub.io/images` dans `Chart.yaml`.
4. **Mettre à jour l'image PostgreSQL CNPG** : consulter le catalogue officiel <https://github.com/cloudnative-pg/artifacts/blob/main/image-catalogs/catalog-system-trixie.yaml> pour trouver la dernière version mineure disponible (ex. `18.7`). Mettre à jour `auxiliaryImage.tag` dans `values.yaml` (format `<version>-system-trixie`, sans la date) et l'annotation `artifacthub.io/images` pour `postgresql` dans `Chart.yaml`.
5. Si nouvelles options : les ajouter dans `values.yaml` + templates concernés.
6. Si breaking changes : implémenter la gestion dans les templates.
7. Incrémenter `version` dans `Chart.yaml` (patch ou mineure selon le cas).
8. Régénérer le README si `values.yaml` a changé.
9. Valider avec `helm dependency update && helm lint . && helm template . --debug`.

## Release d'une nouvelle version du chart

### 1. Déterminer le type de bump de version

- **Patch** (`x.y.Z+1`) : upgrade d'image seule (ex. `image.tag` dans `values.yaml` + `appVersion` dans `Chart.yaml`). C'est le cas le plus fréquent (géré automatiquement par Renovate avec les commits `chore: Upgrade Vaultwarden to X.Y.Z`).
- **Mineur** (`x.Y+1.0`) : breaking change dans le chart (changement de structure des values, suppression/renommage de clés, changement de comportement par défaut incompatible).
- **Majeur** (`X+1.0.0`) : changement incompatible majeur (ex. migration de CNPG, changement de moteur de base de données).

### 2. Incrémenter la version du chart

Mettre à jour le champ `version` dans `Chart.yaml` selon le bump décidé.
Si l'`appVersion` change (upgrade d'image Vaultwarden), la mettre à jour aussi.

### 3. Valider le chart

```bash
helm dependency update
helm lint .
helm template . --debug
```

Les trois commandes doivent passer sans erreur avant de continuer.

### 4. Mettre à jour la documentation README

Si des valeurs ont été ajoutées/modifiées dans `values.yaml`, régénérer le tableau de documentation :

```bash
docker run --rm -v $(pwd):/mnt -w /mnt \
  ghcr.io/bitnami-labs/readme-generator-for-helm/readme-generator \
  -v values.yaml -r README.md
```

### 5. Commit et push

```bash
git add Chart.yaml values.yaml README.md
git commit -m "chore: release <version>"
git push origin main
```

### 6. Tag sur main

```bash
VERSION=$(grep '^version:' Chart.yaml | awk '{print $2}')
git tag "v$VERSION" main
git push origin "v$VERSION"
```

## Conventions

- Branche principale : `main`.
- La version du chart suit le Semantic Versioning (https://semver.org/).
- Ne jamais releaser sans que `helm lint` et `helm template` passent.
- Le tag de release est toujours `v<chart-version>` (ex. `v1.2.8`).

### Style Helm / Bitnami

- Utiliser les helpers du chart `common` (`common.names.fullname`, `common.labels.standard`, `common.images.image`, etc.) — ne pas réinventer les helpers de nommage.
- Les labels et annotations suivent le pattern Bitnami via `common.labels.*`.
- Ne jamais éditer les fichiers sous `charts/` (dépendance externe).

### Documentation des valeurs

- `values.yaml` utilise les commentaires structurés Bitnami : `## @param`, `## @section`, `## @skip`, `## ref:` pour générer la doc README.
- Toute nouvelle valeur doit être documentée avec ces annotations.

### Gestion des versions de l'image

- Le tag image dans `values.yaml` (`image.tag`) et l'`appVersion` dans `Chart.yaml` doivent rester synchronisés avec la version Vaultwarden cible.
- Les montées de version de l'image sont gérées automatiquement par **Renovate** (`renovate.json`). Les commits automatiques suivent le pattern `chore(deps): update docker.io/vaultwarden/server docker tag to vX.Y.Z` ou `chore: Upgrade Vaultwarden to X.Y.Z` après merge.
- L'annotation `artifacthub.io/images` dans `Chart.yaml` doit aussi refléter le tag actuel.

### Secrets et sécurité

- Ne jamais commiter de secrets en clair. Tous les secrets sont auto-générés ou référencés via `existingSecret`.
- Le `adminToken` (panel `/admin`) est stocké dans un Secret Kubernetes, généré automatiquement si non fourni.

## Commandes utiles

```bash
# Valider les templates
helm template vaultwarden . --debug

# Lint du chart
helm lint .

# Dry-run d'installation
helm install vaultwarden . --dry-run --debug \
  --set ingress.hosts[0].host=vaultwarden.example.com \
  --set cnpg.enabled=true

# Mettre à jour les dépendances
helm dependency update

# Packager le chart
helm package .

# Vérifier les ressources déployées
kubectl get all,certificates,secrets,cluster -l app.kubernetes.io/name=vaultwarden

# Accès local
kubectl port-forward svc/vaultwarden 8080:8080
curl http://localhost:8080/alive
```

## Points d'attention

- **Port 8080** : c'est le port Rocket/Actix de Vaultwarden, pas 3000 ni 8000.
- **Health endpoint** : `/alive` (pas `/healthz` ou `/`).
- **Admin panel** : `/admin`, protégé par `adminToken` (défini dans `values.yaml` ou auto-généré dans le Secret).
- **Base de données** : PostgreSQL via CloudNativePG (CNPG). Le chart déploie un `Cluster` CNPG. Pour utiliser une base externe, définir `database.type: external` et fournir `database.external.*`.
- **Web Vault** : activé par défaut (`webVaultEnabled: "true"`), servi par le serveur Vaultwarden lui-même.
- **Variables d'environnement** : passées via ConfigMap (`configmap.yaml`), les secrets via `secrets.yaml`. Vaultwarden utilise des variables d'environnement en majuscules (ex. `ADMIN_TOKEN`, `DATABASE_URL`, `SMTP_HOST`).
- **TLS interne (CA)** : optionnel via `tls.internalCA.*` pour chiffrer les communications avec CNPG.
- **NetworkPolicies** : activables via `networkPolicy.enabled`, couvrent ingress (Ingress controller, Prometheus) et egress (DNS, SMTP, PostgreSQL, S3, services externes).

## CI/CD

- **GitLab CI** : `.gitlab-ci.yml` inclut le template externe `doca/gitlab-ci-lib` (pipeline `helm.yaml`) pour le lint et le packaging.
- **Forgejo Actions** :
  - `helm-test.yaml` (sur PR vers `main`) : lint + test via workflow réutilisable `doca/workflows`.
  - `helm-publish.yaml` (sur push vers `main`) : lint → `helm package` → push OCI sur Docker Hub (`oci://registry-1.docker.io/captnbp`) via OIDC → Vault pour les credentials → signature cosign avec clé Vault (`hashivault://cosign`).
- **Renovate** : `renovate.json` pour les mises à jour automatiques de l'image Vaultwarden.
