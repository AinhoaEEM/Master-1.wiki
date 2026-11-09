# Les designs patterns

Un pattern est une notion architecturale ( ça résout un problème récurrent( c'est une idée de solution))
GoF's book( Gang of Four )

**Objectif design pattern :** 

- La docummentation de la soulution
> un nom
> Explication du principe

- Haut niveau d'abstraction 
> UML

_Il y a 23 designs patterns dans le GoF_


## Design pattern : Observer

le contexte : plusieurs vues pour les mêmes informations( données)
Le problème : Gestion dynamique de vues , amélioration de la réutilisabilité des vues, Cohérence des vues

## Design pattern : Façade

## Design pattern : Mediator

Problème: Assurer l'interface avec plusieurs objets

La solution : insérer une classe intermédiaire qui se charge des échange entre les divers éléments


## Design pattern : Singleton 

Problème : Assure qu'une classe n'a qu'une seule instance 

Solution : 
> Constructeur privé
> Une méthode renvoie la seule instance existante

## Design pattern : Composite 

Problème : Gérer un objet comme un groupe d'objets

Solution : 
> Une feuille et le composite sont des éléments implémentant les méthodes de l'éléments
> Le composite implémente des méthodes de gestion des feuilles 

Design pattern : Flyweight

Problème : Limiter la duplication de données

Solution : Créer des objets partageables( ou non) via une Fabrique qui contrôle la création



Design pattern : Proxy

Contexte : Objet de services pour utilisateurs multiples

Problème : Contrôler l'accès à un objet 

Solution : Créer un objet qui intercepte et délègue le traitement
