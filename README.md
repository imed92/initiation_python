# 🐍 Basics Python

## Présentation
Python est un langage de programmation **simple et puissant**.  
Il permet de créer :
- des **sites web**,
- des **scripts d'automatisation**,
- des programmes d’**analyse de données**,
- des **jeux vidéo**,
- et bien d’autres choses encore.

---

## 🎬 Premier script

```python
print("Bonjour tout le monde ! J'ai 68 ans")
```
➡️ Ici, nous utilisons la fonction intégrée print() pour afficher une chaîne de caractères (string).

Explication :

print() → fonction d’affichage.

"Bonjour tout le monde ! J'ai 68 ans" → texte (de type string) passé en paramètre à print.

🔢 Types de données
Python gère différents types de données. Voici les 4 principaux pour débuter :

1. String (chaîne de caractères)
Délimité par des guillemets simples ' ou doubles ".

Sert à représenter du texte.

```python
print("toto")  # string
```
1. Integer (entier)
Nombres sans virgule (positifs ou négatifs).

Utilisés pour les calculs arithmétiques.

```python
print(45)  # integer
```
1. Float (nombre à virgule flottante)
Nombres décimaux.

Utiles pour les mesures, les prix, etc.

```python
print(33.55)  # float
```
1. Bool (booléen)
Valeurs logiques : True ou False.

Utilisées dans les conditions.

```python
print(True)   # booléen
print(False)  # booléen
```
📦 Variables
Une variable est comme une boîte qui contient une valeur.
On lui donne un nom et une valeur.

```python
prenom = "toto"   # string
age = 18          # integer
age2 = "20"       # string
```
⚠️ Attention aux types
```python
resultat = age + age2
print(resultat)
```
Ici, une erreur se produit ❌ :

age est un int

age2 est une string
➡️ Impossible d’additionner deux types différents directement.

➕ Addition de chaînes vs entiers
Cas 1 : Addition de deux strings
Résultat → concaténation (elles se collent).

```python
var1 = "10"
var2 = "10"
resultat = var1 + var2
print(resultat)  # affiche "1010"
```
Cas 2 : Addition de deux integers
Résultat → vraie addition.

```python
var1 = 10
var2 = 10
resultat = var1 + var2
print(resultat)  # affiche 20
```
✅ Résumé :

"10" + "10" → "1010" (concaténation de deux strings).

10 + 10 → 20 (somme de deux integers).