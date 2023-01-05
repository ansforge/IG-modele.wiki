FSH nécessite d'avoir des packages avec snapshot et differential. Il est possible de générer les snapshots dans le FHIR CACHE:

- Installer dotnet sdk : https://dotnet.microsoft.com/en-us/download
- Lancer la commande `dotnet tool install --global Firely.Terminal --version 2.5.0-beta-7`


Exemples d'usage : 

- `fhir bake --package hl7.fhir.fr.core`
- `fhir bake --package ans.annuaire.fhir.r4`
- `fhir bake --package ans.cisis.fhir.r4`



Source : https://fshschool.org/docs/sushi/running/#structure-definition-is-missing-snapshot-error
