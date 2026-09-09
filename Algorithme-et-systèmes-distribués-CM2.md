# Variable et affectation

Toutes les variables sont typées 

Il n'y a pas de ; à la fin d'une ligne de code , il faut juste aller à la ligne

Exemple de définition de constante:

const search int = 1
const Pi float32= 3.14

# Structure 

affectation : m = maStruct {10,"test"}

Déclaration : m := maStruct {10,"test"}

Utilisation : val = m.x
         

# Tableaux : Array(Statique) et Slice(Dynamique)

La 1ère case d'un tableau est d'indice 0
Affectation : t[3]=10

Array 
- Tableau fixe,, déclaration Array 👍 t := [3] int {100, 200, 150}

Slice 
var t[] int 

Allocation mémoire : t = make ([int, 5)

ajout dynamique : t = append(t,500)

# Conditions 

## if: similaire en C 
mais pas de parenthèses, accolades obligatoires, respect des oassages à la ligne

exemple : 
if x > y {
   x = x+1
} else {
   x =x-1
}

## Switch: similaire au C 

mais pas de parenthèses et pas de break

exemple : 
switch x {
 case 0 : 
     ...
 case 1 : 
     ...
 default : 
     ...
}

autre : 
switch {
 case x == 3:
    instruction 1
 case y < b : 
    instruction2
 default : 
   instruction3
}

# Les boucles

## Que la boucle for 
exemple : 
 for i := 0 ; i < 10 ; i++ {
     sum = sum +i
}

### Equivalent boucle while : 

sum := 1
for ; sum <1000 {
    sum += sum
}
### simplification

 sum := 1
for sum < 1000 {
   sum += sum
}

### boucle infinie 
for {
   // traitement sans fin
}

# Boucles sur tableau

mot-clé len
exemple : 
for i := 0; i < len(tab) ; i++ {
 sum = sum + tab[i]
} 

Itération avec range ( passe en revue les cases d'un tableau au sein d'une boucle
exemple 1: itération sur les indices du tableau 
for i := range tab {
     sum = sum + tab[i]
}

exemple 2 : itération sur les indices et les éléments  du tableau 
for i,e := range tab {
     sum = sum +e *i //e = tab[i]
}

exemple 3 : itération sur les éléments du tableau 
for _,e := range tab { // on a pas besoin de l'itérateur
     sum = sum + e
}

# Canaux 

 communication entre processus par des canaux synchrones

mot clé **chan** et indication du type des messages 

Déclaration :  **var can1 chan int **
Allocation mémoire:   **can1 = make (chan int)**


## Communications : 
 * Réception (Lecture) dans un canal : **variable = <- canal ( valeur reçue écrite dans la variable)**
* Envoi (Écriture) dans un canal : **canal <- variable ( on envoie directement dans un canal)**
* la valeur lue ou écrite doit être compatible avec le canal (même type)
* Cas particulier : réception sans stockage en mémoire : 
>  Dans le cas d'une synchronisation : <- canal ( Je reçois une valeur dans le canal et je ne la stocke pas, permet la synchronisation des processus)
- Plusieurs émetteurs et récepteurs possibles 

## Types dans les canaux  : 
* Types simples : par copie (valeur)
* Types tableaux : par référence (adresse)
> non conseillé
>peut entraîner des problèmes de mémoire partagée 

## Deux modes se synchronisation : Synchrone et sans buffer(sans fil d'attente)

### Les canaux synchrones sont des canaux vides 
* l'envoie d'un message est bloquant tant que le récepteur n'écoute pas le canal
* 
### Les canaux avec buffer(asynchrones)
* contenance paramétrable
*asynchrones
*si le buffer intégré au canal n'est pas plein alors l'envoi de message est dissocié de la réception et non bloquant
*La réception est bloquante si le buffer est vide 

### Allocation mémoire

can1 = make ( chan int, 5 )


exemple 
*canal synchrone (sans buffer)
> création/allocation
 canSynch := make ( chan int )
>Exemple : interblocage 
 canSynch = <- 0
<-canSynch

*Canal synchrone
> Exemple 
canAsynch := make (chant int, 5)

canAsynch= <-0
<- canAsynch

## Tableau de canaux 
Déclaration : 
var tabCan [10] chan int 

Initialisation du tableau et des cases
 for i := range tabCan {
   tabCan [i] = make ( chan int )
}

Selection

opérateur select , un peu comme un switch avec des essaie d’envoi et réception dans les canaux 

Syntaxe : 
 select {
   case canal1 <- x:
      x++
   case y = <- canl2:
      ...
    case <- canl3:
      ...
}

Si une opération est faisable , elle est exécutée, ainsi que les instructions associées
Si plusieurs opérations sont faisables, exécution " au hasard"
Sinon select reste bloqué en attente d'une opération faisable

Fonctions

*mot clé func
La façon par laquelle on va décrire le fonctionnement des ...

> identifiant(nom de la fonction)
> paramètres
> valeur de retour

exemple : 
 func affichage ( nombre int )( int , string) {

   fmt.Println (nombre)
   fmt.Println("fin de la fonction")
   return 1 , "fini"
}

* Fonction anonyme 

> une fonction anonyme est sans identifiant , elle n'a pas de nom
>  elle est utilisé immédiatement après déclaration, déclarée et appelé en un seul bloc

Dans une fonction anonyme les variables déclarées à l’extérieur de la fonction sont accessible dans la fonction  alors que les variables à l’extérieur de la fonction ne sont pas accessible pour une fonction non anonyme

# Méthodes 

* Syntaxe 
> func receveur identifiant paramètres valeurs de retours
> receveur : nom et type (un seul)

exemple : 

_type MyInt int_
_func (nombre myInt) affichage () (int, string){_
     _fmt.Println (nombre)_
     _fmt.Println("fin de la fonction")_
     _return 1 , "fini"_
_}_

var n MyInt = 3
x,s := n.affichage

# Goroutine

* morceau de code indépendant souvent assimilé à un thread
* elles partagent le même espace d'adressage( celle d'un processus)
* 3 états possibles : 
* en cours d'exécution
* en attente de communication(bloquée)
* Terminée

**Difference entre création et exécution dune goroutine**

lorsqu'une goroutine est crée elle n'est pas forcément exécutée immédiatement
Au contraire le modèle d'exécution du code d'une fonction est d'exécuter toutes les instructions tant qu'elle n'est pas bloquée. Toutes les goroutines sont crées mais il ne faut pas faire d'hypothèses sur quand elles seront exécutées

* Création d'une goroutine : 
1. Mot clé go suivi de l'appel d'une fonction 

exemple: 

func main (){
...
go f (a)

..
}



Synchronisations

