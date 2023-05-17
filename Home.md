# Welcome to the chatGPyThon wiki!

## Explication de l'application web
L'application consiste dans la création de réponses automatiques à des emails.
Elle est divisée en deux parties, frontend et backend.

### Backend

Le backend est réalisé avec python.
Ceci permet d'utiliser faciliment le concept de "Thread" avec le module 'threading' (https://docs.python.org/3/library/threading.html).

#### Libraries

- La bibliothèque Flask a été utilisée pour créer l'application web (https://pypi.org/project/Flask/).

- La bibliothèque flask_cors a été utilisée pour admettre les cors sur l'application web (https://pypi.org/project/Flask-Cors/).

- La bibliothèque swagger_ui a été utilisée pour documenter l'api crée avec flask (https://pypi.org/project/flask-swagger-ui/).

- la bibliothèque Openai a été utilisée pour appeler l'api de 'openai' (https://platform.openai.com/docs/libraries).

#### Fonctionnement

Le backend met à disposition un 'endpoint' qui sera appelé par le frontent en fournissant le texte de l'email qu'on veux processer.

### Frontend
Le frontend est réalisé avec le framework "ReactJS"
La librairie 'Material UI' a été utilisée pour styler l'application

Il permet:
- l'insertion du texte (body) de l'email auquel on veux répondre dans un champ de texte.
- l'insertion du ton de réponse de l'email, les possibilités sont: Neutre, Heureux, Faché, comprehensif, triste.
- l'insertion d'un style de réponse de l'email, qui peux ètre: formel, informel. 

## Problèmes rencontrés

L'annonce de la consigne etant de réaliser une application en temps réel, en aient à disposition uniquement quatre journées de cours pour la réalisation du projet, vois-ci comment les journées se sont deroulées:
jour 1: la formation du groupe a été effectuée et une réunion pour decider le sujet a eu lieu.
jour 2: le sujet a été enoncé au prof qui l'a validé. à la fin du cours on a realisé que notre projet ne réponds pas au principe d'application en temps réel, donc on a essayé de trouver une resolution à ça, la question suivante se pose: changer de sujet ou essayer de l'adapter? aucune réponse a été donnée.
jour 3: entre les deux jours de cours, le developpement de l'application a avancé, on a donc pris l'option de adapter le fonctionnement de l'application pour la transformere en 'temps réel'.

Le concept de 'temps réel' s'applique dans notre application plustôt dans la partie input, 










Le principe de notre application etant une application plustôt de type evennementiel, on a du adapter le fonctionnement et la logique de notree application pour la faire devenir de type 'en temps réelle'.


## Conclusion