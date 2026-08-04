# Fiche produit – Documents (ISO 19110)
### Feature Catalogue – Grottocenter.org

---

## 1. Identification du catalogue

| Élément | Valeur |
|--------|--------|
| **Nom du catalogue** | Catalogue des Documents |
| **Version** | 1.0 |
| **Date** | 2026-08-04 |
| **Responsable** | Grottocenter.org |
| **Contact** | contact@grottocenter.org |
| **Norme** | ISO 19110:2016 – Feature Catalogue |
| **Format de diffusion** | JSON-LD |
| **Base URI** | `documents/` |
| **Contexte JSON-LD** | `https://ontology.uis-speleo.org/grottocenter.org_context.jsonld` |

---

## 2. Portée du catalogue

Ce catalogue décrit les **documents bibliographiques** associés aux cavités, entrées, massifs ou organisations dans Grottocenter.  
Un document peut être :

- un article scientifique,  
- une publication spéléologique,  
- un fascicule,  
- un document administratif,  
- un fichier multimédia,  
- une ressource bibliographique.

Il inclut les métadonnées bibliographiques, les auteurs, les organisations, les fichiers associés, les liens vers les entrées ou cavités, et les informations de validation.

---

## 3. Feature Type principal : `Document`

| Élément | Valeur |
|--------|--------|
| **Nom** | Document |
| **Définition** | Ressource bibliographique décrivant ou documentant une cavité, une entrée, un massif ou un élément spéléologique. |
| **Identifiant** | `dct:BibliographicResource` |
| **Géométrie** | Aucune |
| **Multiplicité** | 1 document = 1 instance |

---

## 4. Attributs du Feature Type `Document`

### 4.1. Identification

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `@id` | string | Identifiant unique | `"1000"` |
| `id` | integer | Identifiant numérique | `1000` |
| `type` | string | Type de document | `"Article"` |
| `title` | string | Titre du document | `"Bibliography"` |
| `description` | string | Résumé ou description | `"Coleman, J. 1955, Irish Geography, 3, p.102"` |
| `isDeleted` | boolean | Document supprimé | `false` |
| `isValidated` | boolean | Document validé | `true` |
| `redirectTo` | string/null | Redirection éventuelle | `null` |

---

### 4.2. Métadonnées bibliographiques

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `datePublication` | date | Date de publication | `1955-01-01` |
| `license` | string | Licence | `"CC-BY-SA"` |
| `issue` | string/null | Numéro de publication | `null` |
| `pages` | string/null | Pages | `null` |
| `subjects` | array | Sujets | `[]` |
| `mainLanguage` | string | Langue principale | `"000"` |
| `languages` | array | Langues | `["000"]` |

---

### 4.3. Métadonnées d’inscription

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `dateInscription` | datetime | Date d’ajout | `2010-01-29T18:21:32.000Z` |
| `dateReviewed` | datetime/null | Date de revue | `null` |
| `dateValidation` | datetime | Date de validation | `2020-12-22T00:14:06.621Z` |

---

### 4.4. Auteur / Relecteur / Validateur

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `creator.id` | integer | Identifiant créateur | `1` |
| `creator.nickname` | string | Nom créateur | `"Clément Rz"` |
| `creatorComment` | string/null | Commentaire créateur | `null` |
| `authors` | array | Auteurs | `[]` |
| `authorsOrganization` | array | Organisations auteurs | `[]` |
| `reviewer` | object/null | Relecteur | `null` |
| `validator.id` | integer | Identifiant validateur | `33` |
| `validator.nickname` | string | Nom validateur | `"Unknown"` |
| `validatorComment` | string/null | Commentaire validateur | `null` |
| `editor` | object/null | Éditeur | `null` |
| `library` | object/null | Bibliothèque | `null` |

---

## 5. Relations

### 5.1. Relation : `relatedToEntrance`

| Élément | Valeur |
|--------|--------|
| **Nom** | relatedToEntrance |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Le document est lié à une ou plusieurs entrées. |

**Exemple d’entrée liée :**

| Champ | Exemple |
|-------|---------|
| `entrances[0].id` | `11272` |
| `name` | `"Church Cave"` |
| `language` | `"eng"` |
| `country` | `"IE"` |
| `region` | `"Claremorris-Swinford Municipal District"` |
| `county` | `"County Mayo"` |
| `iso3166` | `"IE-MO"` |
| `latitude` | `53.5391` |
| `longitude` | `-9.28433` |
| `isSensitive` | `false` |

---

### 5.2. Relation : `relatedToCave`

| Élément | Valeur |
|--------|--------|
| **Nom** | relatedToCave |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Le document peut être lié à une cavité. |

**cave :**  
`null` *(aucune cavité associée)*

---

### 5.3. Relation : `relatedToMassif`

| Élément | Valeur |
|--------|--------|
| **Nom** | relatedToMassif |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Le document peut être lié à un massif. |

**massifs :**  
`[]`

---

### 5.4. Relation : `hasFiles`

| Élément | Valeur |
|--------|--------|
| **Nom** | hasFiles |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Fichiers associés au document. |

**files :**  
`[]`

---

### 5.5. Relation : `hasAuthorizationDocument`

| Élément | Valeur |
|--------|--------|
| **Nom** | hasAuthorizationDocument |
| **Type** | Association |
| **Multiplicité** | 0..1 |
| **Description** | Document d’autor