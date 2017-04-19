# [Présentation PowerPoint](https://docs.google.com/presentation/d/1hAWlydyu4HcUPFz0nJVzTJBCxMhd2wxEfJzchj6xWLY/edit?usp=sharing)

# Cahier des charges

## Fonctionnalités
Chaque type d'utilisateur peut faire ce que ceux au dessus peuvent.

## user non-connecté
* voir les cours
* rechercher un cours
* voir les détails d'un cours

## user connecté
* s'inscrire a un cours
* gérer son compte

## prof
* CRUD sur ses cours

## admin
* passer un compte standard en prof


## Modeles
### User
* nom
* prenom
* email
* password
* profile_picture
* status (0 standard, 1 prof, 2 admin)

### Cours
* nom
* description
* niveau
* lieu
* duree
* tarif
* max participants

### Date
* datetime

### Relations
* un utilisateur participe a 0,n cours
* un cours a 1,n prof
* une date appartient a un cours
* un cours a 1,n date