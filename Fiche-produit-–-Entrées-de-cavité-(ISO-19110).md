# Fiche produit – Entrées de cavité (ISO 19110)
### Feature Catalogue – Grottocenter.org

---

## 1. Identification du catalogue

| Élément | Valeur |
|--------|--------|
| **Nom du catalogue** | Catalogue des Entrées de cavité |
| **Version** | 1.0 |
| **Date** | 2026-08-04 |
| **Responsable** | Grottocenter.org |
| **Contact** | contact@grottocenter.org |
| **Norme** | ISO 19110:2016 – Feature Catalogue |
| **Format de diffusion** | JSON-LD |
| **Base URI** | `entrances/` |
| **Contexte JSON-LD** | `https://ontology.uis-speleo.org/grottocenter.org_context.jsonld` |

---

## 2. Portée du catalogue

Ce catalogue décrit les **entrées de cavités** (grottes, gouffres, mines, ouvrages souterrains), incluant :

- leur localisation,
- leurs caractéristiques spéléologiques,
- leurs relations avec les cavités,
- les documents, descriptions, commentaires et historiques associés,
- les indicateurs de danger et de sensibilité,
- les métadonnées de qualité.

Il s’applique à toutes les entrées référencées dans Grottocenter.

---

## 3. Feature Type principal : `Entrance`

| Élément | Valeur |
|--------|--------|
| **Nom** | Entrance |
| **Définition** | Point d’accès physique permettant d’entrer dans une cavité souterraine. |
| **Identifiant** | `https://ontology.uis-speleo.org/ontology/#UndergroundCavity` |
| **Géométrie** | Point (latitude, longitude, altitude) |
| **Multiplicité** | 1 entrée = 1 instance |

---

## 4. Attributs du Feature Type `Entrance`

### 4.1. Identification

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `@id` | string | Identifiant unique | `1` |
| `name` | string | Nom de l’entrée | `Jean-Bernard (Gouffre) [V4] [V04]` |
| `discoveryYear` | integer | Année de découverte | `1963` |
| `language` | string | Langue principale | `fra` |

---

### 4.2. Localisation

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `latitude` | float | Latitude WGS84 | `46.10222` |
| `longitude` | float | Longitude WGS84 | `6.77962` |
| `altitude` | integer | Altitude en mètres | `1836` |
| `city` | string | Commune | `Samoëns` |
| `county` | string | Département | `Haute-Savoie` |
| `region` | string | Région | `Auvergne-Rhône-Alpes` |
| `country` | string | Pays | `FR` |
| `iso3166` | string | Code ISO du département | `FR-74` |
| `geology` | string | Code géologique | `Q82480` |
| `precision` | float/null | Précision de la localisation | `null` |

---

### 4.3. Caractéristiques spéléologiques

| Nom | Type | Description | Exemple |
|-----|------|-------------|---------|
| `isTouristic` | boolean | Entrée touristique | `false` |
| `hasBat` | boolean