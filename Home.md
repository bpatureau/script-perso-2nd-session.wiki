Fonctionnalités principales
1. Fusionner plusieurs fichiers CSV (--combine)

Objectif : Regrouper tous les fichiers CSV d’un dossier en un seul fichier consolidé.
Description SMART :

Spécifique : Le programme parcourt tous les fichiers .csv dans un dossier donné et les fusionne dans un fichier unique. Chaque ligne de CSV est enrichie par une colonne supplémentaire Secteur correspondant au nom du fichier d’origine.

Mesurable : Le succès est mesuré par la création effective du fichier fichier_combine.csv (ou le nom choisi par l’utilisateur).

Atteignable : Le script utilise les modules standard de Python (csv, pathlib) pour traiter les fichiers de manière fiable.

Réaliste : Fonctionne avec un nombre arbitraire de fichiers CSV, tant que leur format est compatible (colonnes similaires).

Temporel : Le temps d’exécution dépend du nombre de fichiers et du volume de données, mais le processus est instantané pour des dossiers standards (<100 fichiers, <50 000 lignes par fichier).

Exemple d’utilisation :

python stock_manager.py --combine --input_dir ./stocks --output_file stock_fusion.csv

2. Rechercher une valeur dans un CSV (--search)

Objectif : Identifier rapidement les lignes correspondant à un critère spécifique dans un fichier CSV.
Description SMART :

Spécifique : L’utilisateur peut rechercher une valeur dans une colonne spécifique ou dans l’ensemble du fichier.

Mesurable : Le programme retourne toutes les lignes correspondant à la recherche ou un message “Aucun résultat trouvé”.

Atteignable : La recherche est insensible à la casse et peut être appliquée sur n’importe quelle colonne existante.

Réaliste : Fonctionne sur des fichiers CSV fusionnés ou individuels.

Temporel : Instantané sur des fichiers standards, quelques secondes pour des fichiers très volumineux (>100 000 lignes).

Exemple d’utilisation :

python stock_manager.py --search --search_file stock_fusion.csv --value "Ordinateur" --field "Produit"

3. Générer un rapport de stock (report)

Objectif : Calculer et synthétiser la quantité totale et la valeur totale des produits.
Description SMART :

Spécifique : Le rapport additionne la colonne quantité et multiplie par la colonne prix unitaire pour obtenir la valeur totale.

Mesurable : Le programme crée un fichier CSV rapport_stock_YYYY-MM-DD.csv contenant les totaux.

Atteignable : Les colonnes attendues sont quantité et prix unitaire. Les erreurs de conversion sont ignorées pour ne pas bloquer l’exécution.

Réaliste : Convient aux fichiers de stock courants, avec ou sans fusion préalable.

Temporel : Rapport généré en quelques secondes pour des fichiers standards.

Exemple d’utilisation :

python stock_manager.py --combine --input_dir ./stocks --output_file stock_fusion.csv
# Le rapport est automatiquement généré après la fusion

4. Ergonomie et flexibilité

Supporte les fichiers CSV encodés en UTF-8 ou UTF-8-sig (Excel Windows).

Détecte automatiquement l’absence de fichiers ou de colonnes et affiche des messages clairs d’erreur.

Les fichiers de sortie sont horodatés pour éviter les conflits de noms.
