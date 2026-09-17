Pour l'interface   List  , il y a trois méthodes implémentées par la classe   ArrayList  qui sont très pratiques :

   *  add  – pour ajouter un nouvel élément à la fin d'un tableau. Ici, vous devez fournir un nouvel élément. Vous pouvez également insérer un nouvel élément à une position donnée en spécifiant l'index avant la valeur. Par exemple,   myList.add(1,12)  insère un entier avec la valeur 12 sur la position 1, et déplace la valeur existante sur la position 2, et ainsi de suite ;

  *  set  – pour remplacer un nouvel élément sur un index spécifique. Ici, vous devez fournir un nouvel élément et l'index sur lequel vous voulez qu'une nouvelle valeur soit positionnée ;

  *  remove  – pour supprimer un élément existant sur un index spécifique. Ici, vous devez fournir l'index de l'élément que vous souhaitez supprimer. Si vous n'avez plus besoin du premier élément, vous pouvez le retirer de la position 0. Cela déplacera le deuxième élément original de la position 1 à la position 0, le troisième de la position 2 à la position 1, et ainsi de suite.


# Utilisez une collection non ordonnée – ensembles

Pour déclarer des ensembles , on va utiliser HashSet( ensemble non ordonné)

Il permet d'ajouter, supprimer et compter les éléments d'un ensemble

# Dictionnaire ou maps

Un dictionnaire est une liste d'éléments organisés en fonction d'une clé. Cette clé est un terme spécifique que vous recherchez pour trouver sa définition ou sa valeur. C'est ce qu'on appelle une association "Clé <> Valeur" (Key <> Value) >.

Toutes les clés d'un dictionnaire doivent être uniques

On peut ajouter, supprimer un élément par sa clé  , accéder à la valeur d'un élément par sa clé 

Accès à une valeur => get()

Ajout d'une valeur => put()

supprimer un élément => remove()

compter les éléments => size()


* Conteneurs de taille fixe : Arrays - Les éléments d'un tableau sont indexés .

* Liste ordonnés : List - Les éléments d'une liste se comportent comme un tableau. Le nombre d'éléments peut évoluer en ajoutant et en supprimant des éléments

* List non ordonnées : Sets - Les éléments d'un ensemble sont stockés sans ordre particulier.

* Dictionnaires : Maps - les éléments d'un dictionnaire sont organisés par paire clé-valeur et sont accessibles à l'aide d'une clé.



