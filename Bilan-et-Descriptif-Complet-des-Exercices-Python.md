# Bilan et Descriptif Complet des Exercices Python

Ce document récapitule l'ensemble des scripts réalisés, leur fonctionnement ainsi que toutes les commandes et fonctions Python utilisées.

---

## 1. Calculatrice en boucle

* **Objectif :** Demander deux nombres à l'utilisateur pour calculer leur somme et leur puissance en boucle.

### Commandes et fonctions utilisées :
* `while condition:` : Boucle qui répète les instructions tant que la réponse est `"oui"`.
* `input("message")` : Demande une saisie clavier à l'utilisateur.
* `float(...)` : Convertit le texte saisi en nombre décimal (à virgule).
* `print(f"...")` : Affiche un message formaté (f-string) avec les variables intégrées.
* `+` et `**` : Opérateurs mathématiques pour l'addition et la puissance (exposant).
* `.strip()` : Supprime les espaces inutiles avant et après la saisie.
* `.lower()` : Convertit toute la chaîne de caractères en minuscules.

---

## 2. Journal de connexion texte (`log.txt`)

* **Objectif :** Enregistrer le nom d'un utilisateur ainsi que la date et l'heure de connexion dans un fichier texte.

### Commandes et fonctions utilisées :
* `from datetime import datetime` : Importe la classe `datetime` pour gérer la date et l'heure.
* `datetime.now()` : Récupère la date et l'heure actuelles exactes de l'ordinateur.
* `.strftime('%Y-%m-%d %H:%M:%S')` : Formate la date et l'heure en texte lisible (`Année-Mois-Jour Heure:Minute:Seconde`).
* `open("log.txt", "w", encoding="utf8")` : Ouvre (ou crée) le fichier en mode écriture (`"w"` pour écraser) avec gestion des accents (`utf8`).
* `fi.write(...)` : Écrit du texte à l'intérieur du fichier ouvert.
* `\n` : Caractère spécial permettant d'effectuer un retour à la ligne dans le fichier.
* `fi.close()` : Ferme proprement le fichier pour sauvegarder les modifications.

---

## 3. Génération de rapport web (`Jlog02.py` → `loge.html`)

* **Objectif :** Générer automatiquement une page web HTML contenant l'historique des connexions et l'ouvrir dans le navigateur.

### Commandes et fonctions utilisées :
* `import webbrowser` : Importe le module permettant de contrôler le navigateur web.
* `open("loge.html", "w", encoding="utf8")` : Crée le fichier web `loge.html` en écriture.
* `fi.write("<html><head><meta charset='utf-8'></head><body>\n")` : Écrit la structure de base d'une page HTML5.
* `webbrowser.open("loge.html")` : Ouvre automatiquement le fichier HTML généré dans le navigateur par défaut.

---

## 4. Détecteur de mots-clés / Analyse de texte (`textScane.py`)

* **Objectif :** Analyser un texte saisi pour détecter la présence d'un caractère suspect (`€`) et rediriger vers le site gouvernemental de cybersécurité.

### Commandes et fonctions utilisées :
* `if "€" in texte.lower():` : Condition vérifiant si le symbole `"€"` est présent dans le texte (en minuscules).
* `in` : Opérateur d'appartenance qui recherche une sous-chaîne dans un texte.
* `else:` : Bloc exécuté si la condition du `if` est fausse (aucun caractère suspect trouvé).
* `webbrowser.open("https://cyber.gouv.fr")` : Ouvre une URL externe (le site de l'ANSSI) dans le navigateur à la fin du programme.

---

## Lexique récapitulatif de toutes les commandes

| Commande / Fonction | Rôle principal |
| :--- | :--- |
| `import` / `from ... import` | Charger des modules externes (`datetime`, `webbrowser`) |
| `print()` | Afficher un résultat ou un message dans la console |
| `input()` | Récupérer une saisie de l'utilisateur |
| `float()` | Convertir du texte en nombre décimal |
| `.strip()` | Nettoyer les espaces en début et fin de texte |
| `.lower()` | Passer un texte en minuscules |
| `while` | Créer une boucle répétitive conditionnelle |
| `if` / `else` | Créer des conditions (si / sinon) |
| `in` | Vérifier la présence d'un élément dans un texte |
| `datetime.now()` | Obtenir la date et l'heure actuelles |
| `.strftime()` | Mettre en forme une date/heure |
| `open()` | Ouvrir ou créer un fichier (`.txt`, `.html`) |
| `.write()` | Écrire des données dans un fichier |
| `.close()` | Fermer et enregistrer un fichier |
| `webbrowser.open()` | Lancer un fichier local ou un site web dans le navigateur |
