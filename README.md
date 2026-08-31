# projet_automate

# Projet étudiant : Analyseur d'université

Ce dépôt présente un projet universitaire de programmation d'automates finis réalisé en Python dans le cadre du cursus de Licence d'Informatique à Sorbonne Université (Unité d'Enseignement de Mathématiques discrètes - LU2IN005).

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

## 🧩 Exemple d'automate analysé

Le projet intègre des outils de représentation graphique pour valider le comportement des automates. Voici un exemple de structure d'automate traité par le programme :

```dot
digraph a {
 rankdir=LR
0[ label ="0", color=red ];
0 -> 1 [ label = "a" ];
1[ label ="1",];
1 -> 2 [ label = "b" ];
1 -> 3 [ label = "b" ];
2[ label ="2",];
3[ label ="3", color=red ];
3 -> 3 [ label = "a" ];
3 -> 4 [ label = "a, b" ];
4[ label ="4",];
4 -> 5 [ label = "a, b" ];
5[ label ="5",peripheries=2 ];
5 -> 3 [ label = "a" ];
5 -> 4 [ label = "b" ];
}
```

## 🛠️ Technologies utilisées

- **Python** (Programmation orientée objet, manipulation d'ensembles, expressions régulières avec `sp`).
- **Jupyter Notebook** (`automate_etudiant.ipynb`) pour les TME et les tests unitaires.
- **Graphviz** pour le rendu visuel des graphes d'automates.
