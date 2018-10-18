La création d'une nouvelle story se fait en plusieurs étapes qui sont détaillées ici :
Chaque story est dans un fichier .json à placer dans le dossier : data/stories/ 
Le nom du fichier n'est pas important.
## 1. Paramètres d'une story
```javascript
{
    "id": 1,
    "name": "Story 1",
    "description": "Story test pour commencer",
    "nbPlayers": 2,
    "roles": [1,2,3],
    "actions": [{...}, {...}, {...}],
    "interfaces": [{...}, {...}, {...}]
}
```
* **id** : Identifiant unique de la story
* **name** : Intitulé de la story
* **description** : _(facultatif)_ Description de la story
* **nbPlayers** : Nombre de joueurs connectés au serveur requis pour lancer la partie
* **roles** : Liste des identifiants des rôles disponibles dans cette story (doit être supérieur ou égal au nombre de joueurs requis)
* **actions** : Liste des actions de la story (voir chapitre suivant)
* **interfaces** : UNE interface par joueur (voir chapitre interfaces)

## 2. Création des Actions
La liste des actions est la retranscription directe de la frise affichée sur l'écran du maître du jeu. Elles doivent impérativement être placées dans **l'ordre de déclenchement**.
```javascript
{
    "id": "action3",
    "name": "Une action 3",
    "description": "Action utilisée pour afficher tel composant",
    "master": true
}
```
* **id** : Identifiant unique de l'action (attention c'est obligatoirement une chaine de caractères sans accents et non uniquement un nombre comme les autres)
* **name** : Intitulé de l'action
* **description** : (_facultatif_) Description de l'action
* **master** : (_facultatif_) true/false indique si cette action figure sur le panneau du maître du jeu
## 3. Création des Interfaces
Les interfaces sont l'ensemble des écrans possibles pour chaque rôle. Il y a donc obligatoirement **une interface par rôle**.
```javascript
{
    "roleId": 1
    "pages": [{...}, {...}, {...}],
    "cols": 6,
    "rows": 6,
    "displayIa": true
    "messages": [{...}, {...}, {...}]
}
```
* **roleId** : Identifiant du rôle lié à cette interface
* **pages** : Description des pages qui composent cette interface (voir chapitre suivant)
* **cols** : nombre de colonnes pour la grille (où placer les composants) des pages. Cette valeur peut être surchargée dans chaque page.
* **cols** : nombre de lignes pour la grille (où placer les composants) des pages. Cette valeur peut être surchargée dans chaque page.
* **displayIa** : true/false affiche ou non l'IA dans l'interface (en haut à droite de l'écran)
* **messages** : (_facultatif_) Liste des messages possibles affichés par l'IA (voir chapitre de configuration de l'IA)
## 4. Ajout des pages de Composants
```javascript
{
    "id": 1,
    "background": "./img.png",
    "components": [{...}, {...}, {...}],
    "cols": 5,
    "rows": 8
}
```
* **id** : identifiant unique d'une page
* **background** : (_facultatif_) image utilisé en fond de la grille pour la page donnée
* **components** : Liste des composants présent sur la grille de cette page (voir chapitre sur la liste des composants)
* **cols** : (_facultatif_) nombre de colonnes pour la grille (surcharge de la valeur de l'interface)
* **rows** : (_facultatif_) nombre de lignes pour la grille (surcharge de la valeur de l'interface)