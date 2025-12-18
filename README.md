# PROJET-POO-PIXEL-ART
# 🖼️ Gestion d’images en niveaux de gris avec régions (Python)

Ce projet implémente une **modélisation simple d’une image en niveaux de gris** en utilisant la programmation orientée objet (POO) en Python.

---

## 🔹 Fonctionnalités
- Représentation d’un **pixel** par ses coordonnées `(x, y)` et son **intensité**
- Création d’une **image** sous forme de matrice de pixels
- Définition de **régions** avec une intensité unique
- Ajout de pixels à des régions spécifiques
- Insertion automatique des pixels des régions dans l’image
- Création d’une **image fille** héritant de l’image mère
- Remplissage automatique des pixels vides avec une intensité fixe (`127`)

---

## 🧱 Structure du projet

### `Pixel`
- Stocke les coordonnées `(x, y)`
- Contient l’intensité (niveau de gris)

### `Region`
- Identifiée par un **label**
- Possède une **intensité unique**
- Regroupe plusieurs pixels appartenant à la même région

### `Image`
- Représente une image comme une **matrice de pixels**
- Gère plusieurs régions
- Insère les pixels des régions dans la matrice

### `ImageFille`
- Hérite de la classe `Image`
- Complète automatiquement les pixels non définis avec une intensité par défaut

---

## ▶️ Utilisation

1. Lancer le script Python  
2. Entrer la largeur et la hauteur de l’image  
3. Définir les régions et leurs intensités  
4. Ajouter les pixels à chaque région  
5. Générer l’image mère puis l’image fille  

---

## 📌 Exemple de sortie

```text
Région s (Intensité: 2):
2 2 2 2 2 2
