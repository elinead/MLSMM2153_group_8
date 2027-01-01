# Projet Web Mining : Billboard Hot 100

Projet réalisé pour le cours MLSMM2153 Web Mining (UCLouvain, 2026-2027) par le groupe 8 : Eline Adam, Naïs Simond et Zélie Vandendaele.

## Question

> Peut-on mieux prédire si une chanson reste au moins 10 semaines dans le Billboard Hot 100 en ajoutant de l'information trouvée en ligne ?

Nous travaillons sur les 5 126 chansons entrées dans le classement entre 2010 et 2020, avec une ligne par chanson. La cible `target_10_weeks` vaut 1 si la chanson est restée au moins 10 semaines, et 0 sinon (44,7 % de 1).

Nous entraînons d'abord une baseline avec les variables de Kaggle, puis le même modèle avec les variables du web en plus.

## Contenu du dépôt

Tout le code est dans `Notebook.ipynb`, avec des commentaires et les résultats affichés. Les données ne sont pas dans le dépôt. Elles sont dans un dossier Google Drive partagé avec les professeurs (voir ci-dessous). Sans ce dossier, le notebook peut aussi les télécharger et les collecter lui-même.

## Sources

| Source | Utilisation | Accès |
|---|---|---|
| [Billboard Hot 100 Audio Features](https://www.kaggle.com/datasets/thedevastator/billboard-hot-100-audio-features) (Kaggle) | classement et caractéristiques audio Spotify | téléchargement automatique avec `kagglehub` |
| [LRCLIB](https://lrclib.net/docs) | paroles des chansons | API, sans clé |
| [Wikipédia en anglais](https://www.mediawiki.org/wiki/API:Main_page) | pages des artistes et liens entre elles | API, sans clé |

Une page Wikipédia actuelle parle déjà du succès de l'artiste. Pour éviter cette fuite d'information, nous prenons la version de la page au 1er janvier de l'année où la chanson entre dans le classement.

## Reproduire les analyses

### 1. Récupérer les données

1. Se connecter à Google et ouvrir [notre dossier Drive partagé `Projet_WebMining`](https://drive.google.com/drive/folders/1Azywk64MDZkY_tEG1FBE9BwYZQCrzPsw).
2. Télécharger le dossier (clic droit > Télécharger), puis le décompresser.
3. Déposer le dossier `Projet_WebMining` dans son propre Drive, directement dans « Mon Drive » et sans changer son nom. Les fichiers doivent se trouver dans `Mon Drive/Projet_WebMining/data/`.

Le notebook retrouve alors les paroles et les pages Wikipédia déjà collectées, et ne refait pas la collecte.

### 2. Lancer le notebook dans Google Colab

1. Ouvrir [le notebook dans Colab](https://colab.research.google.com/github/elinead/MLSMM2153_group_8/blob/main/Notebook.ipynb), avec le même compte Google.
2. Choisir un GPU : Exécution > Modifier le type d'exécution > T4 GPU.
3. Dans la partie 2b, remplacer l'adresse e-mail de `USER_AGENT` par la sienne, car Wikipédia demande de pouvoir identifier l'auteur des requêtes.
4. Lancer toutes les cellules : Exécution > Tout exécuter.
5. Accepter l'accès à Google Drive quand Colab le demande.

### Refaire la collecte depuis zéro

Sans les fichiers du Drive, le notebook télécharge les données de Kaggle et refait toute la collecte. Il fait une pause après chaque requête pour ne pas surcharger les sites. La collecte des paroles prend donc au moins 1 h 25 (5 126 chansons, 1 seconde de pause par requête). Celle de Wikipédia prend au moins 40 minutes, avec deux requêtes pour chacun des 2 416 couples artiste-année.

Si la collecte s'arrête, il suffit de relancer le notebook : elle reprend là où elle s'était arrêtée.

## Étapes du notebook

1. Nettoyage des données : choix des chansons, création de la cible, jointure avec les caractéristiques audio.
2. Collecte web : paroles sur LRCLIB et pages Wikipédia des artistes.
3. Variables issues du web : sentiment, TF-IDF, Doc2Vec, BERT (dont un fine-tuning) et mesures du graphe des artistes.
4. Variables de la baseline : genres, collaborations, mois d'entrée, passé de l'artiste, titres entrés la même semaine.
5. Baseline et modèles enrichis : protocole, réglage, comparaison finale et importance des variables.
6. Visualisations : matrice de confusion et corrélations.

## Fichiers du dossier `data/`

| Fichier | Contenu |
|---|---|
| `Hot Stuff.csv`, `Hot 100 Audio Features.csv` | fichiers de Kaggle |
| `data.csv` | tableau nettoyé, une ligne par chanson |
| `scraped/lyrics_lrclib.jsonl` | paroles |
| `wikipedia.csv` | texte et liens des pages Wikipédia |
| `results/` | chiffres de couverture et échantillons à contrôler à la main |
| `gephi/` | graphe de 2017, à ouvrir dans Gephi (`graph_2017.gml`) |

Pour refaire la figure du rapport, ouvrir `graph_2017.gml` dans Gephi et garder la plus grande composante. La taille des nœuds dépend du PageRank et leur couleur de la communauté (modularité).

## Protocole

Tous les modèles sont des régressions logistiques avec le même prétraitement. Seules les variables changent de l'un à l'autre.

Nous entraînons sur les chansons de 2010 à 2017 (3 325) et nous testons sur celles de 2018 à 2020 (1 801). Le paramètre `C` est choisi par validation croisée temporelle (`TimeSeriesSplit`, 5 blocs), uniquement sur l'entraînement. La métrique est l'AUC.

## Résultats

| Modèle | AUC validation croisée (2010-2017) | AUC test (2018-2020) |
|---|---|---|
| Baseline | 0,718 | 0,774 |
| + sentiment | 0,719 | 0,777 |
| + TF-IDF | 0,719 | 0,776 |
| + Doc2Vec | 0,719 | 0,780 |
| + BERT (SBERT) | 0,696 | 0,749 |
| + graphe | 0,719 | 0,778 |
| + tout | 0,720 | 0,781 |

Les variables du web améliorent très peu la prédiction. Le modèle « + tout » réunit le sentiment, le graphe et le meilleur bloc de paroles en validation croisée, qui est ici la simple présence de paroles (`has_lyrics`).

Les résultats peuvent changer légèrement d'une exécution à l'autre, car LRCLIB et Wikipédia évoluent et le fine-tuning de BERT ne donne pas toujours exactement la même AUC.
