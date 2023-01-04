# Gestion des alias

Les alias sont des variables permettant de définir un raccourci pour une URL ou un OID. 

Par exemple, on peut ainsi définir l’alias $phdDevice pour représenter l’URL «http://hl7.org/fhir/uv/phd/StructureDefinition/PhdDevice»:
>Alias: $PhdDevice = http://hl7.org/fhir/uv/phd/StructureDefinition/PhdDevice

puis, l’utiliser de la manière suivante au sein d’un profil FSH :

> \* device only Reference($PhdDevice)


Dans les projets ANS, il est recommandé de rassembler tous les alias dans un fichier d’alias unique, appelé « aliases.fsh » et situé dans le répertoire racine afin d’éviter les redondances et de faciliter la gestion de ces informations.

Exemple:
> Alias: $PhdDevice = http://hl7.org/fhir/uv/phd/StructureDefinition/PhdDevice   
> Alias: $UCUM = http://unitsofmeasure.org   
> Alias: $vitalsigns = http://hl7.org/fhir/StructureDefinition/vitalsigns   
> Alias: $FrObservationBp = http://interopsante.org/fhir/StructureDefinition/FrObservationBp  
> Alias: $fr-patient = http://interopsante.org/fhir/StructureDefinition/FrPatient  

