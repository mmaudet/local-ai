# Local AI - Configuration Docker pour n8n

Configuration Docker personnalisée pour exécuter n8n localement avec des fonctionnalités étendues pour l'automatisation et l'IA.

## Description

Ce projet fournit un environnement Docker complet pour n8n, enrichi avec des outils et packages supplémentaires pour faciliter l'intégration d'IA et d'automatisations avancées.

## Caractéristiques

- **Image n8n personnalisée** avec packages système additionnels
- **Support Python** (Python 3 + pip) pour scripts et intégrations
- **Chromium** intégré pour le web scraping et l'automatisation de navigateur
- **Astral uv/uvx** pour la gestion rapide de packages Python
- **Packages npm** : mailparser, node-ical
- **Locale française** par défaut
- **Volumes persistants** pour données et backups

## Prérequis

- Docker
- Docker Compose

## Installation

1. Cloner le repository :
```bash
git clone https://github.com/mmaudet/local-ai.git
cd local-ai
```

2. Copier le fichier d'exemple d'environnement :
```bash
cp .env.example .env
```

3. Éditer le fichier `.env` avec vos configurations :
```bash
# Ajuster les variables selon vos besoins
DOMAIN_NAME=example.com
SUBDOMAIN=n8n
SSL_EMAIL=user@example.com
GENERIC_TIMEZONE=Europe/Paris
```

4. Générer les secrets nécessaires (si besoin) :
```bash
# Générer N8N_ENCRYPTION_KEY
openssl rand -base64 32

# Générer N8N_USER_MANAGEMENT_JWT_SECRET
openssl rand -base64 32
```

Ajouter ces valeurs dans votre fichier `.env`.

## Utilisation

### Démarrer n8n

```bash
docker-compose up -d
```

### Accéder à l'interface

Ouvrir votre navigateur à l'adresse : `http://localhost:5678`

### Voir les logs

```bash
docker-compose logs -f n8n
```

### Arrêter n8n

```bash
docker-compose down
```

### Redémarrer après modifications

```bash
docker-compose down
docker-compose up -d --build
```

## Structure du projet

```
.
├── Dockerfile              # Image Docker personnalisée pour n8n
├── docker-compose.yml      # Configuration des services Docker
├── .env.example           # Template de configuration
├── .gitignore             # Fichiers exclus du versioning
├── n8n/
│   └── backup/           # Dossier pour les backups n8n
└── shared/               # Dossier partagé entre host et conteneur
```

## Volumes

- `n8n_storage` : Stockage des données n8n (workflows, credentials, etc.)
- `./n8n/backup` : Dossier de backup accessible depuis l'hôte
- `./shared` : Dossier partagé pour échanger des fichiers

## Configuration avancée

### Packages Python supplémentaires

Pour installer des packages Python supplémentaires, modifier le `Dockerfile` :

```dockerfile
RUN pip3 install package-name
```

### Modules npm supplémentaires

```dockerfile
RUN npm install -g module-name
```

Puis ajouter le module dans `NODE_FUNCTION_ALLOW_EXTERNAL` dans `docker-compose.yml`.

### Webhooks et ngrok

Le projet est pré-configuré pour utiliser ngrok. Modifier la variable `WEBHOOK_URL` dans `docker-compose.yml` avec votre URL ngrok.

## Licence

Ce projet est open source et disponible sous licence MIT.
