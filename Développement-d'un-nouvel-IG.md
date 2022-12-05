# Mise en place du repo GitHub

Prérequis:
* Avoir un [compte GitHub](https://ansforge.github.io/Documentation/pages/docs/github.html)
* L'associer à l'[organisation ANS](https://ansforge.github.io/Documentation/pages/quick-start/biencommencer.html)

Tâche:
* Créer un [nouveau repository](https://github.com/organizations/ansforge/repositories/new) en utilisant le template ansforge/FIG_ans-ig-sample.
* Le nommer FIG_ans-ig-[nom du volet, idéalement le trigramme]
* Le laisser en public

L'IG est créé! Il faut maintenant le personnaliser

# Paramétrage de l'IG

Lors de la création d'un IG, il y a une première phase de paramétrage à effectuer. Il faut remplir:
* Le fichier sushi-config, avec:
   * l'id, qui sera également l'id du package, qui doit s'appeler "ans.fhir.fr.[trigramme]"
   * l'url canonique, dont le format est encore à déterminer
   * le nom, le titre ...
* Rapporter les mêmes modifications dans package-list:
   * package-id, titre, url canonique, introduction descriptive...
* modifier le paramètre ig dans ig.ini pour qu'il soit de la forme fsh-generated/resources/ImplementationGuide-[package-id].json --> Cette étape est nécessaire, sans cela, il y aura des erreurs.


# Convention de nommage des ressources de conformité

* name : utiliser le format upper camel case. Ex : FrPatient
* id : utiliser le format kebab-case, ex : fr-patient
* url : [base]/StructureDefinition/[id] (généré automatiquement par sushi)

Un projet d'uniformisation sera lancé en 2023 avec la transformation de FrCore en IG avec FSH