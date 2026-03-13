

# 🐍 Python : Gestion des Types et des Chaînes Multi-lignes

## 1\. Connaître le Type d'une Variable

Pour identifier le type de n'importe quelle variable en Python, utilisez la fonction intégrée `type()`.

| Fonction | Utilité | Exemple | Résultat |
| :--- | :--- | :--- | :--- |
| **`type(variable)`** | Retourne la classe ou le type de l'objet. | `type(42)` | `<class 'int'>` |

### ✅ Vérification du Type (Bonne Pratique)

Pour vérifier si une variable correspond à un type spécifique, utilisez `isinstance()`, car elle gère mieux les concepts d'héritage.

  * **Syntaxe :** `isinstance(variable, type_attendu)`
  * **Exemple :** `isinstance("bonjour", str)` retourne `True`.
  * **Vérification multiple :** `isinstance(variable, (int, float))`

-----

## 2\. Créer un String Multi-lignes

Utilisez les **triples guillemets** pour une lecture et une écriture aisées des chaînes de caractères s'étendant sur plusieurs lignes.

### 📝 Méthode Recommandée

```python
chaine = """
Première ligne de texte.
Deuxième ligne.
"""
# Note: Les sauts de ligne sont inclus dans la chaîne.
```

### ⚙️ Méthode Alternative

Utilisez le caractère de saut de ligne explicite (`\n`) :

```python
chaine = "Ligne 1\nLigne 2\nLigne 3"
```

-----

## 3\. Extraire le Contenu Ligne par Ligne

Pour transformer une chaîne multi-lignes en une liste de lignes individuelles, utilisez la méthode de chaîne **`splitlines()`**.

### 🌟 La fonction `splitlines()` (Indispensable)

  * **Rôle :** Divise la chaîne en une liste, chaque élément étant une ligne.
  * **Avantage :** Gère automatiquement et correctement les différents types de sauts de ligne (`\n`, `\r\n`, etc.).

<!-- end list -->

```python
texte = "A\nB\nC"
lignes = texte.splitlines()

# lignes est maintenant : ['A', 'B', 'C']
```

### Parcourir et Traiter chaque ligne

```python
for ligne in chaine_multilignes.splitlines():
    ligne_nettoyee = ligne.strip()  # Supprimer les espaces blancs indésirables

    if ligne_nettoyee:
        print(f"Ligne traitée : {ligne_nettoyee}")
```


## 4 Fiche Mémo Python : `strip()` vs `splitlines()`

| Caractéristique | `strip()` | `splitlines()` |
| :---: | :---: | :---: |
| **But Principal** | **Nettoyer les extrémités** d'une chaîne. | **Diviser** une chaîne en lignes. |
| **Action** | Supprime les caractères spécifiés (par défaut les espaces blancs : espace, `\n`, `\t`, etc.) du **début et de la fin**. | Divise la chaîne en une liste en utilisant tous les types de sauts de ligne (`\n`, `\r`, `\r\n`) comme séparateurs. |
| **Résultat** | Une **chaîne** unique et "élaguée". | Une **liste** de chaînes (les lignes). |
| **Syntaxe** | `chaine.strip([caractères])` | `chaine.splitlines([keepends=False])` |
| **Exemple** | `' \n Hello '.strip()` → `'Hello'` | `'L1\nL2'.splitlines()` → `['L1', 'L2']` |