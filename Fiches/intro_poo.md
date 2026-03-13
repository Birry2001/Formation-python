
### 1. Les concepts fondamentaux de la POO

Plutôt que de manipuler uniquement des variables et des fonctions (approche mathématique), la POO considère l'univers comme un ensemble d'**objets** [[00:55](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=55)].

#### Objets, Attributs et Méthodes

* **Objet** : Tout élément de notre univers (un stylo, un ordinateur, une personne) [[01:03](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=63)].
* **Attributs** : Ce sont les caractéristiques qui qualifient l'objet (nom, adjectifs).
* *Exemple du stylo* : couleur, marque, poids, quantité d'encre [[01:25](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=85)].


* **Méthodes** : Ce sont les actions que l'objet peut effectuer (verbes). Les méthodes peuvent modifier les attributs de l'objet lui-même ou d'autres objets [[01:44](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=104)].
* *Exemple du stylo* : l'action "écrire" diminue la quantité d'encre (attribut) [[02:03](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=123)].



#### Classes

* Une **Classe** est le plan de conception (moule) qui permet de créer plusieurs objets du même type [[03:11](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=191)].
* C'est dans la classe que l'on définit quels seront les attributs et les méthodes partagés par tous les objets de cette catégorie [[03:26](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=206)].

---

### 2. Application en Machine Learning (Exemple de NumPy)

En Machine Learning et Data Science, Python est rempli d'objets. Il est crucial de comprendre ces notions pour naviguer dans la documentation technique (NumPy, SciPy, Scikit-Learn) [[03:54](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=234)].

#### La classe `ndarray` de NumPy

* **Rôle** : Permet de créer des tableaux à n-dimensions (*n-dimensional array*) [[04:22](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=262)].
* **Attributs de l'objet** : `size` (taille), `ndim` (dimension), `real` (partie réelle), etc. [[04:43](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=283)].
* **Méthodes de l'objet** : `sum()` (somme), `sort()` (tri), `reshape()` (redimensionnement) [[05:03](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=303)].

#### Création d'un objet (Le Constructeur)

Pour créer un objet à partir d'une classe, on utilise un **constructeur**. Dans NumPy, c'est souvent la fonction `array()` [[05:32](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=332)].

```python
import numpy as np

# Création d'un objet tableau
mon_tableau = np.array([1, 2, 3]) 

# Accès aux attributs et méthodes (Syntaxe : objet.élément)
print(mon_tableau.size) # Affiche 3 (Attribut) [00:06:12]

```

---

### 3. Ce qu'il faut retenir pour la pratique

* **Indispensable** : Comprendre ce qu'est une classe, un objet, une méthode et un attribut pour utiliser efficacement les bibliothèques de Data Science [[06:47](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=407)].
* **Facultatif** : En Machine Learning "pur", il n'est généralement **pas nécessaire de savoir créer ses propres classes**. Il vaut mieux se concentrer sur la manipulation des données et les algorithmes [[07:12](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=432)].

---

### Bonus : Astuce sur les Dictionnaires

La vidéo propose une solution d'exercice montrant une utilisation puissante des dictionnaires au sein d'une boucle `for` pour charger des données [[07:53](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=473)] :

* On ne peut pas créer de nouvelles variables dynamiquement dans une boucle `for`.
* **Solution** : Utiliser un dictionnaire vide et créer de nouvelles **clés** dynamiquement pour stocker les résultats (ex: le contenu de différents fichiers) [[08:26](http://www.youtube.com/watch?v=2LdLiCtVUEA&t=506)].

```python
d = {}
for file in list_fichiers:
    with open(file, 'r') as f:
        d[file] = f.read().splitlines() # Le nom du fichier devient la clé

```

**URL de la vidéo :** [PYTHON PROGRAMMATION ORIENTÉE OBJET (9/30)](http://www.youtube.com/watch?v=2LdLiCtVUEA)