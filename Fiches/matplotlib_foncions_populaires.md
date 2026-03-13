Salut à tous ! C'est Guillaume de **Machine Learnia**. On fête aujourd'hui la moitié de cette formation (15/30) avec une vidéo spéciale : mon **Top 5 des graphiques Matplotlib** les plus utiles pour le Machine Learning.

L'objectif, c'est de passer de la théorie à la pratique avec des cas réels. On va utiliser le célèbre dataset des fleurs d'Iris pour illustrer tout ça. Allez, on plonge dans le code ! [[00:18](http://www.youtube.com/watch?v=MILtbfrMGL4&t=18)]

---

### 5. La Classification : `plt.scatter()` [[00:24](http://www.youtube.com/watch?v=MILtbfrMGL4&t=24)]

Indispensable pour visualiser comment vos données se répartissent en classes. On utilise le paramètre `c` (color) pour colorier les points selon leurs étiquettes (y).

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris

# Chargement du dataset Iris [00:01:47]
iris = load_iris()
x = iris.data # 4 variables : longueur/largeur pétale et sépale
y = iris.target # 3 classes : 0, 1, 2

# Graphique de classification [00:02:43]
plt.scatter(x[:, 0], x[:, 1], c=y, alpha=0.8, s=x[:, 3]*100)
plt.xlabel('Longueur Sépale')
plt.ylabel('Largeur Sépale')
plt.title('Classification des Iris')
plt.show()

```

* **Astuces Pro** : `alpha` contrôle la transparence pour voir les points superposés, et `s` permet de faire varier la taille des points selon une 3e variable. [[04:30](http://www.youtube.com/watch?v=MILtbfrMGL4&t=270)]

---

### 4. La Visualisation 3D : `Axes3D` [[05:19](http://www.youtube.com/watch?v=MILtbfrMGL4&t=319)]

Pour voir une dimension supplémentaire ou visualiser des surfaces mathématiques.

```python
from mpl_toolkits.mplot3d import Axes3D

# Nuage de points 3D [00:06:24]
ax = plt.axes(projection='3d')
ax.scatter(x[:, 0], x[:, 1], x[:, 2], c=y)
plt.show()

# Surfaces mathématiques [00:07:23]
f = lambda x, y: np.sin(x) + np.cos(x + y)
X = np.linspace(0, 5, 100)
Y = np.linspace(0, 5, 100)
X, Y = np.meshgrid(X, Y) # Création d'une grille [00:08:06]
Z = f(X, Y)

ax = plt.axes(projection='3d')
ax.plot_surface(X, Y, Z, cmap='viridis')
plt.show()

```

---

### 3. Les Histogrammes : `plt.hist()` [[09:29](http://www.youtube.com/watch?v=MILtbfrMGL4&t=569)]

Crucial pour voir la **distribution** de vos données et vérifier si elles suivent une loi normale.

```python
# Histogramme simple [00:10:12]
plt.hist(x[:, 0], bins=30) 
plt.show()

# Histogramme 2D (Distribution jointe) [00:11:47]
plt.hist2d(x[:, 0], x[:, 1], cmap='Blues')
plt.colorbar() # Légende des couleurs [00:12:23]
plt.show()

# Analyse de pixels d'image [00:13:16]
from scipy import misc
face = misc.face(gray=True)
plt.hist(face.ravel(), bins=255) # On aplatit l'image [00:13:52]
plt.show()

```

---

### 2. Optimisation : `plt.contour()` [[14:17](http://www.youtube.com/watch?v=MILtbfrMGL4&t=857)]

Pour voir une fonction 3D en vue de dessus, très utile pour comprendre les fonctions de coût et les gradients en IA.

```python
# Vue de dessus avec lignes de niveau [00:15:06]
plt.contour(X, Y, Z, 20, colors='black')
plt.show()

# Version remplie avec couleurs [00:16:22]
plt.contourf(X, Y, Z, 20, cmap='RdGy')
plt.colorbar()
plt.show()

```

---

### 1. Le ROI : `plt.imshow()` [[16:52](http://www.youtube.com/watch?v=MILtbfrMGL4&t=1012)]

Le graphique le plus puissant. Il affiche n'importe quelle matrice NumPy sous forme d'image.

```python
# Visualisation d'image
plt.imshow(face, cmap='gray')

# Visualisation de matrice de corrélation [00:17:55]
plt.imshow(np.corrcoef(x.T), cmap='hot')
plt.colorbar()
plt.show()

# Visualisation de fonction mathématique [00:19:01]
plt.imshow(Z)
plt.show()

```

---

### 🏆 Solution de l'Exercice Précédent : Automatisation [[19:18](http://www.youtube.com/watch?v=MILtbfrMGL4&t=1158)]

Il s'agissait de créer une fonction capable de tracer dynamiquement toutes les expériences contenues dans un dictionnaire.

```python
dataset = {f"experience{i}": np.random.randn(100) for i in range(4)}

def graphique(data):
    n = len(data)
    plt.figure(figsize=(12, 10))
    
    # Utilisation de zip pour itérer sur les clés et la position [00:20:55]
    for i, key in enumerate(data.keys()):
        plt.subplot(n, 1, i + 1)
        plt.plot(data[key])
        plt.title(key)
        
    plt.tight_layout() # Pour éviter que les titres se chevauchent
    plt.show()

graphique(dataset)

```

**Nouvel Exercice** : Adaptez ce code pour afficher les 4 variables du dataset Iris (x0, x1, x2, x3) sur une seule figure avec 4 sous-graphiques. C'est la technique secrète pour analyser vos datasets d'un seul coup d'œil ! [[23:17](http://www.youtube.com/watch?v=MILtbfrMGL4&t=1397)]

Dites-moi en commentaire quel graphique vous préférez ! À très vite pour la suite. [[24:12](http://www.youtube.com/watch?v=MILtbfrMGL4&t=1452)]