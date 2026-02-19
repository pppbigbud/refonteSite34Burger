# 34burger Docker Environment

## 🐳 Démarrage rapide

```bash
# Démarrer tous les services
docker-compose up -d

# Arrêter tous les services
docker-compose down

# Voir les logs
docker-compose logs -f
```

## 🌐 Accès aux services

- **WordPress**: http://localhost:8080
- **phpMyAdmin**: http://localhost:8081
  - Utilisateur: root
  - Mot de passe: rootpassword

## 📁 Structure des fichiers

- `docker-compose.yml`: Configuration Docker
- `wp-config.php`: Configuration WordPress adaptée pour Docker
- `wp-content/`: Thèmes et plugins de 34burger
- `34burger-database.sql`: Base de données originale

## 🔧 Personnalisation

### Modifier la base de données
1. Accédez à phpMyAdmin (http://localhost:8081)
2. Connectez-vous avec root/rootpassword
3. Modifiez la base `34burger`

### Développer le thème
1. Modifiez les fichiers dans `wp-content/themes/`
2. Les changements sont reflétés en temps réel

### Ajouter des plugins
1. Téléchargez les plugins dans `wp-content/plugins/`
2. Activez-les depuis l'admin WordPress

## 🗑️ Nettoyage

```bash
# Supprimer tous les conteneurs et volumes
docker-compose down -v

# Reconstruire les images
docker-compose build --no-cache
```

## 🚀 Déploiement

Quand la refonte est terminée :
1. Exportez la base modifiée depuis phpMyAdmin
2. Uploadez les fichiers modifiés sur le serveur
3. Importez la base de données sur le serveur
