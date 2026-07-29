📘 Cahier des charges d’échange de données – Grottocenter
Jeux de données : cavités naturelles, cavités anthropiques, phénomènes de surface
1. Objet du document
Définir les modalités d’échange des données entre Grottocenter et le BRGM.

Spécifier les exigences techniques, normatives et organisationnelles.

Garantir la conformité aux normes ISO relatives à l’information géographique.

Assurer l’interopérabilité, la qualité et la pérennité des données échangées.

2. Périmètre des données échangées
2.1 Types de données concernés
Cavités naturelles (grottes, gouffres, avens, réseaux souterrains).

Cavités anthropiques (mines, carrières, ouvrages souterrains).

Phénomènes de surface associés (dolines, effondrements, pertes, résurgences).

Points d’accès, entrées, coordonnées, géométrie.

Informations descriptives (dimensions, géologie, hydrologie, risques).

Métadonnées complètes associées à chaque jeu.

2.2 Étendue géographique
France métropolitaine et DOM-TOM (ou périmètre défini avec BRGM).

2.3 Étendue temporelle
Données historiques + données actuelles.

Date de mise à jour incluse dans les métadonnées ISO 19115.

3. Normes ISO applicables
3.1 ISO 19115 – Métadonnées
Exigences :

Métadonnées complètes pour chaque jeu de données.

Profil minimal : identification, étendue, qualité, contraintes, distribution, lineage.

Format : ISO 19139 (XML) ou JSON conforme au profil BRGM.

3.2 ISO 19107 – Schéma spatial
Exigences :

Géométries conformes aux primitives ISO (Point, Curve, Surface).

Topologie cohérente : absence de duplications, intersections invalides, géométries non fermées.

3.3 ISO 19111 – Référencement spatial
Exigences :

CRS obligatoire : RGF93 / Lambert-93 (EPSG:2154) pour la France.

Documentation des transformations si données sources dans un autre CRS.

3.4 ISO 19157 – Qualité des données
Exigences :

Mesure et documentation des éléments de qualité :

Complétude

Exactitude positionnelle

Exactitude des attributs

Cohérence logique

Exactitude temporelle

Lineage (historique de production)

Rapport qualité joint à chaque livraison.

3.5 ISO 19131 – Spécifications de produits
Exigences :

Une fiche produit par jeu de données :

Description

Contenu

Format

CRS

Qualité attendue

Métadonnées obligatoires

Fréquence de mise à jour

Contraintes d’usage

4. Modèle conceptuel et schéma de données
4.1 Modèle conceptuel (UML)
Entités : Cavité, Entrée, Phénomène de surface, Commune, Département, Réseau.

Relations :

Cavité → Entrées (1-n)

Cavité → Phénomènes associés (0-n)

Cavité → Réseau (0-1)

4.2 Schéma logique
Types de géométrie :

Entrée : Point

Cavité : Curve ou MultiCurve (axes, galeries)

Phénomène de surface : Point ou Surface

Attributs obligatoires :

Identifiant unique

Nom

Type de cavité

Coordonnées

Profondeur / développement

Commune / département

Date de mise à jour

Source / contributeur

4.3 Contraintes
Unicité des identifiants.

Géométries valides (ISO 19107).

CRS conforme (ISO 19111).

5. Formats d’échange
5.1 Formats acceptés
GeoPackage (.gpkg) – recommandé

GML 3.x – conforme aux schémas ISO/OGC

CSV + WKT – pour données tabulaires simples

Shapefile – toléré mais non recommandé

5.2 Structure des fichiers
Un fichier par jeu de données.

Métadonnées ISO 19115 fournies dans un fichier séparé (XML/ISO19139).

Rapport qualité ISO 19157 joint.

6. Métadonnées (ISO 19115)
6.1 Champs obligatoires
Titre

Résumé

Responsable / contact

Date de création / mise à jour

Étendue géographique

CRS

Contraintes d’usage

Qualité (résumé + lien vers rapport ISO 19157)

Lineage (processus de production)

6.2 Format
XML ISO 19139

JSON conforme au profil BRGM (si applicable)

7. Qualité des données (ISO 19157)
7.1 Métriques à mesurer
Complétude des attributs

Exactitude positionnelle (mètres)

Cohérence logique (topologie, relations)

Exactitude thématique (types, classifications)

Exactitude temporelle (dates)

Lineage documenté

7.2 Rapport qualité
Méthodes de mesure

Résultats

Taux d’erreur

Actions correctives

Version du jeu de données

8. Processus de mise à jour
8.1 Fréquence
Mise à jour trimestrielle ou semestrielle (à définir avec BRGM).

8.2 Versioning
Numérotation : v1.0, v1.1, etc.

Changelog fourni dans les métadonnées.

9. Modalités de transfert
Dépôt sécurisé (SFTP, HTTPS).

Structure du paquet :

Données

Métadonnées ISO 19115

Rapport qualité ISO 19157

Fiche produit ISO 19131

Documentation technique

10. Tests d’intégration et validation
Test d’ingestion par BRGM.

Vérification :

Conformité CRS

Validité géométrique

Métadonnées complètes

Qualité documentée

PV d’acceptation.

11. Responsabilités
Grottocenter
Production des données

Contrôle qualité

Génération des métadonnées

Livraison des paquets

BRGM
Validation

Intégration

Retour d’anomalies

12. Annexes
Profil de métadonnées ISO 19115

Modèle UML

Fiches produit ISO 19131

Exemples de fichiers GeoPackage

Modèle de rapport qualité ISO 19157