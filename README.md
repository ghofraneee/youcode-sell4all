# Sell4All

Bonjour ! Ce dépôt rassemble mon travail réalisé dans le cadre du projet de sélection pour le parcours **Développement en Intelligence Artificielle de YouCode**.

##  Le Besoin (Pourquoi ce projet ?)

L'entreprise **Sell4All** vend des vêtements d'occasion en ligne. Après 6 mois d'activité, l'objectif est de préparer le terrain pour une future fonctionnalité d'IA : un système de recommandation automatique de produits. 

Avant de coder l'IA, il faut s'assurer que les bases de données sont saines. Mon rôle ici a été de nettoyer, qualifier et analyser le tout premier jeu de données de l'entreprise pour voir s'il tient la route.

---

##  Mon Journal de Bord (Déroulement sur 3 jours)

* **Jour 1 : Découverte & Setup**
    * Configuration de mon environnement de travail sur **VS Code** avec l'installation des extensions Python et Jupyter.
    * Chargement du fichier brut `dataset-sell4all.csv` et première inspection de sa structure (`df.info()`). C'est ici que j'ai audité la qualité globale des lignes et répondu aux questions techniques fondamentales.
* **Jour 2 : Statistiques & Visualisation**
    * Calcul des indicateurs clés (moyennes, médianes de l'âge et des dépenses).
    * Traitement de la question bonus (regroupement de l'âge médian par pays).
    * Création d'un graphique en barres avec **Matplotlib** pour visualiser la répartition géographique des dépenses moyennes.
* **Jour 3 : Nettoyage, Export & Documentation**
    * Tri sélectif : suppression des comptes doublons et élimination des profils ayant dépensé moins de 10 € (non représentatifs pour l'IA).
    * Filtrage des colonnes cibles demandées et export vers le fichier final propre `cleaned-dataset-sell4all.csv`.
    * Rédaction de ce fichier de documentation.

---

##  Les Fonctionnalités Développées

* **Audit de structure complet** intégré directement dans les cellules Markdown du Notebook.
* **Analyse descriptive** avec calcul automatisé des tendances centrales (Moyenne vs Médiane).
* **Graphique analytique** propre, trié et lisible représentant les dépenses moyennes par pays.
* **Pipeline de nettoyage de données** :
    * Suppression de 5 doublons stricts.
    * Suppression de 3 lignes d'achats inférieurs à 10 €.
    * *Résultat :* Le dataset passe de 505 lignes initiales à **497 lignes parfaitement exploitables**.
* **Export ciblé** contenant uniquement les colonnes critiques : `Country`, `Age`, `Gender`, `Customer spendings`.

---

##  Les Difficultés Rencontrées & Mes Solutions

* **Le problème du PATH Windows :** Au tout début, j'ai essayé de lancer Jupyter via l'invite de commandes classique, mais Windows ne trouvait pas la commande à cause de variables d'environnement mal configurées.
    * *Ma solution :* Au lieu de perdre des heures à bidouiller le PATH du système, j'ai décidé d'utiliser l'environnement de développement intégré de **VS Code**. En installant les extensions officielles *Python* et *Jupyter*, j'ai pu exécuter mon fichier `.ipynb` directement dans l'interface graphique de manière isolée et fluide.
* **L'erreur d'import de module dans le Notebook :** Après avoir installé `pandas` et `matplotlib`, mon Notebook continuait de me dire qu'ils étaient introuvables.
    * *Ma solution :* J'ai ouvert le terminal intégré de VS Code pour forcer l'installation sur le bon environnement global, puis j'ai tout simplement cliqué sur le bouton **"Restart"** du Kernel en haut à droite du Notebook pour rafraîchir l'environnement. Tout a fonctionné directement après.

---

##  Comment Lancer le Projet Chez Vous ?

### Prérequis
Avoir installé **Python** sur votre machine.

### Étape 1 : Installer les bibliothèques nécessaires
Ouvrez votre terminal et installez les dépendances avec cette commande :
```bash
pip install pandas matplotlib