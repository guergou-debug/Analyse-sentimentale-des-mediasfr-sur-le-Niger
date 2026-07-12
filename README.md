# Analyse Comparative du Discours Médiatique face aux Ruptures Politiques au Niger

## 📌 Présentation du Projet
Ce projet de *text mining* et d'analyse quantitative de données textuelles examine le traitement médiatique de la situation politique au Niger par les principaux journaux français (dont *Le Figaro*, *Le Monde*, etc.). L'objectif est de mesurer scientifiquement s'il existe un changement structurel de sémantique et une hostilité ou un durcissement du ton lors du passage du **Régime de Mohamed Bazoum** au **Régime Actuel (Transition / CNSP)** suite au coup d'État du 26 juillet 2023.

Le projet adopte une approche itérative rigoureuse, allant de la collecte et de l'extraction de données brutes à la modélisation statistique avancée (Lexique de polarité sur-mesure, analyse de réseaux de co-occurrences et décomposition factorielle).

---

## 🛠️ Stack Technique & Outils
*   **Langage :** Python 3.13
*   **Traitement de Données & NLP :** `pandas`, `numpy`, `scikit-learn` (`CountVectorizer`, `TfidfVectorizer`, `TruncatedSVD`)
*   **Analyse de Graphiques & Réseaux :** `networkx`, `matplotlib`, `seaborn`, `wordcloud`
*   **Environnement :** Jupyter Notebooks

---

## 📁 Structure du Projet
```text
├── data/
│   ├── raw/           # Articles bruts au format .txt (NOMJOURNAL_AAAA-MM-JJ_ID.txt)
│   └── processed/     # Base de données finale consolidée et nettoyée (.csv)
├── notebooks/
|__ outputs/           # contient les figures/resulats de l'analyse         
│   ├── 1_data_extraction.ipynb    # Extraction dynamique des métadonnées et parsing
│   ├── 2_preprocessing.ipynb       # Tokenisation, lemmatisation et suppression du bruit
│   ├── 3_sentiment_analysis.ipynb  # Calcul du score sémantique via lexique personnalisé
│   └── 4_visualization.ipynb       # Génération des rendus analytiques avancés
└── README.md
```
## ⚙️ Pipeline d'Analyse (Notebooks)
1. Extraction et Structuration (1_data_processing.ipynb)
Le pipeline lit dynamiquement les fichiers .txt du dossier raw. Une fonction de parsing avancée utilise des expressions régulières (Regex) pour extraire automatiquement :

La date de publication.

Le journal émetteur (identification automatique des entités : Le Monde, Le Figaro, etc.).

L'auteur de l'article.

Le régime politique associé (classification temporelle stricte par rapport à la date de rupture du 26 juillet 2023).

2. Filtrage Sémantique et Traitement du Bruit (2_text_cleaning.ipynb)
Pour éviter la saturation des analyses par des termes génériques, une liste de mots vides (stop words) étendue et contextualisée au contexte sahélien a été implémentée de manière itérative. Sont ainsi exclus :

Les verbes béquilles (être, avoir, faire...).

Les marqueurs temporels résiduels (dimanche, dernier, mois...).

La géographie évidente s'agissant du Sahel (Mali, Burkina, Faso, Niamey...).

3. Modélisation du Sentiment sur-mesure (3_sentiment_analysis.ipynb)
Pour s'affranchir des biais des boîtes noires de NLP classiques, le score de sentiment est calculé à l'aide d'un dictionnaire de polarité lexical personnalisé adapté aux dynamiques politiques régionales :

Pôle Négatif (Crise/Instabilité) : putsch, junte, sanction, embargo, attaque, tension...

Pôle Positif (Stabilité/Coopération) : partenariat, démocratie, accord, développement, légitime...
Le score final est normalisé par article selon sa densité textuelle (fréquence relative des mots chargés sur la longueur totale).

4. Visualisations Statistiques Avancées (4_visualization.ipynb)
Le dernier module génère quatre types de livrables graphiques pour appuyer les conclusions de la recherche :

Boxplots Comparatifs : Analyse distributionnelle des scores de sentiment par régime et par journal.

Double Barplots de Fréquence : Confrontation directe des 15 mots-clés dominants de chaque période.

Nuages de Mots (Word Clouds) : Empreintes sémantiques croisées mettant en évidence le glissement lexical.

Graphe de Co-occurrence (Analyse de Réseau) : Cartographie relationnelle (networkx) révélant la structure narrative et l'association des mots sous le régime de la Transition.

## 🚀 Installation et Utilisation
1. Cloner le projet et s'assurer que les articles .txt sont correctement placés dans data/raw/.

2. Installer les dépendances requises via votre gestionnaire de paquets :
```bash
pip install pandas numpy scikit-learn networkx matplotlib seaborn wordcloud
```
3. Exécuter les notebooks dans l'ordre chronologique (1 à 4) pour reconstruire l'ensemble de l'analyse et générer les graphiques.
