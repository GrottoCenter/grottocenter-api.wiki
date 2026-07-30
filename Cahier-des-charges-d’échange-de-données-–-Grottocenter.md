CAHIER DES CHARGES DE MISE A DISPOSITION DE DONNÉES
site Grottocenter.org édité par l'association Wikicaves 
Conformité aux normes ISO 19115 – 19107 – 19111 – 19157 – 19131

# 1. Objet du document
Ce cahier des charges définit les modalités techniques, organisationnelles et normatives pour la mise a disposition de données par le site https://grottocenter.org concernant les cavités naturelles et anthropiques

Il garantit la conformité aux normes ISO relatives à l’information géographique et assure l’interopérabilité, la qualité et la pérennité des données.

# 2. Périmètre des données échangées
# 2.1 Jeux de données concernés
* Cavités, 
* Entrées de cavités,
Les cavités et les entrées de cavités sont associés a des jeux de données qui sont également fournis et qui concernent
* Organisations,
* Massifs,
* Documents

## 2.2 Étendue géographique
Global

## 2.3 Étendue temporelle
Données historiques et actuelles.
La date de mise à jour figure dans les métadonnées associées a chaque jeu de données.

# 3. Normes ISO applicables
## 3.1 ISO 19115 – Métadonnées
Métadonnées complètes pour chaque jeu.
* Format : JSON
* Entrées de cavité : https://api.grottocenter.org/api/v1/entrances/id
* Cavité : https://api.grottocenter.org/api/v1/persons/id
* Organisation : https://api.grottocenter.org/api/v1/organizations/id
* Document : https://api.grottocenter.org/api/v1/documents/id
* Massifs : https://api.grottocenter.org/api/v1/massifs/id

## 3.2 ISO 19107 – Schéma spatial
Géométries conformes aux primitives ISO (Point, Multi Curve).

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
Cavité  → Document
Cavité → Massif
Cavité

## 4.3 Géométries
Entrée : Point
Cavité : Point calculé a partir de la moyenne des valeurs des points des entrées associées à la cavité
Massif : Multi Curve
Organisation : Point
Document : pas de géométrie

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

Cette section définit le profil de métadonnées ISO 19115 que Grottocenter utilise pour fournir des métadonnées complètes, normalisées et compatibles.

Ce profil est obligatoire pour tous les jeux de données livrés :
* Cavités
* Entrées de cavités
* Documents
* Massifs
* Organisations

Il est conforme à :

* ISO 19115:2014 (métadonnées)
* ISO 19139 (schéma XML)
* ISO 19157 (qualité)

## 6.1. Métadonnées fournies

A. Identification du jeu de données (obligatoire)
Chaque jeu de données comporte :

* title : Data made available by the Wikicaves association
* abstract : Global subsurface data comprising datasets on cave entrances and caves, organizations, documents related to caves, and links between cave entrances and territories.
* purpose : The datasets aim to establish the global reference for karst and the underground environment.
* status : ongoing
* pointOfContact : Wikicaves Association contact@grottocenter.org
* date : Update date
* language : en
* topicCategory : geoscientificInformation

B. Étendue spatiale et temporelle (obligatoire)
* geographicExtent:
  westBoundLongitude: -180
  eastBoundLongitude: 180
  southBoundLatitude: -90
  northBoundLatitude: 90

C. Système de référence (obligatoire)
* referenceSystemInfo : EPSG:4326 (GWS 84)

D. Qualité des données (ISO 19157) (obligatoire)
* lineage : historique de production
* dataQualityInfo :
* scope = dataset
* report = complétude, exactitude positionnelle, cohérence logique, exactitude thématique, exactitude temporelle
* rapport qualité inclus dans les métadonnées

E. Contraintes d’accès et d’utilisation (obligatoire)
* useConstraints: Unless otherwise noted, copyright-protected content is licensed under CC-BY-SA, and content not subject to copyright is licensed under ODbL.
* accessConstraints: To comply with applicable laws or to protect cave entrances designated by users as sensitive, information regarding certain cave entrances is inaccessible. The affected entrances are marked with metadata that allows them to be identified.

F. Distribution (obligatoire)
* distributionFormat: JSON (.json .zip)
* transferOptions: HTTPS

