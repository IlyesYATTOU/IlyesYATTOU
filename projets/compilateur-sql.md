# Compilateur SQL vers C

Un compilateur qui transforme une requête SQL en programme C autonome, capable de lire des fichiers CSV.

**Technologies** : Python, Lark, C99, GitLab CI  
**Contexte** : projet réalisé à TELECOM Nancy · Équipe de 4 · en cours  
**Code** : [compilateur-sql-vers-c](https://github.com/IlyesYATTOU/compilateur-sql-vers-c)

## Aperçu

![Une jointure compilée puis exécutée](../images/sql-compilation.png)

## Fonctionnalités

- Analyse de la requête, arbre syntaxique, validation, puis génération du code C
- `SELECT`, `WHERE`, `ORDER BY`, jointures et opérations ensemblistes
- Tests unitaires et tests de bout en bout

## Ma contribution

- Grammaire et analyse syntaxique avec Lark
- Lecture des CSV côté C
- Intégration continue et scripts de test

## À améliorer

La logique à trois valeurs de SQL (vrai, faux, `NULL`) reste à compléter dans les conditions.

[← Tous les projets](../README.md)
