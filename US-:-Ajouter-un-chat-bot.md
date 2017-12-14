## API.AI

    var request = app.textRequest('<Le message texte>', {
        sessionId: 'uniqueSessionId'  // ID de session est une chaîne arbitraire.
    });

L'app API.AI

    request.on('response', function(response) {
        console.log(response);
    });

Regardez la démonstration sur youtube avec une base de données vide ici :
[![Regardez la démo sur youtube](https://i.ytimg.com/vi/Pkd766JBSAs/1.jpg)](https://youtu.be/Pkd766JBSAs)


Regardez la démo sur youtube avec une base de données déjà pleine ici :
[![Regardez la démo sur youtube](https://i.ytimg.com/vi/Rrkzn8fK_Uw/3.jpg)](https://youtu.be/Rrkzn8fK_Uw)



