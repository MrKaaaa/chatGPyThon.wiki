# Welcome to the chatGPyThon wiki!

## Explication de l'application web
L'application consiste dans la création de réponses automatiques à des emails.
Elle est divisée en deux parties, frontend et backend.

### Backend

Le backend est réalisé avec python.
Ceci permet d'utiliser faciliment le concept de "Thread" avec la librarie ''.

Le backend met à disposition un 'endpoint' qui sera appelé par le frontent en fournissant le texte de l'email qu'on veux processer.

### Frontend
Le frontend est réalisé avec le framework "ReactJS"
La librairie 'Material UI' a été utilisée pour styler l'application

Il permet:
- l'insertion du texte (body) de l'email auquel on veux répondre dans un champ de texte.
- l'insertion du ton de réponse de l'email, les possibilités sont: Neutre, Heureux, Faché, comprehensif, triste.
- l'insertion d'un style de réponse de l'email, qui peux ètre: formel, informel. 

## Problèmes rencontrés

Le principe de notre application etant une application plustôt de type evennementiel, on a du adapter le fonctionnement et la logique de notree application pour la faire devenir de type 'en temps réelle'.


## Conclusion