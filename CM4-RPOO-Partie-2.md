
* Parcours en profondeur : de la racine à chaque feuille

* Parcours en largeur : parcours par niveau( nœud )


* Parcours préfixe => nœud + this.gauche + this.droit

* Parcours infixe => this.gauche + nœud + this.droit

* Parcours postfixe =>  this.gauche + this.droit + nœud 

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/5b6870c4-ecd4-4211-b6fd-a6c76d48906e" />

_**Utilisation d'une pile pour faire le parcours en profondeur **_
_**Utilisation d'une file pour un parcours en largeur **_


public class ChaîneSimple <E> {

       public static <E>  ChaineSimple <E> concat(ChaineSimple <E> c1, ChaineSimple <E> c2) {

        if(c1==null) return c2;
        if(c2==null) return c1;
        ChaineSimple <E> c = c1;
        while (c.suivant!= null) c=c.suivant ; 
        c.suivant = c2;
        return c1; 

}


  public class ArbreBinaire <E> {

      public ChaineSimple<E> prefixe (){
             return concat(new ChaineSimple <>(this.valeur) ,concat( this.gauche==null?null:this.gauche.prefixe()),concat(this.droit==null?null:this.droit.prefixe();


      public ChaineSimple<E> infixe (){
             return concat( this.gauche==null?null:this.gauche.prefixe()),new ChaineSimple <>(this.valeur) ,concat(this.droit==null?null:this.droit.prefixe();


     public ChaineSimple<E> postfixe (){
             return concat( this.gauche==null?null:this.gauche.prefixe()) ,concat(this.droit==null?null:this.droit.prefixe(),new ChaineSimple <>(this.valeur);



public E minimum(){
   
   ArbreBinaire <E> a = this;
   while (a.gauche != null) {
       a.gauche;
   }
   return a.gauche;
}


version recursive : 

if(this.gauche == null){
    return this.valeur;
}
 return this.gauche.minimum();


public E maximum(){
   
   ArbreBinaire <E> a = this;
   while (a.droit != null) {
       a.droit;
   }
   return a.droit;
}


version recursive : 

if(this.droit == null){
    return this.valeur;
}
 return this.droit.maximum();




## Arbre de recherche 


Un arbre de recherche est un arbre binaire soumis à deux contraintes supplémentaires dépendantes d'une relation d'ordre liée aux étiquettes

- Les étiquettes qui apparaissent dans le sous-arbre gauche d'un nœud sont toutes strictement inférieures à l'étiquette du nœud 
- Les étiquettes qui apparaissent dans le sous-arbre droit d'un nœud sont toutes strictement supérieures à l'étiquette du nœud 
*
* Pour faire les comparaison on n'utilise pas equals sur un arbre Binaire mais on utilise la méthode compareTo donc on implements la classe Comparable 



public boolean contient ( E v ) {

      int comp = this.valeur.compareto(v);
      if ( comp ==0) return true;
      if(comp<0 && this.droit != null) return this.droit.contient ( v);
      if(comp>0 && this.gauche!= null) return this.gauche.contient(v);
      return false;

}
 
public boolean ajoute ( E v ){

      int comp = this.valeur.compareto(v);
      if ( comp ==0) return false;
      if(comp<0 )
        if( this.droit == null) 
            this.insereElementDroit(v, true);
            return true;
         }    
         else{
             return this.droit.ajoute(v);
         }
      if(comp>0 )
         if( this.gauche= null)
            this.inserElementGauche(v,true);
            return true;
          } else {
              return this.gauche.ajoute(v);
    }

ArbreBinaire <Integer> a = new ArbreBinaire<>(); 




 