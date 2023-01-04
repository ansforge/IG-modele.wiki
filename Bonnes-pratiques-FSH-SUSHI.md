# Factorisation

Sushi et FSH permettent de factoriser beaucoup d'informations, et de les centraliser afin d'en faciliter l'accès et la gestion.
Il est recommandé de faire bénéficier au maximum les projets de cette possibilité de centraliser les informations redondantes.

# Statut et version des profils

Dans le cas où les structures-definitions d'un projet sont au même niveau de statut ( Active, draft etc...) , il est recommandé de configurer le statut dans le fichier sushi-config.yaml et de supprimer le paramètre "status" renseigné dans les profils.  
Idem pour la version du profil.  
Le statut et la version des l'ensemble des profils seront renseignées exclusivement dans sushi-config.yaml:

> status: active  
> version: 1.3 

# Extensions et valueSets

Il est recommandé de classer les extensions et les valueSets source (FSH) dans des sous-répertoires spécifiques, input\fsh\Extensions et input\fsh\ValueSets.
Les structure-definitions des profils seront placés dans input\fsh.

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

