# TP 3 · Séance 4 — Une application multi-services avec Docker Compose

*API Flask + PostgreSQL + stockage objet MinIO*

| | |
| --- | --- |
| **Cours** | Introduction au Cloud Computing · L3 SI (RIST & BDGL) · UFHB, Abidjan |
| **Etudiant** | Die Haissemon Fabrice|
| **Date** | 23 novembre 2026 |
| **Environnement** | VM `ubuntu-srv` (VirtualBox, 3 Go de RAM), Docker et Docker Compose |
| **Technologies** | Flask (Python 3.12), PostgreSQL 17, MinIO (image Chainguard), boto3, psycopg 3 |

## Sommaire

1. [Objectif](#1-objectif)
2. [Architecture](#2-architecture)
3. [Contenu du dépôt](#3-contenu-du-dépôt)
4. [Lancer le projet](#4-lancer-le-projet)
5. [Déroulement du TP](#5-déroulement-du-tp)
   - [Partie 0 — Préparer la VM](#partie-0--préparer-la-vm)
   - [Partie 1 — Décrire et lancer l'application](#partie-1--décrire-et-lancer-lapplication)
   - [Partie 2 — Vérifier la persistance](#partie-2--vérifier-la-persistance)
   - [Partie 3 — Brancher l'API sur la base et le stockage](#partie-3--brancher-lapi-sur-la-base-et-le-stockage)
   - [Partie 4 — Sortir les secrets et nettoyer](#partie-4--sortir-les-secrets-et-nettoyer)
6. [Bilan](#6-bilan)

---

## 1. Objectif

Une application réelle ne tient pas dans un seul conteneur : elle a besoin d'une base de données et d'un endroit où ranger ses fichiers. Ce TP assemble trois services sur une même VM avec Docker Compose :

- décrire l'application complète dans un seul fichier `docker-compose.yml` ;
- comprendre le réseau et les volumes créés par Compose ;
- brancher une API sur une base PostgreSQL et sur un stockage objet compatible S3 ;
- sortir les mots de passe du fichier Compose grâce à un fichier `.env`.

## 2. Architecture

Les trois services partagent le réseau privé `tp3_default` créé par Compose. Seuls l'API (port 5000) et la console MinIO (port 9001) sont publiés sur la VM, puis redirigés vers Windows par VirtualBox. La base et l'API S3 de MinIO restent internes.

```
Windows (hôte)                VM ubuntu-srv : réseau Docker tp3_default

 navigateur / curl.exe ─5000─▶ api   (Flask, 172.18.0.4)
                                 ├──▶ db     (PostgreSQL 17, 172.18.0.2)  interne, port 5432
                                 └──▶ minio  (API S3 :9000, 172.18.0.3)   interne
 navigateur ─────────────9001─▶ minio  (console web :9001)
```

| Service | Image | Rôle | Port publié |
| --- | --- | --- | --- |
| `api` | construite depuis `./api` | Reçoit les requêtes, écrit en base et dans le stockage | 5000 |
| `db` | `postgres:17` | Données structurées (table `fichiers`) | aucun |
| `minio` | `cgr.dev/chainguard/minio:latest` | Stockage objet compatible S3 (bucket `fichiers`) | 9001 (console) |

Routes de l'API (version 2.0) :

| Méthode et route | Rôle |
| --- | --- |
| `GET /` | Informations sur l'API (version 2.0) |
| `GET /sante` | Vérifie la base et le stockage |
| `POST /fichiers` | Reçoit un fichier (champ `fichier`), l'écrit dans le bucket, enregistre sa clé en base |
| `GET /fichiers` | Liste les fichiers déposés, depuis la base |
| `GET /fichiers/<id>` | Renvoie le contenu du fichier, lu dans le bucket |

## 3. Contenu du dépôt

```
.
├── TP3.md               # ce compte rendu
├── docker-compose.yml   # description des trois services
├── .gitignore           # contient .env
├── api/
│   ├── Dockerfile       # celui du TP 2 (python:3.12-slim)
│   ├── requirements.txt # flask, psycopg[binary], boto3
│   └── app.py           # API version 2.0
└── captures/            # captures d'écran citées dans ce document
```

Le fichier `.env` contient les mots de passe : il n'est **jamais** versionné.

## 4. Lancer le projet

Prérequis : Docker et Docker Compose, ainsi que les images `postgres:17` et `cgr.dev/chainguard/minio:latest`.

```bash
# 1. Créer le fichier de secrets (non versionné)
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env

# 2. Construire et démarrer les trois services
docker compose up -d --build

# 3. Vérifier
docker compose ps
curl -s http://localhost:5000/sante        # {"base":"ok","stockage":"ok"}

# 4. Arrêter en gardant les données (ajouter -v pour tout effacer)
docker compose down
```

Console MinIO : `http://127.0.0.1:9001` (identifiant `tp3admin`). API : `http://127.0.0.1:5000`.

---

## 5. Déroulement du TP

### Partie 0 — Préparer la VM

**Réglages VirtualBox.** La VM reçoit 3 Go de RAM (trois services tournent en même temps) et deux redirections de ports : `minio` (9001) et `api` (5000).

```powershell
VBoxManage modifyvm ubuntu-srv --memory 3072
VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
ssh -p 2222 etudiant@127.0.0.1
```

Vérification des réglages :

```powershell
VBoxManage showvminfo ubuntu-srv | Select-String "Memory size|Rule"
```

![Réglages de la VM : 3072 Mo et redirections api (5000) et minio (9001)](captures/01-partie0-vm.png)

La sortie confirme `Memory size: 3072MB` ainsi que les règles `api` (5000), `minio` (9001) et `ssh` (2222).

**Dossier du projet et images.**

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

![Suppression des anciens conteneurs, création de ~/tp3 et téléchargement des deux images](captures/02-partie0-images.png)

Les anciens conteneurs du TP 2 sont supprimés pour libérer le port 5000, le dossier `~/tp3` contient une copie de l'API du TP 2, et les deux images sont téléchargées.

### Partie 1 — Décrire et lancer l'application

#### 1.1 Le fichier Compose

Le fichier `docker-compose.yml` décrit trois services :

- **`api`** : construit depuis `./api`, publie le port 5000, reçoit ses réglages par variables d'environnement (`DATABASE_URL`, `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET`) et attend que la base soit `healthy` ;
- **`db`** : `postgres:17`, avec le volume `db-data` pour ses données et un healthcheck `pg_isready` toutes les 5 secondes ;
- **`minio`** : image Chainguard, exécutée en root (`user: "0:0"`) pour pouvoir écrire dans `/data`, console publiée sur le port 9001, volume `minio-data`.

La syntaxe est vérifiée avec `docker compose config -q` (aucun message : le fichier est valide). Le fichier complet est dans le dépôt (`docker-compose.yml`).

#### 1.2 Lancement et observation

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

![Construction de l'image de l'API et création du réseau, des volumes et des conteneurs](captures/03-partie1-up-build.png)

Compose construit l'image `tp3-api` (environ 3 minutes la première fois, à cause du téléchargement de `python:3.12-slim` et de l'installation des dépendances), crée le réseau `tp3_default` et les volumes `tp3_db-data` et `tp3_minio-data`, puis démarre les conteneurs : la base devient `Healthy` avant que l'API ne démarre.

Exploration du réseau et de la résolution des noms :

```bash
docker network ls | grep tp3
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
nc -zv localhost 5432
docker compose exec db psql -U app -d app -c "SELECT version();"
```

![Conteneurs, réseau tp3_default, adresses IP, résolution des noms et refus de connexion sur le port 5432](captures/04-partie1-reseau-et-partie2-table.png)

Résultats observés :

- `docker compose ps` : trois conteneurs `tp3-api-1`, `tp3-db-1` (healthy) et `tp3-minio-1`. Seuls les ports 5000 et 9001 sont publiés sur la VM ; le 5432 apparaît sans redirection (`5432/tcp`).
- Réseau `tp3_default` de type `bridge`, avec `tp3-db-1` en `172.18.0.2`, `tp3-minio-1` en `172.18.0.3` et `tp3-api-1` en `172.18.0.4`.
- Depuis l'API, `db` se résout en `172.18.0.2` et `minio` en `172.18.0.3`.
- `nc -zv localhost 5432` échoue avec `Connection refused`.

La console MinIO est ensuite ouverte dans le navigateur de Windows, à l'adresse `http://127.0.0.1:9001` (identifiant `tp3admin`).

> **Capture à ajouter :** console MinIO ouverte et connectée, à enregistrer sous `captures/09-minio-console.png`.

#### Questions de la partie 1

**Q1. Quels sont les noms des trois conteneurs créés ? D'où vient le préfixe `tp3` ?**

Les conteneurs sont `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Le préfixe `tp3` est le nom du projet Compose, qui est par défaut le nom du dossier dans lequel on lance la commande (`~/tp3`). Le suffixe `-1` est le numéro de l'instance du service.

**Q2. Quelles adresses IP ont les trois services sur le réseau `tp3_default` ? À quelle adresse le nom `db` se résout-il depuis l'API ?**

| Conteneur | Adresse IP |
| --- | --- |
| `tp3-db-1` | `172.18.0.2/16` |
| `tp3-minio-1` | `172.18.0.3/16` |
| `tp3-api-1` | `172.18.0.4/16` |

Depuis l'API, le nom `db` se résout en `172.18.0.2`, grâce au DNS interne de Docker. C'est pour cela que `DATABASE_URL` contient simplement `@db:5432` : on n'écrit jamais d'adresse IP, qui peut changer à chaque recréation du conteneur.

**Q3. Le port 5432 est-il joignable depuis la VM (`nc`) ? Pourquoi ? Est-ce un bon choix de sécurité ?**

Non : `nc` répond `Connection refused`. Le service `db` n'a pas de section `ports` dans le fichier Compose, donc son port 5432 n'est pas publié sur la VM. Il n'est joignable que depuis le réseau Docker, par l'API. C'est un bon choix de sécurité : une base de données ne doit pas être exposée à l'extérieur, ce qui réduit la surface d'attaque. C'est le même principe qu'un sous-réseau privé dans le cloud : la base est placée dans un sous-réseau sans accès direct depuis Internet, et seul le service applicatif peut l'atteindre.

**Q4. À quoi servent le healthcheck de `db` et la condition `service_healthy` ? Que pourrait-il se passer sans eux ?**

Le healthcheck lance `pg_isready` toutes les 5 secondes et marque `db` comme `healthy` quand PostgreSQL accepte réellement les connexions. La condition `service_healthy` dans `depends_on` fait attendre l'API jusqu'à ce moment. Sans eux, Compose démarrerait l'API dès que le conteneur `db` existe, alors que PostgreSQL est encore en train d'initialiser ses fichiers : l'API échouerait à se connecter et pourrait s'arrêter.

### Partie 2 — Vérifier la persistance

**Étape 1 : créer une table de test.**

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

La table `test` est créée, une ligne est insérée (`INSERT 0 1`) et le `SELECT` renvoie `bonjour TP3` (voir la fin de la [capture 04](captures/04-partie1-reseau-et-partie2-table.png)).

**Étape 2 : `down` sans les volumes, puis relance.**

```bash
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

**Étape 3 : où Docker range le volume.**

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker system df -v | grep tp3
```

**Étape 4 : `down -v`, puis relance.**

```bash
docker compose down -v
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Persistance : down, volumes conservés, relance, ligne retrouvée, emplacement du volume et down -v](captures/05-partie2-persistance.png)

Résultats observés :

- Après `docker compose down`, `docker compose ps -a` ne liste plus aucun conteneur, mais `docker volume ls` montre toujours `tp3_db-data` et `tp3_minio-data`.
- Après `up -d`, le `SELECT` retrouve la ligne `bonjour TP3` : les données vivaient dans le volume.
- Le volume `tp3_db-data` est situé dans `/var/lib/docker/volumes/tp3_db-data/_data` et occupe 47 Mo (`du`) ou 48,41 Mo (`docker system df`). Le volume `tp3_minio-data` occupe 20,34 ko.
- Avec `down -v`, les conteneurs et les volumes sont supprimés. Après le `up -d` suivant, la base repart vide : la table `test` n'existe plus.

> **Capture à ajouter :** `SELECT * FROM test;` après `down -v` puis `up -d` (erreur : table inexistante), à enregistrer sous `captures/10-partie2-down-v.png`.

#### Questions de la partie 2

**Q1. Tableau récapitulatif de `down` et de `down -v`.**

| Commande | Conteneurs | Réseau | Volumes | Ligne `bonjour TP3` |
| --- | --- | --- | --- | --- |
| `docker compose down` | supprimés | supprimé | **conservés** | conservée |
| `docker compose down -v` | supprimés | supprimé | **supprimés** | perdue |

**Q2. Où se trouvent physiquement les données de PostgreSQL ? Quel est l'équivalent cloud d'un volume attaché à un serveur ?**

Les données sont dans le volume nommé `tp3_db-data`, géré par Docker sur le disque de la VM, dans `/var/lib/docker/volumes/tp3_db-data/_data`. Dans le conteneur, elles sont montées dans `/var/lib/postgresql/data`. L'équivalent cloud est le **stockage bloc** : un disque virtuel attaché à une machine, comme Amazon EBS ou les disques managés d'Azure.

**Q3. Pourquoi ne faut-il jamais lancer `down -v` sur un serveur de production sans sauvegarde ?**

Parce que `down -v` supprime définitivement les volumes, donc toutes les données de la base, sans corbeille ni retour en arrière. Sans sauvegarde, la perte est irréversible.

### Partie 3 — Brancher l'API sur la base et le stockage

La version 2.0 de l'API garde le **fichier** dans le bucket MinIO et sa **description** (nom, clé, taille, date) dans PostgreSQL. Au démarrage, la fonction `initialiser()` crée la table `fichiers` et le bucket, en réessayant jusqu'à 30 fois (toutes les 2 secondes) tant que la base et le stockage ne répondent pas.

**Étape 1 : remplacer les dépendances et le code** (`api/requirements.txt` avec `flask`, `psycopg[binary]` et `boto3`, puis `api/app.py`, fournis dans le dépôt).

**Étape 2 : reconstruire seulement l'API et vérifier.**

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
```

**Étape 3 : déposer, lister, télécharger, provoquer une erreur.**

```bash
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers      # erreur volontaire
```

**Étape 4 : vérifier les deux côtés.**

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

![Démarrage de l'API 2.0, dépôts de fichiers, liste, téléchargement, erreur volontaire et contenu de la table](captures/06-partie3-api.png)

Résultats observés :

- Le journal de l'API affiche `Base et stockage prêts`.
- `GET /` renvoie `{"binome":"NOM1-NOM2","message":"API fil rouge","version":"2.0"}`.
- `GET /sante` renvoie `{"base":"ok","stockage":"ok"}` : l'API voit bien les deux services.
- Le dépôt de `releve.txt` renvoie l'identifiant 1, la taille 24 et la clé `c1d7d5cee1ed41d587bc00834d937657-releve.txt`. Celui de `hostname` renvoie l'identifiant 2 et la taille 9.
- `GET /fichiers` liste les deux fichiers avec leur date de dépôt, et `GET /fichiers/1` renvoie `Relevé de notes fictif`, lu dans le bucket.
- L'envoi avec un mauvais nom de champ renvoie `{"erreur":"champ 'fichier' manquant"}`.
- La table `fichiers` contient bien les deux lignes (id, nom, clé, taille).

> **Capture à ajouter :** bucket `fichiers` dans la console MinIO avec les objets déposés, à enregistrer sous `captures/11-minio-bucket.png`.

**Étape 5 : déposer une image depuis Windows.**

```powershell
curl.exe -F "fichier=@C:\Users\$env:USERNAME\Pictures\photo.jpg" http://127.0.0.1:5000/fichiers
```

Puis ouverture de `http://127.0.0.1:5000/fichiers/3` dans le navigateur : la photo s'affiche, servie par l'API depuis le bucket.

> **Capture à ajouter :** la commande `curl.exe` et la photo affichée dans le navigateur, à enregistrer sous `captures/12-partie3-photo.png`.

#### Questions de la partie 3

**Q1. Quel est le rôle de l'identifiant aléatoire `uuid4` devant le nom du fichier ?**

Il rend la clé de l'objet unique (par exemple `c1d7d5cee1ed41d587bc00834d937657-releve.txt`). Sans lui, deux étudiants qui déposeraient chacun un `photo.jpg` auraient la même clé, et le second fichier écraserait le premier dans le bucket.

**Q2. Qu'y a-t-il dans PostgreSQL et dans MinIO pour un même fichier ? Pourquoi ne pas mettre le fichier dans la base ?**

PostgreSQL contient la **description** du fichier (identifiant, nom, clé, taille, date de dépôt), et MinIO contient le **contenu** du fichier, retrouvé grâce à la clé. Mettre les fichiers dans la base la ferait gonfler, ralentirait les sauvegardes et augmenterait le coût de stockage. Le stockage objet est conçu pour cela : il est peu cher et conçu pour de gros volumes de fichiers.

**Q3. Que faudrait-il changer pour utiliser Amazon S3 au lieu de MinIO ?**

- Dans le code : ne plus fournir `endpoint_url` (donc supprimer `S3_ENDPOINT`), utiliser de vraies clés AWS ou, mieux, un rôle IAM, et indiquer la bonne région.
- Dans le fichier Compose : supprimer le service `minio` et son volume, et adapter les variables `S3_*` de l'API. Le nom du bucket doit être unique sur tout S3.

Le reste du code de l'API ne change pas, puisque MinIO est compatible avec l'API S3.

**Q4. Pourquoi l'API attend-elle la base et le stockage au démarrage (`initialiser`) alors qu'il y a déjà `depends_on` ?**

`depends_on` ne règle que l'**ordre de démarrage**. Pour MinIO, la condition `service_started` signifie que le conteneur est lancé, pas que le serveur est prêt à répondre. La fonction `initialiser()` réessaie donc jusqu'à ce que la base et le stockage répondent. Cette robustesse est utile aussi en production, où un service peut redémarrer à tout moment.

### Partie 4 — Sortir les secrets et nettoyer

**Étape 1 : créer `.env` et l'exclure de Git.**

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env
echo ".env" >> .gitignore
```

**Étape 2 : remplacer les mots de passe par des références.** Dans `docker-compose.yml` (édité avec `nano`), `app_mdp` devient `${POSTGRES_PASSWORD}` et `tp3-secret-123` devient `${MINIO_ROOT_PASSWORD}`, soit quatre remplacements. Les mêmes valeurs sont gardées dans `.env`, car PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la toute première création du volume.

```bash
nano docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
```

**Étape 3 : arrêter en gardant les volumes** (pour la séance 6).

```bash
docker compose down
docker volume ls | grep tp3
```

![Création de .env, vérification des remplacements, docker compose config, relance et arrêt](captures/07-partie4-secrets.png)

![Les volumes tp3_db-data et tp3_minio-data sont conservés après docker compose down](captures/08-partie4-volumes-conserves.png)

Résultats observés :

- `docker compose config` affiche `S3_SECRET_KEY: tp3-secret-123` et `MINIO_ROOT_PASSWORD: tp3-secret-123` : les références `${MINIO_ROOT_PASSWORD}` sont bien remplacées par la vraie valeur lue dans `.env`.
- Après `up -d`, `GET /sante` répond toujours `{"base":"ok","stockage":"ok"}`.
- Après `docker compose down` (sans `-v`), les deux volumes `tp3_db-data` et `tp3_minio-data` sont toujours présents.

**Anomalie relevée sur la capture 07.** Le `grep` montre deux erreurs dans `docker-compose.yml` :

| Ligne | Observé | Attendu |
| --- | --- | --- |
| 7 | `DATABASE_URL: postgresql://app:app_mdp@db:5432/app` | `DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app` |
| 22 | `POSTGRES_PASSWORD: ${POSTDRES_PASSWORD}` (faute de frappe) | `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}` |

La faute de frappe `POSTDRES` explique l'avertissement de Compose (`The "POSTDRES_PASSWORD" variable is not set. Defaulting to a blank string`) et le `POSTGRES_PASSWORD: ""` affiché par `docker compose config`. Tout fonctionne malgré tout, car la base a été initialisée plus tôt avec `app_mdp` (le volume existe déjà) et `DATABASE_URL` contient encore l'ancien mot de passe. Sur un volume neuf, en revanche, PostgreSQL refuserait de démarrer sans mot de passe. Correction :

```bash
sed -i 's/POSTDRES_PASSWORD/POSTGRES_PASSWORD/; s#app:app_mdp@#app:${POSTGRES_PASSWORD}@#' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'      # plus aucun avertissement
```

#### Questions de la partie 4

**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu ?**

`docker compose config` affiche la **vraie valeur** du mot de passe, lue dans `.env` (voir `tp3-secret-123` sur la capture). Le secret n'a donc disparu que du **dépôt Git** : il reste dans le fichier `.env` de la machine et dans l'environnement des conteneurs. L'objectif est de ne jamais publier le secret avec le code, pas de le faire disparaître de la machine.

**Q2. Quelles solutions sont plus sûres qu'un fichier `.env` pour gérer des secrets dans le cloud ?**

Un gestionnaire de secrets managé : AWS Secrets Manager, Azure Key Vault, Google Secret Manager ou HashiCorp Vault. Les secrets y sont chiffrés, leur accès est contrôlé et journalisé, et ils peuvent être renouvelés sans modifier le code.

---

## 6. Bilan

- **Un seul fichier décrit toute l'application** : trois services, un réseau privé et deux volumes, démarrés par une seule commande.
- **Le réseau Compose** donne à chaque service un nom résolu par le DNS interne ; seuls l'API et la console MinIO sont exposés, la base reste privée.
- **Les volumes** conservent les données au-delà de la vie des conteneurs ; `down -v` les supprime définitivement.
- **L'API 2.0** range le contenu des fichiers dans le stockage objet et leur description dans la base, ce qui prépare le passage à Amazon S3 et aux bases managées de la séance 7.
- **Les secrets** sortent du fichier Compose grâce à `.env`, exclu de Git. Une relecture attentive est nécessaire : une simple faute de frappe dans un nom de variable (`POSTDRES`) passe inaperçue tant que la base existe déjà.

**Difficultés rencontrées.** La construction de l'image de l'API est longue la première fois (environ 3 minutes). Après chaque `up -d`, il faut attendre que `db` soit `healthy` avant de lancer une requête, sinon la connexion échoue.
