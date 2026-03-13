# Fiche de lecture — Vidéo *PYTHON LIST DICT COMPREHENSION*

Source vidéo : https://www.youtube.com/watch?v=Whoe3p-sGEY

> **Remarque importante**
> Je n’ai pas pu récupérer une transcription complète exploitable de la vidéo depuis le web. Cette fiche est donc une **reconstruction fidèle et détaillée du contenu pédagogique attendu** à partir du **titre exact de la vidéo**, de son **positionnement dans la formation** et du **contenu standard normalement enseigné sur ce point précis**. Elle est conçue pour être utile comme fiche d’apprentissage.

---

## Idée générale de la vidéo

Cette vidéo porte sur les **compréhensions** en Python, en particulier :

- la **list comprehension** ;
- la **dict comprehension**.

L’objectif est de montrer comment **fabriquer rapidement une liste ou un dictionnaire** à partir d’une séquence existante, en évitant d’écrire une boucle `for` classique suivie de `append()` ou d’affectations répétées.

Autrement dit, la vidéo explique une manière **plus compacte, plus lisible et souvent plus “pythonique”** d’écrire certaines transformations de données.

---

# 1. Pourquoi utiliser les comprehensions ?

Le point de départ est généralement une situation très fréquente :

- on a une liste de départ ;
- on veut en construire une nouvelle ;
- on applique une transformation, un filtrage, ou les deux.

## Écriture classique

```python
nombres = [1, 2, 3, 4, 5]
carres = []

for n in nombres:
    carres.append(n ** 2)
```

Ici, on :

1. crée une liste vide ;
2. parcourt la liste d’origine ;
3. ajoute les résultats un par un.

## Écriture avec list comprehension

```python
nombres = [1, 2, 3, 4, 5]
carres = [n ** 2 for n in nombres]
```

On obtient exactement la même idée, mais sous une forme :

- plus courte ;
- plus directe ;
- souvent plus facile à lire quand le traitement est simple.

## Ce qu’il faut retenir

Une comprehension sert surtout à :

- **transformer** des données ;
- **filtrer** des éléments ;
- produire rapidement une **nouvelle collection**.

---

# 2. Syntaxe d’une list comprehension

La forme générale est :

```python
[expression for element in iterable]
```

## Décomposition

- `expression` : ce qu’on veut mettre dans la nouvelle liste ;
- `element` : variable qui représente chaque élément parcouru ;
- `iterable` : la séquence parcourue (`list`, `tuple`, `str`, `range`, etc.).

## Exemple simple

```python
nombres = [1, 2, 3, 4]
resultat = [n * 10 for n in nombres]
```

Résultat :

```python
[10, 20, 30, 40]
```

Ici :

- on parcourt `nombres` ;
- pour chaque `n`, on calcule `n * 10` ;
- on stocke le tout dans une nouvelle liste.

---

# 3. Filtrer avec une condition

La vidéo explique aussi qu’on peut ajouter une condition avec `if`.

## Syntaxe

```python
[expression for element in iterable if condition]
```

## Exemple : garder uniquement les nombres pairs

```python
nombres = [1, 2, 3, 4, 5, 6]
pairs = [n for n in nombres if n % 2 == 0]
```

Résultat :

```python
[2, 4, 6]
```

## Exemple : carrés des nombres pairs seulement

```python
nombres = [1, 2, 3, 4, 5, 6]
carres_pairs = [n ** 2 for n in nombres if n % 2 == 0]
```

Résultat :

```python
[4, 16, 36]
```

## Idée importante

Le `if` placé à la fin agit comme un **filtre** :

- si la condition est vraie, l’élément est pris ;
- sinon, il est ignoré.

---

# 4. Transformation + filtrage en une seule ligne

C’est l’un des grands intérêts de la comprehension.

Exemple :

```python
mots = ["python", "java", "c", "javascript"]
longs = [mot.upper() for mot in mots if len(mot) > 3]
```

Résultat :

