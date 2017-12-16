# US : Ajouter un chat bot 
### El hassan ; Dounia ; Ikram

## La plate-forme api.ai ([dialogflow.com](https://api.ai)) :
Nous avons utilisé l'appi `API.AI` de la plate-forme de traitement du langage naturel en chaîne de caractère.

### Obtenir une réponse :

De nombreuses plateformes et services vous permettent d’intégrer une application avec un système AI utilisant le langage naturel, y compris `IBM Watson`,  `Microsoft LUIS`. Nous, pour créer une interface de conversation rapide, nous avons choisi `API.AI`, car il fournit un compte de développeur gratuit et nous permet de configurer rapidement un système de discussion rapide à l’aide de son interface Web et de la bibliothèque `Node.js`.

### Conofiguration `API.AI` :

Une fois que vous avez créé un compte sur le site [dialogflow.com](https://api.ai) et créez un “agent”, reportez-vous au guide “Getting Started” (Mise en route).

Ensuite, aller sur le préréglage « small Talk » dans le menu de gauche, puis, ensuite, basculez la commande pour activer le service.

![api.ai dialogflow](https://scontent-cdg2-1.xx.fbcdn.net/v/t35.0-12/25434435_1514723568596972_1600446858_o.png?oh=4653b5c3923028d193cfb6bf78e3c0c7&oe=5A3551E0)

Personnalisez votre agent « small-talk » comme vous le souhaitez en utilisant l’interface web fourni par la plate-form API.AI.

## Une conversation artificielle :

Nous utilisant une interface graphique d'envoi de formulaire pour récupèrer le message de l'utilisateur et après l’envoi du message vers `API.AI`, cette dernière analyse et envoie un texte de réponse.
Pour ce faire nous avons intégré le plugin `apiai` avec notre application `Node.js` ce qui nous permettera de construire un chatbot AI pour avoir une conversation artificielle.

## Le plugin `API.AI` :

En établissant une connexion via le plugin de l'appi `Api.AI` et gâce à une clé 'Client access token' entre le client et le serveur, nos messages de conversation seront passés d’un côté à l’autre entre le navigateur et notre serveur, dès que les données textuelles seront envoyés par l’application Web grâce à son formulaire (le message texte) où le plugin envoie une requête et l'IA de l' `API.ai` renvoie le texte de réponse.

Accédez à la page `“General Settings”` (Paramètres généraux) en cliquant sur l’icône à côté du nom de votre agent dans le menu, et obtenez votre clé API. Vous aurez besoin de l'identifiant `“client access token”` (jeton d’accès client) pour utiliser l'api dans notre application Node.js. (pour un compte déjà configuré vous pouvez me contacter pour vous fournir une clé : `client access token`)

Vous devez renseigner lidentifiant `client access token` dans le fichier `auth.js` :

    'APIAI_TOKEN' : "",

## Fonctionnement (envoi/réponse) :

Envoyez le message à `API.ai`, la plate-forme de traitement du langage naturel, sous la forme d'une chaîne de texte :

    var request = app.textRequest('<Le message texte>', {
        sessionId: 'uniqueSessionId'  // ID de session est une chaîne arbitraire.
    });


l'app API.AI envoie une réponse au message envoyé (response: le message « AI ») :

    request.on('response', function(response) {
        console.log(response);
    });


Exemple de données JSON en résultat de la request :

    {
      "id": "c4923f7b-5f92-46b6-a47a-f2e8274dd3a8",
      "timestamp": "2017-12-14T19:59:13.327Z",
      "lang": "fr",
      "result": {
        "source": "domains",
        "resolvedQuery": "Tu es licencié.",
        "action": "smalltalk.agent.fired",
        "actionIncomplete": false,
        "parameters": {},
        "contexts": [],
        "metadata": {},
        "fulfillment": {
          "speech": "Ok, super ! Ciao",
          "messages": [
            {
              "type": 0,
              "speech": "Ok, super ! Ciao"
            }
          ]
        },
        "score": 1
      },
      "status": {
        "code": 200,
        "errorType": "success",
        "webhookTimedOut": false
      },
      "sessionId": "35174c3a-cccb-4b0e-879f-a6333065c21f"
    }
    
## Stockage dans la base de données mongo : 

Mongoose est très pratique pour fournir un accès à la base de données. Après avoir conçu et créé notre propre modèle nous allons pouvoir stocker les données dans la base. Le module Mongoose est un outil de modélisation d'objets MongoDB conçu pour fonctionner dans un environnement asynchrone.

Mongoose agit en tant que frontal de MongoDB, base de données NoSQL open source qui utilise un modèle de données orienté document. 

Le modèle est défini à l'aide de l'interface Schema. Le schéma nous permet de définir les champs stockés dans chaque document avec les exigences de validation et les valeurs par défaut.


    const chatbotSchema = mongoose.Schema({

        user       : {
            type : mongoose.Schema.Types.ObjectId,
            ref : 'User'
        },
        date 	   : Number,
        textMsg    : String,
        rspApiai   : String,

    })


Pour créer un enregistrement, nous définissant une instance du modèle, puis appeler save(). 

            var newTchat = new Tchat()
            newTchat.user = req.user
            newTchat.date = new Date().getTime()
            newTchat.textMsg = textQuery
            newTchat.rspApiai = rspApiai

            newTchat.save(function(err) {
                res.redirect('/chatbot')
            })


La méthode find() pour obtenir tous les enregistrements correspondants au modèle.

        Tchat.find({})

## Regardez la démonstration sur youtube avec une base de données vide ici :

[![Regardez la démo sur youtube](https://scontent-cdg2-1.xx.fbcdn.net/v/t35.0-12/25397801_1514711485264847_506719471_o.png?oh=9f53b0aba096b422fa7053096c6c3578&oe=5A358427)](https://youtu.be/Pkd766JBSAs)


## Regardez la démo sur youtube avec une base de données déjà pleine ici :

[![Regardez la démo sur youtube](https://scontent-cdg2-1.xx.fbcdn.net/v/t35.0-12/25434182_1514711608598168_440255786_o.png?oh=2c2a5b9eb95ba06fa6129ac90b2bf73d&oe=5A357577)](https://youtu.be/Rrkzn8fK_Uw)

