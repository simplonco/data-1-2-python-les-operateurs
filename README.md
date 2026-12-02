---
title: "1.2 Python - Les opérateurs"
description: "Apprends à manipuler les opérateurs arithmétiques, de comparaison et logiques en Python."
show_toc: true
---

## Introduction

Dans cette ressource, tu apprendras à manipuler les opérateurs en Python.

## Objectifs

- ✅ Etre en mesure de réaliser des calculs en Python
- ✅ Savoir écrire des conditions complexes

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.1 Python - Les variables"](https://simplonco.github.io/data-1-1-python-les-variables/)

## Qu'est ce qu'un opérateur en python ?

Un opérateur est un symbole (`+`, `>`, `<=`...) ou un mot réservé (`and`, `or`, `is`...) permettant de réaliser une opération.

Le symbole `=` que nous avons utilisé à la ressource précédente est également un opérateur, plus précisément l'opérateur d'affectation.
{:.alert-info}

Les opérateurs sont essentiels en programmation : ils permettent de réaliser des opérations mathématiques entre des variables (opérateurs arithmétiques), de comparer des valeurs (opérateurs de comparaison) ou de combiner des expressions vraies ou fausses (opérateurs logiques).

## Les opérateurs arithmétiques

Ces opérateurs permettent d'effectuer des opérations mathématiques comme par exemple l'addition ou encore la soustraction. Voici une liste des opérateurs arithmétiques que tu utiliseras fréquemment :

![](images/operateurs-arithmetiques.png)

## Les opérateurs de comparaison

Ces opérateurs permettent de comparer deux valeurs, et le résultat est un booléen (`True` ou `False`). Voici une liste des opérateurs de comparaison avec des exemples :

![](images/operateurs-comparaison.png)

## Les opérateurs logiques

Comme pour les opérateurs de comparaison, les opérateurs logiques renvoient un booléen. Tu rencontreras les opérateurs `and`, `or`, et `not`. Le tableau ci-dessous montre quelques exemples :

![](images/operateurs-logiques.png)

## Quiz

{% capture quiz_data %}
[{"question": "Quel est le résultat de l'expression (-22 // 5) ?", "options": ["-5", "4", "3", "-4"], "correct": 0}, {"question": "Quel est le résultat de l'expression (2 * 4 ** 2 * 5) ?", "options": ["320", "160", "1073741824"], "correct": 1}, {"question": "Quel est le résultat de l'expression 32 % 5 ?", "options": ["2", "6", "32", "5"], "correct": 0}, {"question": "Parmi les opérateurs suivants lesquels sont des opérateurs logiques", "options": ["and", "+", "=", "or", "not"], "correct": [0, 3, 4]}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## Challenge

Dans ce challenge, tu mettras en pratique ce que tu as appris précédemment. Suis le lien ci-dessous et réalise les exercices.  
**N'oublie pas de faire une copie du google colab sur ton propre Drive avant de commencer les exercices**  
[Python 1.2 Les opérateurs](https://colab.research.google.com/github/simplonco/data-1-2-python-les-operateurs/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous.

### 1. Calcul d'un prix

Écris un programme qui demande à l'utilisateur un prix unitaire HT, un taux de TVA et un nombre d'articles, puis qui calcule le montant TTC de l'achat. Affiche le montant TTC.

### 2. Conversion de durées (1)

Écris un programme qui demande une durée en secondes à l'utilisateur et qui la convertit en heures, minutes et secondes. Affiche le résultat.

Par exemple, 12334 secondes deviennent 3 heures, 25 minutes et 34 secondes.

### 3. Conversion de durées (2)

Écris un programme qui demande une durée en heures, minutes et secondes à l'utilisateur et qui la convertit en secondes. Affiche le résultat.

Par exemple, 3 heures, 25 minutes et 34 secondes deviennent 12334 secondes.

---

[Voir la solution](solution){:.alert-info}
