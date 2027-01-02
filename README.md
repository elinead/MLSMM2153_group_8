# Projet Web Mining : Billboard Hot 100

Projet réalisé pour le cours MLSMM2153 Web Mining (UCLouvain, 2026-2027) par le groupe 8 : Eline Adam, Naïs Simond et Zélie Vandendaele.

## Question

> Peut-on mieux prédire si une chanson reste au moins 10 semaines dans le Billboard Hot 100 en ajoutant de l'information trouvée en ligne ?

Nous travaillons sur les 5 126 chansons entrées dans le classement entre 2010 et 2020, avec une ligne par chanson. La cible `target_10_weeks` vaut 1 si la chanson est restée au moins 10 semaines, et 0 sinon (44,7 % de 1).

Nous entraînons d'abord une baseline avec les variables de Kaggle, puis le même modèle avec les variables du web en plus.

## Contenu du dépôt

Tout le code est dans `Notebook.ipynb`, avec des commentaires. Les résultats s'affichent quand on exécute le notebook ; les principaux sont repris à la fin de ce README.

Les données ne sont pas dans le dépôt, car elles contiennent des paroles protégées par le droit d'auteur. Elles sont dans un fichier `data.zip` à télécharger (voir ci-dessous). Sans ce fichier, le notebook peut aussi les télécharger et les collecter lui-même.

## Sources

