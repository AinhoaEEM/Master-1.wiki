# Test de Logiciels

## **Introduction**

Nature des bugs  : 

* erreurs de spécification et d' intégration
* gestion mémoire et arithmétique
* Déploiement et test

Deux bugs historques : 
 
* ariane 5 
* Mars climate Orbiter(1990)

Deux bugs récents  : 
 
 * CrowdStrike Falcon (Juillet 2024)
 * Faille OAuth et attaque Microsoft Midnight Blizzard(Début 2024)

Coût d'un bug  :

* pour les utilisateurs :    économique , humain, environnemental
* Pour les fournisseurs : 
- coût*10(phase de conception), coût*100( Phase de spécification),coût*1000( Phase exploitation)


Faute, erreur, défaut, défaillance

Faute :  caractéristique de logiciel qui risque de provoquer une défaillance ou une erreur d'une exécution

Erreur :  écart entre une valeur ou une condition calculée observée

## Validation vs vérification

* Pour éviter les bugs

* Pour assurer la qualité des logiciels  : 

> Capacité fonctionnelle, fiabilité, performance, maintenabilité, portablité

Validation d'un modèle( développe t-on le bon système )

 Vérification ( développe t-on bien le système )

Techniques de validation  :  

* interviews, revues et inspections de spécificationsou manuels, prototypage rapide ( maquettes,etc.), étude de performances/ simulations, test et preuve à partir de spécifications 

Techniques de vérification  :  

*Preuve de programmes, Model-checking, test de logiciels 


Test  :  l' exécution ouy évaluation d'un système , permet de réduire les risques d'anomalies et bugs , il fait partie du processus de developpement 

TMA(maintenance applicative )

Coût du test ( 35 - 50%)

Tous le gros logiciels ont des erreurs résiduelles 

IL y a des seuils de testabilité parce qu'on ne peut pas tout prouver, ni tout tester

Vocabulaire du test  : 

* Objectif de test  :  comportement du système à tester

* Cas de test  :  Données à fournir en entrée au système de manière à déclencher un objectif de test 

* Scénario de test  :  Séquence d'actions externes permettant d'exécuter le cas de test 

* Oracle :  Décision de la réussite de l ' exécution d'un cas de test, comparaison entre le résultat attendu et le résultat obtenu


Les principes généraux des tests  :  

1. Mettre en eveidence la presnece de défaut
2. Les tests exhaustifs sont impossibles  ! 
3. Tester  tôt
4. Regroupement des défauts
5. Le paradoxe du pesticide 
6. Les tests dépendants du contexte
7. L'illusion d'absences de défauts 



## Processus de test fondammentaux

 JUnit permet d'exécuter et faire l'oracle 


### Classification selom les modalités du test  :  

* Test statique  :  sans exécuter le programme sur les données réelles
* Test dynamique :  exécuter le programme( ou un composant) 

### Classification selon l 'automatisation du test 

* Test manuel  :  effectue les opérations suivantes  
>  entrer les données de test par ex via interface 
> lancer les tests
> Observer le résultats et les comparer avec les résultats attendus
* Test automatique  :  Utilisation d'un support d'outils qui déchargent le testeur
> lancement des tests
> de l'enregistrement des résultats
> parfois de la génération de l'oracle
> du test unitaire pour Java( ex. JUnit)
> de la génération automatique de cas de test

### Classification selon le niveau de détails


* Test unitaire :  vérifié le fonctionnement de chaque composant en isolation du reste du système

* Test d' intégration  :  vérifié le comportement global du système, une fois intégré


### Classification selon les niveaux d'accessibilité 

* Test de boite blanche est fonde sur l'analayse de la structure interne d' un composant 
$ Test de boite noire ne se base sur aucune analyse de la structure interne du composant ou système
* Test de boite grise consiste à tester un système avec une connaissance limitée de sa structure interne


Green Testing

 le Green Software  : Un logiciel éco-conçu désigne tout logiciel pensé, développé et exécuté en minimisant son empreinte carbon et son impact environnemental global.