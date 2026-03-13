
### 1. Introduction aux dimensions du ndarray

Le `ndarray` permet de modéliser l'univers avec différentes dimensions :

* **1D (Vecteur)** : Une séquence d'index (0, 1, 2...). Ressemble à une liste mais plus puissante.
* **2D (Matrice)** : Ressemble à un tableau Excel.
* En Machine Learning : les lignes sont les **exemples**, les colonnes sont les **variables** (features/target).
* En traitement d'image : stocke les pixels (ex: 0 pour noir, 255 pour blanc).


* **3D (Cube)** : Utilisé pour les images en couleur (3 couches : Rouge, Vert, Bleu).

---

### 2. Attributs fondamentaux d'un objet ndarray

Ce sont les variables internes qui décrivent l'objet tableau créé :

* **`ndim`** : Le nombre de dimensions (1, 2, 3...).
* **`shape`** : Un **tuple** indiquant la forme (lignes, colonnes).
* `shape[0]` : Accède au nombre de lignes.
* `shape[1]` : Accède au nombre de colonnes.
* *Note : Étant un tuple, shape est immuable (protégé)*.


* **`size`** : Le nombre total d'éléments (produit des dimensions).

---

### 3. Les Constructeurs de Tableaux (Initialisation)

#### Constructeur manuel et de base

```python
import numpy as np

# Création manuelle (nécessite une liste entre crochets)
A = np.array([1, 2, 3]) [00:05:35]

# Initialisation avec des zéros ou des uns (prend un tuple pour les dimensions)
B = np.zeros((3, 2)) # 3 lignes, 2 colonnes [00:07:33]
C = np.ones((3, 4))  # 3 lignes, 4 colonnes [00:08:23]

# Initialisation avec une valeur spécifique
D = np.full((2, 3), 9) # Remplit de 9 [00:08:56]

# Matrice identité
E = np.eye(4) # Diagonale de 1 sur une matrice 4x4 [00:11:57]

```

#### Nombres aléatoires (Module `random`)

```python
# Nombres selon la distribution normale (moyenne 0, variance 1)
# Attention : ne prend pas de tuple, mais des arguments séparés
F = np.random.randn(3, 4) [00:10:05]

# Fixer le générateur pour reproduire les résultats
np.random.seed(0) [00:10:43]

```

#### Séquences numériques

```python
# linspace(début, fin, nombre_d_éléments) : répartis de façon égale
G = np.linspace(0, 10, 20) [00:12:18]

# arange(début, fin, pas) : similaire à range() mais pour les tableaux
H = np.arange(0, 10, 0.5) [00:12:56]

```

---

### 4. Le paramètre `dtype` (Précision vs Performance)

Vous pouvez préciser le type de données via le paramètre `dtype` dans n'importe quel constructeur :

* **Types disponibles** : `int8`, `int16`, `int32`, `int64`, `float16`, `float32`, `float64`.
* **Principe** : Plus le nombre de bits est élevé (64), plus la précision est grande mais plus le programme est lent.
* **Usage** : Utiliser `float16` permet d'entraîner des modèles plus rapidement avec moins de mémoire.

---

### 5. Manipulation et Assemblage de Tableaux

#### Méthodes d'assemblage (Stacking)

```python
# Assemblage Horizontal (colle les colonnes)
np.hstack((A, B)) [00:16:16]

# Assemblage Vertical (colle les lignes)
np.vstack((A, B)) [00:16:43]

# Méthode universelle recommandée : concatenate
# axis=0 : vertical (comme vstack)
# axis=1 : horizontal (comme hstack)
np.concatenate((A, B), axis=0) [00:17:31]

```

#### Méthodes de redimensionnement

* **`reshape()`** : Change la forme du tableau sans modifier les données.
```python
D = D.reshape((3, 4)) # Requis : nb d'éléments initial = final [00:19:22]

```


* *Astuce calcul matriciel* : Transformer un tableau 1D `(3,)` en `(3, 1)` via `A = A.reshape((A.shape[0], 1))` pour éviter les erreurs de calcul.


* **`squeeze()`** : Supprime toutes les dimensions où la valeur est égale à 1.
* **`ravel()`** : "Aplatit" un tableau multidimensionnel pour le transformer en un vecteur 1D.

---

### 6. Exercice d'application

**Objectif** : Créer une fonction `initialisation(m, n)` qui :

1. Génère une matrice aléatoire (loi normale) de dimensions .
2. Lui ajoute une colonne "biais" (remplie de 1) tout à droite.
3. Retourne la matrice finale de dimension .

*Indice de la vidéo : utiliser `np.random.randn`, `np.ones`, `np.reshape` et `np.concatenate`.*

---

**URL de la vidéo :** [PYTHON NUMPY machine learning (10/30)](http://www.youtube.com/watch?v=NzDQTrqsxas)