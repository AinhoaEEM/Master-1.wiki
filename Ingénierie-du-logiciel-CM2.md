#  Le langage UML 

Uml standard international, il n'est pas un langage de programmation.
il permet : 
* D'éliminer les ambiguïtés et les imprécisions  des descriptions informelles
* De faciliter l'analyse et les évolutions du système
* De rendre les modèles productifs (transformation de modèles, génération de code, etc.)
* Et surtout : de documenter la production logicielle, réfléchir, de communiquer à son propos

UML n'est pas un langage de programmation orienté

Chaque flèche est un attribut Java
 
Site pour faire des diagrammes UML :
*  https://sequencediagram.org
* https://www.planttext.com


Diagramme de cas d'utilisation  ( use case)

Objectifs :  
1. Définir les limites précises du système
2. Modéliser le point de vue des utilisateurs: quelles sont les fonctionnalités du système du point de vue utilisateur ?

=> les acteurs ( ils interagissent avec le système )
1.  Règle CU : les acteurs existent indépendamment du système

=> Les fonctionnalités

2. Règle CU2 : un cas d'utilisation( besoin fonctionnel) doit pouvoir compléter la phrase : "Tiens, j'utiliserais bien ce système pour..."

=> Ce que le système devra faire, du point de vue acteur( donc pas comment !)
-> "Sommaire des fonctionnalités"
-> Ensemble des scénarios d'utilisations possibles


Différence entre Use Case / User stories

 Structure d'une User Stories : en tant que... je veux pouvoir... afin de ...

 Structure d'une Use Case : acteur , plus précis qu'une case, intérêt de l'acteur

La use case répond à la question qui veut quoi et pourquoi ?

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/ec88854e-d0ba-4d3a-b1b2-cb43605b8c6f" />


<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/3359a5b2-1826-4be1-8d59-ee3f24e2f3db" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/c4d91f8f-f6f7-4814-82b7-218a63baa13f" />

Diagrammes de séquence d'analyse 

Séquence temporelle d'interactions entre : 

- les acteurs et l'application 
