# Vanech Vigie

Vanech Vigie surveille des sites web accessibles publiquement afin de détecter certains changements techniques, d'en mesurer le risque et de présenter des constats compréhensibles. Le projet fournit une API et une démonstration d'incidents fictifs.

> Le service est en développement. Un score ou un constat automatisé est indicatif, ne constitue pas un audit exhaustif et ne prouve jamais une intrusion.

## Sommaire

- [Présentation](#présentation)
- [Fonctionnement](#fonctionnement)
- [Architecture technique](#architecture-technique)
- [Installation locale](#installation-locale)
- [Configuration](#configuration)
- [Déploiement](#déploiement)
- [API et démonstration](#api-et-démonstration)
- [Roadmap](#roadmap)
- [Historique des versions](#historique-des-versions)
- [Sécurité](#sécurité)

## Présentation

Les changements de DNS, de certificats TLS, d'en-têtes HTTP ou de scripts tiers peuvent signaler une évolution importante ou un risque à examiner. Vanech Vigie collecte ces éléments, les compare avec un instantané précédent et les résume dans un rapport.

La première version du Copilote répond à une question à la fois sur un rapport existant. Les données transmises au modèle viennent exclusivement du rapport enregistré dans Redis ou d'un incident de démonstration; le contenu fourni par le navigateur n'est pas utilisé comme rapport d'analyse.

## Fonctionnement

1. Le client obtient une session après validation de Turnstile. Un cookie de session `HttpOnly`, `Secure`, `SameSite=Strict` et un jeton CSRF protègent les appels d'analyse.
2. L'API applique des quotas Redis et valide les URL avant toute connexion afin de limiter les requêtes vers des adresses privées ou réservées.
3. Les collecteurs relèvent le statut HTTP, quelques en-têtes de sécurité, les scripts tiers, des enregistrements DNS et des informations TLS.
4. Un rapport est mis en cache dans Redis pendant 15 minutes. Un instantané exploitable est conservé 7 jours pour la comparaison suivante.
5. Le moteur de détection produit des constats et des changements; un score de 100 est diminué selon la gravité des éléments détectés.
6. Le Copilote peut expliquer un rapport ou répondre à une question ponctuelle. Les réponses sont validées contre un schéma JSON et mises en cache 15 minutes. L'IA peut échouer; le rapport et ses constats restent accessibles.

## Architecture technique

- **API** : Python 3.12, FastAPI, Pydantic Settings, Redis et clients HTTP/DNS asynchrones. Le code est dans [`backend/app`](https://github.com/Emma1411/vanech-vigie/tree/main/backend/app).
- **Redis** : Upstash, connexion TLS (`rediss://`), utilisé pour sessions, quotas, rapports et cache IA.
- **Worker Cloudflare** : point d'entrée public, limite de débit, transmet l'adresse client et un secret partagé au service d'origine. Le Worker est configuré dans [`infra/worker`](https://github.com/Emma1411/vanech-vigie/tree/main/infra/worker).
- **Google Cloud Run** : exécute l'image de l'API en `us-central1`. L'accès direct est refusé sans le secret partagé du Worker.
- **Secret Manager** : conserve les URL et clés secrètes; le compte de service d'exécution n'accède qu'aux secrets nécessaires.
- **Artifact Registry** : stocke les images Docker.
- **GitHub Actions** : CI, Ruff, tests/couverture, CodeQL et Trivy; un workflow séparé publie puis déploie une image identifiée par digest.
- **Identité GitHub → Google** : Workload Identity Federation (OIDC), sans clé de compte de service longue durée.
- **DeepSeek** : génération de réponses JSON, sans outils ni mémoire conversationnelle dans cette version.

## Installation locale

Prérequis : Git, Python 3.12+, Docker avec Compose. Depuis la racine du dépôt :

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
ruff check --fix .
ruff format .
pytest --cov=app --cov-report=term --cov-fail-under=90
cd ..
docker compose up --build
```

L'API locale est disponible sur `http://localhost:8000/api/health`; la documentation OpenAPI (`/docs`) n'est activée qu'en développement.

Pour lancer le serveur Python sans Docker, depuis `backend` et avec les variables de développement définies :

```powershell
uvicorn app.main:create_app --factory --reload
```

## Configuration

Les paramètres sont lus avec le préfixe `VV_`. Les valeurs ci-dessous sont des noms et des exemples de formats uniquement; ne stockez aucune vraie clé dans Git, une issue ou cette page.

| Variable | Rôle | Exemple non secret / règle |
| --- | --- | --- |
| `VV_ENVIRONMENT` | Mode d'exécution | `development`, `staging` ou `production`; valeur par défaut `production` |
| `VV_REDIS_URL` | Redis et cache | `rediss://…` en production; valeur locale possible en développement |
| `VV_TURNSTILE_SECRET` | Vérification Cloudflare Turnstile | Requise hors développement; conserver dans Secret Manager |
| `VV_IP_HASH_SECRET` | Hachage HMAC des adresses IP | Au moins 32 caractères hors développement; générer aléatoirement |
| `VV_PROXY_SECRET` | Authentification Worker → Cloud Run | Au moins 32 caractères hors développement; partager uniquement via Secret Manager et le secret Wrangler |
| `VV_DEEPSEEK_API_KEY` | Clé d'accès à l'API DeepSeek | Facultative pour les rapports, nécessaire pour les réponses IA; stocker dans Secret Manager |
| `VV_DEEPSEEK_MODEL` | Modèle DeepSeek | `deepseek-flash` par défaut |
| `VV_ALLOWED_ORIGIN` | Origine autorisée pour les requêtes mutantes | URL HTTPS du Worker en production |

Le modèle `Settings` exige `VV_TURNSTILE_SECRET`, `VV_IP_HASH_SECRET` et `VV_PROXY_SECRET` en staging/production. Le fichier `.env` est ignoré par Git. Utilisez un gestionnaire de mots de passe et Secret Manager pour les valeurs réelles. Toute clé déjà publiée doit être révoquée puis remplacée.

Services requis en production : projet Google Cloud avec facturation, Cloud Run, Artifact Registry, Secret Manager, compte de service runtime, Worker Cloudflare, Redis Upstash et compte DeepSeek si l'IA est activée.

## Déploiement

Le déploiement est déclenché par un push réussi sur `main` après la CI. Le workflow construit l'image, la scanne avec Trivy, la pousse dans Artifact Registry, génère une attestation de provenance et déploie le digest sur Cloud Run. L'environnement GitHub `production` exige une approbation manuelle.

Configuration nécessaire du dépôt GitHub : variables Actions `WIF_PROVIDER` et `DEPLOYER_SA`, provenant des sorties Terraform correspondantes; environnement `production` avec une approbatrice requise. L'authentification cloud utilise OIDC/WIF.

Le Worker public est actuellement [`https://vigie-production.mbengalaemmanuel.workers.dev`](https://vigie-production.mbengalaemmanuel.workers.dev). L'URL `run.app` sert d'origine et doit répondre `403` aux appels directs sans secret proxy.

## API et démonstration

- `GET /api/health` : statut et version.
- `POST /api/session` : demande une session; origine et Turnstile requis.
- `POST /api/scans/check` : valide une cible publique avec session et CSRF.
- `POST /api/scans` : collecte un rapport, le met en cache et le compare à l'instantané précédent.
- `POST /api/ai/explain` : explique un incident de démonstration ou le rapport mis en cache d'une URL.
- `POST /api/ai/ask` : répond à une question sur le même type de rapport.
- `GET /api/demo/script`, `/api/demo/nameserver`, `/api/demo/header`, `/api/demo/certificate` : scénarios fictifs reproductibles, sans scanner un site tiers.

Les routes mutantes requièrent un cookie de session et le header `X-CSRF-Token`. Les scénarios de démonstration sont fictifs et ne décrivent aucun incident réel.

## Roadmap

- [x] Socle Python, API de santé, tests et CI.
- [x] Réduction de la surface Docker, image Alpine et scan d'image.
- [x] Sessions, CSRF, Turnstile, quotas Redis et contrôles anti-SSRF.
- [x] Collecte DNS/TLS/HTTP, comparaison, score et incidents fictifs.
- [x] Worker Cloudflare, Cloud Run, Secret Manager et déploiement OIDC approuvé.
- [x] Analyste et Copilote DeepSeek question par question.
- [ ] Interface web accessible et ergonomique.
- [ ] Observabilité, alertes d'exploitation, rétention/purge documentées et exercices de restauration.
- [ ] Évaluation systématique de la qualité IA, coûts, limites et résistance aux contenus adversariaux.
- [ ] Élargir les tests d'intégration cloud; ajouter staging uniquement si le besoin et le budget le justifient.

## Historique des versions

| Lot | Livré |
| --- | --- |
| 1 — Socle | Structure du dépôt, API FastAPI et endpoint santé, trois tests, Ruff, Docker/Compose, CI, CodeQL et Dependabot. |
| 2 — Sécurité | Image Alpine, sessions, CSRF, Turnstile, quotas Redis, validation anti-SSRF et politique de sécurité; `dnspython` corrigé ultérieurement en 2.9.2. |
| 3 — Surveillance | Collecteurs HTTP, TLS et DNS; détection, comparaison, score, cache et quatre scénarios fictifs de démonstration. |
| 4a — Infrastructure | Terraform, Cloud Run, Artifact Registry, Secret Manager, compte runtime et vérification du secret partagé Worker. |
| 4b — Publication | Cloudflare Worker et limite de débit, Workload Identity Federation, workflow de build/scans/attestation/déploiement et approbation de l'environnement `production`. |
| 5a — IA | Client DeepSeek, explication JSON et copilote ponctuel fondés uniquement sur un rapport Redis ou une démo; validation des réponses et quotas dédiés. |

Consulter les [versions et commits du dépôt](https://github.com/Emma1411/vanech-vigie/commits/main) pour l'historique détaillé.

## Sécurité

Ne publiez jamais de secrets, URL Redis avec identifiants, clés Turnstile/DeepSeek, secrets proxy ou clés privées. Signalez une vulnérabilité via le canal privé du dépôt, pas dans une issue publique. Voir la [politique de sécurité](https://github.com/Emma1411/vanech-vigie/blob/main/SECURITY.md).