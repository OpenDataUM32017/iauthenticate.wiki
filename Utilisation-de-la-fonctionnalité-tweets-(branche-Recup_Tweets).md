# Qu'est-ce qu'elle fait?
La fonctionnalité tweet permet d'afficher les tweets de l'utilisateur qui se connecte via la page `/humeur`, puis de choisir d'afficher les tweets d'un autre utilisateur de son choix via la zone de recherche.

# Comment l'utiliser?
Pour pouvoir utiliser cette fonctionnalité, il est nécessaire de mettre à jour le fichier auth.js en ajoutant à la variable `'twitterAuth'` l'access token et le token secret disponible dans les paramètres de votre application développeur:
`'twitterAuth' : {
        'consumerKey'       : '',
        'consumerSecret'    : '',
	'accessTokenAccess' : '',
	'acessTokenSecret'  : '',
        'callbackURL'       : 'http://localhost:8080/auth/twitter/callback'
    }`

Il est également nécessaire d'installer le package `'twitter'` via la commande `'npm install twitter'`.