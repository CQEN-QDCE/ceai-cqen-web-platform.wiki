#### 1. Écrire sa documentation en markdown dans un dossier appelé "docs" à la racine du site
#### 2. Respecter la syntaxe et bonnes pratiques du langage Markdown: https://www.markdownguide.org/basic-syntax/


Exemple: 

❌
```Markdown
Lorem ipsum dolor sit amet, consectetur adipiscing elit
---
Lorem ipsum dolor sit amet, consectetur adipiscing elit
```
✅
```Markdown
Lorem ipsum dolor sit amet, consectetur adipiscing elit

---

Lorem ipsum dolor sit amet, consectetur adipiscing elit
```

#### 3. Les liens doivent être des url absolues, et non des chemins relatifs.

> Note: pour obtenir l'adresse d'une image stockée sur votre dépôt, vous n'avez qu'à ajouter "`?raw=true`" à l'url ou bien faire un clic droit sur l'image et copier son adresse.

Exemple:

❌
```Markdown
![The San Juan Mountains are beautiful!](/assets/images/san-juan-mountains.jpg "San Juan Mountains")
```
✅
```Markdown
![The San Juan Mountains are beautiful!](https://mdg.imgix.net/assets/images/san-juan-mountains.jpg?auto=format&fit=clip&q=40&w=1080 "San Juan Mountains")
```