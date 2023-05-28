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

Le backend met à disposition un 'endpoint' qui sera appelé par le frontent en fournissant le texte de l'email qu'on veux processer, et les parametres qui définissent le style de réponse, et d'autres  (tout ceci à travers la valeur 'input', qui sera passée à travers de l'URL).

### Frontend
Le frontend est réalisé avec le framework "ReactJS"
La librairie 'Material UI' a été utilisée pour styler l'application

Il permet:
- l'insertion du texte (body) de l'email auquel on veux répondre dans un champ de texte.
- l'insertion du ton de réponse de l'email, les possibilités sont: Neutre, Heureux, Faché, comprehensif, triste.
- l'insertion d'un style de réponse de l'email, qui peux ètre: formel, informel. 
- l'insertion de parametres qui permettent de contextualiser la réponse du mail.

## Problèmes rencontrés

Le concept de 'temps réel' s'applique dans notre application plustôt dans la partie input, dans le sens que l'application est en écoute permanent et à chaque input reçu de l'utilisateur, l'application devrais envoier et modifier la requéte à l'api de OpenAi.
Vu que chacque requete à l'api OpenAi a un cout financier, on a du changer de concept pour éviter de engendrer trop de dépenses pour le projet.

On est donc partis sur le concept du 'delay'.
deux processus sont en marche paralléle, un qui est en écoute permanente de l'input de l'utilisateur(qui sera envoyé à chacque caractére typé), et l'autre qui observe le temps passé entre les inputs de l'utilisateur, quand celui-ci detecte qu'il n'y a plus d'input dans les dernières n° (3 par exemple) secondes, alors il declenche l'appel à l'api.

Donc normalement ceci devrais s'appliquer dans le backend, mais cela n'est pas encore appliqué dans l'application.


## Conclusion

Une chose que notre projet nous a fait rendre compte et que heuresement qu'il existent des librairies comme celles utilisées dans le projet qui permettent de gerer des threads différents et qui permettent d'améliorer les performances de l'application.