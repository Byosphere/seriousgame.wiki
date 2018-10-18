# Paramètres génériques à tous les composants
```javascript
{
    "name": "QuizzButton",
    "cols": "1 / 2",
    "rows": "2 / 2",
    "actionsToDisplay": "action1",
    "actionToHide": "action2",
    "clickAction": "action3",
    "params": {...}
}
```
* **name** : Nom du type de composant à afficher
* **cols** : position en colonne de l'élément sur la grille (colonne de début / colonne de fin)
* **rows** : position en ligne de l'élément sur la grille (ligne de début / ligne de fin)
* **actionToDisplay** : (_facultatif_) Identifiant de l'action qui déclenche l'affichage de ce composant
* **actionToHide** : (_facultatif_) Identifiant de l'action qui déclenche la disparition de ce composant
* **clickAction** : (_facultatif_) Action envoyée lors du clic sur le composant
* **params** : (_facultatif_) Valeurs spécifiques à chaque composant
# QuizzButton
```javascript
"params": {
    "question": "question du quizz ?",
    "answers": [
        {
            "label": "Reponse 1",
            "correct": false,
            "details": " jsqjld sklqj dkqsj lqsjdl qkj" 
        },
        {
            "label": "Reponse 2",
            "correct": false,
            "details": " jsqjld sklqj dkqsj lqsjdl qkj" 
        },
        {
            "label": "Reponse 3",
            "correct": true,
            "details": " jsqjld sklqj dkqsj lqsjdl qkj" 
        },
        {
            "label": "Reponse 4",
            "correct": false,
            "details": " jsqjld sklqj dkqsj lqsjdl qkj" 
        }
    ]
}
```
# ActionButton