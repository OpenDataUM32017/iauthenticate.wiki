## Météo

Nous allons récupérer la météo à partir de la position de l'utilisateur.

Au début, nous avons utilisé l'API de Weather Underground. Celle-ci fonctionnait bien pour l'affichage de la météo en fonction de la position de l'utilisateur, mais, durant le développement, nous avons rencontré un problème avec l'API qui n'est pas compatible avec la façon de récupérer la latitude et la longitude. Ce code étant déjà utilisé par ailleurs, nous ne pouvions pas le modifier. Nous avons donc changé d'API et choisi Open Weather Map. Nous devons récupérer la clé puis faire une requête pour pouvoir l'utiliser.


## Api open weathermap
*récupération de la clé

*création de la requête fetch et récupération de la longitude et latitude dans l'URL 

*récupération de la météo,température et la vitesse du vent dans les champs input hidden 

## fichier route.js
*modification du fichier route.js pour insérer les données dans la base de données

## fichier humeur.js
*modification du fichier humeur.js(ajout des parametres dans la bd)

*ajout des icônes qui décrit le temps


## documentation API pour description de la météo :

https://openweathermap.org/weather-conditions


##  Récupération de l'historique d'humeur

récupération de l'historique d'humeur et la météo à partir de la base de données afin de représenter ces données sous forme d'un graphe en analysant si la météo a un effet sur l'humeur d'une personne X ou pas. 

