# Tame: the only dilf and milf dating app
> Whether you are DILF, MILF, or looking for them, you'll find what you are looking to tame.
## I Introduction
Ce premier cahier des charges défini le périmètre à remplir lors de l’ébauche applicative que nous allons travailler.
Il s’agira donc de créer une première implémentation d’architecture orienté microservices.
Nous suivront la méthodologie de travail du TDD.
Cette première implémentation concerne la mise en place des services Users, permettant de récupérer, créer, modifier et supprimer ces derniers côté BackEnd et persistance.
De plus, une première implémentation de la logique métier propre à ces utilisateurs sera mise en place.
## II Technologies
Nous nous baserons sur une stack Java.
L’architecture microservice sera implémentée via le framework micronaut, ce dernier étant fait pour implémenter cette architecture avec une approche moderne.
Le framework de test sera JUnit.
Nous utiliserons la base de données MariaDB.
### III Périmètre fonctionnel
Partie Users:
* Permettre de créer un nouvel utilisateur
* Permettre de modifier un utilisateur
* Permettre de supprimer un utilisateur
* Permettre de récupérer un utilisateur
* Permettre de récupérer une liste d’utilisateur 
* Gérer la récupération des utilisateurs avec des DAO

