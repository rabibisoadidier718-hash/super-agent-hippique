# Super Agent Hippique

Analyse statistique des courses hippiques, sans clé API. Un seul fichier : `index.html`.

## Lancer
- Ouvrir `index.html` dans un navigateur, ou activer GitHub Pages (Settings > Pages > Deploy from a branch > main / root).

## Installer comme application
GitHub Pages doit être activé. Ouvrir l'adresse du site dans Chrome, puis « Installer l'application » (ou menu ⋮ > Ajouter à l'écran d'accueil). Sur iPhone : Safari > Partager > Sur l'écran d'accueil.

## Utiliser
1. Créer une course, puis saisir les partants ou importer un CSV.
2. Lire l'analyse et les paris.
3. Enregistrer la prédiction avant le départ, puis saisir l'arrivée dans Bilan.

## Importer toute la journée
Dans « Courses », un seul CSV avec l'en-tête :
`date;heure;reunion;course;hippodrome;discipline;longueur;num;nom;musique;cote`

## Format CSV d'une course
`num;nom;musique;cote;jockey;entraineur;poids;corde;distance;terrain;hippodrome;ferrure;gains;jours;np`

## Limites
- Aucune collecte automatique des programmes ni des résultats.
- Les pondérations sont des choix de départ, non validés sur des données réelles.
- Aucun gain n'est garanti.

