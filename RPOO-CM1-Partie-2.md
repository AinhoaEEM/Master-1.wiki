# STRUCTURES RECURSIVES

Objectifs : 
- Renforcement de la maitrise de l'algorithmique, des structures de données et de la programmation orientée objet


SDR : Structure de Données de Récursives


##  Chaines simples 
 Une structure de données est une agrégation de données
 Structure statique : quantité de données constantes ( tableaux)

Chaîne : assemblage d'objets permettant le parcours séquentiel dans un sens (chaîne simple) ou dans les deux (chaîne double)

 `public class ChaineSimple<E> {`

         `public E valeur;`
         `public ChaineSimple<E> suivant;`

        `// Constructeur avec valeur de début et suite de chaîne `
        `public ChaineSimple(E valeur, ChaineSimple<E> suivant) {`
               `this.valeur = valeur;`
               `this.suivant = suivant;`
        `}`
       `// Constructeur de chaîne réduite à 1 élément : `
       `public ChaineSimple(E valeur) {        `
              `this(valeur, null); `
       `}`
`}`

ChaineSimple<Integer> ch = new ChaineSimple<>(-2);

ch = new ChaineSimple<>( 7, ch );

Attention : double inteprétation d'un objet de type ChaineSimple!
> ch : premier chaînon de la chaine 
> ch : par induction, toute la chaine 

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/b9db42c1-aecf-4804-b002-349d42ab3aec" />

``public String toString(){``

 ``string retour = " ( "+ this.valeur;``

 ``for(ChaineSimple<E> c = this.suivantt; c!=null; c=  c.suivant){``

     `retour += ", "+ c.valeur;`

 `}`

 `return retour;`

`}`
   
`Version récursive : `

 `public String toString(){`

        `return "("+ this.toStringR()+")";`

`}`

`private String toString(){  `

       `if(this.suivant == null){`

          `return this.valeur +";`

       `return this.valeur + this.suivant.toStringR();// on n'a pas une récursivité terminale`

       
Récursivité terminale : l'appel récursif peut se substituer à l'appel en cours( c'est exactement une boucle ) // Faire une recherche sur ça et sur l'accumulateur 

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/d2a93f6c-081c-454e-b35d-73b062d7cebf" />


`public ChaineSimple<E> insereElementSuivant(E valeur) {`

       `ChaineSimple <E> res = new ChaineSimple<>(valeur, this.suivant);`

       `this.suivant = res;`

       `return res;`
`}`   


public Chainesimple<E> supprimeElementSuivant(){
        
       res = this.suivant;
       if(res != null ) {
         this.suivant = res.suivant;
         res.suivant = null;
       }
      return res ;
}


public ChaineSimple<E> inverse () {
        
       ChaineSimple <E> res = null;
      for( ChaineSimple <E> c = this; c!= null; c = c.suivant){
           res = new ChaineSimple<> (c.valeur,res);
      }
      return res;
}
       

       
        

   

 
