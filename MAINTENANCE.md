# Maintenance du fork Innov8Lab

Ce fork (`PPBarzin/deer-flow`) suit `bytedance/deer-flow` upstream.
La branche de travail est `innov8lab-main`. Ne jamais commiter directement sur `upstream-tracking` ni sur `main`.

## Structure des branches

| Branche | Rôle |
|---------|------|
| `innov8lab-main` | Branche de travail — contient tous les commits de durcissement Innov8Lab. Branche par défaut du fork. |
| `upstream-tracking` | Miroir exact de `upstream/main`. Jamais de commits locaux. Mis à jour via `fetch + merge --ff-only` uniquement. |
| `main` | Copie initiale du fork GitHub. Non utilisée. |

## Workflow de merge upstream

```bash
# 1. Mettre à jour upstream-tracking
git fetch upstream
git checkout upstream-tracking
git merge --ff-only upstream/main   # Doit toujours passer en fast-forward
git push origin upstream-tracking

# 2. Comparer avec innov8lab-main sur les surfaces critiques (voir ci-dessous)
git diff innov8lab-main..upstream-tracking -- \
  docker/docker-compose.yaml \
  docker/docker-compose-dev.yaml \
  config.example.yaml \
  backend/packages/harness/deerflow/community/

# 3. Si les diffs sont acceptables, merger dans innov8lab-main
git checkout innov8lab-main
git merge upstream-tracking --no-ff -m "chore: merge upstream <date>"

# 4. Résoudre les conflits éventuels sur les fichiers durcis
#    (docker-compose: vérifier que nos suppressions sont préservées)

# 5. Créer un nouveau tag de pin
git tag innov8lab-YYYY-MM-DD
git push origin innov8lab-main innov8lab-YYYY-MM-DD
```

## Surfaces critiques à inspecter à chaque merge

### `docker/docker-compose*.yaml`
Vérifier qu'upstream n'a pas réintroduit :
- `/var/run/docker.sock` dans gateway ou langgraph
- `~/.claude` ou `~/.codex` en bind mount
- Le service `provisioner` (K8s, non utilisé sur Innov8Lab)
- Un nouveau réseau qui écraserait `deerflow_net`

### `config.example.yaml`
Vérifier qu'upstream n'a pas ajouté :
- Un provider cloud activé par défaut (cloud memory, crawl externe, etc.)
- Une nouvelle clé API ByteDance obligatoire
- Un endpoint de télémétrie

### `backend/packages/harness/deerflow/community/`
Vérifier qu'upstream n'a pas ajouté :
- Un nouveau module qui appelle un service externe ByteDance
- Une dépendance à `infoquest` (module supprimé dans ce fork)
- Un module de reporting / telemetry

## Convention de tag

Format : `innov8lab-YYYY-MM-DD`

Chaque tag représente l'état stable validé sur Innov8Lab. Le tag actif est
documenté dans `reports/01-deerflow-setup.md`.

## État initial

- Tag de départ : `innov8lab-2026-04-20` (HEAD de `upstream/main` au 20 avril 2026)
- Commit de sécurité inclus : `2176b2b` (path traversal CVE, 16 avril 2026)
- Commits Innov8Lab au-dessus :
  1. `security: remove docker socket and home dir mounts, rename network to deerflow_net`
  2. `security: remove InfoQuest module (replaced by local SearXNG)`
  3. `docs: add MAINTENANCE.md for upstream merge workflow`
