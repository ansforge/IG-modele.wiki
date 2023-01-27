
Avec genonce:
- java.lang.NullPointerException: Cannot invoke "org.hl7.fhir.r5.model.DataType.isPrimitive()" because "type" is null
L'erreur vient du fait qu'il y a des fichiers qui ne finissent pas par .md ou par .xml dans pagecontent


La gestion des dépendances:
- Il faut toujours utiliser des packages issus du FHIR Package Registry lorsque l'on définit des dépendances. La duplication des fichiers ou la référence par URL est une très mauvaise pratique car on perd tout l'intérêt du versioning