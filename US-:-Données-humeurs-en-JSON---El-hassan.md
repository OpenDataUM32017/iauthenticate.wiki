# Données humeurs en JSON - El hassan

* Récupérer l'ensemble des émotions émises en json :

Cette fonction est identique à res.send(). Lorsqu'on lui passe un objet en paramètre. Toutefois, elle peut être utilisée aussi pour la conversion au JSON formaté.

        res.json(docs)

Le choix est fait sur une fonction terminale. Ce qui signifie que généralement pour une requête donnée, l'application doit exécuter cette fonction à la fin, en dernière ligne du code (d'où l'utilisation du retour conseillée dans ces documents).

L'objet réponse de la méthode json() définit correctement toutes les en-têtes et renvoie la réponse au format JSON qui est envoyée après sur la page d'affichage.

* Stockage des données dans fichier JSON :

J'ai choisi aussi de parser ces données avec la méthode JSON.stringify() qui convertit un tableau, une valeur javaScript, un objet en chaîne JSON formaté.

        JSON.stringify(docs)

Par la suite je stocke le résultat dans fichier Json enregistré dans le serveur grâce au module "fs" et sa fonction writeFile.

        fs.writeFile(file, docsJSON)