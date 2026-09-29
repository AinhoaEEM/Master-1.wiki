## Mode d'un compilateur idéal : parser/erreur

Au départ : mode parser

Détection d'une erreur -> mode erreur

Quand le parseur se trouve en mode erreurs il a 4 manière de réagir : 

 - **Mode panique** : sans correction , sans ou avec récupération( ça permet de revenir dans le mode parser 

- **Avec correction** : on remplis les cases vides avec des routines de traitement d'erreurs qui seront adaptés au erreurs

- **Correction locale** : rajout de règles spécifique correspondant à des motifs d'erreurs assez classique


## Mode panique 

Localisation vague de l'erreur 

 * Récupération par continuation
=> sur un symbole terminal de X ( last/dernier), pb : il n'existe pas toujours de marqueurs de fin

=> Sur un premier terminal après l'occurrence de X ( follow/suivant), lié au contexte


* Récupération par restart



### Génération d'analyseurs syntaxiques

grammaire -> Générateur d'analyseur syntaxique -> Automate à pile 

Séquence de symboles --> Analyseur syntaxique --> Arbre de syntaxe abstraite

# Analyse sémantique 

Arbre syntaxique --> Analyse sémantique --> Arbre syntaxique décoré

* Vérification des propriétés sémantiques statiques des programmes (contextuelles) 

* Vérification des types , analyse de pointeurs, évaluation statique d'expressions, déclaration de variables.

-> L'analyse sémantique occupe une place très importante et complexe dans un compilateur 

## Définition dirigée par la syntaxe (DDS)



 
