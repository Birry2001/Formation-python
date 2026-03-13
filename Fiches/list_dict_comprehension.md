
---

# 📘 Fiche de lecture — Listes et Tuples en Python

---

# Structures de séquence

```python
ma_liste = [1, 2, 3]
mon_tuple = (1, 2, 3)
texte = "Python"
```

* Les **listes, tuples et strings** sont des **séquences**.
* Les éléments sont **ordonnés et indexés**.
* Chaque élément possède une **position (index)** dans la structure. ([ActuIA][1])

---

# Listes (mutables)

```python
notes = [10, 12, 14, 16]
print(notes)
```

* Une **liste** permet de stocker plusieurs valeurs dans une seule variable.
* Les éléments sont séparés par des **virgules** et entourés de **crochets `[ ]`**.
* Une liste peut contenir **différents types de données**.

Exemple :

```python
data = [10, "Python", 3.14, True]
```

* Contrairement aux tableaux de certains langages, les listes Python **acceptent des types différents**. ([Video Highlight | AI Video Summarizer][2])

---

# Indexing (accès par index)

```python
notes = [10, 12, 14, 16]

print(notes[0])
print(notes[2])
```

* L’**index** permet d’accéder à un élément.
* Les index commencent à **0**.

Exemple :

```
index :   0   1   2   3
valeur : 10  12  14  16
```

---

# Index négatif

```python
notes = [10, 12, 14, 16]

print(notes[-1])
print(notes[-2])
```

* Les index négatifs permettent d’accéder aux éléments **depuis la fin**.

Exemple :

```
-1 → dernier élément
-2 → avant-dernier
```

---

# Longueur d’une liste

```python
notes = [10, 12, 14, 16]

print(len(notes))
```

* La fonction **len()** permet de connaître le **nombre d’éléments** dans la liste.

---

# Slicing (extraire une sous-liste)

```python
notes = [10, 12, 14, 16, 18]

print(notes[1:4])
```

Résultat :

```
[12, 14, 16]
```

* Le **slicing** permet d’extraire une partie d’une liste.
* Syntaxe :

```
liste[debut:fin]
```

* L’index **fin n’est pas inclus**.

Exemples :

```python
notes[:3]
notes[2:]
notes[:]
```

---

# Modification d’une liste

```python
notes = [10, 12, 14]

notes[1] = 20
print(notes)
```

Résultat :

```
[10, 20, 14]
```

* Les listes sont **mutables**.
* On peut **modifier les valeurs** après la création.

---

# Erreur d’index

```python
notes = [10, 12, 14]

print(notes[5])
```

* Si l’index n’existe pas → **IndexError**.
* Il faut respecter les limites de la liste.

---

# Parcourir une liste avec une boucle

```python
notes = [10, 12, 14]

for note in notes:
    print(note)
```

* La boucle **for** permet de parcourir chaque élément de la liste.
* C’est la méthode la plus simple pour itérer sur une séquence.

---

# Tuples (immutables)

```python
point = (1, 2)

x, y = point
```

* Un **tuple** ressemble à une liste mais il est **immuable**.
* Une fois créé, on **ne peut plus modifier ses éléments**. ([Koor][3])
* Les tuples utilisent des **parenthèses `( )`**.

Exemple :

```python
coord = (3, 5)
```

---

# Accéder aux éléments d’un tuple

```python
coord = (3, 5, 7)

print(coord[0])
print(coord[2])
```

* Les tuples utilisent **le même système d’index que les listes**.

---

# Slicing sur un tuple

```python
coord = (1, 2, 3, 4)

print(coord[1:3])
```

Résultat :

```
(2, 3)
```

* Le slicing fonctionne **exactement comme avec les listes**.

---

# Dépacking de tuple

```python
point = (10, 20)

x, y = point

print(x)
print(y)
```

* Le **tuple unpacking** permet d’assigner plusieurs variables en une seule ligne.

---

# Différence liste vs tuple

```python
liste = [1, 2, 3]
tuple_ = (1, 2, 3)
```

Liste :

```python
liste[0] = 10
```

Tuple :

```python
tuple_[0] = 10
```

→ Erreur.

* Les **listes sont modifiables (mutables)**.
* Les **tuples sont non modifiables (immutables)**.

---

# Trois façons d’accéder aux éléments d’une liste

La vidéo conclut que l’on peut accéder aux éléments d’une liste de **trois manières** :

1️⃣ **Indexing**

```python
liste[0]
```

2️⃣ **Slicing**

```python
liste[1:3]
```

3️⃣ **Iterating**

```python
for element in liste:
    print(element)
```

Ces trois techniques permettent de manipuler les éléments d’une séquence. ([ActuIA][1])

---

# 🧠 Résumé global de la vidéo

La vidéo explique :

* les **séquences Python**
* la **création de listes**
* l’**indexing**
* le **slicing**
* la **modification des listes**
* l’**itération avec for**
* les **tuples**
* la **différence entre mutabilité et immutabilité**
* le **dépacking de tuples**

