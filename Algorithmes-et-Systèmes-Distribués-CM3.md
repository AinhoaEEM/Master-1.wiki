Le message null : utilisation et justification

* Dans un modèle synchrone, un processus doit envoyer systématiquement un message à tous ses voisins sortants à chaque jour.
* Mais un processus n'a pas forcément un message utile ( au sens algorithmique) à envoyer à chaque tour.
* Dans ce cas, comme il doit envoyer un message, le processus doit envoyer un message vide, que l'on appelle message null : cela symbolise une absence de message utile.
* Un message null est codé par une valeur particulière, qui le distingue des message utiles (-1) ; on fera un #define 
* Un message null qui est reçu doit être ignoré, il ne change pas l'état, puisqu'il n'a aucune signification pour l'algorithme applicatif
* Il peut être mit en œuvre par un timeout dans un système réel 

Eléments constitutifs d'un algorithme synchrone:  
* L'ensemble des messages ( ils peut être infini)
* in (i) out(i): les entrées et sorties
* states(i): ensembles des etats
* start(i):l'état initial du processus
* trans(i) : fonction de transition qui calcule le nouvel état du processus en fonction de l'état courant et des messages reçus en entrée
* msgs(i): une fonction de génération de messages qui produit un message pour chaque sortie du processus en fonction de l'état courant 


