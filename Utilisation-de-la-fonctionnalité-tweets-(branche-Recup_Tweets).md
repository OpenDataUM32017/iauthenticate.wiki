# Qu'est-ce qu'elle fait?
La fonctionnalité tweet permet d'afficher les 20 derniers tweets de l'utilisateur qui se connecte via la page `/humeur`, puis de choisir d'afficher les 20 derniers tweets d'un autre utilisateur de son choix via la zone de recherche. Les tweets affichés sont également sauvegardés en base MongoDB, si l'ID du tweet ne correspond pas à un tweet déjà dans la base (ce qui évite ainsi la redondance).

# Comment l'utiliser?
Pour pouvoir utiliser cette fonctionnalité, il est nécessaire de mettre à jour le fichier auth.js en ajoutant à la variable `'twitterAuth'` l'access token et le token secret disponible dans les paramètres de votre application développeur:
`'twitterAuth' : {
        'consumerKey'       : '',
        'consumerSecret'    : '',
	'accessTokenAccess' : '',
	'acessTokenSecret'  : '',
        'callbackURL'       : 'http://localhost:8080/auth/twitter/callback'
    }`

Il est nécessaire d'installer le package `'twitter'` via la commande `'npm install twitter'`. Ce package assure la communication avec l'API de twitter pour récupérer les tweets de façon programmatique (utilisateur, date, durée, etc..).