| Source | Utilisation | Accès |
|---|---|---|
| [Billboard Hot 100 Audio Features](https://www.kaggle.com/datasets/thedevastator/billboard-hot-100-audio-features) (Kaggle) | classement et caractéristiques audio Spotify | téléchargement automatique avec `kagglehub` |
| [LRCLIB](https://lrclib.net/docs) | paroles des chansons | API, sans clé |
| [Wikipédia en anglais](https://www.mediawiki.org/wiki/API:Main_page) | pages des artistes et liens entre elles | API, sans clé |

Une page Wikipédia actuelle parle déjà du succès de l'artiste. Pour éviter cette fuite d'information, nous prenons la version de la page au 1er janvier de l'année où la chanson entre dans le classement.

## Reproduire les analyses

Il faut :

- une adresse UCLouvain, pour télécharger les données sur OneDrive ;
- un compte Google, pour utiliser Google Colab et Google Drive. N'importe lequel convient : il n'a pas besoin d'être lié à l'adresse UCLouvain.

### 1. Préparer un dossier sur son ordinateur

1. Créer un dossier nommé `Projet_WebMining_2026-2027_Groupe8`, par exemple sur le Bureau.
2. Ouvrir [data.zip sur OneDrive](https://uclouvain-my.sharepoint.com/:u:/g/personal/nais_simond_student_uclouvain_be/IQAXzp79SSmXRKTl2db_jSHqAaS3MzRpez9GIVP7Gp7rawY?e=dtGawl) et se connecter avec son adresse UCLouvain.
3. Cliquer sur « Télécharger », puis déplacer `data.zip` dans ce dossier, **sans le décompresser**.

Le dossier doit contenir :

```
Projet_WebMining_2026-2027_Groupe8/
└── data.zip
```

Sur Mac, Safari peut décompresser le fichier automatiquement. Dans ce cas, faire un clic droit sur le dossier `data` > Compresser, pour retrouver un fichier `data.zip`.

Il n'est pas nécessaire de télécharger le notebook : il s'ouvre directement dans Colab à l'étape suivante.

### 2. Lancer le notebook dans Google Colab (conseillé)

1. Ouvrir [le notebook dans Colab](https://colab.research.google.com/github/elinead/MLSMM2153_group_8/blob/main/Notebook.ipynb) et se connecter à son compte Google.
2. Choisir un GPU : Exécution > Modifier le type d'exécution > T4 GPU > Enregistrer.
3. Lancer toutes les cellules : Exécution > Tout exécuter. Si Colab affiche un avertissement parce que le notebook vient de GitHub, choisir « Exécuter quand même ».
4. Accepter l'accès à Google Drive, en laissant toutes les cases cochées. Le notebook crée un dossier `Projet_WebMining` dans « Mon Drive » pour y ranger les données. Il n'y a rien à y déposer soi-même.
5. Sous la deuxième cellule de code, quand le message « Choisissez le fichier data.zip » apparaît, cliquer sur le bouton et sélectionner `data.zip` dans le dossier `Projet_WebMining_2026-2027_Groupe8`. Le notebook attend ce fichier avant de continuer.
6. Attendre la fin de l'import. Ces deux lignes doivent s'afficher :

```
data/wikipedia.csv : trouvé
data/scraped/lyrics_lrclib.jsonl : trouvé
```

Le reste du notebook s'exécute ensuite tout seul. Il retrouve les paroles et les pages Wikipédia déjà collectées, et ne refait pas la collecte. L'import n'est à faire qu'une fois : les données restent dans le Drive pour les exécutions suivantes.

Facultatif : dans la partie 2b, on peut remplacer l'adresse e-mail de `USER_AGENT` par la sienne avant de lancer les cellules, car Wikipédia demande de pouvoir identifier l'auteur des requêtes. Même avec `data.zip`, le notebook envoie encore quelques requêtes à Wikipédia.

Pour garder une copie du notebook avec ses résultats : Fichier > Enregistrer une copie dans Drive.

### En cas de problème

| Problème | Solution |
|---|---|
| Une ligne affiche « absent » | Arrêter l'exécution, puis relancer la deuxième cellule de code avec le bon fichier `data.zip`. Sinon, la collecte recommence depuis zéro. |
| Le lien OneDrive refuse l'accès | Vérifier que l'on est connecté avec son adresse UCLouvain, et pas avec un compte Microsoft personnel. |
| L'accès à Google Drive échoue | Relancer la première cellule de code et laisser toutes les cases cochées. |
| Le notebook est très lent | Vérifier que le GPU est activé (point 2), puis relancer toutes les cellules. |
| La session Colab s'est arrêtée | Relancer toutes les cellules. `data.zip` n'est pas redemandé, car les données sont déjà dans le Drive. |

### Autre possibilité : en local

1. Créer un dossier nommé `Projet_WebMining_2026-2027_Groupe8` sur son ordinateur, s'il n'existe pas encore.
2. Télécharger le notebook : sur la page d'accueil du dépôt (sur github.com), cliquer sur le bouton vert « Code », puis sur « Download ZIP ». Décompresser le fichier obtenu et placer `Notebook.ipynb` dans le dossier.
3. Télécharger `data.zip` depuis OneDrive, comme expliqué au [point 1](#1-préparer-un-dossier-sur-son-ordinateur), et le placer dans le même dossier.
4. Décompresser `data.zip` dans ce dossier. On doit obtenir :

```
Projet_WebMining_2026-2027_Groupe8/
├── Notebook.ipynb
└── data/
    ├── wikipedia.csv
    ├── scraped/
    └── ...
```

5. Avec Python 3.12, ouvrir un terminal dans ce dossier et lancer :

```bash
pip install jupyter pandas numpy scipy matplotlib scikit-learn kagglehub requests beautifulsoup4 nltk gensim sentence-transformers transformers datasets accelerate torch scikit-network
jupyter notebook Notebook.ipynb
```

6. Lancer les cellules dans l'ordre. Sans GPU, l'analyse de sentiment et les modèles BERT sont beaucoup plus lents.

### Refaire la collecte depuis zéro

Sans `data.zip`, le notebook télécharge les données de Kaggle et refait toute la collecte. Dans Colab, cliquer sur « Annuler » quand le notebook demande le fichier.

Avant de commencer, remplacer l'adresse e-mail de `USER_AGENT` (partie 2b) par la sienne, car Wikipédia demande de pouvoir identifier l'auteur des requêtes.

Le notebook fait une pause après chaque requête pour ne pas surcharger les sites. La collecte des paroles prend donc au moins 1 h 25 (5 126 chansons, 1 seconde de pause par requête). Celle de Wikipédia prend au moins 40 minutes, avec deux requêtes pour chacun des 2 416 couples artiste-année.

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
| `results/` | chiffres de couverture et échantillons contrôlés à la main |
| `gephi/` | graphe de 2017, à ouvrir dans Gephi (`graph_2017.gml`) |

Pour refaire la figure du rapport, ouvrir `graph_2017.gml` dans Gephi et garder la plus grande composante. La taille des nœuds dépend du PageRank et leur couleur de la communauté (modularité).

## Protocole

Tous les modèles du tableau ci-dessous sont des régressions logistiques avec le même prétraitement. Seules les variables changent de l'un à l'autre.

Nous entraînons sur les chansons de 2010 à 2017 (3 325) et nous testons sur celles de 2018 à 2020 (1 801). Le paramètre `C` est choisi par validation croisée temporelle (`TimeSeriesSplit`, 5 blocs), uniquement sur l'entraînement. La métrique est l'AUC.

## Résultats

| Modèle | AUC validation croisée (2010-2017) | AUC test (2018-2020) |
|---|---:|---:|
| Baseline | 0,718 | 0,774 |
| + sentiment | 0,719 | 0,777 |
| + TF-IDF | 0,719 | 0,776 |
| + Doc2Vec | 0,719 | 0,780 |
| + BERT (SBERT) | 0,696 | 0,749 |
| + graphe | 0,719 | 0,778 |
| + tout | 0,720 | 0,781 |

Les variables du web améliorent très peu la prédiction. Le modèle « + tout » réunit le sentiment, le graphe et le meilleur bloc de paroles en validation croisée, qui est ici la simple présence de paroles (`has_lyrics`).

Avec `data.zip`, une nouvelle exécution complète a redonné les mêmes valeurs pour ce tableau. Seul le fine-tuning de BERT, évalué à part, change légèrement d'une exécution à l'autre (AUC test de 0,622, puis de 0,613). Si la collecte est refaite, les résultats peuvent aussi changer un peu, car LRCLIB et Wikipédia évoluent.
