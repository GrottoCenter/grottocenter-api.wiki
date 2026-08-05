# 1. Identification du catalogue

| Élément | Valeur |
|--------|--------|
| **Nom du catalogue** | Catalogue des Organisations |
| **Version** | 1.0 |
| **Date** | 2026-08-04 |
| **Responsable** | Association Wikicaves |
| **Contact** | contact@grottocenter.org |
| **Norme** | ISO 19110:2016 – Feature Catalogue |
| **Format de diffusion** | JSON |
| **Base URI** | `organizations/` |

---

# 2. Portée du catalogue

Ce catalogue décrit les **organisations spéléologiques** présentes dans Grottocenter, incluant :

- clubs spéléo, fédérations, comités régionaux,
- organisations exploratrices ou gestionnaires,
- partenaires officiels,
- producteurs de documents,
- associations liées à des entrées, cavités, massifs ou réseaux.

Il inclut les métadonnées administratives, les coordonnées, les documents associés, les explorations, les partenariats et les zones gérées.

---

# 3. Feature Type principal : `Organization`

| Élément | Valeur |
|--------|--------|
| **Nom** | Organization |
| **Définition** | Entité administrative ou associative liée à la pratique, l’exploration ou la gestion de la spéléologie. |
| **Identifiant** | `http://purl.org/dc/terms/Location` |
| **Géométrie** | Point (optionnel) |
| **Multiplicité** | 1 organisation = 1 instance |

---

# 4. Attributs du Feature Type `Organization`

## 4.1. Identification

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

## 4.2. Métadonnées d’inscription

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `dateInscription` | datetime | Date d’ajout | `2020-12-23T01:06:12.654Z` |
| `dateReviewed` | datetime/null | Date de revue | `null` |

---

## 4.3. Auteur / Relecteur

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `author.id` | integer | Identifiant auteur | `3583` |
| `author.nickname` | string | Nom auteur | `"Vincent Verdon"` |
| `reviewer` | object/null | Relecteur | `null` |

---

## 4.4. Localisation (optionnelle)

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

## 4.5. Informations internes

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `pictureFileName` | string/null | Logo ou image | `null` |
| `yearBirth` | integer/null | Année de création | `null` |

---

# 5. Relations

# 5.1. Relations – Membres (Cavers)

| Nom     | Type     | Description                                      | Cardinalité |
|---------|----------|--------------------------------------------------|-------------|
| cavers  | Object[] | Liste des personnes membres ou associés          | 0..n        |

## 5.2. Relations – Documents

| Nom        | Type     | Description                                   | Cardinalité |
|------------|----------|-----------------------------------------------|-------------|
| documents  | Object[] | Documents produits ou associés à l’organisation | 0..n        |

## 5.3. Relations – Exploration

| Relation            | Description                        | Cardinalité |
|---------------------|------------------------------------|-------------|
| exploredEntrances   | Entrées explorées                  | 0..n        |
| exploredNetworks    | Réseaux explorés                   | 0..n        |

## 5.4. Relations – Gestion

| Relation         | Description        | Cardinalité |
|------------------|--------------------|-------------|
| managedCountries | Pays gérés         | 0..n        |
| managedRegions   | Régions gérées     | 0..n        |
| managedMassifs   | Massifs gérés      | 0..n        |

## 5.5. Contraintes

| Code | Description                                                     |
|------|-----------------------------------------------------------------|
| C1   | id doit être unique                                             |
| C2   | latitude et longitude doivent être renseignées                  |
| C3   | name ne peut être vide                                          |
| C4   | isDeleted = false pour une fiche active                         |
| C5   | Relations facultatives (membres, documents, explorations)       |



