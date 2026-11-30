# ADR 006 : deploiement de MaintAI avec Docker et GitHub Actions

- Statut : accepte
- Date : 2026-11-29

## Contexte

MaintAI doit etre deploye sur une machine qui n'installe pas Python ni les outils d'entraînement. La CI doit produire une image reproductible et une release identifiable, tandis que le modèle, les données et la clé API doivent rester séparés de l'image.

## Décision

GitHub Actions construit l'image Docker pour chaque validation. L'image est publiée dans GHCR uniquement lors d'un tag `v*`. Le PC de déploiement utilise `deploy/compose.yaml`, un fichier `.env` contenant `MAINTAI_IMAGE` et `MAINTAI_API_KEY`, les artefacts `models/` et `data/` issus de la CI, ainsi qu'un dossier `logs/` persistant.

Le compose lance les services `api` et `ui` depuis la même image. L'API charge le modèle depuis `/app/models/model.joblib`; les données de référence sont montées en lecture seule depuis `/app/data`.

## Retour arrière

Pour revenir à une version précédente, il faut modifier uniquement `MAINTAI_IMAGE` dans `.env`, par exemple remplacer `:v0.5.1` par `:v0.5.0`, puis lancer `docker compose up -d`. Docker Compose recrée les conteneurs sans réinstaller Python ni modifier le code source du PC.

## Conséquences

Cette solution sépare les responsabilités: la CI valide et construit; GHCR conserve les images; Docker Compose orchestre le déploiement; MLflow/DVC restent utiles pour la traçabilité des modèles et des données.

L'artefact du modèle doit correspondre à l'image déployée et être transféré séparément. Le fichier `.env`, les clés, les modèles, les journaux et les données ne doivent pas être versionnés avec Git.
