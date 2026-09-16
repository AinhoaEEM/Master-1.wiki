`void test1 () {`

`Array < String > ts = new Array < String >(5) ;`

`ts.set( 0/,"Hello") ; // équivalent de new String ("Hello")`
 
`assertTrue(ts.get(0/) == "Hello") ;`

`} `// ça ne fonctionne pas 

== : opérateur d'identité, testant les références 

**Test valide :**
 
 `void test1 () {`

`Array < String > ts = new Array < String > (5);`

`String s = "Hello";`

`ts.set(0/,s);`

`assertTrue(ts.get(0/) == s);`

`} `// Là ça fonctionne 

IndexOf : permet de retrouver la position de stockage d'un objet


`int indexOf (E e) {`
  
  `for( int idx = 0; idx < this.size (); idx++){`

        `if ( this.get(idx).equals(e) ) return idx;`

  `}`
  
  `return -1 ;`

`}`



ON N'UTILISE PAS == POUR FAIRE DES COMPARAISONS, ON UTILISE EQUALS !!

`class counter {`
 
  `int e ; `

  `public Counter () { cv= 0; }`

  `void inc () {`

     `c ++ ;`
  `}`
  
  `void dec () {`

    `c++;`
  `}`

  `int get () { return c ; }`


`void test Counter () {`
  `Counter c  = new Counter ();`

  `Array < Counter > tc = new Array <>(2);`

  `tc.set(0,c);`

  `asserTrue(tc.get(0).equals (c));`

  `}`


`void testCounter2 {`

  `Array < Counter > tc = new Array <>(2);`

  `tc.set(0,new Counter ());`
  
  `tc.get(0).inc();`
  
  `assertTrue(tc.get(0).get() ;`

  `Counter c2 = new Counter ();`

  `c2.inc();`

  `asserTrue(tc.indexOf(c));`


`class Counter  {`

 `bool equals (object o) {`
   
   `if( 0 == null ) return false ;`


   `if( !(0 instanceof Counter)) `

      `return false ;`


   Counter  other = ( Counter ) o;

   return this.get() == o.get();
 
}
}

boolean equals ( Array < E > o ) {
 
  if( o == null ) return false ; 

  if ( ! ( o instanceof Array ) return false ; 

  Array < E > other = ( Array <>) o;

  if ( other.size() != this.size()) return false ;

   for( int idx = 0 ; idx < this.size(); idx ++) {

       if( ! ( this.get(idx).equals(other.get(idx)) {

          return false ;

       }
  return true; 

}

Dans une collection de type liste , la capacité( mise en œuvre) n'est pas connue du point de vue utilisateur et size retourne le nombre d’éléments ajoutés

On a donc la notion de liste vide, d'ajouter et de retirer


Interface List {

    boolean add (E e);
  
    E remove ( E e) ;

    E remove ( int idx ) ;

    // avec le reste de tableau 
}


public boolean add (E e) {

  this.checkCapacity (this.size() +1);

  this.tab( this.size()] = e ;

  this.s++;

  return true ();

}

class DynArray implements List < E > {

  E tab [];

  int s ;

  void checkcapacity ( int newCapa){

     if ( thiscapacity() >= newCapa) return ;

     E newTab = new E[newCapa ]  ;

     for ( int idx =  ; idx < this.size() ; idx ++ ){

        newTab[idx] = this.tab[idx]; 
 
        this.tab = newTab;
 }

     public DynArray () {

        this.s = 0;
        this.tab = new Object [0];

     }

    

}

    



