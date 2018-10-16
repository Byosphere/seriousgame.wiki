Pour créer un nouveau rôle utilisable dans l'application, il faut l'ajouter dans le fichier de configuration "roles.json".
Voici la liste des paramètres possibles pour un rôle :
```javascript 
{
    "id": 1,
    "name": "Rôle Fictif",
    "description": "lorem isdfoiqsdhf qlksdjqkldj qksl jqslk jqks jqld",
    "img": "./image.png",
    "disabled": false
},
```
* **id** : identifiant unique utilisé comme référence lorsque les rôles disponibles sont indiqués dans les stories
* **name** : Intitulé du rôle
* **description** : Description rapide du rôle
* **img** : Image utilisée lors de l'écran de sélection des rôles
* **disabled** : indique si le rôle est libre ou déjà pris (mettre à _false_ par défaut)