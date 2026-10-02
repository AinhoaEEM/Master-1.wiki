# Stratégie de tests

Deux grandes familles de tests; statiques et dynamique

* Statique: le code ne peut pas s'exécuter soit parce qu'il n'est pas complet, soit parce qu'on n'a pas la plateforme permettant de l'exécuter. Pa contre, exigence pour le testeur une connaissance des techniques

* Dynamique : le test peut être repousser à la fin du développement du logiciel , c'est mis en œuvre par des non-informaticiens

POC(Preuve de Concept) : Permet de valider un choix en faisant un test , sur un programme lambda, s'utilise facilement dans les tests de non-régression

## Stratégie des tests dynamiques 

 Le logiciel a un comportement qui dépend de ses interactions avec son environnement 

- Techniques aléatoires 

 Tirage aléatoire d'un grand nombre de valeurs distinctes afin de découvrir les erreurs
> test statiques : test par tirage aléatoire , résultats expérimentaux très variables , les résultats changent selon l'environnement et le temps
> test par mutation  : soit P un programme , T un jeu de test (fonctionnel, structurel); P est correct pour tous les tests.

<img width="380" height="300" alt="image" src="https://github.com/user-attachments/assets/df597af6-3e7d-4dd0-84dc-1d0b7d729c2b" />


- Technique boite noire 

Techniques se basant  sur les spécifications pour la génération des jeux de tests et non sur les détails d'implémentation

- Techniques de boite blanche

 Techniques se basant sur les détails de réalisation ( implantation) de logiciel pour la génération des jeux de tests

Techniques également appelée techniques de test structurel ou de structure

La technique repose sur l'exploitation des graphes de contrôle (instructions) et des graphes de flot de données

Utilisation de la structure du logiciel pour la définition des critères de couverture 

## Stratégies de test statiques

Je cherche les erreurs en analysant juste les documents 

Les procédés pouvant être utilisés :  
- Analyse statique du code 
> règles de codage ( exemple : checkstyle, etc.)
> On cherche à vérifier la niveau de complexité du code 
 > Niveau d'imbrication des boucles, nombre d'instructions par méthodes ou sous-programme , nombre de paramètres par méthodes ou sous-programme 


