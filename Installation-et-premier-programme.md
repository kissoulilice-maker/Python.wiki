# Installation et premier programme Python

Cette page explique comment installer Python, installer Visual Studio Code et configurer son environnement de développement pour programmer en Python.

## 1. Installer Python

Python est le langage qui permet d'exécuter nos programmes.

### Étape 1 : Télécharger Python

Rendez-vous sur le site officiel :

https://www.python.org/downloads/

Cliquez sur le bouton de téléchargement de Python pour Windows.

### Étape 2 : Installer Python

1. Ouvrez le fichier téléchargé.
2. Cochez la case **Add Python to PATH** si elle est proposée.
3. Cliquez sur **Install Now**.
4. Attendez la fin de l'installation.
5. Cliquez sur **Close**.

> **Important :** l'ajout de Python au PATH permet de lancer Python depuis le terminal.

### Étape 3 : Vérifier l'installation

1. Appuyez sur `Windows + R`.
2. Écrivez `cmd`.
3. Appuyez sur Entrée.

Tapez la commande suivante :

```bash
python --version
```

Exemple de résultat :

```text
Python 3.x.x
```

Si la version apparaît, Python est correctement installé.

## 2. Installer Visual Studio Code

Visual Studio Code (VS Code) est un éditeur de code qui permet d'écrire et d'organiser nos programmes.

### Étape 1 : Télécharger VS Code

Rendez-vous sur le site officiel :

https://code.visualstudio.com/

Cliquez sur **Download for Windows**.

### Étape 2 : Installer VS Code

1. Ouvrez le fichier téléchargé.
2. Acceptez les conditions d'utilisation.
3. Cliquez sur **Suivant**.
4. Choisissez le dossier d'installation.
5. Dans les tâches supplémentaires, vous pouvez cocher :
   - Ajouter une action « Ouvrir avec Code ».
   - Ajouter au PATH.
   - Créer une icône sur le bureau.
6. Cliquez sur **Installer**.
7. Une fois l'installation terminée, cliquez sur **Terminer**.

VS Code est maintenant installé sur votre ordinateur.

## 3. Configurer VS Code pour Python

Pour programmer en Python dans VS Code, il faut installer l'extension Python.

### Étape 1 : Ouvrir les extensions

1. Lancez Visual Studio Code.
2. Cliquez sur l'icône **Extensions** dans la barre latérale gauche.
3. Vous pouvez aussi utiliser le raccourci `Ctrl + Shift + X`.

### Étape 2 : Installer l'extension Python

1. Dans la barre de recherche, écrivez `Python`.
2. Recherchez l'extension publiée par **Microsoft**.
3. Cliquez sur **Install**.

Cette extension permet notamment :

- L'aide à l'écriture du code.
- La détection de certaines erreurs.
- Le débogage.
- La sélection de l'interpréteur Python.

### Étape 3 : Sélectionner l'interpréteur Python

1. Ouvrez la palette de commandes avec `Ctrl + Shift + P`.
2. Recherchez `Python: Select Interpreter`.
3. Sélectionnez la version de Python installée sur votre ordinateur.

L'interpréteur est le programme qui exécute réellement le code Python.

## 4. Créer son premier programme

Nous allons maintenant créer un petit programme pour vérifier que tout fonctionne.

### Étape 1 : Créer un dossier

Créez un dossier sur votre ordinateur nommé :

```text
MonPremierProjet
```

Dans VS Code, cliquez sur **File > Open Folder** et sélectionnez ce dossier.

### Étape 2 : Créer un fichier Python

1. Cliquez sur **New File**.
2. Nommez le fichier `hello.py`.
3. Vérifiez que le fichier possède bien l'extension `.py`.

### Étape 3 : Écrire le code

Dans le fichier `hello.py`, écrivez :

```python
print("Hello World !")
print("Mon premier programme Python fonctionne.")
```

La fonction `print()` permet d'afficher du texte dans la console.

## 5. Exécuter le programme

1. Dans VS Code, cliquez sur **Terminal**.
2. Sélectionnez **New Terminal**.
3. Vérifiez que le terminal se trouve dans le dossier du projet.
4. Tapez la commande :

```bash
python hello.py
```

Appuyez sur Entrée.

### Résultat attendu

```text
Hello World !
Mon premier programme Python fonctionne.
```

Si ces deux phrases apparaissent, votre premier programme fonctionne !

## 6. Résolution des problèmes

| Problème | Solution |
|---|---|
| Python n'est pas reconnu | Vérifier son installation et le PATH. |
| Le fichier ne s'exécute pas | Vérifier son nom et son extension `.py`. |
| Aucun interpréteur n'est sélectionné | Utiliser `Python: Select Interpreter`. |
| Le terminal ne trouve pas le fichier | Vérifier le dossier ouvert dans le terminal. |
| La commande `python` ne fonctionne pas | Essayer `py hello.py` sous Windows. |

## 7. À retenir

Pour programmer en Python avec VS Code, il faut :

1. Installer Python.
2. Installer Visual Studio Code.
3. Installer l'extension Python.
4. Sélectionner l'interpréteur.
5. Créer un fichier `.py`.
6. Exécuter son programme dans le terminal.

**Python exécute le programme, tandis que VS Code permet de l'écrire et de l'organiser.**

---

[Retour à l'accueil](Home)