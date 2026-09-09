# Classes et objets

Un attribut est par défaut private, il n'est accessible que depuis l'intérieur de la classe : principe encapsulation

This s'utilise quand le paramètre  porte le même nom que l'attribut et pour appeler une méthode ou un attribut depuis l'intérieur de la classe.

@Override => redéfinition d'une méthode.



# Interface 

Une interface définit un contrat , une liste de méthodes que les classes qui l'implémentent doivent fournir

# Polymorphisme 

Le polymorphisme permet de manipuler des objets de types différents via une référence commune ( classe parente ou interface)

exemple : 

Personne p = new Etudiant("Ainhoa",21,"Informatique");

p.direBonjour(); //exécute la version d'Étudiant, pas celle de Personne

Le polymorphisme veut dire plusieurs formes, ça permet à un type parent de contenir un objet d'une classe enfant et d'appeler la version de la méthode qui correspond au véritable objet.

# Classe abstraite 

Une classe abstraite ne peut pas être instanciée directement, elle sert de base commune avec des méthodes parfois non implémentées.



# Collections & génériques

## les génériques 

Ils permettent d'écrire du code qui fonctionne avec différents types tout en gardant la sécurité du typage à la compilation, sans cast manuel

Ex : 

public class Boite<T> {
  private T contenu;
  public void mettre( T contenu) {
     this.contenu = contenu ;
  }
  public T sortir () { return contenu; }
}

## Les principales collections

###  List - ordonnées, doublons autorisés


* ArrayList : accès rapide, par index 

> insertion/suppression lente au milieu , faut décaler tous les éléments suivants

> Basé sur un tableau interne ( redimensionné automatiquement)

> Beaucoup de lecture /accès par index

**//ajout**

arrayList.add();

arrayList.add(0,"P");

**//Accès rapide **

String val = arrayList.get(1); // accès directe par index

**//Modification**

arrayList.set(1,"a"); //remplacer l'élément à l'index 1

**//Suppression**

arrayList.remove(0); //par index( décale tout)

arrayList.remove("c"); //par valeur(recherche +décalage)

**//Recherche**

int index = arrayList.indexOf("La"); 

boolean contient = arrayList.contains("Java");


**//Taille et parcours **

System.out.println(arrayList.size());

for( String s : arrayList){

   System.out.println(s);

}






* LinkedList 

>  Insertion/suppression rapide via un Itérator par exemple, sinon 
> accès par index plus lent, il faut parcourir depuis le début ou la fin  jusqu’à l'index trouvé
> Basé sur une liste doublement chaînée (chaque élément pointe vers le précédent et le suivant)

**// Ajout **

linkedList.addFirst("a");

Linked.addLast("a");

linkedList.add("c");

**//Accès aux extrémités**

String premier = linkedList.getFirst();

String dernier = linkedList.getLast();

**//Suppression aux extrémités**

linkedList.removeFirst();

linkedList.removeLast();

**//Accès par index**

String val = linkedList.get(1);

**//Utilisation comme pile ( Stack)**

linkedList <Integer> pile = new linkedList <>();

pile.push(1); // équivalent de addFirst

pile.push(2);

int sommet = pile.pop(); //équivalent à removeFist (LIFO)


**//Utilisation comme file (Queue)**

linkedList <Integer> file = new linkedList <>();

file.offer(); //ajoute en queue

int premierFile = file.poll(); //retire en tête(FIFO)


Exemple : 

List<String> noms = new ArrayList<>();
noms.add("Ainhoa");
noms.add("Marie");
noms.get(0);
noms.rendre("Marie");


* Set -pas de doublons

Set <String> villes = new HashSet <>();

villes.add("Brest");

>HashSet : pas d'ordre garanti

>TreeSet : Trié automatiquement

>LinkedHashSet : garde l'ordre d'insertion

* Map - paires clé/valeur 

Map <String, Integer> ages = new HashMap<>();

ages.put("Ainhoa",21);

ages.get("Ainhoa");

ages.getOrDefault("Tom",0); //0 si absent

for( MapEntry <String, Integer> entry: ages.entrySet()) {
   System.out.println(entry.getkey() + "->" +entry.getvalue());

* Tri et comparaison

List <Personne> liste = new ArrayList <>();

//Tri avec comparator(lambda)

liste.sort((p1,p2) -> p1.getAge() -p2..getAge());

//Ou via Comparator.comparing

liste.sort(comparator.comparing(Personne::getNom));

# Fonctions de manipulations String

`* **int length()                         // taille de la chaîne**`

`* **char charAt(int i)                  //caractère d'indice i**`

`* **char [] toCharArray()               //transformation en tableau**`

`* **boolean equalsIgnoreCase(String s) // test d'égalité indépendamment de la cast**`

`* **int compareTo(String s)             // Comparaison de chaînes**`

`* **int compareToIgnoreCase(String s)**`

`* **String Substring(int i)            //Sous-chaîne commençant à l'indice i**`

`* **String substring( int i, int j)    // sous-chaîne demanrrant de l'indice i inclus à j exclus**`

`* **boolean startwith(String prefix)   // test d'existence d'un préfixe**`

`* **boolean endswith(String suffix)**`

`* **String toLowerCase();**`

`* **String toUpperCase()**`

`* **String replace(char c1, char c2)**`

`* **String replaceAll(String e, String r)**`

`* **static String valueOf(boolean b)**`

`* **static void arrayCopy(Object s, int i, Object d, int j, int l)**`

`* **static int[] copyOf(int[] t, int newlength)**`

`* **static int[] copyOfRange(int[] t, int i, int j)**`

`* **static boolean equals(int[]a1, int[]a2)**`

`* **static String toString(int[] a)**`



La boucle foreach permet de faire un parcours par lecture du tableau

# Structure de l'API

L'API standard de java contient de nombreuses classes et interfaces organisées en package.


***
Package                  Usage     
***
java.lang  :               éléments fondamentaux du langage ( importés automatiquement)
***
java.io      :             gestion des entrées et sorties et en particulier de /et vers des fichiers
***
java.util     :            structures et fonctions utilitaires, dont les collections
***
java.nio    :              Compléments de gestion des entrées/sorties
***
java.math     :            objets et fonctions mathématiques complémentaires
***
java.net     :             gestion des connexions réseau
***
java.text   :              fonctions d'analyse syntaxiques( parsing)
***
java.time   :              Gestion du temps, des durées et des dates
***
java.applet :              Création d'applications légères typiquement destinées aux clients web
***
java.beans  :              Gestion des javaBeans(Composants java reutilisables)
***




