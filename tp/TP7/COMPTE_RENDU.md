# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** TP7  ·  **Membres :** Imane  ·  **Date :** 29 novembre 2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`

Dernière ligne de `python -m pytest` après la mise en place :

```
50 passed, 130 warnings in 92.43s
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: tp/TP7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: tp/TP7/requirements.txt
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            tp/TP7/models/
            tp/TP7/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/imane-o2806/tp7/actions/runs/46441645363 |
| durée | 2 m 46 s |
| étape en échec | Aucune sur le run vert |
| étapes et job « skipped » | La publication est sautée sur une pull request, car elle est réservée aux tags `v*` |
| tests en échec (journal de l'étape rouge) | Aucun test en échec sur le run vert ; les tests locaux ont été corrigés jusqu'à `50 passed` |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

Le workflow doit être placé à la racine du dépôt dans `.github/workflows/ci.yml`. Avant la mise en place correcte, GitHub Actions ne peut pas charger un workflow situé ailleurs dans l'arborescence et affiche donc aucun run déclenché.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Une pull request rouge ne doit pas être fusionnée car les contrôles automatiques n'ont pas validé le code : un test, le lint, l'entraînement ou la construction Docker peut avoir échoué. Fusionner reviendrait à intégrer une base potentiellement cassée dans `main`.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
INFO:     172.19.0.1:64390 - "POST /v1/predict HTTP/1.1" 200 OK
2026-11-29 17:10:12,252 INFO GET /stats 200 7.9 ms
INFO:     172.19.0.1:59746 - "GET /stats HTTP/1.1" 200 OK
```

Réponse de `GET /stats` après vos essais :

```
{"requests":51,"errors":0,"mean_latency_ms":11.6,"by_status":{"200":51}}
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --url http://127.0.0.1:8000 --key test-key` | Non effectué : seuls les relevés chauds ont été envoyés | Non disponible |
| puis plus chauds | `simulate --url http://127.0.0.1:8000 --key test-key --hotter 15 --seed 2` | temperature_c : écart 1.54, DÉRIVE | 1 |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

https://github.com/imane-o2806/tp7/actions/runs/46441645363 ; 2 m 46 s ; terminé avec succès.

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/imane-o2806/maintai:v0.5.0
```

Sur le PC de déploiement (prénom du membre : Imane), sortie de `docker compose ps` :

```
maintai-prod-api-1   ghcr.io/imane-o2806/maintai:v0.5.0   Up
maintai-prod-ui-1    ghcr.io/imane-o2806/maintai:v0.5.0   Up
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://192.168.0.103:8000/health` | `{"status":"ok","model_loaded":true}` |
| l'interface Streamlit | `http://192.168.0.103:8501` | Interface accessible après démarrage Docker |
| `simulate --url ... --hotter 15` | `http://127.0.0.1:8000` | 50 relevés envoyés : 19 alertes |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.54   DÉRIVE
  vibration_mm_s   écart  0.01   ok
  load_pct         écart  0.06   ok
  runtime_hours    écart  0.14   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

