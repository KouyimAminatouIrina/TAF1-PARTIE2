# TAF1-PARTIE2
Une API backend simple permettant de gérer des articles de blog avec Node.js, Express, SQLite et une documentation Swagger.

🚀 Fonctionnalités
       CRUD complet sur les articles
       Recherche d’articles par mot-clé
       Filtrage par catégorie, auteur et date
       Base de données SQLite
       Documentation API avec Swagger
       Structure MVC (Model / Controller / Routes)

🛠️ Technologies utilisées
      Node.js
      Express.js
      SQLite3
      Swagger (swagger-jsdoc + swagger-ui-express)
      CORS
      Nodemon (développement)     

      Structure du projet
blog-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── articleController.js
│
├── models/
│   └── articleModel.js
│
├── routes/
│   └── articleRoutes.js
│
├── docs/
│   └── swagger.js
│
├── database/
│   └── blog.db
│
├── app.js
├── package.json
└── README.md

        Installation
   1-cloner le projet
            git clone https://github.com/KouyimAminatouIrina/TAF1-PARTIE2.git
            cd blog-api
   2-Installer les dépendances
             npm install
   3-lancer le projet
            npm start
   4-Acces a l'application
            http://localhost:3000
            
            Endpoints principaux
1- Créer un article
             POST /api/articles
2- Récupérer tous les articles
             GET /api/articles
3- Rechercher des articles
             GET /api/articles/search?query=mot
4- Récupérer un article par ID
             GET /api/articles/:id
5- Modifier un article
            PUT /api/articles/:id
6- Supprimer un article
            DELETE /api/articles/:id
