## Le site api.ai (dialogflow.com) :

![api.ai dialogflow](https://scontent-cdg2-1.xx.fbcdn.net/v/t35.0-12/25434435_1514723568596972_1600446858_o.png?oh=4653b5c3923028d193cfb6bf78e3c0c7&oe=5A3551E0)


## Le plugin API.AI :

    var request = app.textRequest('<Le message texte>', {
        sessionId: 'uniqueSessionId'  // ID de session est une chaîne arbitraire.
    });

L'app API.AI

    request.on('response', function(response) {
        console.log(response);
    });

JSON en résultat de la request :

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
    


## Regardez la démonstration sur youtube avec une base de données vide ici :

[![Regardez la démo sur youtube](https://scontent-cdg2-1.xx.fbcdn.net/v/t35.0-12/25397801_1514711485264847_506719471_o.png?oh=9f53b0aba096b422fa7053096c6c3578&oe=5A358427)](https://youtu.be/Pkd766JBSAs)


## Regardez la démo sur youtube avec une base de données déjà pleine ici :

[![Regardez la démo sur youtube](https://scontent-cdg2-1.xx.fbcdn.net/v/t35.0-12/25434182_1514711608598168_440255786_o.png?oh=2c2a5b9eb95ba06fa6129ac90b2bf73d&oe=5A357577)](https://youtu.be/Rrkzn8fK_Uw)



