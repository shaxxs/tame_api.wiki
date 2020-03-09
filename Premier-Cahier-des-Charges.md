# Tame: the only dilf and milf dating app
> Whether you are DILF, MILF, or looking for one, find what you are looking to tame.
## I Introduction
Ce premier cahier des charges définit le périmètre à remplir lors de l’ébauche applicative que nous allons travailler.
Il s’agira donc de créer une première implémentation d’architecture orientée microservices.
Nous suivrons la méthodologie de travail du TDD.
Cette première implémentation concerne la mise en place des services Users, permettant de récupérer, créer, modifier et supprimer ces derniers côté BackEnd et persistance.
De plus, une première implémentation de la logique métier propre à ces utilisateurs sera mise en place.
## II Technologies
Nous nous baserons sur une stack Java.
L’architecture microservice sera implémentée via le framework Micronaut, ce dernier étant fait pour implémenter cette architecture avec une approche moderne.
Le framework de test sera JUnit.
Nous utiliserons la base de données MariaDB.
### III Périmètre fonctionnel
Partie Users:
* Permettre de créer un nouvel utilisateur
* Permettre de modifier un utilisateur
* Permettre de supprimer un utilisateur
* Permettre de récupérer un utilisateur
* Permettre de récupérer une liste d’utilisateurs 
* Gérer la récupération des utilisateurs avec des DAO

