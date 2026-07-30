CAHIER DES CHARGES DE MISE A DISPOSITION DE DONNÉES
site Grottocenter.org édité par l'association Wikicaves 
Jeux de données : Cavités
Conformité aux normes ISO 19115 – 19107 – 19111 – 19157 – 19131

# 1. Objet du document
Ce cahier des charges définit les modalités techniques, organisationnelles et normatives pour la mise a disposition de données par le site https://grottocenter.org concernant les cavités naturelles et anthropiques,

Il garantit la conformité aux normes ISO relatives à l’information géographique et assure l’interopérabilité, la qualité et la pérennité des données.

# 2. Périmètre des données échangées
# 2.1 Jeux de données concernés
* Cavités, 
* Entrées de cavités,

## 2.2 Étendue géographique
Ensemble de la planète

## 2.3 Étendue temporelle
Données historiques et actuelles.
La date de mise à jour figure dans les métadonnées associées a chaque jeu de données.

# 3. Normes ISO applicables
## 3.1 ISO 19115 – Métadonnées
Métadonnées complètes pour chaque jeu.
Format : JSON
Entrées de cavité : https://api.grottocenter.org/api/v1/entrances/id
Cavité : https://api.grottocenter.org/api/v1/caves/id

## 3.2 ISO 19107 – Schéma spatial
Géométries conformes aux primitives ISO (Point).

## 3.3 ISO 19111 – Référencement spatial
CRS : WGS 84 (EPSG:4326).

## 3.4 ISO 19157 – Qualité des données
Mesure et documentation de : complétude, exactitude positionnelle, exactitude thématique, cohérence logique, exactitude temporelle, lineage.
Rapport qualité intégré dans les métadonnées.

## 3.5 ISO 19131 – Spécifications de produits
Une fiche produit par jeu de données (voir section 10).

# 4. Modèle conceptuel et schéma de données
## 4.1 Entités principales
Cavité
Entrée

## 4.2 Relations
Cavité → Entrées (1-n)

## 4.3 Géométries
Entrée : Point
Cavité : Point calculé a partir de la moyenne des valeurs des points des entrées associées à la cavité

## 4.4 Contraintes
* Identifiants uniques.
* Géométries valides (ISO 19107).
* CRS conforme (ISO 19111).

# 5. Formats d’échange
## 5.1 Format utilisé pour la mise a disposition des données
Un fichier Json (.json) par jeu de données mis a disposition dans un fichier unique compressé (.zip)


## 5.2 Structure des paquets
Chaque livraison contient :
* Données
* Métadonnées ISO 19115
* Rapport qualité ISO 19157
* Fiche produit ISO 19131
* Documentation technique
<img width="230" height="130" alt="image" src="https://github.com/user-attachments/assets/875eb4a1-050c-44c4-9bbc-0dd75551e98a" />
<img width="115" height="95" alt="image" src="https://github.com/user-attachments/assets/4eefee34-9f92-4072-abc2-79a72b97aa0f" />
<img width="166" height="198" alt="image" src="https://github.com/user-attachments/assets/79eb82d2-b5c9-49b6-82a3-2ae6dfe484f4" />

# 6. Métadonnées (ISO 19115)

Cette section définit le profil de métadonnées ISO 19115 que Grottocenter utilisera pour fournir des métadonnées complètes, normalisées et compatibles.

Ce profil est obligatoire pour tous les jeux de données livrés :
* Cavités
* Entrées de cavités

Il est conforme à :

* ISO 19115:2014 (métadonnées)
* ISO 19139 (schéma XML)
* ISO 19157 (qualité)

## 6.1. Métadonnées fournies

A. Identification du jeu de données (obligatoire)
Chaque jeu doit inclure :

* title : nom du jeu
* abstract : résumé clair et concis
* purpose : objectif du jeu
* status : état (completed, ongoing)
* pointOfContact : organisation responsable (Grottocenter)
* date : date de création ou mise à jour
* language : fr
* topicCategory : geoscientificInformation

B. Étendue spatiale et temporelle (obligatoire)
* geographicExtent : bounding box France métropolitaine
* temporalExtent : période couverte (si applicable)

C. Système de référence (obligatoire)
* referenceSystemInfo : EPSG:2154 (RGF93 / Lambert-93)

D. Qualité des données (ISO 19157) (obligatoire)
* lineage : historique de production
* dataQualityInfo :
* scope = dataset
* report = complétude, exactitude positionnelle, cohérence logique, exactitude thématique, exactitude temporelle
* rapport qualité inclus dans les métadonnées

E. Contraintes d’accès et d’utilisation (obligatoire)
* useConstraints : licence (ODbL, CC-BY ou autre selon accord BRGM)
* accessConstraints : restrictions éventuelles (ex : cavités sensibles)

F. Distribution (obligatoire)
* distributionFormat : JSON
* transferOptions : HTTPS

G. Métadonnées elles-mêmes (obligatoire)
* metadataIdentifier : identifiant unique
* metadataStandardName : ISO 19115
* metadataStandardVersion : 2014
* metadataDateStamp : date de création des métadonnées

## 6.2. Gabarit XML ISO 19139 intégré au cahier des charges
Ce gabarit doit être utilisé pour toutes les livraisons :


