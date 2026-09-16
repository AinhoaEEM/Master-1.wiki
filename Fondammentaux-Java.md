###  JDK (Kit de développement Java) => Il comprend: 
* JRE( Java Runtime  Environment) : exécute les programmes
* Compilateur (Javac) : transforme le code en bytecode


### Utilisation IDE(Environnement de Développement Intégrés) : 

1. IntelliJ IDEA 
2. Eclipse
3. VsCode

# Structure de base  d'un programme Java : 

**Composants principaux :** 

1. Paquet (Package)
Regroupe des classes dans un même projet.

2. Les importations 
Permet d'utiliser des classes existantes de la bibliothèques Java ou d'autres bibliothèques 

3.Classe principale

4. Méthode principale 

5. Commandes et logiques et logiques

**import java.util.Scanner; // Importe  la classe scanner pour lire les données**

**Du coup dans la méthode main , il faut initialiser  avec Scanner entree = new Scanner(System.in)**

**Pour afficher du teste => System.out.println()**

**Pour lire du texte taper sur le clavier => entree.nextLine()**


# Comment fonctionne Java : 

le processus d'exécution passe par 3 composants principaux  qui travaillent ensembles

1. **JDK **
**Contient le compilateur java, les outils pour créer des programmes, inclut le JRE**

**2. JRE **
**Contient les bibliothèques, la JVM, nécessaire pour exécuter les programmes **

**3. JVM ( java Virtual Machine) **

**C'est le cœur de Java**
*** Interprète le bytecode(.class)**
*** Exécute le programme sur le système  d'exploitation**
*** C'est grâce à la JVM que Java fonctionne partout **
**Chaque system possède sa propre JVM **
**! La JVM est la machine virtuelle qui rend Java multiplateforme**

## Flux d'exécution :

- Code java(.java) -> Compilateur (javac) -> Bytecode(.class) -> JVM -> Programme en cours d'exécution

Entrées de Données

Lecture des données de l'utilisateur 

 Étapes nécessaires:

1. Importer la classe Scanner ( import java.util.Scanner;)
2. Créer un objet Scanner ( Scanner scanner = new Scanner(System.in)
3. Utiliser les méthodes pour lire des données( System.out.print("Enter your name:");    String name = scanner.nextline();)
4. Fermer la Scanner après utilisation ( scanner.close();)

