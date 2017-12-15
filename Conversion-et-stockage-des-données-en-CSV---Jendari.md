Pour convertir les données et les stocker dans un fichier cvs je me suis servi de : csv-express, un module de réponse CSV pour Express.

Prend en paramètre 
    - un tableau de tableaux ou d'objets 
    - csvHeaders (facultatif) un booléen pour renvoyer des en-têtes sur le fichier CSV de sortie. La valeur par défaut de ce paramètre est false c'est pour ça je le fais passer en true.
    - et d'autres paramètres facultatifs


Ses avantages :

- Traite les valeurs null et undefined comme des chaînes vides dans la sortie.
- Prise en charge de différents encodages, utf-8 par défaut
- Meilleur traitement des nombres pour une reconnaissance meilleure es types de données par les applications telles qu'Excel
