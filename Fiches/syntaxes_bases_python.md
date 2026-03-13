Je pars directement dans le concret, comme un mini-mémo complet de Python. Tu peux garder ça comme “antisèche”.

---

## 1. Variables, types et opérations de base

### Déclaration de variables

```python
x = 10          # int
pi = 3.14       # float
name = "Alice"  # str
is_ok = True    # bool
```

* Pas besoin de déclarer le type, Python l’infère.
* Nom de variable : lettres, chiffres, `_` mais ne doit pas commencer par un chiffre.

### Types de base

```python
a = 42           # int
b = 3.5          # float
c = "hello"      # str
d = True         # bool
```

### Opérateurs

* **Arithmétiques** : `+ - * / // % **`
* **Comparaison** : `== != < <= > >=`
* **Logiques** : `and`, `or`, `not`

```python
a = 10
b = 3

print(a + b)   # 13
print(a / b)   # 3.333...
print(a // b)  # 3 (division entière)
print(a % b)   # 1 (reste)
print(a ** b)  # 1000 (puissance)

x = (a > 5) and (b < 5)  # True
```

### Conversion de types

```python
x = "123"
n = int(x)       # 123
s = str(3.14)    # "3.14"
f = float("2.5") # 2.5
```

### Entrée / sortie simple

```python
name = input("Votre nom : ")
print("Bonjour", name)
```

---

## 2. Chaînes de caractères (str)

```python
s = "Bonjour"
print(len(s))       # longueur
print(s[0])         # 'B'
print(s[-1])        # 'r'
print(s[1:4])       # 'onj' (slice)
```

Quelques méthodes utiles :

```python
s.lower()           # "bonjour"
s.upper()           # "BONJOUR"
s.startswith("Bon") # True
s.endswith("jour")  # True
"hello " * 3        # "hello hello hello "
"nom: " + name      # concaténation
```

Formatage moderne (f-strings) :

```python
age = 20
msg = f"{name} a {age} ans"
print(msg)
```

---

## 3. Structures de données : list, tuple, dict, set

### Listes

```python
numbers = [1, 2, 3, 4]
mixed = [1, "a", True]

print(numbers[0])     # 1
print(numbers[-1])    # 4
numbers[1] = 10       # modification
```

Méthodes importantes :

```python
numbers.append(5)     # ajoute à la fin
numbers.insert(1, 99) # insère à l’indice 1
numbers.remove(3)     # supprime la valeur 3
x = numbers.pop()     # supprime et renvoie le dernier élément
numbers.sort()        # trie sur place
sorted_numbers = sorted(numbers)  # renvoie une nouvelle liste triée
```

Slicing :

```python
lst = [0, 1, 2, 3, 4, 5]
print(lst[1:4])   # [1, 2, 3]
print(lst[:3])    # [0, 1, 2]
print(lst[3:])    # [3, 4, 5]
print(lst[::2])   # [0, 2, 4]
```

### Tuples (immutables)

```python
point = (1, 2)
x, y = point  # dépacking
```

* Comme une liste mais non modifiable.

### Dictionnaires (dict)

```python
person = {
    "name": "Bob",
    "age": 25
}

print(person["name"])      # "Bob"
person["city"] = "Paris"   # ajout
person["age"] = 26         # modification
```

Méthodes utiles :

```python
person.keys()      # dict_keys(...)
person.values()    # dict_values(...)
person.items()     # dict_items(...)

for key, value in person.items():
    print(key, value)

value = person.get("age", 0)  # 26 (0 par défaut si pas trouvé)
```

### Ensembles (set)

```python
s = {1, 2, 3}
s.add(4)
s.remove(2)
print(3 in s)  # True
```

* Pas de doublons, utile pour tests d’appartenance et opérations ensemblistes.

---

## 4. Conditions (if / elif / else)

Syntaxe :

```python
x = 10

if x > 0:
    print("Positif")
elif x == 0:
    print("Nul")
else:
    print("Négatif")
```

Raccourci conditionnel (opérateur ternary) :

```python
result = "pair" if x % 2 == 0 else "impair"
```

---

## 5. Boucles (structures itératives)

### Boucle `while`

```python
i = 0
while i < 5:
    print(i)
    i += 1
```

### Boucle `for`

* En Python, on itère “sur quelque chose” (liste, chaîne, range, etc.).

```python
for i in range(5):      # 0,1,2,3,4
    print(i)

for i in range(2, 6):   # 2,3,4,5
    print(i)

for i in range(0, 10, 2):  # 0,2,4,6,8
    print(i)
```

Sur une liste :

```python
fruits = ["pomme", "banane", "orange"]

for fruit in fruits:
    print(fruit)
```

Avec l’indice en même temps : `enumerate`

```python
for i, fruit in enumerate(fruits):
    print(i, fruit)
```

Parallèle sur plusieurs listes : `zip`

```python
names = ["Alice", "Bob"]
ages = [25, 30]

for name, age in zip(names, ages):
    print(name, age)
```

### `break` et `continue`

```python
# break : sort de la boucle
for i in range(10):
    if i == 5:
        break
    print(i)

# continue : passe directement à l’itération suivante
for i in range(10):
    if i % 2 == 0:
        continue
    print(i)  # affiche seulement les impairs
```

### Compréhensions de liste (list comprehensions)

```python
# Liste des carrés de 0 à 9
squares = [i ** 2 for i in range(10)]

# Filtrer + transformer
even_squares = [i ** 2 for i in range(10) if i % 2 == 0]
```

---

## 6. Fonctions

### Définition de base

```python
def say_hello():
    print("Hello!")

def add(a, b):
    return a + b

result = add(3, 4)  # 7
```

### Arguments avec valeur par défaut

```python
def greet(name="inconnu"):
    print(f"Bonjour {name}")

greet("Alice")
greet()
```

