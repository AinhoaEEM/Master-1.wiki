On sera évalué sur les arbres AVL

public boolean supprime(E v) {

      if(this.feuille) throw new IllegalStateException();
      if(this.gauche != null){ 
            ArbreBinaire <E> maxg = this.gauche;
            while ( maxg.droit ! = null) maxg= maxd.droit;
            this.valeur = maxg.valeur;
            ArbreBinaire<E> p = maxg.pere;
            if(p.gauche == maxg)p.supprimeElementGauche(); else 
             p.supprimeElementDroit(); 
       return true;

                
      }

}

On **appelle facteur d’équilibrage** d’un arbre binaire la différence entre la longueur de branche droite et la longueur de branche gauche. Illustration (avec f.e. : facteur d’équilibrage) 

Un arbre binaire partiellement équilibré est un arbre dont tous les éléments ont un facteur d’équilibrage compris entre -1 et 1. Dans l’illustration suivante, le facteur d’équilibrage est indiqué pour chaque élément.

Arbre binaire de recherche toujours partiellement équilibré

  

