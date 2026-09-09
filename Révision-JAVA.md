# Classes et objets

Un attribut est par défaut private, il n'est accessible que depuis l'intérieur de la classe : principe encapsulation

This s'utilise quand le paramètre  porte le même nom que l'attribut et ^pour appeler une méthode ou un attribut depuis l'intérieur de la classe.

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


* LinkedList : Insertion/suppression rapide, accès par index plus lent

Exemple : 

List<String> noms = new ArrayList<>();
noms.add("Ainhoa");
noms.add("Marie");
noms.get(0);
noms.rendre("Marie");



