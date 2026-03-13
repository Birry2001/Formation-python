
### 1. Théorie des Axes et Navigation

Pour ne jamais se perdre dans un espace multidimensionnel, il faut se déplacer sur **un seul axe à la fois** [[01:30](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=90)] :

* **Axe 0** : Les lignes (mouvement vertical) [[01:18](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=78)].
* **Axe 1** : Les colonnes (mouvement horizontal) [[01:21](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=81)].
* Les axes sont orthogonaux : changer de position sur un axe n'affecte pas la position sur les autres [[01:41](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=101)].

---

### 2. Indexing (Accès à un élément précis)

L'indexing consiste à accéder à une valeur unique en indiquant ses coordonnées exactes dans le tableau [[01:50](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=110)].

**Exemple sur un tableau 3x3 :**

```python
import numpy as np
A = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

A[0, 0] # Première ligne, première colonne -> 1 [00:02:16]
A[0, 1] # Première ligne, deuxième colonne -> 2 [00:02:23]
A[1, 1] # Deuxième ligne, deuxième colonne -> 5 [00:02:32]

```

---

### 3. Slicing et Sunsetting (Extraction de sections)

Le slicing permet d'extraire des blocs ou des lignes/colonnes entières en utilisant la syntaxe `début:fin:pas` [[02:46](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=166)].

#### Extraction de lignes et colonnes

* **Accéder à une colonne entière** : `A[:, 0]` (Tous les éléments des lignes, index 0 des colonnes) [[03:01](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=181)].
* **Accéder à une ligne entière** : `A[0, :]` ou simplement `A[0]` (NumPy comprend par défaut qu'on cible l'axe principal) [[03:22](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=202)].

#### Extraction de blocs (Sous-tableaux)

```python
# Sélectionner les 2 premières lignes et les 2 premières colonnes
B = A[0:2, 0:2] # Résultat : [[1, 2], [4, 5]] [00:04:13]

```

#### Utilisation d'index négatifs

* `A[:, -2:]` : Sélectionne les deux dernières colonnes du tableau, peu importe sa largeur totale [[06:15](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=375)].

#### Modification par Slicing

On peut modifier une section entière d'un tableau en une seule commande :

```python
A[0:2, 0:2] = 10 # Remplace le bloc 2x2 par des 10 [00:05:02]

```

#### Utilisation du "Pas" (Gymnastique mathématique)

```python
# Prendre une ligne sur deux et une colonne sur deux
C = np.zeros((5, 5))
C[::2, ::2] = 1 # Remplit en damier [00:08:37]

```

---

### 4. Boolean Indexing et Masking (Filtrage)

C'est la technique la plus utile en Machine Learning pour filtrer des données selon des critères logiques [[09:21](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=561)].

#### Création d'un Masque

Une opération de comparaison sur un tableau produit un tableau de booléens de même dimension [[09:50](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=590)].

```python
A = np.random.randint(0, 10, [5, 5])
masque = A < 5 # Tableau de True/False [00:09:56]

```

#### Application du Masque (Modification)

```python
A[A < 5] = 10 # Remplace tous les nombres < 5 par 10 [00:10:24]

```

#### Filtrage avec conditions multiples

On peut combiner les conditions avec des opérateurs logiques (ex: `&` pour ET, `|` pour OU) [[11:00](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=660)].

```python
A[(A < 5) & (A > 2)] = 10

```

#### Filtrage avec perte de dimension

Appliquer un masque pour extraire des données transforme le tableau en un vecteur 1D (perte de la `shape` initiale) [[12:12](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=732)].

```python
sous_ensemble = A[A < 5] # Retourne uniquement les valeurs respectant la condition [00:12:23]

```

---

### 5. Cas pratique : Traitement d'image

L'image est un `ndarray`. Pour une image en noir et blanc, on a un tableau 2D [[15:11](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=911)].

* **Zoom** : S'effectue en utilisant le slicing sur les lignes et colonnes du milieu de l'image [[15:18](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=918)].
* **Luminosité** : Utiliser le Boolean Indexing pour cibler les pixels trop sombres ou trop clairs et modifier leur valeur (ex: mettre à 255 les pixels > 200) [[15:43](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=943)].

---

### 6. Correction de l'exercice précédent [[16:02](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=962)]

**Objectif** : Ajouter une colonne de biais (remplie de 1) à droite d'une matrice aléatoire .

```python
def initialisation(m, n):
    X = np.random.randn(m, n)
    # Création du vecteur de biais (colonne de 1) de taille (m, 1)
    bias = np.ones((X.shape[0], 1))
    # Assemblage horizontal selon l'axe 1
    X = np.concatenate((X, bias), axis=1)
    return X

```

---

### 7. Exercice de la vidéo [[13:35](http://www.youtube.com/watch?v=vw4u9uBFFqU&t=815)]

1. Charger la photo "Face" de SciPy en noir et blanc.
2. **Zoomer** d'un quart vers le centre de la photo en utilisant `shape` et le slicing.
3. **Bonus** : Utiliser le Boolean Indexing pour augmenter ou réduire la luminosité de certains pixels.

**URL de la vidéo :** [PYTHON NUMPY Indexing Slicing Masking (11/30)](http://www.youtube.com/watch?v=vw4u9uBFFqU)