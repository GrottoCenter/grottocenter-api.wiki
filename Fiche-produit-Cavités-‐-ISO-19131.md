📘 FICHE PRODUIT – ISO 19131
Jeu de données : Cavités (naturelles et anthropiques)
1. Identification du produit
Nom du produit : Cavités – Grottocenter

Version : 1.0

Date : JJ/MM/AAAA

Responsable : Grottocenter.org

Contact : contact@grottocenter.org

Résumé :  
Jeu de données décrivant les cavités naturelles (grottes, avens, gouffres) et anthropiques (mines, carrières, ouvrages souterrains), incluant leurs entrées, caractéristiques géométriques, attributs descriptifs et informations géologiques/hydrologiques.

2. Objectifs et usages
Inventaire national des cavités pour la connaissance du sous-sol.

Analyse des risques (effondrements, instabilités).

Études hydrogéologiques (résurgences, pertes, réseaux karstiques).

Intégration dans les bases BRGM (BD Cavités, BD Karst, BD Risques).

Support aux collectivités pour l’aménagement du territoire.

3. Contenu du produit
3.1 Entités principales
Cavité

Entrée de cavité

Réseau souterrain (optionnel)

Commune / département (référentiel externe)

3.2 Attributs obligatoires
Cavité :

Identifiant unique

Nom

Type (naturelle / anthropique)

Développement (m)

Profondeur (m)

Commune

Département

Date de mise à jour

Source / contributeur

Statut d’accès (libre, réglementé, interdit)

Entrée :

Identifiant entrée

Identifiant cavité

Coordonnées (Point)

Altitude

Accessibilité

3.3 Attributs optionnels
Géologie (formation, lithologie)

Hydrologie (perte, résurgence, débit)

Risques associés

Description textuelle

Historique d’exploration

4. Modèle spatial (ISO 19107 / ISO 19111)
Géométrie :

Entrée : Point

Cavité : Curve ou MultiCurve (axes, galeries)

Topologie :

Géométries valides (absence de self-intersections)

Relation cavité–entrées (1-n)

Système de coordonnées :

RGF93 / Lambert-93 (EPSG:2154)

Transformations documentées si données sources dans un autre CRS

5. Qualité du produit (ISO 19157)
5.1 Éléments de qualité à mesurer
Complétude : taux d’attributs renseignés

Exactitude positionnelle : précision des coordonnées (m)

Exactitude des attributs : cohérence des valeurs (types, unités)

Cohérence logique : relations cavité–entrées, géométries valides

Exactitude temporelle : dates de mise à jour

Lineage : historique de production et transformations

5.2 Rapport qualité
Un rapport qualité est fourni à chaque livraison, incluant :

Méthodes de mesure

Résultats

Taux d’erreur

Actions correctives

Version du jeu de données

6. Métadonnées (ISO 19115)
Métadonnées complètes fournies au format ISO 19139 (XML) :

Titre, résumé

Responsable, contact

Étendue géographique

CRS

Contraintes d’usage

Qualité (résumé + lien vers rapport ISO 19157)

Lineage

Distribution (formats, URL, fréquence de mise à jour)

7. Format de livraison
GeoPackage (.gpkg) – recommandé

GML 3.x – conforme aux schémas OGC

CSV + WKT – pour données tabulaires simples

Métadonnées fournies en XML ISO 19139

Rapport qualité en PDF ou texte structuré

8. Fréquence de mise à jour
Trimestrielle ou semestrielle (à définir avec BRGM)

9. Contraintes d’accès et d’utilisation
Licence : à définir (ex. ODbL, CC-BY, ou licence BRGM spécifique)

Restrictions : données sensibles (accès aux cavités) à moduler selon les règles BRGM

10. Exemples de fichiers fournis
Exemple GeoPackage

Exemple métadonnées XML

Exemple rapport qualité