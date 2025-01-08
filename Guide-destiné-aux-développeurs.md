Collecte des informations sur l’espace de travail

Voici une proposition de guide développeur pour le wiki GitHub :

# Guide Développeur

## Architecture du projet

### Structure des dossiers
```plaintext
.
├── composants/          # Classes principales
├── parser/             # Parseur GIFT
├── examens/            # Examens générés
├── graphiques/         # Graphiques générés
├── spec/               # Tests unitaires
├── temp/               # Fichiers temporaires
└── VCardGeneree/       # VCards générées
```

### Composants principaux

#### Classes métier

- [VCardGenerateur](../blob/main/composants/VCardGenerateur.js) : Gestion de la génération des VCards
- [CollectionQuestion](../blob/main/composants/CollectionQuestion.js) : Gestion des collections de questions
- [Question](../blob/main/composants/Question.js) : Modélisation d'une question
- [StatsGenerateur](../blob/main/composants/StatsGenerateur.js) : Génération des graphiques statistiques

#### Parser

- [GiftParser](../blob/main/parser/GiftParser.js) : Parse les fichiers au format GIFT

#### Interface CLI

- [Cli.js](../blob/main/Cli.js) : Point d'entrée, gère les commandes utilisateur

## Tests

Les tests unitaires sont écrits avec Jasmine et se trouvent dans le dossier [spec](../blob/main/spec)


. Pour lancer les tests :

```bash
npm test
```

## Pistes d'évolution

### Court terme

1. Améliorer la validation des entrées
2. Ajouter plus de tests unitaires
3. Optimiser les performances du parseur
4. Améliorer la gestion des erreurs
5. Assurer un temps de réponse rapide pour les opérations de recherche et de génération de fichiers

### Moyen terme

1. Supporter plus de formats de fichiers (ex: XML, JSON)
2. Ajouter une interface web
3. Implémenter une base de données
4. Ajouter des fonctionnalités de collaboration

### Long terme

1. Intégration avec des LMS (Moodle)

## Bonnes pratiques

1. Suivre les conventions de nommage existantes
2. Documenter les nouvelles fonctionnalités
3. Écrire des tests unitaires

## Points d'attention

- [La validation des entrées dans VCardGenerateur](../blob/main/composants/VCardGenerateur.js)
- [La gestion de la mémoire dans le parser](../blob/main/parser/GiftParser.js)
- Les chemins de fichiers cross-platform
- La rétrocompatibilité du format GIFT

## Documentation technique

Pour plus de détails sur l'implémentation, consulter les commentaires dans le code source.
