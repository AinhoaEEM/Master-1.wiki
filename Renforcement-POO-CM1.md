Tableau : ensemble d'objets accessible par 1 index et de taille fixe 
On ne change pas la taille d'un tableau
Dessiner quand on pense aux algorithmes
NOTION DE TABLEAU 

Le premier indice d'un tableau c'est 0 parce que en C l'indice d'1 tableau représente un décalage par rapport un  début de mémoire 

Interface d'un tableau 👍 - get, set, size
pas de remove, ni d'ajout car c'est un tableau fixe 
 
Fonction qui va être appeler par la machine virtuelle pour initialiser les propriété de l'objet de façon à ce qu'ils commencent leur vie en étant valide

Ex: 
class Array implements Tableau {
  Object []tab;

  public Array ( int size ){
     this.tab = new Object(size);
  }

  int size(){
     return tab.length();
  }

  void set(int idx, Object e){
     this.lab[idx] = e;
  }
 
  