# Fiche produit – Organisations (ISO 19110)
### Feature Catalogue – Grottocenter.org

---

## 1. Identification du catalogue

| Élément | Valeur |
|--------|--------|
| **Nom du catalogue** | Catalogue des Organisations |
| **Version** | 1.0 |
| **Date** | 2026-08-04 |
| **Responsable** | Grottocenter.org |
| **Contact** | contact@grottocenter.org |
| **Norme** | ISO 19110:2016 – Feature Catalogue |
| **Format de diffusion** | JSON-LD |
| **Base URI** | `organizations/` |
| **Contexte JSON-LD** | `https://ontology.uis-speleo.org/grottocenter.org_context.jsonld` |

---

## 2. Portée du catalogue

Ce catalogue décrit les **organisations spéléologiques** présentes dans Grottocenter, incluant :

- clubs spéléo, fédérations, comités régionaux,
- organisations exploratrices ou gestionnaires,
- partenaires officiels,
- producteurs de documents,
- associations liées à des entrées, cavités, massifs ou réseaux.

Il inclut les métadonnées administratives, les coordonnées, les documents associés, les explorations, les partenariats et les zones gérées.

---

## 3. Feature Type principal : `Organization`

| Élément | Valeur |
|--------|--------|
| **Nom** | Organization |
| **Définition** | Entité administrative ou associative liée à la pratique, l’exploration ou la gestion de la spéléologie. |
| **Identifiant** | `http://purl.org/dc/terms/Location` |
| **Géométrie** | Point (optionnel) |
| **Multiplicité** | 1 organisation = 1 instance |

---

## 4. Attributs du Feature Type `Organization`

### 4.1. Identification

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `@id` | string | Identifiant unique | `"1000"` |
| `id` | integer | Identifiant numérique | `1000` |
| `name` | string | Nom de l’organisation | `"SPÉLÉO-CLUB METZ"` |
| `nameId` | integer | Identifiant du nom | `62662` |
| `language` | string | Langue principale | `"000"` |
| `isDeleted` | boolean | Organisation supprimée | `false` |
| `redirectTo` | string/null | Redirection éventuelle | `null` |
| `isOfficialPartner` | boolean | Partenaire officiel | `false` |

---

### 4.2. Métadonnées d’inscription

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `dateInscription` | datetime | Date d’ajout | `2020-12-23T01:06:12.654Z` |
| `dateReviewed` | datetime/null | Date de revue | `null` |

---

### 4.3. Auteur / Relecteur

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `author.id` | integer | Identifiant auteur | `3583` |
| `author.nickname` | string | Nom auteur | `"Vincent Verdon"` |
| `reviewer` | object/null | Relecteur | `null` |

---

### 4.4. Localisation (optionnelle)

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `latitude` | float/null | Latitude | `null` |
| `longitude` | float/null | Longitude | `null` |
| `country` | string/null | Pays | `null` |
| `region` | string/null | Région | `null` |
| `county` | string/null | Département | `null` |
| `city` | string/null | Ville | `null` |
| `address` | string/null | Adresse | `null` |
| `postalCode` | string/null | Code postal | `null` |
| `mail` | string/null | Email | `null` |
| `url` | string/null | Site web | `null` |
| `customMessage` | string/null | Message personnalisé | `null` |

---

### 4.5. Informations internes

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `pictureFileName` | string/null | Logo ou image | `null` |
| `yearBirth` | integer/null | Année de création | `null` |

---

## 5. Relations

### 5.1. Relation : `producesDocument`

| Élément | Valeur |
|--------|--------|
| **Nom** | producesDocument |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Documents produits ou publiés par l’organisation. |

**Exemple :**

| Champ | Exemple |
|-------|---------|
| `documents[0].id` | `22596` |
| `type` | `"Collection"` |
| `title` | `"Spéléo L"` |
| `description` | *Bulletin du CRSAL puis Lispel puis Liges* |
| `isValidated` | `true` |

---

### 5.2. Relation : `exploresEntrance`

| Élément | Valeur |
|--------|--------|
| **Nom** | exploresEntrance |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Entrées explorées par l’organisation. |

**exploredEntrances :**  
`[]`

---

### 5.3. Relation : `exploresNetwork`

| Élément | Valeur |
|--------|--------|
| **Nom** | exploresNetwork |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Réseaux souterrains explorés par l’organisation. |

**exploredNetworks :**  
`[]`

---

### 5.4. Relation : `partnerOfEntrance`

| Élément | Valeur |
|--------|--------|
| **Nom** | partnerOfEntrance |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Entrées pour lesquelles l’organisation est partenaire. |

**partnerEntrances :**  
`[]`

---

### 5.5. Relation : `partnerOfNetwork`

| Élément | Valeur |
|--------|--------|
| **Nom** | partnerOfNetwork |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Réseaux pour lesquels l’organisation est partenaire. |

**partnerNetworks :**  
`[]`

---

### 5.6. Relation : `managesCountry`

| Élément | Valeur |
|--------|--------|
| **Nom** | managesCountry |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Pays gérés par l’organisation.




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

# 3. Types d’objets géographiques
* Feature Type : Organisation
* Définition : entité représentant un club, une association ou une organisation liée au milieu souterrain, incluant son identité, sa localisation, ses membres, les cavités qu'elle a exploré et les revues qu'elle a édité.
* Identifiant : organizations/id

Caractéristiques géométriques
* Géométrie : Point
* Système de coordonnées : WGS84 (EPSG:4326)
* Attributs géométriques : latitude, longitude

# 4. Attributs des organisations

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