G. Métadonnées elles-mêmes (obligatoire)
* metadataIdentifier: unique identifier
* metadataStandardName: ISO 19115
* metadataStandardVersion: 2014
* metadataDateStamp: metadata creation date

## 6.2. Gabarit XML ISO 19139 utilisé pour toutes les livraisons :


<?xml version="1.0" encoding="UTF-8"?>
<gmd:MD_Metadata
    xmlns:gmd="http://www.isotc211.org/2005/gmd"
    xmlns:gco="http://www.isotc211.org/2005/gco"
    xmlns:gml="http://www.opengis.net/gml"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.isotc211.org/2005/gmd
    http://schemas.opengis.net/iso/19139/20070417/gmd/gmd.xsd">

  <gmd:fileIdentifier>
    <gco:CharacterString>**Grottocenter-{Date}**</gco:CharacterString>
  </gmd:fileIdentifier>

  <gmd:metadataStandardName>
    <gco:CharacterString>ISO 19115</gco:CharacterString>
  </gmd:metadataStandardName>

  <gmd:metadataStandardVersion>
    <gco:CharacterString>2014</gco:CharacterString>
  </gmd:metadataStandardVersion>

  <gmd:dateStamp>
    <gco:Date>**{date}**</gco:Date>
  </gmd:dateStamp>

  <gmd:identificationInfo>
    <gmd:MD_DataIdentification>
      <gmd:citation>
        <gmd:CI_Citation>
          <gmd:title>
            <gco:CharacterString>Data made available by the Wikicaves association</gco:CharacterString>
          </gmd:title>
        </gmd:CI_Citation>
      </gmd:citation>

      <gmd:abstract>
        <gco:CharacterString>Global subsurface data comprising datasets on cave entrances and caves, organizations, documents related to caves, and links between cave entrances and territories.</gco:CharacterString>
      </gmd:abstract>

      <gmd:topicCategory>
        <gmd:MD_TopicCategoryCode>geoscientificInformation</gmd:MD_TopicCategoryCode>
      </gmd:topicCategory>

      <gmd:extent>
        <gmd:EX_Extent>
          <gmd:geographicElement>
            <gmd:EX_GeographicBoundingBox>
              <gmd:westBoundLongitude><gco:Decimal>-180</gco:Decimal></gmd:westBoundLongitude>
              <gmd:eastBoundLongitude><gco:Decimal>180</gco:Decimal></gmd:eastBoundLongitude>
              <gmd:southBoundLatitude><gco:Decimal>-90</gco:Decimal></gmd:southBoundLatitude>
              <gmd:northBoundLatitude><gco:Decimal>90</gco:Decimal></gmd:northBoundLatitude>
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
          <gmd:code><gco:CharacterString>EPSG:4326</gco:CharacterString></gmd:code>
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
            <gco:CharacterString>Embedded in the metadata: measurement precision for points, data quality assessment, and update history.</gco:CharacterString>
          </gmd:statement>
        </gmd:LI_Lineage>
      </gmd:lineage>

    </gmd:DQ_DataQuality>
  </gmd:dataQualityInfo>

</gmd:MD_Metadata>


## 6.2 Format
XML ISO 19139

# 7. Qualité des données (ISO 19157)
## 7.1 Éléments de qualité mesurés
* Complétude
* Exactitude positionnelle
* Exactitude des attributs
* Cohérence logique
* Exactitude temporelle
* Lineage

## 7.2 Rapport qualité
Le rapport qualité est inclus dans les métadonnées, il comporte:

Pour les données de type point associé aux entrées de cavité
* précision de la mesure exprimé en mètre
Pour l'ensemble des métadonnées associées a une cavité et à ses entrées
* Un indice sur 100, mis a jour toutes les 24 heures, calculé de la manière suivante
<img width="547" height="507" alt="image" src="https://github.com/user-attachments/assets/e186d1f5-c8c6-43f6-a349-fc6bd4e6df37" />


Pour l'ensemble des jeux de données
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
Les fiches produit complètes font l'objet de pages dédiées, le lien vers ces pages est indiqué ci-dessous

FICHE PRODUIT – ISO 19131
* [Organisations](https://github.com/GrottoCenter/grottocenter-api/wiki/Fiche-produit-Organisations-ISO-19110)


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