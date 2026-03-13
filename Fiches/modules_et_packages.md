Voici la fiche de lecture détaillée des modules et packages Python expliqués dans la vidéo, en respectant le format demandé et en incluant les horodatages.

La vidéo explique l'organisation du code en modules et packages, et présente des modules essentiels pour le Data Science et le Machine Learning [[00:06](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=6)].

-----

### 1\. Modules et Packages

#### Modules

  * Un **Module** est un fichier Python (`.py`) qui contient du code (fonctions, classes, variables) [[00:30](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=30)].
  * C'est l'unité de base pour l'organisation et la réutilisation du code. Au lieu de copier-coller des fonctions entre projets, on importe le module [[01:27](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=87)].

#### Packages

  * Un **Package** est un regroupement de plusieurs modules, utilisé pour organiser le code [[05:54](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=354)].
  * **Exemple :** `matplotlib` est un package, et `pyplot` est un module à l'intérieur de ce package [[06:06](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=366)].

### 2\. Techniques d'Importation

L'instruction `import` permet d'accéder aux fonctionnalités définies dans un module externe ou local.

#### Importation Complète

```python
import nom_du_module
# Accès : nom_du_module.fonction()
```

  * Importe l'intégralité du module [[01:35](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=95)].
  * Nécessite de préfixer les appels de fonctions avec le nom du module [[01:54](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=114)].

#### Importation avec Alias (Surnom)

```python
import nom_du_module as alias
# Exemple : import projet_1 as p1
# Accès : alias.fonction()
```

  * Donne un nom court au module pour gagner du temps lors de l'écriture du code [[03:14](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=194)].

#### Importation Sélective

```python
from nom_du_module import fonction_specifique
# Accès : fonction_specifique()
```

  * Permet d'importer seulement une fonction, une classe ou une variable spécifique, ce qui peut améliorer la performance en n'important pas l'ensemble du module [[03:58](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=238)].

#### Importation de Tout le Contenu

```python
from nom_du_module import *
# Accès : fonction()
```

  * Importe toutes les fonctionnalités directement dans l'espace de noms actuel (`*` signifie `all`) [[04:19](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=259)].

-----

### 3\. Modules Intégrés Essentiels

#### \#\#\# `math` (Mathématiques)

```python
import math
print(math.pi)
print(math.cos(2 * math.pi))
print(math.exp(5))
```

  * Fournit des fonctions et des constantes mathématiques courantes (fonctions trigonométriques, logarithmes, exponentielles, $\pi$, etc.) [[07:01](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=421)].

#### \#\#\# `statistics` (Statistiques)

```python
import statistics
liste_fib = [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
print(statistics.mean(liste_fib))
print(statistics.variance(liste_fib))
```

  * Permet d'effectuer des calculs statistiques de base comme la moyenne (`mean`), la variance, l'écart-type, et la médiane [[07:57](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=477)].

#### \#\#\# `random` (Aléatoire)

```python
import random

# Choisir un élément au hasard
prenoms = ["Jean", "Anne", "Julie"]
random.choice(prenoms) [00:09:14]

# Rendre l'aléatoire reproductible (même séquence de hasard à chaque exécution)
random.seed(0) [00:10:12]

# Générer un float entre 0 et 1
random.random() [00:10:40]

# Générer un int entre A et B (inclus)
random.randint(5, 10) [00:11:06]

# Obtenir un sous-ensemble aléatoire (sans doublons)
random.sample(range(100), 10) [00:11:43]

# Mélanger (brasser) une liste sur place
ma_liste = [1, 2, 3, 4, 5]
random.shuffle(ma_liste) [00:12:50]
```

  * Utile pour générer des nombres aléatoires et choisir des éléments au hasard dans une séquence.

#### \#\#\# `os` (Système d'Exploitation)

```python
import os

# Afficher le répertoire de travail actuel
print(os.getcwd())
```

  * Permet d'interagir avec le système d'exploitation [[13:25](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=805)].
  * La fonction `getcwd()` (`get current working directory`) retourne le répertoire de travail actuel [[13:44](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=824)].

#### \#\#\# `glob` (Gestion des Fichiers)

```python
import glob
# Retourne une liste de tous les fichiers .txt dans le répertoire
fichiers_txt = glob.glob("*.txt") [00:14:46]

# Traiter plusieurs fichiers en chaîne
for file in glob.glob("*.txt"):
    with open(file, 'r') as f:
        contenu = f.read()
```

  * La fonction `glob()` retourne une liste de tous les chemins de fichiers qui correspondent à un motif donné (par exemple, `*` pour tout) [[14:08](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=848)].
  * C'est une technique puissante pour traiter séquentiellement un ensemble de fichiers (Data Science) en la combinant avec la fonction `open()` [[15:25](http://www.youtube.com/watch?v=mSh4h-J0z1c&t=925)].

**URL de la vidéo :** [PYTHON MODULES ET PACKAGES (8/30)](http://www.youtube.com/watch?v=mSh4h-J0z1c)

http://googleusercontent.com/youtube_content/2
