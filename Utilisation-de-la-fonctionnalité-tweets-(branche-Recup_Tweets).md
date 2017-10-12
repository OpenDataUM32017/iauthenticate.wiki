# Qu'est-ce qu'elle fait?
La fonctionnalité tweet permet d'afficher les tweets de l'utilisateur qui se connecte via la page `/humeur`, puis de choisir d'afficher les tweets de l'utilisateur de son choix.

# Comment l'utiliser?
Pour pouvoir utiliser cette fonctionnalité, il est nécessaire de mettre à jour le fichier auth.js en remplaçant la variable `'twitterAuth'` comme suit:
`'twitterAuth' : {
        'consumerKey'       : '',
        'consumerSecret'    : '',
	'accessTokenAccess' : '',
	'acessTokenSecret'  : '',
        'callbackURL'       : 'http://localhost:8080/auth/twitter/callback'
    }`

Il est également nécessaire d'installer le package `'twitter'` via la commande `'npm install twitter'`.