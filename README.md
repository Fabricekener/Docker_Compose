# Docker Compose : API Flask + PostgreSQL + MinIO

Application multi-services décrite dans un seul fichier `docker-compose.yml` : une API Flask reçoit des fichiers, les range dans un stockage objet **MinIO** (compatible S3) et enregistre leur description dans une base **PostgreSQL**.

Projet réalisé pour le **TP 3 (séance 4)** du cours d'*Introduction au Cloud Computing*, L3 Sciences informatiques, Université Félix Houphouët-Boigny (UFHB), Abidjan.

> **Compte rendu complet du TP** (commandes, captures, réponses aux questions) : [TP3.md](TP3.md)

## Architecture

Les trois services partagent le réseau privé `tp3_default` créé par Compose. Seuls l'API (port 5000) et la console MinIO (port 9001) sont publiés. La base et l'API S3 de MinIO restent internes.

```
navigateur / curl ──5000──▶ api (Flask)
                              ├──▶ db     (PostgreSQL 17)       interne
                              └──▶ minio  (API S3, port 9000)   interne
navigateur ────────9001──▶ minio (console web)
```

| Service | Image | Rôle | Port publié |
| --- | --- | --- | --- |
| `api` | construite depuis `./api` | Reçoit les requêtes, écrit en base et dans le stockage | 5000 |
| `db` | `postgres:17` | Description des fichiers (table `fichiers`) | aucun |
| `minio` | `cgr.dev/chainguard/minio:latest` | Contenu des fichiers (bucket `fichiers`) | 9001 (console) |

## Contenu du dépôt

| Élément | Rôle |
| --- | --- |
| [`docker-compose.yml`](docker-compose.yml) | Description des trois services, du réseau et des volumes |
| [`api/`](api) | Code de l'API : `Dockerfile`, `requirements.txt`, `app.py` |
| [`TP3.md`](TP3.md) | Compte rendu du TP |
| [`captures/`](captures) | Captures d'écran citées dans le compte rendu |
| `.gitignore` | Exclut le fichier `.env` (mots de passe) |

Le fichier `.env` n'est volontairement **pas** publié : chacun crée le sien (voir plus bas).

## Prérequis

- Docker et Docker Compose
- Un accès Internet pour télécharger les images `postgres:17` et `cgr.dev/chainguard/minio:latest`
- Environ 3 Go de RAM disponibles

## Démarrage rapide

```bash
# 1. Récupérer le projet
git clone https://github.com/Fabricekener/Docker_Compose.git
cd Docker_Compose

# 2. Créer le fichier de secrets (non versionné)
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env

# 3. Construire et démarrer les trois services
docker compose up -d --build

# 4. Vérifier (attendre que db soit "healthy")
docker compose ps
curl -s http://localhost:5000/sante
```

Réponse attendue de la dernière commande : `{"base":"ok","stockage":"ok"}`.

Choisis tes propres mots de passe si tu veux : les valeurs ci-dessus sont celles du TP.

## Utiliser l'API

| Méthode et route | Rôle |
| --- | --- |
| `GET /` | Informations sur l'API (version 2.0) |
| `GET /sante` | Vérifie la base et le stockage |
| `POST /fichiers` | Dépose un fichier (champ de formulaire `fichier`) |
| `GET /fichiers` | Liste les fichiers déposés |
| `GET /fichiers/<id>` | Renvoie le contenu d'un fichier |

```bash
echo "Relevé de notes fictif" > releve.txt

# Déposer un fichier
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers

# Lister les fichiers, puis télécharger le premier
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
```

Console MinIO : `http://127.0.0.1:9001`, identifiant `tp3admin`, mot de passe = valeur de `MINIO_ROOT_PASSWORD` dans `.env`.

## Arrêter et nettoyer

```bash
docker compose down       # supprime conteneurs et réseau, garde les données (volumes)
docker compose down -v    # supprime aussi les volumes : les données sont perdues
```

## Ce que montre ce TP

- Un seul fichier décrit toute l'application : trois services, un réseau privé et deux volumes.
- Compose fournit un DNS interne : les services se joignent par leur nom (`db`, `minio`).
- Les volumes conservent les données après la suppression des conteneurs.
- Le fichier est stocké dans un bucket compatible S3 et sa description dans PostgreSQL.
- Les mots de passe sont sortis du fichier Compose grâce à un fichier `.env` exclu de Git.

## Technologies

Docker Compose · Python 3.12 (Flask, psycopg 3, boto3) · PostgreSQL 17 · MinIO

## Auteur

Die Haissemon Fabrice, L3 Sciences informatiques (option BDGL), UFHB.