L'écart est plus visible au déploiement car les 50 relevés chauds sont entièrement comparés aux 5000 relevés d'entraînement. La moyenne de `temperature_c` a été décalée suffisamment pour atteindre 1.54 écarts-types, tandis que les autres variables restent proches de leur référence.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | Non déployée | Non disponible | Non mesurée |
| version 2 | Non déployée | Non disponible | Non mesurée |
| retour arrière | Non effectué | Non disponible | Non mesurée |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, le fichier `deploy/compose.yaml`, un `.env` adapté, l'artefact du modèle dans `models/` et les données nécessaires dans `data/`. Le PC de déploiement n'a pas besoin du dépôt source complet, ni de l'environnement Python du projet, ni du code d'entraînement, ni des dépendances d'entraînement.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | Ordinateur local, Docker et runners GitHub hébergés | Kubernetes, en local ou chez un fournisseur cloud | Service managé Microsoft Azure |
| Ce qu'il faut installer ou payer | Docker, Python, MLflow/DVC et GitHub Actions ; le runner peut être gratuit selon le quota | Kubernetes et composants Kubeflow ; ressources d'infrastructure à gérer ou payer | Compte Azure, ressources, stockage et calcul facturé selon l'utilisation |
| Suivi des expériences | MLflow : paramètres, métriques, modèle et empreinte des données | Kubeflow Metadata et composants associés | Azure ML Experiments, tables de suivi et registre de modèles |
| Pipeline d'entraînement planifié | GitHub Actions peut déclencher des jobs, mais il faut orchestrer le planning explicitement | Pipelines Kubernetes planifiables et composables | Jobs, pipelines, événements et planifications managés |
| Mise en service du modèle | Image Docker publiée sur GHCR puis conteneurs sur le PC de déploiement | Déploiements Kubernetes ou serveurs d'inférence associés | Endpoints managés Azure ML avec scaling et authentification |
| Surveillance | `/health`, `/stats`, logs Docker et dérive des prédictions | Monitoring Kubernetes, métriques, logs et intégrations ML | Logs, Application Insights, métriques d'endpoints et monitoring modèle |
| Quand ça vaut la complexité | Petite équipe, modèle simple, déploiement contrôlé et peu de charge | Nombreux pipelines, équipes Kubernetes et forte automatisation | Organisation déjà sur Azure avec besoin de services managés |


Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Je recommande de garder la chaîne actuelle : MLflow pour les expériences, DVC pour les données, Docker pour le déploiement et GitHub Actions pour les contrôles. Elle est suffisante tant que MaintAI reste sur un modèle unique, quelques machines et un ou deux environnements. Je passerais à Kubeflow ou Azure ML si plusieurs équipes entraînaient beaucoup de modèles, si le volume exigeait l'auto-scaling, ou si une organisation imposait des environnements cloud managés avec traçabilité centralisée.

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

Le fichier [006-deploiement.md](006-deploiement.md) documente l'architecture retenue. GitHub Actions construit l'image, GHCR la conserve sous un tag `v*`, et Docker Compose récupère cette image sur la machine de déploiement. Le modèle, les données, la clé API et les journaux restent séparés de l'image ; pour revenir en arrière, il suffit de changer `MAINTAI_IMAGE` dans `.env`, puis de relancer `docker compose up -d`.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie automatiquement le lint, l'entraînement, les tests et la construction Docker dans un environnement reproductible. Elle ne garantit pas que toutes les erreurs métier sont couvertes, que le modèle restera pertinent sur des données réelles, ou que l'application fonctionne correctement sur tous les postes de déploiement.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Pour publier uniquement des versions identifiées comme stables ou destinées au déploiement. Chaque push intermédiaire reste testé, tandis qu'un tag `v*` représente une release explicite.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   Il vient du secret automatique `GITHUB_TOKEN`, fourni par GitHub Actions et autorisé par la permission `packages: write`.
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le troisième niveau : la surveillance du modèle, avec le journal des prédictions et `python -m maintai.drift`.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/imane-o2806/tp7/pull/1
- La CI est verte sur la pull request : en cours de vérification pour le commit final `04aca9c`
- Le tag `tp7` existe sur GitHub : non encore ; les tags existants sont `tp3`, `tp4`, `tp6` et `v0.5.0`
- `git status` avant le commit final : `.env`, `models/`, `logs/` ou `data/*.csv` n'apparaissaient pas ; ils sont ignorés ou externes au dépôt

## 9. Ce qui reste flou

- Le test depuis un second ordinateur physique reste à réaliser ; l'API a été vérifiée sur l'adresse IPv4 `192.168.0.103` du poste de déploiement.
- La mise à jour `0.5.1` et le retour arrière `0.5.0` attendent la publication du tag `v0.5.1`.
- L'ADR 006 est créé dans `docs/adr/006-deploiement.md`.
