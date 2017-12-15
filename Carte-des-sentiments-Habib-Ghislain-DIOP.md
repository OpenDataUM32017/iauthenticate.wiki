### En tant qu'utilisateur, je voudrais avoir une carte des sentiments, avec un dégradé de couleur évoluant en fonction de la concentration des différentes catégories d'humeur "

### L’utilisateur
Moi je suis un utilisateur qui veux avoir une carte qui contient des humeurs, j'aimerais aussi des couleurs dégradées en fonction des positions des humeurs( Rouge triste, jusqu'au vert heureux). 

### Le développeur  
_Je veux utiliser d3 et leaflet pour mettre en place ma carte de chaleur._
En tant que développeur 
* * Je dois accéder la base de données humeur des utilisateurs 
* * Je dois récupérer longitude et latitude de chaque humeur renseignée 
* * Ensuite je dois placer les humeurs dans une carte en utilisant les coordonnées
* * Et finalement à l'aide de la bibliothèque une info bull pour chaque localisation ainsi pour l'humeur dominante.

### Implémentation / Données
- Les données proviennent du json "humeur" crée à partir de Mongo
- Mise en place de la carte avec  la librairie leaflet.js
- Affichage d'un marker avec un popup représentant le type d'émotion (Utilisation de la methode client fetch)
- Mise en place de la carte de chaleur avec leaflet heat

N.B.= le json utilisé n'ayant que ma position, il affiche qu'un marker, et permet pas de visualiser l'impact des couleurs nécessitant plusieurs markers