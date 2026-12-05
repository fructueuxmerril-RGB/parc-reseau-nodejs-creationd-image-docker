# parc-reseau-nodejs-mysql

Petite application web **CRUD** (Create, Read, Update, Delete) de **gestion du parc d'équipements réseau**, écrite en **Node.js** suivant l'architecture **MVC**, et connectée à une base de données **MySQL**.


> Toutes les informations dont vous avez besoin pour démarrer l'application (en local ou dans Docker) s'y trouvent : versions, variables d'environnement, port, commande de démarrage.

---

## 1. Stack technique

| Composant | Version |
|-----------|---------|
| Node.js   | **18.20.4** |
| MySQL     | **8.0** |
| Gestionnaire de paquets | npm |

L'application utilise le paquet npm **`mysql2`** pour se connecter à la base. Ce paquet supporte **nativement** le mode d'authentification par défaut de MySQL 8.0 (`caching_sha2_password`).

### Trouver les bonnes images

Choisissez toujours un **tag précis et complet**, jamais `latest` ni un tag flottant. Un tag imprécis peut tirer une version différente le jour de la correction et faire échouer le lancement.

> L'image Node doit être la variante basée sur **Debian** (celle qui dispose de `apt`), idéalement.

---

## 2. Structure du projet (MVC)

```
parc-reseau-nodejs-mysql/
├── server.js                       # Point d'entrée (configuration Express + démarrage)
├── package.json                    # Dépendances et script de démarrage
├── .env.example                    # Exemple de variables d'environnement
├── config/
│   └── db.js                       # Connexion MySQL + création auto de la base et de la table
├── models/
│   └── equipementModel.js          # Requêtes SQL (la couche « Model »)
├── controllers/
│   └── equipementController.js     # Logique applicative (la couche « Controller »)
├── routes/
│   └── equipementRoutes.js         # Définition des routes HTTP
├── views/                          # Templates EJS (la couche « View »)
│   ├── index.ejs
│   ├── form.ejs
│   └── partials/
└── public/
    └── style.css                   # Feuille de style
```

---

## 3. Variables d'environnement

L'application se configure **uniquement** via des variables d'environnement (aucune valeur sensible n'est codée en dur). Valeurs par défaut :

| Variable      | Défaut       | Description |
|---------------|--------------|-------------|
| `DB_HOST`     | `localhost`  | Hôte du serveur MySQL |
| `DB_PORT`     | `3306`       | Port de MySQL |
| `DB_USER`     | `root`       | Utilisateur MySQL |
| `DB_PASSWORD` | *(vide)*     | Mot de passe MySQL |
| `DB_NAME`     | `netpark`    | Nom de la base de données (créée automatiquement si elle n'existe pas) |
| `PORT`        | `4000`       | Port d'écoute de l'application |


> Au démarrage, l'application crée elle-même la base de données `netpark` et la table `equipements` si elles n'existent pas, puis insère 3 équipements de démonstration. **Vous n'avez aucun script SQL à exécuter à la main.**

> Si MySQL n'est pas encore prêt, l'application attend et réessaie automatiquement la connexion pendant environ 60 secondes.

---

## 4. Démarrage en local

Pré-requis : **Node.js 18.20.4** et un serveur **MySQL 8.0** accessible.

```bash
# 1. Installer les dépendances
npm install

# 2. Configurer les variables d'environnement
cp .env.example .env
#    (adaptez DB_PASSWORD selon votre serveur MySQL local)

# 3. Démarrer l'application
npm start
```

Ouvrez ensuite votre navigateur sur : **http://localhost:4000**

---

## 5. Fonctionnalités

L'application web permet de :

- **Lister** tous les équipements (page d'accueil `/`)
- **Ajouter** un équipement (nom, type, adresse IP, site)
- **Modifier** un équipement existant
- **Supprimer** un équipement

| Méthode | Route                       | Rôle |
|---------|-----------------------------|------|
| GET     | `/`                         | Liste des équipements |
| GET     | `/equipements/new`          | Formulaire d'ajout |
| POST    | `/equipements`              | Créer un équipement |
| GET     | `/equipements/:id/edit`     | Formulaire de modification |
| POST    | `/equipements/:id`          | Mettre à jour un équipement |
| POST    | `/equipements/:id/delete`   | Supprimer un équipement |

Les types d'équipement proposés sont : Routeur, Switch, Point d'accès, Pare-feu, Serveur.

---