**Exercices chaînes Simples**:
***

class ChaineSimple<E> {

    ....

    ....

    ....

    public void maj(Function <E,E> f){
           for(ChaineSimple <E> c = this; c!= null; c= c.suivant){
                     c.valeur = f.apply(c.valeur);
            }
   }

     public void maj ( Function<E,E> f){
          


        this.valeur = f.apply (this.valeur)
        if(this.suivant != null) this.suivant.apply(f)
}


public <T>ChaineSimple<T> map (Function <E,T>f) {

        
     


          
     