### Arguments nommés

```python
def power(base, exponent):
    return base ** exponent

power(2, 3)          # 8
power(exponent=3, base=2)  # 8
```

### `*args` et `**kwargs`

```python
def my_sum(*numbers):
    total = 0
    for n in numbers:
        total += n
    return total

print(my_sum(1, 2, 3))      # 6
print(my_sum(5, 10, 15, 20))# 50
```

```python
def show_info(**info):
    for key, value in info.items():
        print(key, "=", value)

show_info(name="Alice", age=25, city="Paris")
```

### Fonctions anonymes (lambda)

```python
square = lambda x: x ** 2
print(square(5))  # 25

# Exemple avec sorted
pairs = [(1, "a"), (3, "c"), (2, "b")]
pairs_sorted = sorted(pairs, key=lambda p: p[0])
```

### Portée des variables (scope)

* Variable **locale** : définie dans une fonction.
* Variable **globale** : définie en dehors.

```python
x = 10  # globale

def f():
    x = 5  # locale à la fonction
    print(x)  # 5

f()
print(x)  # 10
```

Si tu veux modifier la globale (à éviter en général) :

```python
x = 10

def change():
    global x
    x = 20
```

---

## 7. Modules et importation

### Importer un module

```python
import math

print(math.sqrt(16))   # 4.0
print(math.pi)
```

Autres syntaxes :

```python
from math import sqrt, pi
print(sqrt(25))
print(pi)

import math as m
print(m.cos(0))
```

### Créer son propre module

Fichier `my_module.py` :

```python
def add(a, b):
    return a + b
```

Dans un autre fichier :

```python
import my_module

result = my_module.add(2, 3)
```

---

## 8. Exceptions (try / except / finally)

### Gestion simple

```python
try:
    x = int(input("Entrez un entier : "))
    result = 10 / x
    print(result)
except ValueError:
    print("Ce n'est pas un entier valide")
except ZeroDivisionError:
    print("Division par zéro interdite")
```

### `finally` et `else`

```python
try:
    x = int(input("Entrez un entier : "))
except ValueError:
    print("Erreur de saisie")
else:
    print("Pas d’erreur, x =", x)
finally:
    print("Bloc finally exécuté dans tous les cas")
```

### Lever une exception

```python
def sqrt_positive(x):
    if x < 0:
        raise ValueError("x doit être >= 0")
    return x ** 0.5
```

---

## 9. Fichiers (I/O)

### Lecture

```python
# Méthode classique
f = open("data.txt", "r", encoding="utf-8")
content = f.read()
f.close()

# Méthode recommandée (with)
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
    # ou
    # lines = f.readlines()
```

### Écriture

```python
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("Hello\n")
    f.write("Ligne suivante\n")
```

* `"w"` : écrase le fichier
* `"a"` : ajoute à la fin (append)

---

## 10. Programmation orientée objet (OOP)

### Classe simple

```python
class Person:
    def __init__(self, name, age):
        # __init__ = constructeur
        self.name = name  # attribut d'instance
        self.age = age

    def say_hello(self):
        print(f"Bonjour, je m'appelle {self.name} et j'ai {self.age} ans")

# Utilisation
p = Person("Alice", 30)
p.say_hello()
print(p.name, p.age)
```

* `self` = l’objet lui-même (obligatoire comme 1er argument des méthodes d’instance).
* Attributs : `self.name`, `self.age`, etc.

### Attributs de classe vs d’instance

```python
class Counter:
    count = 0  # attribut de classe

    def __init__(self):
        Counter.count += 1

c1 = Counter()
c2 = Counter()
print(Counter.count)  # 2
```

### Encapsulation (convention)

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self._balance = balance  # convention: _ = "privé"

    def deposit(self, amount):
        self._balance += amount

    def get_balance(self):
        return self._balance
```

### Propriétés (`@property`)

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Température impossible")
        self._celsius = value
```

### Héritage

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print("...")

class Dog(Animal):
    def speak(self):
        print(f"{self.name} dit : Woof!")

class Cat(Animal):
    def speak(self):
        print(f"{self.name} dit : Miaou")

dog = Dog("Rex")
dog.speak()   # Rex dit : Woof!
```

### `super()` pour appeler la classe parente

```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

class Car(Vehicle):
    def __init__(self, brand, wheels):
        super().__init__(brand)  # appelle __init__ de Vehicle
        self.wheels = wheels
```

### Méthodes statiques et de classe

```python
class MathUtils:
    @staticmethod
    def add(a, b):
        return a + b

print(MathUtils.add(2, 3))
```

```python
class Person:
    population = 0

    def __init__(self, name):
        self.name = name
        Person.population += 1

    @classmethod
    def how_many(cls):
        return cls.population

p1 = Person("Alice")
p2 = Person("Bob")
print(Person.how_many())  # 2
```

### Méthodes spéciales (dunder methods)

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"({self.x}, {self.y})"

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

v1 = Vector(1, 2)
v2 = Vector(3, 4)
v3 = v1 + v2
print(v3)  # (4, 6)
```

---

## 11. Quelques éléments “bonus” utiles

### `if __name__ == "__main__":`

```python
def main():
    print("Programme principal")

if __name__ == "__main__":
    main()
```

* Permet de distinguer entre “script exécuté” et “module importé”.

### `pass`

```python
def todo():
    pass  # placeholder, ne fait rien
```

### `with` sur d’autres objets

Tout objet qui gère un “contexte” (ouverture/fermeture, début/fin, etc.) :

```python
with open("file.txt") as f:
    data = f.read()
```

---

Si tu veux, je peux ensuite te faire des **exercices progressifs** pour chaque partie (conditions, boucles, fonctions, classes) pour consolider tout ça.
