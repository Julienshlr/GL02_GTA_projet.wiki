**# Introduction**
Ce document est un guide de démarrage utilisateur, il vous aidera à comprendre et à utiliser les principales fonctionnalités du logiciel de manière efficace.

**# Organisation Générale des fonctions**

Cli.js : Point d’entrée de l’application. Définit les commandes (ex. vcard, sim-exam, compare-exams) et gère la logique de parsing.
giftParser.js : Parseur des fichiers GIFT. 
CollectionQuestion.js : Responsable de toute la gestion des questions (ajout, suppression, liste).
Question.js : Définit la structure d’une question (titre, type, etc.).
VCardGenerateur.js : Vérifie les données et génère les VCards.
StatsGenerateur.js : Produit des histogrammes et compare les types de questions.

**# Utilisation #**

#Prérequis
Node.js doit être installé sur votre machine.

#Fonctionnement et Utilisation

L'exécution de l'application se fait à partir de Cli.js comme mentionner précédemment. Le détail des commandes se trouve dans le readme.

Afficher la liste des commandes disponibles : node Cli.js --help

Obtenir de l'aide sur une commande précise : node Cli.js <commande> --help

