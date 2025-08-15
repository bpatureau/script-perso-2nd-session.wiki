# Gestionnaire CSV de Stock – Documentation des fonctionnalités

## Présentation
Ce programme est un outil de gestion et d’analyse des fichiers CSV de stocks, développé en Python.  
Il permet de :
- Fusionner plusieurs fichiers CSV en un seul fichier consolidé
- Rechercher des informations spécifiques dans un CSV
- Générer un rapport synthétique des stocks avec quantités et valeur totale  

L’outil s’utilise en ligne de commande via différents arguments pour automatiser les tâches courantes de gestion de stock.  

## Fonctionnalités principales

### 1. Fusionner plusieurs fichiers CSV (--combine)
Objectif : Regrouper tous les fichiers CSV d’un dossier en un seul fichier consolidé.  

Description SMART :
- Spécifique : Le programme parcourt tous les fichiers .csv dans un dossier donné et les fusionne dans un fichier unique. Chaque ligne est enrichie par une colonne Secteur correspondant au nom du fichier d’origine.
- Mesurable : Création effective du fichier choisi par l’utilisateur.
- Atteignable : Utilise les modules Python standards pour traiter les fichiers de manière fiable.
- Réaliste : Fonctionne avec un nombre arbitraire de fichiers CSV, à condition que leurs colonnes soient compatibles.
- Temporel : Instantané pour des dossiers standards (<100 fichiers, <50 000 lignes par fichier).

Exemple d’utilisation :  
`python stock_manager.py --combine --input_dir ./stocks --output_file stock_fusion.csv`

### 2. Rechercher une valeur dans un CSV (--search)
Objectif : Identifier rapidement les lignes correspondant à un critère spécifique dans un fichier CSV.

Description SMART :
- Spécifique : Permet de rechercher une valeur dans une colonne donnée ou dans toutes les colonnes d’un fichier CSV.  
- Mesurable : Affiche toutes les lignes correspondant à la recherche ou un message “Aucun résultat trouvé”.  
- Atteignable : Recherche insensible à la casse, fonctionne sur n’importe quelle colonne existante.  
- Réaliste : Peut être utilisé sur des fichiers fusionnés ou individuels, peu importe le nombre de lignes.  
- Temporel : Résultats instantanés pour des fichiers standards, quelques secondes pour fichiers volumineux (>100 000 lignes).

Exemples d’utilisation :  
Rechercher un produit spécifique dans une colonne :  
`python stock_manager.py --search --search_file stock_fusion.csv --value "Ordinateur" --field "Produit"  `
Rechercher une valeur dans toutes les colonnes :  
`python stock_manager.py --search --search_file stock_fusion.csv --value "Clavier"`

Fonctionnalités associées :
- Possibilité de spécifier la colonne (--field) ou de rechercher dans tout le fichier si aucune colonne n’est indiquée.
- Recherche insensible à la casse.
- Affichage direct des lignes correspondantes dans le terminal.

### 3. Générer un rapport de stock (report)
Objectif : Calculer et synthétiser la quantité totale et la valeur totale des produits présents dans un fichier CSV.

Description SMART :
- Spécifique : Additionne la colonne quantité et multiplie chaque ligne par le prix unitaire pour obtenir la valeur totale des stocks.  
- Mesurable : Crée un fichier de rapport horodaté contenant deux colonnes : Quantity et Total Value (€).  
- Atteignable : Fonctionne même si certaines lignes contiennent des valeurs invalides, celles-ci sont ignorées.  
- Réaliste : Adapté aux fichiers de stock standards, qu’ils soient fusionnés ou non.  
- Temporel : Génération instantanée pour des fichiers classiques, quelques secondes pour des fichiers très volumineux.

Exemples d’utilisation :  
Générer un rapport après la fusion de fichiers :  
`python stock_manager.py --combine --input_dir ./stocks --output_file stock_fusion.csv ` 
Le rapport est automatiquement généré après la fusion.

Consulter le rapport généré :  
`rapport_stock_YYYY-MM-DD.csv  `
Le fichier contient deux colonnes : Quantity et Total Value (€).

Fonctionnalités associées :
- Calcul automatique de la quantité totale et de la valeur totale du stock.
- Création d’un fichier CSV horodaté pour éviter les conflits avec les rapports précédents.
- Gestion des erreurs dans les colonnes quantité ou prix unitaire sans bloquer le processus.

### 4. Ergonomie et flexibilité
Objectif : Offrir une utilisation simple et fiable du programme, adaptée à différents environnements et formats de fichiers CSV.

Description SMART :
- Spécifique : Supporte plusieurs encodages pour assurer la compatibilité avec Excel sous Windows et autres systèmes.  
- Mesurable : Affiche des messages clairs en cas d’erreurs (fichier manquant, colonne inexistante, absence de fichiers CSV dans le dossier).  
- Atteignable : Fonctionne sur Windows, Linux et macOS, sans dépendances externes autres que Python standard.  
- Réaliste : Peut traiter un grand nombre de fichiers et lignes de manière fluide, tant que les fichiers respectent le format attendu.  
- Temporel : Temps de réponse rapide, affichage instantané des erreurs et des résultats de recherche.

Fonctionnalités associées :
- Détection automatique de l’absence de fichiers CSV dans le dossier.
- Messages d’erreur explicites pour guider l’utilisateur.
- Gestion automatique de l’historique des rapports via un horodatage dans le nom du fichier.
- Compatible avec des flux de travail automatisés ou des scripts planifiés.

### 5. Exemple de workflow complet
Objectif : Illustrer l’utilisation combinée des différentes fonctionnalités pour la gestion quotidienne des stocks.

Étapes :
1. Fusionner tous les fichiers CSV d’un dossier :  
`python stock_manager.py --combine --input_dir ./stocks --output_file stock_fusion.csv ` 
Tous les fichiers CSV du dossier ./stocks sont consolidés dans stock_fusion.csv.  
Chaque ligne inclut la colonne Secteur correspondant au nom du fichier d’origine.  
Le rapport de stock est automatiquement généré après la fusion.

2. Rechercher un produit spécifique dans le fichier fusionné :  
`python stock_manager.py --search --search_file stock_fusion.csv --value "Clavier" --field "Produit" ` 
Permet de localiser rapidement toutes les occurrences d’un produit précis.  
Si aucune ligne ne correspond, le programme affiche “Aucun résultat trouvé”.

3. Consulter le rapport de stock généré :  
`rapport_stock_YYYY-MM-DD.csv  `
Le fichier contient deux colonnes : Quantity et Total Value (€).  
Permet d’avoir une vue synthétique immédiate du stock total et de sa valeur.

Avantages de ce workflow :
- Automatisation de la consolidation et du reporting.
- Recherche rapide et ciblée dans les fichiers fusionnés.
- Gestion des fichiers horodatés pour garder un historique clair et organisé.
- Adapté aux routines quotidiennes ou hebdomadaires de gestion de stock.


