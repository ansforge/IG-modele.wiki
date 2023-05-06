[DOCUMENTATION OBSOLETE] La documentation est maintenant au format IG! https://interop.esante.gouv.fr/ig/documentation

Selon la documentation FHIR, un Implementation Guide contient un ensemble cohérent de ressources de conformité pour répondre à une problématique particulière.

Un implementation guide, c'est un ensemble cohérent regroupant une page web et une ressource FHIR. Il contient également de manière systématique un package, versionné, contenant l'ensemble des ressources de conformité.


La meilleure pratique serait de créer un Implementation Guide par projet bien spécifique, cela permet:
- De versionner séparément, on peut ainsi mettre à jour chacune des specs séparément sans avoir à mettre à jour celles qui ne sont pas concernées
- Chacune des specs gère ses dépendances indépendamment des autres (aux ressources du ci-sis, aux profils interopsanté), chacune de ces dépendances peuvent être mises à jour séparément
- Les urls sont claires, on sait directement de quelle spec est issue chaque profil, et on peut directement accéder à l'IG facilement
- Ca permet aux éditeurs de surspécifier pour réutiliser certains profils pour un autre cas d'usage, en héritant de tout ou partie


Documentation : 
- https://www.hl7.org/fhir/implementationguide.html
- https://confluence.hl7.org/display/FHIR/NPM+Package+Specification
