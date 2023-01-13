# Règles de nommage des ressources de conformité

* name : utiliser le format PascalCase sans espace. Ex : FrPatient
* title : similaire au nom, avec espaces. Ex : Fr Patient
* id : utiliser le format kebab-case, ex : fr-patient. Cas particulier des SearchParameter : 
* url : [base]/StructureDefinition/[id] (généré automatiquement par sushi). A noter que le nom de la ressource doit être en upper camel case (même format que le nom des ressources dans FHIR core)
* SearchParameter.code : toujours en minuscule! Mots séparés par des tirets "-" si besoin

Lors de la création d'un IG pour un projet en particulier, il est possible de préfixer l'ensemble des ressources de conformité par le trigramme du projet (ex : "ror-...")


L'id de package ne doit pas avoir de majuscule.


Nom des slices:
- Prendre l'id de l'extension s'il s'agit d'une extension
- Sinon, lower camel case



Documentation :
- https://confluence.hl7.org/pages/viewpage.action?pageId=35718826#GuidetoDesigningResources-NamingRules&Guidelines