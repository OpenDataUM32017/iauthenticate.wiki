# Wiki : Kevin - BARBOU DES COURIERES, "IRedOx".

Travail 09/10/2017 : 

* Trouver des solutions pour récupérer les coordonnées GPS de l'utilisateur.

Obtenir les coordonnées GPS : 

    var options = {
     enableHighAccuracy: true,
     timeout: 5000,
     maximumAge: 0
    };

    function success(pos) {
     var crd = pos.coords;

     console.log('Votre position actuelle est :');
     console.log(`Latitude : ${crd.latitude}`);
     console.log(`Longitude: ${crd.longitude}`);
     console.log(`Plus ou moins ${crd.accuracy} mètres.`);
    };

    function error(err) {
     console.warn(`ERROR(${err.code}): ${err.message}`);
    };

    navigator.geolocation.getCurrentPosition(success, error, options);

* API Google Maps pour transformer les coordonnées GPS en ville.
