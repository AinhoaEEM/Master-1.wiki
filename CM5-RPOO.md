Un Map c'est une table d'association couples clé , valeur permettant d'accéder à des valeurs via une clé qui peut ne pas être un entier, et il n'y a pas deux fois la même clé dans une table d'association

Pour vérifier qu'une clé est ou n'est pas présente, il faut parcourir

deux amélioration pour accélérer l'accès à une clé : 
* Une table de Hash est une table d'association améliorer en utilisant le HashCode permettant d'accélérer la recherche

Grâce au Hachage, il y a un indice sur la localisation de l'association recherchée

`class closeDict<K,V> implements Map<K,V> {`

     `Assoc<K,V> [] assocs;`
     `closeDict(){`
        `assocs = new Assoc<K,V>[this.Defaultsize()];`
     `}`
     
      `int capacity () {`
        `return this.assocs.length();`
      `}`

        `/*Table fermée*/`
      `Assoc <K,V> getAssoc(K,V) {`
         `int pos = k.hashcode() % this.capacity(); // on récupère le code permettant de localiser le couple `
         `int start = pos; // on le range dans start`
         `do {      // et à partir de la position a , on fait la recherche de notre clé dans le tableau d'association `
             `Assoc <K,V> a = this.assocs[start];`
             `if( a.getKey().equals(k)) return a; // je trouve le couple et je le retourne `
             `start = (start +1) % this.capacity(); //!!!rechercher (pas compris)`
         `} while ( start != pos);`
      `return null;`
      `}`


      `V get (K k){`
         `Assoc a = this.getAssoc(k) ; //on initialise le tableau `
         `if( a! =null ) return a.getValue(); // S'il y a quelque chose on retourne la valeur`
         `return null; // Sinon on retourne null;`
      `}`
      
`}`


   `class OpenedDict<K,V> implements Map<K,V> {`

      `List <Assoc<K,V>> t [];`

     `/*Table ouverte*/`
     `Assoc <K,V> getAssoc(K,V){`
        `int pos = k.hashcode()%this.capacity();`
        `List<Assoc<K,V>> l = t[pos];`
        `if (l! = null){`
           `Iterator<Assoc<K,V> itor = l.iterator();`
           `while ( itor.hasNext()){`
                 `Assoc<K,V> a= itor.Next();`
                 `if(a.getKet().equals(k) return a ; `
           `}`
        `}`
        `return null; `
    `} `


   ` V put (K k, V v){`

       `int pos = k.hashCode() %this.capacity();`
       `int start = pos;`
       `int free = -1;`
       `do {`
          `Assoc <K,V> a = assocs[start];`
          `if ( a != null) {  `
             `if( a.getKey().equals(k)) {return a.setValue(v);}`
          `else if (free != -1){  free = start;}`
          `start = start+1) %this.capacity();`
       `} while(start != pos);`
       `if (free= -1) throw new FullTableException();`
       `assocs[free] = new Assoc<K,V<(k,v);`
       `return v;`
    `}`

    ` V remove (K k){`
       `pos = k.hashCode() %this.capacity();`
       `int start = pos; `
       `do {`
           `Assoc<K,V> a = assocs[start];`
            `if( a!= null ){`
               `if ( a.getKey().equals(k)){ `
                   `assocs[start] = null;`
                   `return  a.getValue(k);`
                `}`
             `}`
              `start = (start+1) % this.capacity();`
        `} while( start != pos);`
        `return null;`
      `}`

       /*Table ouverte*/
     V securedInt (K k, V v) {

       //essayer avec put ( try/catch)
       // en cas d'exception TableFullException
       // augmenter la capacité
       // 1/ mettre de coté l'ancien tableau assocs
       // dans une variable locale
       // remplacer  this.assoc par 1 mouveau tableau de capacité supérieur
       // 2/ parcourir l'ancien tableau et utiliser put pour replacer les couples dans la table 



Pour les examens TP et CC :
* Meilleurs entrainement , refaire les tp 
* Bien comprendre, bien assimiler
* Comprendre les tp 
* Regarder les annales
*
* Certainement une structure à programmer avec des test données ou pas ( Les test t'aident à comprendre comment on doit faire la structure de ce qu'on nous demande)*Ne pas modifier les tests
       



      