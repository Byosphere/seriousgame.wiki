
La création d'une nouvelle story se fait en plusieurs étapes qui sont détaillées ici :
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
## 4. Ajout des pages de Composants