<?xml version="1.0" encoding="UTF-8"?>
<gmd:MD_Metadata
    xmlns:gmd="http://www.isotc211.org/2005/gmd"
    xmlns:gco="http://www.isotc211.org/2005/gco"
    xmlns:gml="http://www.opengis.net/gml"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.isotc211.org/2005/gmd
    http://schemas.opengis.net/iso/19139/20070417/gmd/gmd.xsd">

  <gmd:fileIdentifier>
    <gco:CharacterString>grottocenter-{jeu}-{version}</gco:CharacterString>
  </gmd:fileIdentifier>

  <gmd:metadataStandardName>
    <gco:CharacterString>ISO 19115</gco:CharacterString>
  </gmd:metadataStandardName>

  <gmd:metadataStandardVersion>
    <gco:CharacterString>2014</gco:CharacterString>
  </gmd:metadataStandardVersion>

  <gmd:dateStamp>
    <gco:Date>{date}</gco:Date>
  </gmd:dateStamp>

  <gmd:identificationInfo>
    <gmd:MD_DataIdentification>
      <gmd:citation>
        <gmd:CI_Citation>
          <gmd:title>
            <gco:CharacterString>{titre}</gco:CharacterString>
          </gmd:title>
        </gmd:CI_Citation>
      </gmd:citation>

      <gmd:abstract>
        <gco:CharacterString>{resume}</gco:CharacterString>
      </gmd:abstract>

      <gmd:topicCategory>
        <gmd:MD_TopicCategoryCode>geoscientificInformation</gmd:MD_TopicCategoryCode>
      </gmd:topicCategory>

      <gmd:extent>
        <gmd:EX_Extent>
          <gmd:geographicElement>
            <gmd:EX_GeographicBoundingBox>
              <gmd:westBoundLongitude><gco:Decimal>-5.0</gco:Decimal></gmd:westBoundLongitude>
              <gmd:eastBoundLongitude><gco:Decimal>10.0</gco:Decimal></gmd:eastBoundLongitude>
              <gmd:southBoundLatitude><gco:Decimal>41.0</gco:Decimal></gmd:southBoundLatitude>
              <gmd:northBoundLatitude><gco:Decimal>51.0</gco:Decimal></gmd:northBoundLatitude>
            </gmd:EX_GeographicBoundingBox>
          </gmd:geographicElement>
        </gmd:EX_Extent>
      </gmd:extent>

    </gmd:MD_DataIdentification>
  </gmd:identificationInfo>

  <gmd:referenceSystemInfo>
    <gmd:MD_ReferenceSystem>
      <gmd:referenceSystemIdentifier>
        <gmd:RS_Identifier>
          <gmd:code><gco:CharacterString>EPSG:2154</gco:CharacterString></gmd:code>
        </gmd:RS_Identifier>
      </gmd:referenceSystemIdentifier>
    </gmd:MD_ReferenceSystem>
  </gmd:referenceSystemInfo>

  <gmd:dataQualityInfo>
    <gmd:DQ_DataQuality>
      <gmd:scope>
        <gmd:DQ_Scope>
          <gmd:level>
            <gmd:MD_ScopeCode codeList="http://www.isotc211.org/2005/resources/codeList.xml#MD_ScopeCode"
                              codeListValue="dataset"/>
          </gmd:level>
        </gmd:DQ_Scope>
      </gmd:scope>

      <gmd:lineage>
        <gmd:LI_Lineage>
          <gmd:statement>
            <gco:CharacterString>{lineage}</gco:CharacterString>
          </gmd:statement>
        </gmd:LI_Lineage>
      </gmd:lineage>

    </gmd:DQ_DataQuality>
  </gmd:dataQualityInfo>

</gmd:MD_Metadata>




## 6.1 Champs obligatoires
* Titre
* Résumé
* Responsable / contact
* Date de création / mise à jour
* Étendue géographique
* CRS
* Contraintes d’usage
* Qualité (résumé + lien vers rapport ISO 19157)
* Lineage
* Distribution

## 6.2 Format
XML ISO 19139

## 6.3. Règles de gestion du profil Grottocenter
Identifiant unique obligatoire :
grottocenter-{jeu}-{version}
CRS obligatoire : EPSG:2154
Résumé obligatoire
Lineage obligatoire
Rapport qualité ISO 19157 obligatoire
Métadonnées versionnées avec les données

## 6.4. Intégration dans les livraisons
Chaque livraison Grottocenter doit contenir :

* Données (GeoPackage / GML)
* Métadonnées ISO 19115 (XML ISO 19139)
* Rapport qualité ISO 19157
* Fiche produit ISO 19131
* Documentation technique

# 7. Qualité des données (ISO 19157)
## 7.1 Éléments de qualité à mesurer
* Complétude
* Exactitude positionnelle
* Exactitude des attributs
* Cohérence logique
* Exactitude temporelle
* Lineage

## 7.2 Rapport qualité
Doit inclure :

* Méthodes de mesure
* Résultats
* Taux d’erreur
* Actions correctives
* Version du jeu de données

# 8. Processus de mise à jour
## 8.1 Fréquence
Mensuelle

## 8.2 Versioning
Changelog fourni dans les métadonnées.

# 9. Modalités de transfert
Dépôt sécurisé (HTTPS).
Structure du paquet conforme à la section 5.2.

# 10. Fiches produit ISO 19131
Les fiches produit complètes sont intégrées ci‑dessous.

FICHE PRODUIT – ISO 19131
Jeu de données : Cavités (naturelles et anthropiques)

# 11. Responsabilités
L'association Wikicaves est responsable de
* La production des données
* Du contrôle qualité
* de la génération des métadonnées
* de la livraison des paquets
Sur l'infrastructure du site https://grottocenter.org

# 12. Annexes
Profil de métadonnées ISO 19115
Modèle UML
Scripts de contrôle qualité
Exemples de fichiers GeoPackage
Modèle de rapport qualité ISO 19157