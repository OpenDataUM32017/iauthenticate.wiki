## Météo

Nous allons récupérer la météo à partir de la position de l'utilisateur.

Au début, nous avons utilisé l'API de Weather Underground. Celle-ci fonctionnait bien pour l'affichage de la météo en fonction de la position de l'utilisateur, mais, durant le développement, nous avons rencontré un problème avec l'API qui n'est pas compatible avec la façon de récupérer la latitude et la longitude. Ce code étant déjà utilisé par ailleurs, nous ne pouvions pas le modifier. Nous avons donc changé d'API et choisi Open Weather Map. Nous devons récupérer la clé puis faire une requête pour pouvoir l'utiliser.


## Api open weathermap
### récupération de la clé Open weather map
   
1) pour récupérer une clé weather map il faut créer un compte sur le site:
https://home.openweathermap.org/users/sign_up

une fois le compte créé: aller à l'onglet=>API Keys et copier la clé fournie
   
2) aller dans le fichier Auth.js =>la partie API_OPENWEATHER =>coller API Keys dans la ligne 'consumerKey'


*PS:L'activation d'une clé API pour les comptes Free et Startup prend 10 minutes. Pour les autres comptes, cela prend de 10 à 60 minutes.

*Vous pouvez générer autant de clés API que nécessaire pour votre abonnement.
  
*création de la requête fetch et récupération de la longitude et latitude dans l'URL 

*récupération de la météo,température et la vitesse du vent dans les champs input hidden 
## installation du module openweather-apis
 installer le module openweather dans le terminal de nodejs (node.js command prompt)  npm install openweather-apis
## fichier route.js
*modification du fichier route.js pour insérer les données dans la base de données

## fichier humeur.js

*modification du fichier humeur.js(ajout des paramétres dans la bd)

*Ajout de l'onglet meteo  etc

*ajout des icônes qui décrit le temps

## Ajout du fichier meteo.ejs

on a ajouté le fichier meteo pour faire les nuages de point 


## documentation API pour description de la météo :

https://openweathermap.org/weather-conditions


##  Récupération de l'historique d'humeur

récupération de l'historique d'humeur et la météo à partir de la base de données afin de représenter ces données sous forme d'un graphe en analysant si la météo a un effet sur l'humeur d'une personne X ou pas. 


## Représentation d'humeur

nous avons récupéré l'historique d'humeur,la localisation et la date à partir de la base de données et on a représenté ces trois variables sous forme d'un graphe qui montre:
une personne X  qui avait déjà enregistré son humeur dans la base avec telle date et telle position, avec un axe X ou on mets les dates,et l'axe Y qui représente la météo, et l'humeur représenté sous forme des point colorés sachant que chaque point représente une humeur spécifié 

*en générale on veut voir  si la météo a un impact sur le changement de notre humeur.
