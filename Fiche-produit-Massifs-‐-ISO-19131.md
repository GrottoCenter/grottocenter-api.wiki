# Fiche produit – Massifs (ISO 19110)
### Feature Catalogue – Grottocenter.org

---

## 1. Identification du catalogue

| Élément | Valeur |
|--------|--------|
| **Nom du catalogue** | Catalogue des Massifs |
| **Version** | 1.0 |
| **Date** | 2026-08-04 |
| **Responsable** | Grottocenter.org |
| **Contact** | contact@grottocenter.org |
| **Norme** | ISO 19110:2016 – Feature Catalogue |
| **Format de diffusion** | JSON-LD |
| **Base URI** | `massifs/` |
| **Contexte JSON-LD** | `https://ontology.uis-speleo.org/grottocenter.org_context.jsonld` |

---

## 2. Portée du catalogue

Ce catalogue décrit les **massifs géographiques** utilisés dans Grottocenter pour structurer les données spéléologiques.  
Un massif est une **entité géographique étendue**, pouvant contenir :

- des cavités,
- des entrées,
- des zones karstiques,
- des organisations gestionnaires ou exploratrices,
- des documents, descriptions, historiques,
- des recommandations (guidelines),
- des polygones géographiques complexes.

Ce catalogue s’applique à tous les massifs référencés dans Grottocenter.

---

## 3. Feature Type principal : `Massif`

| Élément | Valeur |
|--------|--------|
| **Nom** | Massif |
| **Définition** | Zone géographique étendue contenant des cavités, phénomènes karstiques ou zones d’intérêt spéléologique. |
| **Identifiant** | `http://purl.org/dc/terms/Massif` |
| **Géométrie** | MultiPolygon |
| **Multiplicité** | 1 massif = 1 instance |

---

## 4. Attributs du Feature Type `Massif`

### 4.1. Identification

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `@id` | string | Identifiant unique | `"1000"` |
| `id` | integer | Identifiant numérique | `1000` |
| `name` | string | Nom principal | `Shiloh National Military Park` |
| `language` | string | Langue principale | `eng` |
| `isDeleted` | boolean | Massif supprimé | `false` |
| `isSensitive` | boolean | Massif sensible | `true` |
| `isSensitiveLocked` | boolean | Sensibilité verrouillée | `false` |
| `redirectTo` | string/null | Redirection éventuelle | `null` |

---

### 4.2. Métadonnées d’inscription

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `dateInscription` | datetime | Date d’ajout | `2026-03-01T17:35:36.662Z` |
| `dateReviewed` | datetime | Date de revue | `2026-07-17T14:02:38.783Z` |

---

### 4.3. Auteur / Relecteur

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `author.id` | integer | Identifiant auteur | `32181` |
| `author.nickname` | string | Nom auteur | `Frédéric Urien - compte administrateur` |
| `reviewer.id` | integer | Identifiant relecteur | `32181` |
| `reviewer.nickname` | string | Nom relecteur | `Frédéric Urien - compte administrateur` |

---

### 4.4. Géométrie

| Nom | Type | Description