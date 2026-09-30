**Exercices chaînes Simples**:
***

  public class ChaineSimple<E> {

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

        ChaineSimple<T> res = new ChaineSimple<>(f.apply(this.valeur)

        ChaineSimple<T> fin = res;
        for(ChaineSimple<E> c = this.suivant; c!=null;c= c.suivant){
              fin = fin.insertElementSuivant(f.apply(c.valeur))
         return res;
}



   public <T> ChaineSimple<T> map(Function<E,T>){

       return new ChaineSimple<>(f.apply(this.valeur),this.suivant == null ? null: this.suivant.map(apply(f));

}


#  Chaînes doubles


Rien d'un seul constructeur comparé à la chaine simple qui en a deux.

4 méthodes fondamentales: 
- insereElémentSuivant

- insereElementPrecedent

- supprimeElementSuivant 

- supprimeElementPrecedent
        


<img width="400" height="300" alt="WhatsApp Image 2026-09-30 at 14 57 13" src="https://github.com/user-attachments/assets/c01718db-9842-4a9a-85d0-b6a5682444b0" />


   public ChaineDouble<E> insereElementSuivant(E valeur ){

       ChaineDouble<E> res = new ChaineDouble<>(valeur);
       if(this.suivant != null) {
             this.suivant.precedent = res ; 
             res.suivant = this.suivant;
        }
        this.suivant= res;
        this.precedent = this;
        return res;
}



   public ChaineDouble<E> insereElementPrecedent(E valeur){

       ChaineDouble <E> res = new ChaineDouble<>(valeur);
       if(this.precedent!= null){
              this.presedent.suivant= res;
               res.precedent = this.precedent ;
        }
         this.precedent = res;
         this.suivant = this;
        return  res;
}


   public ChaineDouble<E> supprimeElementSuivant() {

      if(this.suivant ==null) return null;
      ChaineDouble<E> res = this.suivant;
      this.suivant = res.suivant;
      if (res.suivant != null ) res.suivant.precedent = this;
      res.suivant = res.precedent = null;
      
}

      
     public ChaineDouble<E> supprimeElementPrecedent() {

      if(this.precedent ==null) return null;
      ChaineDouble<E> res = this.precedent;
      this.precedent = res.precedent;
      if (res.precedent != null ) res.precedent.suivant = this;
      res.precedent = res.suivant = null;
      
}   


    public String toString() {

        String res = "[ "+this.valeur + "]";
        for(ChaineDouble<E> c = this.suivant;c!=null ;c=c.suivant){
                res += ";"+ c.valeur ;
        }
        for(ChaineDouble c = this.precedent; c!=null; c= c.precedent){
                res = c.valeur + ","+ res;
        }
         retrurn res;

}


        
     


          
     