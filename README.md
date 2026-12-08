# MLSMM2153_group_8
Projet de Web Mining : Billboard Hot weekly charts

**Projet Web Mining : Billboard Hot 100**

Projet de groupe du cours MLSMM2153 Web Mining (2026-2027).

**Question**
>Peut-on prédire si une chanson va rester au moins 10 semaines dans le Billboard Hot 100 ?
Une ligne = une chanson, entrée dans le classement entre 2010 et 2020 (5 126 chansons).

>Cible : cible_10_semaines = 1 si la chanson est restée au moins 10 semaines, sinon 0 (45 % de 1).

**Données**
>Dataset Kaggle : Billboard Hot 100 Audio Features
Les fichiers ne sont pas dans le repo. Pour lancer le code :
Téléchargez le dataset sur Kaggle.
Mettez Hot Stuff.csv et Hot 100 Audio Features.csv dans un dossier data/ à la racine du repo.

**Plan du projet**
1. Exploration et nettoyage des données (nettoyage_billboard.ipynb)
2. Modèle de base (baseline) avec les caractéristiques audio
3. Enrichissement par scraping web (Wikipedia, Genius)
4. Text mining (TF-IDF, Doc2Vec, BERT)
5. Analyse de graphe des featurings (PageRank, Gephi)
6. Comparaison des modèles à protocole égal
7. Rapport

   
**Groupe**
Eline Adam
Naïs Simond
Zélie Vandendaele
