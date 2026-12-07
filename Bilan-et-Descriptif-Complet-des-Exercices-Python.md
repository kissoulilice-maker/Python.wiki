# Bilan et Descriptif Complet des Exercices Python

Ce document récapitule l'ensemble des scripts réalisés (`hello.py`, `Jlog01.py`, `Jlog02.py`, `textScane.py`), leur fonctionnement ainsi que toutes les commandes et fonctions Python utilisées.

---

## 1. Calculatrice en boucle (`hello.py`)

* **Objectif :** Demander deux nombres à l'utilisateur pour calculer leur somme et leur puissance en boucle.
* **Commandes et fonctions :**
  * `reponse = "oui"` : Crée et initialise la variable `reponse` pour pouvoir entrer dans la boucle.
  * `while reponse == "oui":` : Répète les instructions tant que la variable `reponse` est égale à `"oui"`.
  * `input("message")` : Demande une saisie clavier à l'utilisateur.
  * `float(...)` : Convertit le texte saisi en nombre décimal.
  * `print(f"...")` : Affiche un message formaté (f-string) avec les variables intégrées.
  * `+` et `**` : Opérateurs mathématiques pour l'addition et la puissance.
  * `.strip()` et `.lower()` : Nettoient les espaces inutiles et convertissent le texte en minuscules.

---

## 2. Journal de connexion texte (`Jlog01.py` → `log.txt`)

* **Objectif :** Enregistrer le nom d'un utilisateur ainsi que la date et l'heure de connexion dans un fichier texte.
* **Commandes et fonctions :**
  * `from datetime import datetime` : Importe la classe `datetime` pour gérer la date et l'heure.
  * `reponse = "oui"` : Initialise la variable de contrôle de la boucle.
  * `while reponse == "oui":` : Boucle permettant d'enregistrer plusieurs connexions à la suite.
  * `datetime.now()` : Récupère la date et l'heure actuelles exactes de l'ordinateur.
  * `.strftime('%Y-%m-%d %H:%M:%S')` : Formate la date et l'heure (`Année-Mois-Jour Heure:Minute:Seconde`).
  * `open("log.txt", "a", encoding="utf8")` : Ouvre (ou crée) le fichier en mode ajout (`"a"`) avec gestion des accents (`utf8`).
  * `fi.write(...)` : Écrit du texte dans le fichier ouvert (`\n` permet de passer à la ligne suivante).
  * `fi.close()` : Ferme proprement le fichier pour sauvegarder les modifications.
  * `#` : Ajoute des commentaires explicatifs dans le code.

---

## 3. Génération de rapport web (`Jlog02.py` → `loge.html`)

* **Objectif :** Générer automatiquement une page web HTML contenant l'historique des connexions et l'ouvrir dans le navigateur.
* **Commandes et fonctions :**
  * `import webbrowser` : Importe le module permettant de contrôler le navigateur web.
  * `reponse = "oui"` : Initialise la condition de départ de la boucle.
  * `open("loge.html", "w", encoding="utf8")` : Crée le fichier web `loge.html` en écriture.
  * `fi.write("<html><head><meta charset='utf-8'></head><body>\n")` : Écrit la structure de base d'une page HTML5.
  * `webbrowser.open("loge.html")` : Ouvre automatiquement le fichier HTML généré dans le navigateur par défaut.

---

## 4. Détecteur de mots-clés / Analyse de texte (`textScane.py`)

* **Objectif :** Analyser un texte saisi pour détecter la présence d'un caractère suspect (`€`) et rediriger vers le site gouvernemental de cybersécurité.
* **Commandes et fonctions :**
  * `reponse = "oui"` : Initialise la boucle d'analyse de texte.
  * `if "€" in texte.lower():` : Condition vérifiant si le symbole `"€"` est présent dans le texte.
  * `in` : Opérateur d'appartenance qui recherche une sous-chaîne dans un texte.
  * `else:` : Bloc exécuté si la condition du `if` est fausse.
  * `webbrowser.open("https://cyber.gouv.fr")` : Ouvre le site officiel de l'ANSSI dans le navigateur à la fin du programme.

---

## Lexique récapitulatif de toutes les commandes

| Commande / Fonction | Rôle principal |
| :--- | :--- |
| `variable = valeur` (ex: `reponse = "oui"`) | Créer une variable et lui affecter une valeur |
| `==` | Comparer deux valeurs (tester l'égalité) |
| `import` / `from ... import` | Charger des modules externes (`datetime`, `webbrowser`) |
| `#` | Écrire un commentaire ignoré par Python |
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
