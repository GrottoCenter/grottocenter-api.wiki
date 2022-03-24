# :fr: French version

:gb: English version [below](#gb-english-version)

## Introduction

Grottocenter, en tant que base de données open source et gratuite de spéléologie, a un vocabulaire bien spécifique. Ce vocabulaire est  principalement inspiré de celui de la spéléologie mais avec quelques spécificités. Regardons-ça ensemble !

## Entrances / Caves / Networks

Pour bien se comprendre
- Lorsqu'on parle d'une cavité cela correspond en base de donnée à une 'entrance' (le point d'entrée) et à une 'cave' (ce qui est derrière ce point d'entrée). Un objet 'entrance' sans 'cave' ne peut pas exister. Le contraire non plus !
- Lorsqu'on parle d'un réseau il s'agit en base de données d'une 'cave' qui est associée à plusieurs 'entrance'.

Une entrée (`entrance`) est un point à partir duquel une cavité est accessible depuis l'extérieur. C'est son interface avec "l'air extérieur" en somme.

## Grotto / Organization

Très simple: un `grotto` EST une `organization`. On a juste changé le terme utilisé. Une organisation peut désigner de nombreuses entités dans Grottocenter : un club de spéléo, un éditeur, une librairie, une université etc.
"Grotto" est encore utilisé dans certaines parties du code à cause du schéma de base de données (la table `t_grotto`). 

:arrow_right:  **Toujours** utilisé le terme `organization` lors des nouveaux développements.

## Entrance / Entry 
`Entrance` est utilisé pour désigner l'entrée d'une cavité. `Entry` était une erreur de traduction du mot français "entrée".

:arrow_right:  **Toujours** utilisé le terme `entrance` lors des nouveaux développements.

***

# :gb: English version

## Introduction

Grottocenter, as a speleological open source and free database, has a very specific vocabulary. This vocabulary is inspired by the speleological one mainly but has its own particularities too. Let's dive into it! 

## Entrances / Caves / Networks

To understand each other well
- When we speak of a cave, this corresponds in the database to an 'entrance' (the entry point) and a 'cave' (what is behind this entry point). An 'entrance' object without 'cave' cannot exist. Not the opposite either!
- When we talk about a network, it is in the database a 'cave' which is associated with several 'entrance'.

An entrance is a point from which a cavity is accessible from the outside, its an interface with the air.

## Grotto / Organization
Very simple: a grotto IS an organization. We just changed the term used. An organization can refer to many entities in Grottocenter: a caving club, a publisher, a bookshop, an university etc.
Grotto is always used in some parts of the code because of the database schema (`t_grotto` table). 

:arrow_right: **Always** use "organization" when developing new features.

## Entrance / Entry 
Entrance is now used to mean "the entrance of a cave". Entry was a bad translation of the french word "entrée", which can be translated by entry and entrance (depending on the context).

:arrow_right: **Always** use "entrance" when developing new features.