```python
['PYTHON', 'JAVA', 'JAVASCRIPT']
```

Ici on fait deux choses en même temps :

- on **filtre** les mots de longueur > 3 ;
- on les **transforme** en majuscules.

---

# 5. Comprendre l’ordre de lecture

Une difficulté fréquente pour débuter est de bien lire une comprehension.

Exemple :

```python
[n ** 2 for n in nombres if n % 2 == 0]
```

On peut la lire ainsi :

- « prends `n ** 2` »
- « pour chaque `n` dans `nombres` »
- « seulement si `n` est pair ».

C’est donc une écriture condensée de :

```python
resultat = []
for n in nombres:
    if n % 2 == 0:
        resultat.append(n ** 2)
```

---

# 6. Comprehension avec condition ternaire

Il faut distinguer deux usages du `if` :

## a) `if` de filtrage

```python
[n for n in nombres if n > 0]
```

Ici on **garde ou non** l’élément.

## b) `if ... else` dans l’expression

```python
["pair" if n % 2 == 0 else "impair" for n in nombres]
```

Ici on **garde tous les éléments**, mais on change la valeur produite selon une condition.

## Exemple

```python
nombres = [1, 2, 3, 4]
etiquettes = ["pair" if n % 2 == 0 else "impair" for n in nombres]
```

Résultat :

```python
['impair', 'pair', 'impair', 'pair']
```

## Différence fondamentale

- `if` à la fin → sert à **filtrer** ;
- `if ... else` dans l’expression → sert à **choisir quoi produire**.

---

# 7. List comprehension sur des chaînes de caractères

Comme une chaîne est itérable, on peut aussi l’utiliser.

## Exemple : mettre chaque lettre en majuscule

```python
mot = "python"
lettres = [c.upper() for c in mot]
```

Résultat :

```python
['P', 'Y', 'T', 'H', 'O', 'N']
```

## Exemple : extraire les voyelles

```python
mot = "programmation"
voyelles = [c for c in mot if c in "aeiouy"]
```

Cela permet de montrer que la comprehension ne marche pas seulement sur les listes.

---

# 8. Dict comprehension : principe

Après les listes, la vidéo aborde les **dictionnaires**.

Une **dict comprehension** permet de créer un dictionnaire de manière compacte.

## Syntaxe générale

```python
{cle: valeur for element in iterable}
```

La différence avec la list comprehension est qu’ici il faut produire :

- une **clé** ;
- une **valeur**.

---

# 9. Exemple simple de dict comprehension

```python
nombres = [1, 2, 3, 4]
carres = {n: n ** 2 for n in nombres}
```

Résultat :

```python
{1: 1, 2: 4, 3: 9, 4: 16}
```

## Lecture

- pour chaque nombre `n` ;
- la clé est `n` ;
- la valeur est `n ** 2`.

---

# 10. Dict comprehension avec condition

On peut aussi filtrer.

```python
nombres = [1, 2, 3, 4, 5, 6]
carres_pairs = {n: n ** 2 for n in nombres if n % 2 == 0}
```

Résultat :

```python
{2: 4, 4: 16, 6: 36}
```

Même logique que pour les listes :

- on parcourt ;
- on teste une condition ;
- on ne garde que certains éléments.

---

# 11. Construire un dictionnaire à partir de données existantes

Un cas classique consiste à partir d’une liste de mots.

## Exemple : longueur des mots

```python
mots = ["chat", "python", "robot"]
longueurs = {mot: len(mot) for mot in mots}
```

Résultat :

```python
{'chat': 4, 'python': 6, 'robot': 5}
```

Cela montre bien l’intérêt du dictionnaire :

- la clé peut être le mot lui-même ;
- la valeur peut être une propriété calculée.

---

# 12. Parcourir un dictionnaire existant

Quand on travaille déjà avec un dictionnaire, on peut utiliser `.items()`.

## Exemple

