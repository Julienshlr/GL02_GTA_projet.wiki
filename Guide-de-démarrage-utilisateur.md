# Introduction

Ce document est un guide de démarrage utilisateur, il vous aidera à comprendre et à utiliser les principales fonctionnalités du logiciel de manière efficace.

# Organisation Générale des fonctions

- **Cli.js** : Point d’entrée de l’application. Définit les commandes (ex. vcard, sim-exam, compare-exams) et gère la logique de parsing.
- **giftParser.js** : Parseur des fichiers GIFT. 
- **CollectionQuestion.js** : Responsable de toute la gestion des questions (ajout, suppression, liste).
- **Question.js** : Définit la structure d’une question (titre, type, etc.).
- **VCardGenerateur.js** : Vérifie les données et génère les VCards.
- **StatsGenerateur.js** : Produit des histogrammes et compare les types de questions.

# Utilisation

## Prérequis

Node.js doit être installé sur votre machine.

De plus, il faut se placer dans le répertoire du projet avec la commande :

```bash
cd
```

Installez les modules requis avec la commande :

```bash
npm install
```

## Fonctionnement et Utilisation

L'exécution de l'application se fait à partir de Cli.js comme mentionné précédemment.

> [!IMPORTANT]
> Vérifiez que vous êtes bien dans le répertoire du projet avec la commande :

```bash
pwd
```
  
  
### Commandes utiles

> [!TIP]
> Obtenir la liste des commandes et leur utilité
```bash
node Cli.js --help
```
###
> [!TIP]
> Obtenir de l'aide sur une commande précise
```bash
node Cli.js <commande> --help
```
###
### Commandes principales
###
1.  Générer un fichier VCard
Sans options
```bash
node Cli.js vcard <prenom> <nom> <telephone> <email>
```
###
Avec options
```bash
node Cli.js vcard <prenom> <nom> <telephone> <email> --adresse <adresse> --output <nomFichier> --uri <uri>
```
###
> [!NOTE]
> Pour plus d'informations notamment concernant les formats des différents champs, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
### 
2. Rechercher une question selon un critère dans les données
  
Rechercher le type et le titre de chaque question de la base de données
```bash
node Cli.js recherche
```
###
Rechercher le type et le titre d'une question en fonction d'un critère dans la base de données
```bash
node Cli.js recherche --motcle <mots clés> --titre <titre> --type <type>
```
###
> [!NOTE]
> Pour plus d'informations notamment concernant les types possibles, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
###
3. Ajouter une question à l'examen en cours de création
```bash
node Cli.js add-question <nomFichier> <titre>
```
###
> [!NOTE]
> Pour plus d'informations notamment concernant le nom du fichier, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
###
4. Retirer une question de l'examen en cours de création
```bash
node Cli.js remove-question <titre>
```
###
> [!NOTE]
> Pour plus d'informations, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
###
5. Lister les questions de l'examen en cours de création
```bash
node Cli.js list-exam
```
###
> [!NOTE]
> Pour plus d'informations, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
###
6. Exporter un examen en cours de création
```bash
node Cli.js export-exam <nomDossier> <nomFichier>
```
###
> [!NOTE]
> Pour plus d'informations notamment concernant le nom du fichier, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
###
7. Générer un histogramme des types de question d'un fichier
```bash
node Cli.js generate-histogram <chemin du fichier>
```
###
> [!NOTE]
> Pour plus d'informations, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
 ###
8. Simuler un examen sur le terminal à partir d'un fichier GIFT
```bash
node Cli.js sim-exam <chemin du fichier>
```
###
> [!NOTE]
> Pour plus d'informations, référez-vous au Tip "Obtenir de l'aide sur une commande précise".
  


