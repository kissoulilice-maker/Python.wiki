# Python et cybersécurité

Python est un langage très utilisé dans le domaine de la cybersécurité. Il permet d'automatiser des tâches, d'analyser des données et de comprendre le fonctionnement des réseaux informatiques.

Son utilisation doit toujours respecter la loi et les autorisations données.

## 1. Les utilisations de Python en cybersécurité

Python peut être utilisé pour :

- Analyser des fichiers et des journaux système (logs).
- Automatiser certaines tâches de sécurité.
- Analyser des communications réseau.
- Vérifier l'intégrité des fichiers.
- Communiquer avec des services Web.
- Développer des outils de diagnostic.

## 2. Les bibliothèques importantes

Une bibliothèque est un ensemble de fonctionnalités que l'on peut utiliser dans un programme.

### A. Socket

La bibliothèque `socket` permet de créer des communications entre plusieurs machines.

Elle permet notamment de comprendre :
- Les adresses IP.
- Les ports réseau.
- Les communications client-serveur.

### B. Hashlib

La bibliothèque `hashlib` permet de calculer une empreinte numérique appelée **hachage**.

Exemple avec SHA-256 :

```python
import hashlib

message = "Bonjour"

empreinte = hashlib.sha256(
    message.encode("utf-8")
).hexdigest()

print(empreinte)
```

Le hachage permet notamment de vérifier si un fichier a été modifié.

**Attention :** le hachage n'est pas du chiffrement. Il ne permet pas de retrouver directement le message d'origine.

### C. Requests

La bibliothèque `requests` permet d'envoyer des requêtes HTTP vers des serveurs Web.

Elle peut être utilisée pour communiquer avec des API et récupérer des informations.

### D. Scapy

La bibliothèque `scapy` permet de manipuler et d'analyser des paquets réseau.

Elle est notamment utilisée pour apprendre les protocoles réseau et réaliser des analyses dans un environnement autorisé.

## 3. Bibliothèques standard et externes

Il existe deux catégories de bibliothèques :

| Bibliothèque | Catégorie |
|---|---|
| `socket` | Standard |
| `hashlib` | Standard |
| `requests` | Externe |
| `scapy` | Externe |

Les bibliothèques standard sont intégrées à Python. Les bibliothèques externes doivent généralement être installées séparément.

## 4. Les bonnes pratiques en cybersécurité

Lorsqu'on utilise Python en cybersécurité, il faut respecter plusieurs règles :

- Travailler uniquement sur des systèmes autorisés.
- Utiliser un laboratoire de test pour apprendre.
- Ne jamais divulguer des informations confidentielles.
- Protéger les mots de passe et les clés secrètes.
- Vérifier les données reçues par un programme.
- Respecter la législation.

## 5. À retenir

Python est un outil intéressant pour la cybersécurité grâce à ses bibliothèques et ses capacités d'automatisation.

Il permet notamment d'analyser des fichiers, de comprendre les réseaux et de développer des outils de défense.

---

[Retour à l'accueil](Home)