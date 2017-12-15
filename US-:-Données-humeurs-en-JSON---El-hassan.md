# Données humeurs en `JSON` - El hassan

* Récupérer l'ensemble des émotions émises en `JSON` :

L'objet `res` (response) représente la réponse `HTTP` envoyée par une application `Express` lorsqu'elle reçoit une requête `HTTP`. nous avons besoin de requêtes `HTTP` pour publier des données. J'ai utilisé ici la fonction `res.json()` qui envoie une réponse `JSON`. 

Cette fonction est identique à `res.send()`. Lorsqu'on lui passe un objet en paramètre. Toutefois, elle peut être utilisée aussi pour la conversion au `JSON` formaté.

        res.json(docs)

Le choix est fait sur une fonction terminale. Ce qui signifie que généralement pour une requête donnée, l'application doit exécuter cette fonction à la fin, en dernière ligne du code (d'où l'utilisation du retour conseillée dans ces documents).

L'objet réponse de la méthode `json()` définit correctement toutes les en-têtes et renvoie la réponse au format `JSON` qui est envoyée après sur la page d'affichage.

Mais la principale différence entre `res.json()` et `res.send()` vient quand nous devons passer des objets non comme une réponse, `res.json` converti aussi les non-objets (ex: `null`, `undefined`) qui ne sont en fait pas un `JSON` valide alors que `res.send()` ne les convertira pas.

* Stockage des données dans fichier JSON :

J'ai choisi aussi de parser ces données avec la méthode `JSON.stringify()` qui convertit un tableau, une valeur javaScript, un objet en chaîne `JSON` formaté.

        JSON.stringify(docs)

Par la suite je stocke le résultat dans fichier Json enregistré dans le serveur grâce au module `fs` et sa fonction `writeFile`.

        fs.writeFile(file, docsJSON)

## Api Actualités XML

Aussi pour la branch actualités en `XML` via le site le monde j'ai utilisé le plugin `libxmljs` pour pouvoir parser une résponse `XML` pour accéder plus facilment aux noeuds qui constitues le schéma `XML` puis constitué un tableau et facilté sa manipulation pour l'affichage dans le template `Javascript`.

            libxmljs.parseXml()
