# Projet étudiant : Automate

Ce dépôt présente un projet universitaire de programmation d'automates finis réalisé en Python dans le cadre du cursus de Licence d'Informatique à Sorbonne Université (Unité d'Enseignement de Mathématiques discrètes - LU2IN005), réalisé par Lisa Larive et Rayane Yousfi.

## 🚀 À propos du projet

Ce projet a pour objectif d'implémenter et de manipuler des structures de données et des algorithmes fondamentaux sur les **automates finis non déterministes et déterministes** vus en cours et en TD. Il permet de modéliser des automates, de gérer leurs états et transitions, et d'effectuer des opérations d'analyse et de manipulation de langages formels.

### Fonctionnalités principales

- **Structures de données orientées objet** : Gestion modulaire à l'aide des classes `State`, `Transition`, et `Automate` (héritant de `AutomateBase`).
- **Création et manipulation** : Initialisation d'automates à partir d'ensembles d'états, de transitions ou de fichiers textuels parsés.
- **Visualisation graphique** : Génération et affichage d'automates sous format visuel grâce à l'intégration de **Graphviz** (fichiers `.dot` et export en images).
- **Algorithmes fondamentaux** :
  - Calcul des fonctions de transition et des successeurs (`succElem`, `succ`).
  - Vérification de propriétés (complétude, déterminisme, acceptation de mots).
  - Complétion d'automates avec un état puits ($\bot$).

## 🛠️ Technologies utilisées

- **Python** (Programmation orientée objet, manipulation d'ensembles, expressions régulières avec `sp`).
- **Jupyter Notebook** (`Larive_Lisa_Rayane_Yousfi_maths_versionfinale.ipynb`) pour les TME et les tests unitaires.
- **Graphviz** pour le rendu visuel des graphes d'automates.
