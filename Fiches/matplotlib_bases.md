Salut à tous ! C'est Guillaume de **Machine Learnia**. J'espère que vous avez la forme !

Vous avez demandé l'exhaustivité ? Vous allez l'avoir. Dans cette vidéo, on décortique **Matplotlib** de A à Z. Le but, c'est que vous arrêtiez de perdre du temps sur Stack Overflow à cause de graphiques qui buggent. On va voir comment créer des visuels percutants pour vos modèles de Machine Learning sans s'emmêler les pinceaux entre les différentes méthodes.

Allez, on passe sur Jupyter Notebook, et on ne rate aucun détail !

---

### 1. La Méthode "Pyplot" (L'approche fonctionnelle)

C'est la méthode la plus simple. On utilise le module `plt` comme une interface directe.

#### A. Tracer une courbe simple avec `plot()`

Pour tracer , il faut deux tableaux de **mêmes dimensions**.

```python
import numpy as np
import matplotlib.pyplot as plt

# Données d'exemple
x = np.linspace(0, 2, 10)
y = x**2

plt.plot(x, y)
plt.show() # Affiche et vide la figure courante [00:03:28]

```

#### B. Nuage de points avec `scatter()`

Si vous ne voulez pas de ligne continue mais des points isolés :

```python
plt.scatter(x, y)

```

#### C. Customisation essentielle (Les 3 paramètres à retenir)

Ne vous noyez pas dans la doc. Retenez ces trois-là :

1. **`c`** (color) : `'red'`, `'blue'`, `'black'`, ou codes hexadécimaux.
2. **`lw`** (linewidth) : épaisseur du trait (ex: `lw=3`).
3. **`ls`** (linestyle) : style du trait (ex: `'--'` pour des pointillés).

```python
plt.plot(x, y, c='red', lw=3, ls='--')

```

---

### 2. Le Cycle de Vie d'une Figure (Le point le plus confus !)

Si vous comprenez ça, vous n'aurez plus jamais de bug. Une figure, c'est votre feuille de papier.

1. **Création** : `plt.figure(figsize=(12, 8))` (taille en pouces/inches).
2. **Superposition** : Chaque appel à `plot()` ajoute une couche sur la même feuille.
3. **Habillage** :
* `plt.title("Titre de la figure")`
* `plt.xlabel("Axe X")` / `plt.ylabel("Axe Y")`
* `plt.legend()` : Pour afficher les étiquettes. **Attention**, il faut avoir mis un `label` dans vos fonctions `plot` !


4. **Affichage / Sauvegarde** :
* `plt.savefig('graphique.png')`
* `plt.show()` : Indispensable pour fermer la figure et passer à la suite.



```python
plt.figure(figsize=(8, 5))
plt.plot(x, y, label='Quadratique')
plt.plot(x, x**3, label='Cubique')
plt.title('Mon Graphique')
plt.xlabel('x')
plt.ylabel('f(x)')
plt.legend()
plt.show()

```

---

### 3. Les Grilles de Graphiques : `subplot()`

Pour mettre plusieurs graphiques côte à côte sur la même figure.
Syntaxe : `plt.subplot(nb_lignes, nb_colonnes, index_du_graphique)`.

```python
plt.figure()

# Premier graphique (en haut)
plt.subplot(2, 1, 1)
plt.plot(x, y, c='red')
plt.title('Graphique 1')

# Deuxième graphique (en bas)
plt.subplot(2, 1, 2)
plt.plot(x, np.sin(x), c='blue')
plt.title('Graphique 2')

plt.show()

```

---

### 4. La Méthode "Orientée Objet" (Plus avancée)

Je ne la recommande pas pour 99% de vos besoins, mais vous devez savoir la lire. Elle utilise des objets `fig` (la fenêtre) et `ax` (les graphiques).

#### Le piège de l'objet `ax`

Quand vous créez plusieurs subplots en mode objet, `ax` n'est pas un objet mais un **tableau NumPy** contenant des objets !

```python
# Partage de l'axe X entre les graphiques [00:14:12]
fig, ax = plt.subplots(2, 1, sharex=True)

# On accède aux graphiques par indexation NumPy
ax[0].plot(x, y)
ax[1].plot(x, np.sin(x))
plt.show()

```

---

### 5. L'Exercice de la Vidéo : Visualisation Multi-Expériences

**Objectif** : Créer une fonction qui automatise l'affichage de 4 expériences stockées dans un dictionnaire.


### Résumé final pour ne pas se tromper 📝

* **Restez simple** : Utilisez Pyplot (`plt.plot`) pour presque tout.
* **Axe X et Y** : Vérifiez TOUJOURS que vos dimensions correspondent (erreur de shape NumPy).
* **Légendes** : N'oubliez pas l'argument `label=` dans le `plot` avant d'appeler `plt.legend()`.
* **Nettoyage** : Terminez vos blocs par `plt.show()`.

Voilà, vous avez maintenant toutes les clés pour maîtriser les bases de Matplotlib. Si vous avez des questions, ou si vous voulez voir d'autres librairies comme Seaborn, dites-le moi en commentaire, je réponds à tout le monde !

On se retrouve très vite pour la prochaine vidéo. Salut à tous !