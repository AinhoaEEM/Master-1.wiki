# Arbres Binaires

Un arbres en sens mathématiques est un graphe orienté, ayant une seule source( racine), n'a pas de cycles mais des chemins ( on ne passe par lui qu'une seule fois)

* feuille : sommet n'ayant pas de successeur
* hauteur : longueur du plus grand chemin de la racine à une feuille
* nœud : sommet qui possède au moins un fils
* fils/enfants : successeurs d'un sommet
* étiquette : valeur porté par un sommet ( Peut être un nombre ou un objet , un tableau, ou même un arbre)

Arbre n-aire : contraintes  supplémentaires dépendantes d'une valeur n :
> les nœuds possèdent au plus n fils
> la position des fils est significatives


## Arbres binaires

Fils ( gauche ou droit) => cela doit être visible sur l'arbre dessiner)

  public class ArbreBinaire<E> {

         public E valeur ;
         public int hauteur;
         public ArbreBinaire <E> pere;
         public ArbreBinaire <E> gauche;
         public ArbreBinaire <E> droit;

         //constructeur d'arbre binaire réduit à une racine
         public ArbreBinaire( E valeur) {

                this.valeur = valeur ;
                this.hauteur = 0;
                this.pere = null;
                this.gauche = null;
                this.droit = null;

         }


  }
Calculer la hauteur d'un arbre signifie parcourir tout l'arbre, mais on peut stocker dans chaque sommet la hauteur de l'arbre 

**Attention :  on nomme arbre une instance de Arbre Binaire qui représente à la fois sa racine et toutes les branches qui en découlent, mais pas l’éventuel arbre englobant qui contient cette instance**.

Exercice 9 : 

  public boolean feuille () {
        
       return  this.gauche == null && this.droit == null;
       // return this.hauteur == 0;
  } 

  Exercice 10 :
  public  void majHauteur () {

       int hg = this.gauche!= null ? this.gauche.hauteur : -1;
       int hd = this.droit!= null ? this.droit.hauteur : -1;
       int h = (hg > hd ? hg: hd) + 1;
       if(h!= this.hauteur ){
            this.hauteur = h;
            if (this.pere ! = null) this.pere.majHauteur();// Récursivité terminale
            }
  }


 Exercice 11:

      public ArbreBinaire><E> insereElementGauche( E valeur, boolean agg){

         // Création d'un nouvelle arbre res de hauteur 0 
         // Mon ancien fils gauche à pour père res 
         // et mon acien fils gauche est le nouveau fils gauche de res
         // Res à pour père this( moi )
         // This a pour nouveau fils gauche res 
         // Je fais la majHauteur sur res
         // Au cas où je n'ai pas de fils gauche , je deviens le père de res et lui mon fils
         // je fais majHauteur sur moi pas sur res
         
          ArbreBinaire<E> res = new ArbreBinaire <>(valeur);
          if( this.gauche !=null) {
              this.gauche.pere = res;
              if( agg) res.gauche = this.gauche;
               else    res.droit = this.gauche;
          }
          this.gauche  = res; 
          res.pere = this;
          res.majHauteur(); this.majHauteur();
     
          return res;

     }

        public ArbreBinaire><E> insereElementDroite( E valeur, boolean add){

         // Création d'un nouvelle arbre res de hauteur 0 
         // Mon ancien fils droit à pour père res 
         // et mon ancien fils droit est le nouveau fils droit de res
         // Res à pour père this( moi )
         // This a pour nouveau fils droit res 
         // Je fais la majHauteur sur res
         // Au cas où je n'ai pas de fils droit , je deviens le père de res et lui mon fils
         // je fais majHauteur sur moi pas sur res
         
          ArbreBinaire<E> res = new ArbreBinaire <>(valeur);
          if( this.droit !=null) {
              this.droit.pere = res;
              if( add) res.droit = this.droit;
               else    res.gauche = this.droit;
          }
          this.droit  = res; 
          res.pere = this;
          res.majHauteur(); this.majHauteur();

          return res;
     }
       



     public ArbreBinaire<E> insereElementPere(E valeur , boolean tfg){


            //Création d'un nouvelle feuille de hauteur 0 et de valeur E 
            // Si mon père existe son fils 


            ArbreBinaire<E> res = new ArbreBinaire<>(valeur);
            if( this.pere ! = null ) {
                 if( this.pere.gauche==this) this.pere.gauche =res;
                  else                       this.pere.droit= res;
              res.pere = this.pere;
              if( (tfg)  res.gauche = this; 
              else       res.droit = this;
              res.majHauteur(); this.majHauteur();

              return res;
     }
       
     Exercice 12 : 

     public ArbreBinaire<E> supprimeElementGauche(){
            
          if( this.gauche ! =null || this.gauche.gauch!=null && this.gauche.droit !=null) return null;

          ArbreBinaire <E> res = this.gauche;
          this.gauche = res.gauche;
          if( res.gauche != null) res.gauche.pere= this;
          res.gauche = res.droit = res.pere = null;
          res.hauteur = 0;
          this.majHaiteur();
          return res;
    }