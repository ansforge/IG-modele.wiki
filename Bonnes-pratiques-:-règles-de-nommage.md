# Règles de nommage des ressources de conformité

* id : utiliser le format kebab-case, ex : fr-patient. Cas particulier des SearchParameter : 
* title : similaire au nom, avec espaces. Ex : Fr Patient
* name : utiliser le format PascalCase sans espace. Ex : FrPatient
* url : [base]/StructureDefinition/[id] (généré automatiquement par sushi). A noter que le nom de la ressource doit être en upper camel case (même format que le nom des ressources dans FHIR core)
* SearchParameter.code : toujours en minuscule! Mots séparés par des tirets "-" si besoin

Lors de la création d'un IG pour un projet en particulier, il est possible de préfixer l'ensemble des ressources de conformité par le trigramme du projet (ex : "ror-...")


Ces règles ont été définies en s'inspirant de l'IG us-core, exemple du profil Us Core Patient :
* id : us-core-patient
* title : US Core Patient Profile
* name : USCorePatientProfile
* url : http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient


L'id de package ne doit pas avoir de majuscule.


Nom des slices:
- Prendre l'id de l'extension s'il s'agit d'une extension
- Sinon, lower camel case



Documentation :
- https://confluence.hl7.org/pages/viewpage.action?pageId=35718826#GuidetoDesigningResources-NamingRules&Guidelines


# L'URL canonique

L'URL canonique est un outil très puissant dans le standard HL7 FHIR, il permet d'identifier de manière unique:
- chaque implementation guide
- chaque profil

## URL canonique de l'IG

L'URL canonique de l'IG permet d'accéder à sa page web, c'est à dire la spécification narrative et technique (ex : https://www.hl7.org/fhir/us/core).

## L'URL canonique des ressources de conformance

A partir de ce lien, il y a une API Rest FHIR, qui permet d'accéder aux ressources de conformité conformément à la FHIR search (https://www.hl7.org/fhir/search.html). On obtient ainsi les url canoniques de chaque profil (ex : http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).
L'URL canonique des profils est construite au format : [base]/[ResourceType]/[id] pour qu'elle corresponde à une requête FHIR Search

L'outil HL7 IG Publisher, combiné avec sushi, gère automatiquement certaines redirections et génère automatiquement les urls des profils à partir de l'url base indiquée.

Ainsi, l'url canonique d'un profil permet de facilement retrouver la spécification d'où elle est issue de manière très efficace et claire.

Documentation :
- https://confluence.hl7.org/pages/viewpage.action?pageId=35718627#IGPublisherDocumentation-CanonicalURL
- https://confluence.hl7.org/pages/viewpage.action?pageId=81027536#MaintainingaFHIRIGPublication-CanonicalURLs


La gestion des dépendances:
- Il faut toujours utiliser des packages issus du FHIR Package Registry lorsque l'on définit des dépendances. La duplication des fichiers ou la référence par URL est une très mauvaise pratique car on perd tout l'intérêt du versioning