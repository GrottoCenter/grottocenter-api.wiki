# Fiche produit – Cavités (ISO 19110)
### Feature Catalogue – Grottocenter.org

---

## 1. Identification du catalogue

| Élément | Valeur |
|--------|--------|
| **Nom du catalogue** | Catalogue des Cavités |
| **Version** | 1.0 |
| **Date** | 2026-08-04 |
| **Responsable** | Grottocenter.org |
| **Contact** | contact@grottocenter.org |
| **Norme** | ISO 19110:2016 – Feature Catalogue |
| **Format de diffusion** | JSON-LD |
| **Base URI** | `caves/` |
| **Contexte JSON-LD** | `https://ontology.uis-speleo.org/grottocenter.org_context.jsonld` |

---

## 2. Portée du catalogue

Ce catalogue décrit les **cavités souterraines** (grottes, gouffres, mines, ouvrages anthropiques), incluant :

- leurs caractéristiques spéléologiques (profondeur, développement, température),
- leurs noms et variantes,
- leurs entrées associées,
- leurs documents, descriptions, historiques,
- leurs organisations exploratrices,
- leurs métadonnées de qualité.

Il s’applique à toutes les cavités référencées dans Grottocenter.

---

## 3. Feature Type principal : `Cave`

| Élément | Valeur |
|--------|--------|
| **Nom** | Cave |
| **Définition** | Cavité souterraine naturelle ou anthropique, incluant ses caractéristiques physiques et ses éléments documentaires. |
| **Identifiant** | `https://ontology.uis-speleo.org/ontology/#UndergroundCavity` |
| **Géométrie** | Point (via ses entrées) |
| **Multiplicité** | 1 cavité = 1 instance |

---

## 4. Attributs du Feature Type `Cave`

### 4.1. Identification

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `@id` | string | Identifiant unique | `1000` |
| `name` | string | Nom principal | `Bergerie de Labeil n°2 (Grotte de la)` |
| `language` | string | Langue principale | `fra` |
| `isDeleted` | boolean | Cavité supprimée | `false` |
| `redirectTo` | string/null | Redirection éventuelle | `null` |

---

### 4.2. Caractéristiques spéléologiques

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `depth` | integer | Profondeur (m) | `8` |
| `length` | integer | Développement (m) | `25` |
| `temperature` | float/null | Température | `null` |
| `isDiving` | boolean | Cavité nécessitant plongée | `false` |

---

### 4.3. Métadonnées d’inscription

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `dateInscription` | datetime | Date d’ajout | `2009-01-22T16:09:28.000Z` |
| `dateReviewed` | datetime | Date de revue | `2022-05-18T14:40:13.040Z` |

---

### 4.4. Auteur / Relecteur

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `author.id` | integer | Identifiant auteur | `16` |
| `author.nickname` | string | Nom auteur | `Nathan` |
| `reviewer` | object/null | Relecteur | `null` |

---

## 5. Relations

### 5.1. Relation : `hasEntrance`

| Élément | Valeur |
|--------|--------|
| **Nom** | hasEntrance |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | La cavité possède une ou plusieurs entrées. |

**Entrée associée (exemple)** :

| Champ | Exemple |
|-------|---------|
| `entrances[0].id` | `1000` |
| `entrances[0].name` | `Bergerie de Labeil n°2 (Grotte de la)` |
| `country` | `FR` |
| `region` | `Occitanie` |
| `county` | `Hérault` |
| `city` | `Lauroux` |
| `iso3166` | `FR-34` |
| `latitude` | `43.7978534406439` |
| `longitude` | `3.26115912972574` |
| `isSensitive` | `false` |

---

### 5.2. Relation : `belongsToMassif`

| Élément | Valeur |
|--------|--------|
| **Nom** | belongsToMassif |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | La cavité est située dans un massif. |

**Massif associé :**

| Champ | Exemple |
|-------|---------|
| `massifs[0].id` | `5737` |
| `massifs[0].name` | `Grands Causses` |
| `language` | `fra` |

---

### 5.3. Relation : `hasDocument`

| Élément | Valeur |
|--------|--------|
| **Nom** | hasDocument |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Documents associés à la cavité. |

**Documents :**  
`[]` *(aucun document pour cette cavité)*

---

### 5.4. Relation : `exploredByOrganization`

| Élément | Valeur |
|--------|--------|
| **Nom** | exploredByOrganization |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Organisations ayant exploré la cavité. |

**exploringOrganizations :**  
`[]` *(aucune organisation associée)*

---

### 5.5. Relation : `hasGuideline`

| Élément | Valeur |
|--------|--------|
| **Nom** | hasGuideline |
| **Type** | Association |
| **Multiplicité** | 0..n |
| **Description** | Recommandations spécifiques. |

**guidelines :**  
`[]`

---

## 6. Collections associées

### 6.1. Noms

| Champ | Exemple |
|-------|---------|
| id | `126940` |
| name | `Bergerie de Labeil n°2 (Grotte de la)` |
| isMain | `true` |
| language | `fra` |
| dateInscription | `2009-01-22T16:09:28.000Z` |
| isDeleted | `false` |
| author | `16` |

---

### 6.2. Descriptions

`descriptions: []`  
*(aucune description associée)*

---

## 7. Contraintes

| Contrainte | Description |
|------------|-------------|
| Identifiant unique | `@id` doit être unique |
| Nom obligatoire | `name` |
| Profondeur et longueur | doivent être numériques |
| Entrées | au moins une entrée recommandée |
| Massif | optionnel |
| Documents | optionnels |
| Langue | `language` obligatoire |

---

## 8. Exemple JSON-LD minimal

```json
{
  "@context": "https://ontology.uis-speleo.org/grottocenter.org_context.jsonld",
  "@id": "1000",
  "@type": "https://ontology.uis-speleo.org/ontology/#UndergroundCavity",
  "name": "Bergerie de Labeil n°2 (Grotte de la)",
  "language": "fra",
  "depth": 8,
  "length": 25,
  "isDiving": false,
  "entrances": [
    {
      "id": 1000,
      "latitude": 43.7978534406439,
      "longitude": 3.26115912972574,
      "city": "Lauroux",
      "county": "Hérault",
      "region": "Occitanie",
      "country": "FR"
    }
  ]
}