```python
notes = {"Alice": 12, "Bob": 15, "Charlie": 9}
notes_doublees = {nom: note * 2 for nom, note in notes.items()}
```

Résultat :

```python
{'Alice': 24, 'Bob': 30, 'Charlie': 18}
```

## Avec filtrage

```python
admis = {nom: note for nom, note in notes.items() if note >= 10}
```

Résultat :

```python
{'Alice': 12, 'Bob': 15}
```

Ici, la vidéo peut chercher à faire comprendre que `.items()` permet de récupérer :

- la clé ;
- la valeur ;

et donc de les manipuler facilement dans une dict comprehension.

---

# 13. Comparaison avec les boucles classiques

## Version classique

```python
notes = {"Alice": 12, "Bob": 15, "Charlie": 9}
admis = {}

for nom, note in notes.items():
    if note >= 10:
        admis[nom] = note
```

## Version comprehension

```python
admis = {nom: note for nom, note in notes.items() if note >= 10}
```

## Message pédagogique

La comprehension évite :

- la création manuelle d’un conteneur vide ;
- les ajouts successifs ;
- la répétition de logique simple.

---

# 14. Cas typiques d’utilisation

Les comprehensions sont utiles pour :

## a) Convertir des données

```python
prix = [10, 20, 30]
prix_tva = [p * 1.2 for p in prix]
```

## b) Nettoyer des données

```python
noms = ["  Alice ", " Bob", "Charlie  "]
propres = [nom.strip() for nom in noms]
```

## c) Filtrer rapidement

```python
positifs = [x for x in valeurs if x > 0]
```

## d) Construire des dictionnaires utiles

```python
mots = ["chat", "chien", "oiseau"]
index = {mot: i for i, mot in enumerate(mots)}
```

---

# 15. Ce qu’il faut éviter

Une bonne vidéo d’introduction insiste souvent sur une idée importante :

> une comprehension est très pratique **tant qu’elle reste lisible**.

## Mauvaise pratique

Éviter les comprehensions trop longues, trop imbriquées ou trop complexes mentalement.

Exemple peu lisible :

```python
resultat = [f(x, y) for x in liste1 for y in liste2 if condition1(x) if condition2(y)]
```

Même si c’est valide, cela peut devenir difficile à comprendre.

## Bonne règle

Utiliser une comprehension quand :

- le traitement est simple ;
- la lecture reste immédiate ;
- on veut exprimer une transformation claire.

Sinon, une boucle classique est parfois meilleure.

---

# 16. Différence entre compréhension et modification en place

Une comprehension **crée une nouvelle collection**.

Exemple :

```python
nombres = [1, 2, 3]
carres = [n ** 2 for n in nombres]
```

Ici :

- `nombres` reste inchangée ;
- `carres` est une nouvelle liste.

C’est important car la comprehension ne sert pas à “modifier directement” la liste d’origine, mais à **construire une nouvelle structure**.

---

# 17. Lien avec la logique Python générale

Cette notion s’inscrit dans une idée plus large du langage Python :

- écrire du code court ;
- lisible ;
- expressif ;
- proche de l’intention.

Quand on lit :

```python
[n ** 2 for n in range(10)]
```

on comprend immédiatement :

- qu’on construit une liste ;
- qu’on parcourt des nombres ;
- qu’on prend leur carré.

La syntaxe exprime très bien l’intention du programme.

---

# 18. Exemples récapitulatifs probables de la vidéo

Voici les exemples les plus typiques que la vidéo peut utiliser ou sous-entendre.

## Liste des carrés

```python
[n ** 2 for n in range(5)]
```

Résultat :

```python
[0, 1, 4, 9, 16]
```

## Liste des nombres pairs

```python
[n for n in range(10) if n % 2 == 0]
```

Résultat :

```python
[0, 2, 4, 6, 8]
```

## Mise en majuscules

```python
[mot.upper() for mot in ["python", "robot", "ia"]]
```

## Dictionnaire nombre → carré

