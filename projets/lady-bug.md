# IA qui joue à Lady Bug

Le jeu d'arcade *Lady Bug* recréé en Python, avec un algorithme génétique qui apprend à y jouer.

**Technologies** : Python, Tkinter, NumPy, PyGAD  
**Contexte** : projet réalisé à TELECOM Nancy · Équipe de 3 · 2026  
**Code** : [ia-solving-to-lady-bug-game](https://github.com/IlyesYATTOU/ia-solving-to-lady-bug-game)

## Aperçu

![Une partie jouée par l'IA](../images/lady-bug.gif)

## Fonctionnalités

- Labyrinthe à tourniquets pivotants, bonus et insectes qui poursuivent le joueur par le plus court chemin (BFS)
- Version graphique animée et version terminal, sur le même moteur
- Algorithme génétique où chaque génome est une suite d'actions

## Ma contribution

- Architecture et moteur du jeu
- Interface graphique : animations et mise à l'échelle de la fenêtre
- État de la partie et agents qui permettent à une IA de jouer
- Premières optimisations de l'algorithme génétique

## À améliorer

Une suite d'actions apprise ne s'adapte pas quand les règles changent : le meilleur génome actuel perd depuis que tous les insectes poursuivent le joueur. Une recherche A* est en cours.

[← Tous les projets](../README.md)
