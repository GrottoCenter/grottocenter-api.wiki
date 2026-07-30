# 1. Identification du catalogue d’objets
Titre du catalogue : Catalogue des objets – Organisations liées au milieu souterrain

Version : Date de la version
Langue : multilingue
Responsable : Association Wikicaves
Portée : Objet géographique de type Organisation
Niveau : Entité individuelle (feature type)

# 2. Description générale
Ce catalogue décrit le type d’objet Organisations liées au milieu souterrain, tel qu’utilisé dans Grottocenter.
Il inclut les attributs administratifs, géographiques, relationnels et documentaires associés à une organisation.

# 3. Types d’objets géographiques (Feature Types)
## 3.1. Feature Type : Organisation
Définition : entité représentant un club, une association ou une organisation liée au milieu souterrain, incluant son identité, sa localisation, ses membres, les cavités qu'elle a exploré et les revues qu'elle a édité.

Identifiant du type Organization/id

Caractéristiques géométriques
* Géométrie : Point
* Système de coordonnées : WGS84 (EPSG:4326)
* Attributs géométriques : latitude, longitude

# 4. Attributs du Feature Type

## 4.1. Attributs d’identification

| Nom            | Type     | Description                                  |
|----------------|----------|----------------------------------------------|
| id             | Integer  | Identifiant unique de l’organisation         |
| name           | String   | Nom officiel de l’organisation               |
| nameId         | Integer  | Identifiant normalisé du nom                 |
| language       | String   | Langue principale de l’organisation          |
| yearBirth      | Integer  | Année de création                            |

## 4.2. Attributs de gestion

| Nom             | Type        | Description                                      |
|-----------------|-------------|--------------------------------------------------|
| isDeleted       | Boolean     | Indique si l’organisation est supprimée          |
| redirectTo      | Integer/null| Redirection éventuelle vers une autre fiche de la même organisation     |
| dateInscription | DateTime    | Date d’inscription dans Grottocenter             |
| dateReviewed    | DateTime    | Date de dernière révision                        |
| author          | Object      | Auteur de la fiche (id, nom)                     |
| reviewer        | Object/null | Dernier contributeur de la fiche                           |

## 4.3. Attributs géographiques

| Nom         | Type   | Description                          |
|-------------|--------|--------------------------------------|
| latitude    | Float  | Latitude en degrés décimaux          |
| longitude   | Float  | Longitude en degrés décimaux         |
| country     | String | Code pays                            |
| region      | String | Région administrative                |
| county      | String | Département                          |
| city        | String | Ville                                |
| address     | String | Adresse postale                      |
| postalCode  | String | Code postal                          |

## 4.4. Attributs de contact

| Nom           | Type   | Description                         |
|---------------|--------|-------------------------------------|
| mail          | String | Adresse email                       |
| url           | URL    | Site web                            |

## 4.5. Attributs multimédia

| Nom              | Type          | Description                         |
|------------------|---------------|-------------------------------------|
| pictureFileName  | String / Null | Nom du fichier image associé        |

## 4.6. Relations – Membres (Cavers)

| Nom     | Type     | Description                                      | Cardinalité |
|---------|----------|--------------------------------------------------|-------------|
| cavers  | Object[] | Liste des personnes membres ou associés          | 0..n        |

## 4.7. Relations – Documents

| Nom        | Type     | Description                                   | Cardinalité |
|------------|----------|-----------------------------------------------|-------------|
| documents  | Object[] | Documents produits ou associés à l’organisation | 0..n        |

## 4.8. Relations – Exploration

| Relation            | Description                        | Cardinalité |
|---------------------|------------------------------------|-------------|
| exploredEntrances   | Entrées explorées                  | 0..n        |
| exploredNetworks    | Réseaux explorés                   | 0..n        |

## 4.9. Relations – Gestion

| Relation         | Description        | Cardinalité |
|------------------|--------------------|-------------|
| managedCountries | Pays gérés         | 0..n        |
| managedRegions   | Régions gérées     | 0..n        |
| managedMassifs   | Massifs gérés      | 0..n        |

## 4.10. Contraintes

| Code | Description                                                     |
|------|-----------------------------------------------------------------|
| C1   | id doit être unique                                             |
| C2   | latitude et longitude doivent être renseignées                  |
| C3   | name ne peut être vide                                          |
| C4   | isDeleted = false pour une fiche active                         |
| C5   | Relations facultatives (membres, documents, explorations)       |



