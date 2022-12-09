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


# Editer les pages d'un IG

Une des plus importantes parties de l'IG est la document narrative, celle-ci est écrite en [markdown](https://www.markdownguide.org/basic-syntax).
Ces pages sont à ajouter dans input/pagecontent avec l'extension .md. A noter que ces pages doivent être directement contenues dans le dossier pagecontent et ne peuvent pas avoir d'arborescence de fichiers.

Une fois une page créée et rédigée, pour l'ajouter au menu, il faut éditer le fichier sushi-config.yaml. Celui-ci contient deux parties : 

## La partie pages

La partie pages est optionnelle, mais elle permet de donner un titre aux pages (par défaut, c'est le nom du fichier qui est utilisé). A noter, il faut utiliser l'extension .md ici.

La partie pages est de la forme:

```
pages:
    index.md:
        title: Accueil
    specifications_techniques.md:
        construction_des_flux.md:
        st_ajout.md:
            title: Ajout d'un lot de documents
```

## La partie menu

La partie menu permet de définir le menu de navigation dans le header. A noter, il faut utiliser l'extension .html.


La partie menu est de la forme:

```
menu:
  Accueil: index.html
  Spécifications techniques:
      Construction des flux: construction_des_flux.html
      Flux 01: st_flux1.html
      Flux 02: st_flux2.html
  Spécifications fonctionnelles:
```

Lien vers la documentation officielle : 
https://fshschool.org/docs/sushi/configuration/


Lien vers quelques exemples :
https://github.com/HL7/US-Core/blob/master/sushi-config.yaml
https://github.com/ansforge/FIG_ans-ig-PDSm/blob/main/sushi-config.yaml

Bonnes pratiques:
https://build.fhir.org/ig/FHIR/ig-guidance/best-practice.html

Documentation sur le folder input : 
https://build.fhir.org/ig/FHIR/ig-guidance/using-templates.html#igroot-input