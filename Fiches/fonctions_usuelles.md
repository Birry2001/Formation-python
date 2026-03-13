Voici la fiche de lecture détaillée des fonctions intégrées (`built-in functions`) de Python présentées dans la vidéo, en respectant le format demandé et en incluant les horodatages.

Le contenu de la vidéo se concentre sur les fonctions de base les plus utiles en **Data Science, Machine Learning et Deep Learning** [[01:06](http://www.youtube.com/watch?v=v7OTVy6whEY&t=66)].

-----

### Fonctions Simples : Arithmétique et Manipulation de Listes

Ces fonctions sont parmi les plus basiques, mais essentielles pour des opérations courantes [[01:24](http://www.youtube.com/watch?v=v7OTVy6whEY&t=84)].

#### `abs()` (Valeur Absolue)

```python
x = -3
abs(x)
# Résultat : 3
```

  * Retourne la valeur absolue d'un nombre [[01:12](http://www.youtube.com/watch?v=v7OTVy6whEY&t=72)].

#### `round()` (Arrondi)

```python
x = 3.14
round(x)
# Résultat : 3
```

  * Permet d'arrondir un nombre décimal [[01:39](http://www.youtube.com/watch?v=v7OTVy6whEY&t=99)].

#### `max()`, `min()`, `len()`, `sum()`

```python
liste_1 = [12, -19, 5, 23]

max(liste_1) # Résultat : 23 [00:02:03]
min(liste_1) # Résultat : -19 [00:02:08]
len(liste_1) # Résultat : 4 [00:02:15]
sum(liste_1) # Résultat : 18 [00:02:21]
```

  * Fonctions utilitaires pour obtenir respectivement l'élément maximum, l'élément minimum, la longueur et la somme des éléments d'une liste ou autre collection.

#### `all()` et `any()` (Vérification booléenne)

```python
liste_2 = [True, False, True]

all(liste_2) # Résultat : False
any(liste_2) # Résultat : True
```

  * **`all()`** : Retourne `True` si **tous** les éléments d'une structure de données sont `True` (ou équivalents à `True`, c'est-à-dire non nuls) [[02:32](http://www.youtube.com/watch?v=v7OTVy6whEY&t=152)].
  * **`any()`** : Retourne `True` si **au moins un** élément est `True` (ou équivalent à `True`, c'est-à-dire non nul) [[02:42](http://www.youtube.com/watch?v=v7OTVy6whEY&t=162)].
  * Peuvent être utilisées sur des nombres, où `0` est traité comme `False` et toute autre valeur comme `True` [[03:11](http://www.youtube.com/watch?v=v7OTVy6whEY&t=191)].

-----

### Fonctions de Conversion de Type (Type Casting)

Ces fonctions sont vitales pour convertir une variable ou une structure de données d'un type à l'autre [[03:39](http://www.youtube.com/watch?v=v7OTVy6whEY&t=219)].

#### `type()` (Vérification du Type)

```python
x = 10
type(x)
# Résultat : <class 'int'>
```

  * Retourne le type de la variable [[04:16](http://www.youtube.com/watch?v=v7OTVy6whEY&t=256)].

#### `str()`, `int()`, `float()` (Conversion des types numériques et chaînes)

```python
x = 10                  # int
y = str(x)              # "10" (str) [00:04:35]

z = "20"                # str
w = int(z)              # 20 (int) [00:05:03]

a = 10                  # int
b = float(a)            # 10.0 (float) [00:05:35]
```

  * **Attention** : La conversion d'une chaîne non numérique (ex. "bonjour") en `int` provoque une erreur [[05:23](http://www.youtube.com/watch?v=v7OTVy6whEY&t=323)].

#### `tuple()`, `list()` (Conversion des structures de données)

```python
liste_1 = [1, 2, 3]

# Conversion Liste -> Tuple
mon_tuple = tuple(liste_1)
# Résultat : (1, 2, 3) [00:06:38]

# Conversion Tuple -> Liste
ma_liste = list(mon_tuple)
# Résultat : [1, 2, 3] [00:06:55]
```

  * Ces fonctions permettent de changer le type de collection (ex. d'une liste à un tuple).
  * **Recommandation** : Éviter d'utiliser `list` ou `tuple` comme nom de variable pour ne pas écraser les fonctions intégrées [[06:07](http://www.youtube.com/watch?v=v7OTVy6whEY&t=367)].

-----

### Fonction `input()` (Saisie Utilisateur)

```python
saisie = input("Entrez un nombre : ") # Demande à l'utilisateur de saisir une valeur

# La valeur de 'saisie' est TOUJOURS une chaîne de caractères (str) [00:08:25]
type(saisie) # Résultat : <class 'str'> [00:09:22]

# Pour faire un calcul, il faut convertir le type :
nombre = int(saisie) [00:09:40]
```

  * Permet au programme de demander une information à l'utilisateur [[08:13](http://www.youtube.com/watch?v=v7OTVy6whEY&t=493)].
  * Le résultat est toujours une chaîne de caractères, nécessitant une conversion de type (`int()`, `float()`) pour des opérations numériques [[09:31](http://www.youtube.com/watch?v=v7OTVy6whEY&t=571)].

-----

### Fonction `format()` (Formatage de Chaîne)

Permet de personnaliser et de rendre dynamique l'affichage de chaînes de caractères en y insérant des variables [[10:48](http://www.youtube.com/watch?v=v7OTVy6whEY&t=648)].

#### La méthode **f-string** (Méthode recommandée)

```python
x = 30
ville = "Paris"

message = f"La température est de {x} degrés Celsius à {ville}."
# Résultat : La température est de 30 degrés Celsius à Paris. [00:12:04]
```

  * Ajouter un `f` devant la chaîne de caractères et utiliser des accolades `{}` pour insérer directement les variables.

#### La méthode `.format()` (Méthode traditionnelle)

```python
x = 25
ville = "Paris"

message = "La température est de {} degrés Celsius à {}.".format(x, ville)
# Résultat : La température est de 25 degrés Celsius à Paris. [00:11:18]
```

  * Utiliser des accolades `{}` comme marqueurs de position dans la chaîne, puis appeler la méthode `.format()` en passant les variables en argument [[11:34](http://www.youtube.com/watch?v=v7OTVy6whEY&t=694)].

-----

### Fonction `open()` (Gestion des Fichiers)

Utilisée pour ouvrir, lire, créer et modifier des fichiers sur l'ordinateur [[13:33](http://www.youtube.com/watch?v=v7OTVy6whEY&t=813)].

#### Modes d'Ouverture

| Mode | Description | Remarque |
| :--- | :--- | :--- |
| **`r`** | **Read** (Lecture) | Ouvre le fichier pour la lecture seule [[13:59](http://www.youtube.com/watch?v=v7OTVy6whEY&t=839)]. |
| **`w`** | **Write** (Écriture) | Ouvre le fichier pour l'écriture. **Écrase** le contenu existant [[14:06](http://www.youtube.com/watch?v=v7OTVy6whEY&t=846)]. |
| **`a`** | **Append** (Ajout) | Ouvre le fichier pour l'écriture en ajoutant le nouveau contenu à la fin (sans écraser) [[14:11](http://www.youtube.com/watch?v=v7OTVy6whEY&t=851)]. |

#### Lecture et Écriture de base

```python
# Écriture
f = open("mon_fichier.txt", "w") # Ouvre en écriture
f.write("Bonjour")
f.close() # Nécessite la fermeture explicite [00:15:49]

# Lecture
f = open("mon_fichier.txt", "r") # Ouvre en lecture
contenu = f.read()
f.close()
# 'contenu' va contenir la chaîne "Bonjour" [00:16:14]
```

#### Meilleure Pratique : Utilisation de `with open`

```python
with open("mon_fichier.txt", "r") as f:
    contenu = f.read()
# Le fichier est fermé automatiquement à la sortie du bloc 'with' [00:16:41].
```

#### Sauts de Ligne

  * Pour insérer un saut de ligne lors de l'écriture dans un fichier, il faut utiliser la séquence d'échappement **`\n`** [[18:43](http://www.youtube.com/watch?v=v7OTVy6whEY&t=1123)].

<!-- end list -->

```python
f.write("Ligne 1\n") # Écrit "Ligne 1" puis va à la ligne
```

-----

**URL de la vidéo :** [PYTHON BUILT-IN FUNCTIONS (7/30)](http://www.youtube.com/watch?v=v7OTVy6whEY)

http://googleusercontent.com/youtube_content/0