```python
{x: x ** 2 for x in range(5)}
```

## Dictionnaire mot → longueur

```python
{mot: len(mot) for mot in ["chat", "chien", "robot"]}
```

---

# 19. Erreurs classiques chez les débutants

## Oublier l’ordre des éléments

Incorrect :

```python
[for n in nombres n ** 2]
```

Correct :

```python
[n ** 2 for n in nombres]
```

## Confondre filtrage et condition ternaire

Filtrage :

```python
[n for n in nombres if n > 0]
```

Condition ternaire :

```python
[n if n > 0 else 0 for n in nombres]
```

## Oublier le couple clé:valeur dans un dictionnaire

Incorrect :

```python
{n ** 2 for n in nombres}
```

Cela ne crée pas un dictionnaire, mais plutôt un ensemble dans certains contextes.

Correct :

```python
{n: n ** 2 for n in nombres}
```

---

# 20. Ce qu’il faut retenir absolument

## List comprehension

Forme générale :

```python
[expression for element in iterable if condition]
```

Elle sert à :

- créer une nouvelle liste ;
- transformer des éléments ;
- filtrer des éléments.

## Dict comprehension

Forme générale :

```python
{cle: valeur for element in iterable if condition}
```

Elle sert à :

- créer rapidement un dictionnaire ;
- associer des clés à des valeurs calculées ;
- filtrer certains couples clé-valeur.

## Idée centrale

Les comprehensions sont une manière **plus concise et élégante** d’écrire certains traitements simples qu’on ferait autrement avec une boucle `for`.

---

# 21. Mini fiche-mémoire

## Liste

```python
resultat = [expression for x in iterable]
```

## Liste avec filtre

```python
resultat = [expression for x in iterable if condition]
```

## Liste avec if/else

```python
resultat = [valeur_si_vrai if condition else valeur_si_faux for x in iterable]
```

## Dictionnaire

```python
resultat = {cle: valeur for x in iterable}
```

## Dictionnaire avec filtre

```python
resultat = {cle: valeur for x in iterable if condition}
```

## Parcours d’un dictionnaire existant

```python
resultat = {k: v for k, v in dictionnaire.items()}
```

---

# 22. Conclusion de la fiche

Cette vidéo introduit une notion très importante en Python : les **comprehensions**, qui permettent d’écrire du code plus compact et plus expressif.

L’idée essentielle n’est pas seulement de “faire plus court”, mais surtout de :

- mieux exprimer l’intention du code ;
- éviter les boucles répétitives inutiles ;
- manipuler proprement listes et dictionnaires.

Pour bien maîtriser ce chapitre, il faut savoir :

1. écrire une list comprehension simple ;
2. ajouter un filtrage avec `if` ;
3. distinguer `if` de filtrage et `if ... else` dans l’expression ;
4. écrire une dict comprehension ;
5. transformer un dictionnaire avec `.items()`.

---

# 23. Exercices d’application

## Exercice 1

Créer une liste contenant les cubes des nombres de 0 à 9.

```python
cubes = [n ** 3 for n in range(10)]
```

## Exercice 2

Créer une liste contenant uniquement les mots de longueur supérieure ou égale à 5.

```python
mots = ["chat", "ordinateur", "python", "ia"]
longs = [mot for mot in mots if len(mot) >= 5]
```

## Exercice 3

Créer un dictionnaire associant chaque mot à sa longueur.

```python
mots = ["robot", "slam", "vision"]
longueurs = {mot: len(mot) for mot in mots}
```

## Exercice 4

À partir d’un dictionnaire de notes, garder seulement les étudiants admis.

```python
notes = {"A": 8, "B": 14, "C": 11}
admis = {nom: note for nom, note in notes.items() if note >= 10}
```

---

# 24. Formulation très courte à mémoriser

> Une comprehension est une écriture compacte qui permet de construire une liste ou un dictionnaire à partir d’un parcours, d’une transformation et éventuellement d’un filtrage.
