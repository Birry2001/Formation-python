
### 1. Méthodes de base de la classe `ndarray` [[00:21](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=21)]

L'instructeur présente les méthodes essentielles pour analyser un tableau NumPy. Il insiste sur l'importance de comprendre les **axes** :

* **Axe 0** : Vertical (opérations sur les colonnes).
* **Axe 1** : Horizontal (opérations sur les lignes).

```python
import numpy as np

A = np.array([[5, 0, 3],
              [3, 7, 9]])

# Somme de tous les éléments
print(A.sum()) # Résultat: 27

# Somme selon l'axe 0 (vertical)
print(A.sum(axis=0)) # Résultat: [8, 7, 12] [00:01:47]

# Somme selon l'axe 1 (horizontal)
print(A.sum(axis=1)) # Résultat: [8, 19] [00:02:15]

# Autres méthodes de base [00:03:01]
print(A.cumsum()) # Somme cumulée
print(A.prod())   # Produit de tous les éléments
print(A.min())    # Minimum global
print(A.min(axis=0)) # Minimum par colonne

```

### 2. Tri et Indexation Avancée (`argsort`) [[03:50](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=230)]

La méthode `argmin()` donne la position du minimum. Plus important, `argsort()` retourne les index qui permettraient de trier le tableau.

```python
# Position du minimum
print(A.argmin(axis=0)) # Résultat: [1, 0, 0] [00:03:58]

# Exemple détaillé de argsort [00:04:53]
B = np.array([1, 3, -2, 5])
print(B.argsort()) # Résultat: [2, 0, 1, 3] (index des valeurs -2, 1, 3, 5)

```

### 3. Fonctions Mathématiques et Statistiques [[05:50](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=350)]

NumPy propose des fonctions universelles pour des calculs complexes sur chaque élément du tableau.

```python
# Fonctions mathématiques [00:06:44]
print(np.exp(A))  # Exponentielle
print(np.log(A))  # Logarithme (attention au log(0) qui génère une erreur)
print(np.sin(A))  # Sinus
print(np.cos(A))  # Cosinus

# Statistiques [00:07:32]
print(A.mean())   # Moyenne
print(A.std())    # Écart-type (Standard Deviation)
print(A.var())    # Variance

# Corrélation [00:08:35]
# Retourne une matrice de corrélation entre les lignes
print(np.corrcoef(A)) 

# Accéder à la corrélation entre la ligne 1 et 2
print(np.corrcoef(A)[0, 1]) [00:10:22]

```

### 4. Analyse de Fréquence avec `unique` [[10:44](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=644)]

La fonction `np.unique` permet de compter les occurrences. L'instructeur montre comment combiner cela avec `argsort` pour classer les valeurs par fréquence.

```python
# Génération d'un tableau aléatoire pour l'exemple
np.random.seed(0)
C = np.random.randint(0, 10, [5, 5])

# Entités uniques et leurs nombres de répétitions [00:11:09]
values, counts = np.unique(C, return_counts=True)

# Trier les valeurs par leur fréquence d'apparition [00:12:43]
for i in counts.argsort():
    print(f"La valeur {values[i]} apparait {counts[i]} fois") [00:14:20]

```

### 5. Gestion des données manquantes (`NaN`) [[14:52](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=892)]

En situation réelle, les datasets contiennent souvent des `NaN` (Not a Number). Les fonctions classiques retournent `NaN` si une seule valeur est manquante.

```python
D = np.array([[1, 2, 3],
              [4, np.nan, 6]])

# Calculer la moyenne en ignorant les NaN [00:16:20]
print(np.nanmean(D))
print(np.nanstd(D))

# Compter le nombre de NaN [00:16:58]
print(np.isnan(D).sum())

# Calculer le ratio de données manquantes [00:17:40]
print(np.isnan(D).sum() / D.size)

# Remplacer les NaN par une valeur par défaut (0) [00:18:22]
D[np.isnan(D)] = 0

```

### 6. Algèbre Linéaire (Optionnel) [[19:02](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=1142)]

L'instructeur survole les outils pour manipuler les matrices.

```python
M = np.array([[1, 2], [3, 4]])

# Transposée
print(M.T) # [00:19:44]

# Produit matriciel (Dot product)
print(M.dot(M)) # [00:20:15]

# Déterminant, Inverse et Valeurs Propres [00:21:05]
print(np.linalg.det(M))      # Déterminant
print(np.linalg.inv(M))      # Inverse
print(np.linalg.pinv(M))     # Pseudo-inverse (si non inversible) [00:21:54]

# Valeurs et vecteurs propres [00:22:15]
values, vectors = np.linalg.eig(M)

```

### 7. Exercice et Correction (Zoom d'image) [[25:09](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=1509)]

L'instructeur corrige un exercice de la vidéo précédente consistant à zoomer au centre d'une image et à manipuler ses pixels.

```python
# Dimensions de l'image (exemple théorique)
h, w = face.shape[0], face.shape[1]

# Zoom de 1/4 vers le centre par slicing [00:26:45]
zoom_face = face[h//4 : -h//4, w//4 : -w//4]

# Saturation des pixels clairs (si > 150 -> 255) [00:27:48]
zoom_face[zoom_face > 150] = 255

# Compression d'image (réduction de poids par saut de pixel) [00:28:10]
# On prend un pixel sur deux sur chaque axe
compressed_face = face[::2, ::2]

```

### 8. Nouvel Exercice : Standardisation [[22:45](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=1365)]

L'instructeur propose de standardiser chaque colonne d'un dataset (soustraire la moyenne et diviser par l'écart-type) pour mettre les données sur une même échelle, une étape cruciale en Machine Learning.

**Formule enseignée :** `(A - A.mean(axis=0)) / A.std(axis=0)` [[24:06](http://www.youtube.com/watch?v=RwFiNlL4Q8g&t=1446)]

---

*Note : Toutes les URLs de documentation mentionnées dans la vidéo sont disponibles dans sa description YouTube originale.* [[http://www.youtube.com/watch?v=RwFiNlL4Q8g](http://www.youtube.com/watch?v=RwFiNlL4Q8g)]