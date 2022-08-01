Cette page a pour but d'expliquer comment valider un profil contre une ressource sur HAPI FHIR.

Pour cela, il y a besoin:
- De la / des StructureDefinition (des profils, des extensions ...) qui indiquent les contraintes
- Une ou plusieurs instances de ces profils à tester


Il y a deux cas d'usages:
- Le / les profils sont définis dans un package (url [...]/package.tgz, ex : https://www.hl7.org/fhir/us/core/package.tgz)
- Le / les profils ne sont pas issus d'un contexte particulier et il y a juste un fichier xml / json à disposition

# Etape 1 : poster les StructureDefinition sur HAPI FHIR

## Cas a : à partir d'un package
Les packages sont très intéressants pour valider les ressources, car ils contiennent l'intégralité des ressources d'un Implementation Guide, et plus particulièrement l'ensemble des StructureDefinition des extensions et des profils.
Le package permet donc de s'assurer que tout ait bien été importé sur HAPI et que toutes les StructureDefinition de conformité soient bien à disposition pour valider les instances.

Pour importer un package issu d'un Implementation Guide, il suffit d'utiliser ce script python:
https://github.com/nmdp-bioinformatics/igloader


## Cas b : à partir d'un json
Au préalable, il nécessite d'avoir la StructureDefinition au format JSON avec le snapshot populé (dans forge, il y a une option persistante permettant de générer en permanence le snapshot).

Attention : Si vous utilisez ce cas b, assurez-vous que l'ensemble des StructureDefinition soient bien fournies, c'est à dire celles des extensions, des datatypes profilés, etc...

Pour exporter une StructureDefinition vers HAPI, il y a deux possibilités:
- via une requête HTTP POST vers ```https://hapi.fhir.org/baseR4/StructureDefinition``` en mettant la StructureDefinition dans le bundle.
- via l'interface graphique de HAPI ```https://hapi.fhir.org/resource?serverId=home_r4&pretty=false&_summary=&resource=StructureDefinition``` > CRUD Operations > Create


# Etape 2 : valider une instance contre un profil

Lorsque l'ensemble des StructureDefinition (snapshot) nécessaires à la validation d'un profil (profils, extensions...) sont importées dans HAPI, il devient possible de valider une instance contre un profil.
Pour cela, il faudra utiliser l'opération [$validate](https://www.hl7.org/fhir/resource-operation-validate.html) définie par la spec FHIR.

Cette opération peut s'utiliser de deux façons:
- Via une requête HTTP POST vers ```https://hapi.fhir.org/baseR4/[ResourceType]/$validate?_format=json&_pretty=true``` en remplaçant ResourceType par le nom de la ressource à tester et en mettant l'instance dans le bundle
- Via l'interface graphique de HAPI ```https://hapi.fhir.org/resource?serverId=home_r4&pretty=false&_summary=&resource=[ResourceType]``` > CRUD Operations > validate
 