---
title: "1.2 Python - Les opérateurs - Solution"
description: "Apprends à manipuler les opérateurs arithmétiques, de comparaison et logiques en Python."
show_toc: true
parent: "1.2 Python - Les opérateurs"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-2-python-les-operateurs/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## 1. Calcul d'un prix

> Écris un programme qui demande à l'utilisateur un prix unitaire HT, un taux de TVA et un nombre d'articles, puis qui calcule le montant TTC de l'achat. Affiche le montant TTC.

```python
prix_unitaire_ht = float(input("Entre le prix unitaire HT : "))
taux_tva = float(input("Entre le taux de TVA (en %) : "))
nombre_articles = int(input("Entre le nombre d'articles : "))

# Montant TTC = prix HT x (1 + taux / 100) x quantité
montant_ttc = prix_unitaire_ht * (1 + taux_tva / 100) * nombre_articles

# round(..., 2) arrondit le résultat à 2 décimales (les centimes)
print("Le montant TTC de l'achat est de", round(montant_ttc, 2), "€")
```

Par exemple, 3 articles à 10 € HT avec une TVA de 20 % donnent un montant TTC de 36.0 €.

## 2. Conversion de durées (1)

> Écris un programme qui demande une durée en secondes à l'utilisateur et qui la convertit en heures, minutes et secondes. Affiche le résultat.
>
> Par exemple, 12334 secondes deviennent 3 heures, 25 minutes et 34 secondes.

```python
duree = int(input("Entre une durée en secondes : "))

heures = duree // 3600            # nombre d'heures entières (1 heure = 3600 secondes)
reste = duree % 3600              # secondes restantes une fois les heures retirées
minutes = reste // 60             # nombre de minutes entières
secondes = reste % 60             # secondes restantes une fois les minutes retirées

print(heures, "heures,", minutes, "minutes et", secondes, "secondes")
```

## 3. Conversion de durées (2)

> Écris un programme qui demande une durée en heures, minutes et secondes à l'utilisateur et qui la convertit en secondes. Affiche le résultat.
>
> Par exemple, 3 heures, 25 minutes et 34 secondes deviennent 12334 secondes.

```python
heures = int(input("Entre le nombre d'heures : "))
minutes = int(input("Entre le nombre de minutes : "))
secondes = int(input("Entre le nombre de secondes : "))

total = heures * 3600 + minutes * 60 + secondes

print("Cela fait", total, "secondes")
```
