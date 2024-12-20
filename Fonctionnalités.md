# Fonctionnalités 
Voici les différentes fonctionnalités (SMART) du programme : 

### Importation des fichiers CSV
- Permettre l'importation de plusieurs fichiers CSV pour les fusionner en une base de données unique
- Vérification des formats et des colonnes pour éviter les erreurs dans la base de données
- Message d'erreur si des fichiers sont mal structurés ou corrompus

### Recherche rapide dans l'inventaire 
- Critères de recherche : Nom du produit, prix ou catégorie
- Affichage sous forme de tableau avec la possibilité de sauvegarder les résultats dans un fichier
- Recherche insensible à la casse pour plus de facilité

### Génération d'un rapport récapitulatif
- Vue d'ensemble sur les stocks et le nombre d'articles
- Inclure des options de tri et de filtrage pour les rapports (ex : uniquement par catégorie)
- Rapport dans un fichier exporté CSV avec toutes les informations demandées
- Affichage de la confirmation et du chemin du fichier exporté

### Mise à jour et modification des données
- Possibilité de mettre à jour la base de données en faisant des modifications (ajout, modification, suppression)
- Mise à jour instantanée de la base de données consolidées
- Message de confirmation ou d'erreur si le produit n'existe pas

### Exportation et sauvegarde
- Exporter toute la base consolidée ou uniquement un sous ensemble filtré sous format CSV
- Vérification que le fichier ne contient pas d'erreur 

### Gestion des erreurs et validation
- Vérification que les fichiers CSV possèdent bien les colonnes obligatoires (nom, quantité, prix, catégorie)
- Vérification du format des données
- Gestion des doublons
