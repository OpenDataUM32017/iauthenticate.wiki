Comme nous l’avions décidé, c’est une unique variable « niveau de bien être » comprise entre -100 et 100 que nous voulons modéliser. 
Les infos disponibles à l’utilisateur sont :
-	Humeur moyenne et quartiles de l’utilisateur 
-	Distribution des classes d’humeur 
-	Evolution des humeurs en fonction du temps

Outils de visualisation : 
-	 Curseur « pimpé » qui fait apparaître le "bonheur" moyen (codé entièrement avec des balises svg car aucun graphe D3 ne me plaisait)
-	 Boite à moustache qui donne le "bonheur" médian et les quartiles (codé avec D3)
-	 Camembert qui représente le pourcentage de chaque classe de "bonheur" (codé avec D3)
-	 Graphique qui donne l’évolution du bonheur de l’utilisateur en fonction du temps (codé avec D3)

=> tous ces graphiques sont connectés à l'historique des humeurs de l'utilisateur 
(page impliquée : graph_mood.ejs)