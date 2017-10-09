# Description de la base de données : 
Explications de la structures de la futur base de données de la web-application.
## Tables :
Descriptions des différentes tables.
* USERS : id_user, Pseudo
* HUMEURS : id_humeur, humeur, Picto
* HUMEURS_USERS : id_hu, id_user, Timestamp, Latitude, Longitude, id_humeur
* CONNEXIONS : id_connexion, id_user, Mode (local, fb, tweeter, G+), Timestamp
