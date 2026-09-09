Void test1 () {

Array < String > ts = new Array < String >(5) ;

ts.set( 0/,"Hello") ; // équivalent de new String ("Hello")
 
assertTrue(ts.get(0/) == "Hello") ;

} // 9a ne fonctionne pas 

== : opérateur d'identité, testant les références 

Test valide : 
 void teste1 () {

Array < String > ts = new Array < String > (5);

String s = "Hello";

ts.set(0/,s);

assertTrue(ts.get(0/) == s);

} // Là ça fonctionne 


