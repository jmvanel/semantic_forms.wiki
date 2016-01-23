## Introduction
Semantic_forms est une application générique à la fois de navigation du web sémantique et d'annotation,
et un cadriciel (framework) pour construire des applications d'entreprise centrées sur les formulaires (entrée ou lecture seule).
Toutes les données et tous les modèles de données (ontologies) s'appuient sur les recommandations du Web sémantique du W3C:
https://en.wikipedia.org/wiki/Semantic_Web

En ce qui concerne la mise en œuvre, Semantic_forms tire parti de Jena TDB, de Play! Framework, Scala et Banana-RDF.

Semantic_forms est fonctionnel en sortant de la boîte, une fois que vous l'avez construit à partir des sources. Pas besoin d'installer séparément une base de données ou d'autres composants.
Vous pouvez naviguer dans vos données RDF (Turtle, JSON-LD) chargées dans la base locale Jena TDB aussi facilement que dans les profils FOAF sur Internet, ou mélanger les deux.
Semantic_forms ressembleaux pages de DBPedia (par exemple http://dbPedia.org/resource/Cycas), et où l'on peut aussi modifier tous les champs, et charger n'importe quelles données du LOD, y compris des modèles de données et des formulaires.

Le code et la façon de construire à partir de sources sont ici:
https://github.com/jmvanel/semantic_forms/tree/master/scala/forms_play

Un bac à sable est ici:
http://212.47.232.171:9111/

## Naviguer
Coller dans le champ "URI pour afficher" un URI téléchargeable, disons \<U1\>, que ce soit un dbpedia ou profil FOAF, ou une ontologie, affiche les triplets

```turtle
<U1>? P? O.
```
comme application web DBPedia se fait.
Ensuite, vous pouvez naviguer à partir de liens en liens, aussi comme DBPedia.

Essayez de faire glisser et déposer cet URI dans le champ "URI pour afficher":
http://dbpedia.org/resource/Bobby_Bland

Il ya quelques points de départ dans le champ de saisie "URI pour afficher", cliquez sur le triangle sur la droite.

## Chargement de données sémantique
La prochaine chose principale à comprendre pour l'utilisation de l'application est que la navigation et l'affichage d'un URI téléchargeable, charge également dans la base de données Jena TDB. Et puis, données téléchargées est utilisé pour les besoins de toutes les applications: triples affichage, les formulaires, les étiquettes (de rdfs: étiquettes et autres prédicats), recherche, ...
Typiquement, téléchargeable ces URI sont:
- Les profils personnels de profil FOAF
- Entrées de dbpedia.org
- URL d'un conteneur LDP (liée Data Platform)

### Le cache et la base de données RDF

La base de données Jena TDB agit comme un cache pour les données RDF Internet, ce qui signifie:

- Afficher la deuxième fois est beaucoup plus rapide;
- En tenant compte des en-têtes HTTP, les données peuvent être rechargées si la source distante est modifié

L'intérieur de la base de données RDF (SPARQL), les triples téléchargés à partir URI \ <U1 \> sont chargés dans un graphe nommé dont le nom est aussi \ <U1 \>.

Vous pouvez avoir un regard sur les graphes nommés de la page ici dans le sandbox d'outils:
http://212.47.232.171:9111/tools
     
## Édition
### Modification des données existantes
Lors de l'affichage d'un objet URI, cliquez sur le lien à droite après "Propriétés" pour afficher un formulaire de saisie pour cette URI.
Vous pouvez modifier toute triple, créer plusieurs valeurs avec le bouton "+".
Lorsque vous avez terminé l'édition, le bouton Save met à jour la base de données.

### Création d'une nouvelle ressource d'un certain type RDF

Une fois que vous avez téléchargé une ontologie, vous pouvez coller une classe URI dans le champ "créer une instance", et la forme inférée pour la classe sera affiché.
Vous pouvez également sélectionner dans le menu déroulant à proximité de l'une des classes pré-définies (les classes FOAF, etc).
Essayez de regarder pour une classe RDF dans les moteurs de recherche ou LOV Swoogle, et en faisant glisser et déposez le laisser tomber dans le champ "créer une instance"; glisser-déposer pour exemple cette URL pour créer une espèce biologique:
http://dbpedia.org/ontology/Species

REMARQUE: par défaut de nombreuses ontologies utiles sont pré-chargés, comme DBPedia ontologie (voir
[README](https://github.com/jmvanel/semantic_forms/tree/master/scala/forms_play#updading-rdf-content)
 de charger plus). Dans le cas était l'ontologie est pas pré-chargé, vous pouvez le charger comme des données à partir de son URL / URI, comme expliqué ci-dessus dans [Navigation] (# navigation).

(String) champs littérales sont entrés en fonction de leur type de données (chaîne plaine, numéro, date, ...) avec HTML5 champs d'entrée conforme. Le bouton "EDIT" à proximité ouvre une fenêtre pour entrer un texte de plusieurs lignes.

Champs de ressources (liens sémantiques) sont inscrits soit par:
- Coller un URI d'ailleurs,
- Le choix d'une valeur possible URI qui est proposé à proximité du champ, et qui a été déduite de rdfs: range et rdf: triplets de type,
- Entrer dans toute chaîne, qui sera ajouté dans la base de données comme un URI, avec des espaces par des underscores remplacés; rdf: type de cette nouvelle URI est définie selon les ontologies dans la base de données (sur l'enregistrement du formulaire).

Faites attention aux champs marqués d'un "dbpedia achèvement», comme les compétences et les points d'intérêt. Là, on tape quelques lettres, et il est complété par les concepts pertinents de Wikipedia.
ATTENTION: le widget d'achèvement ne fonctionne que sur Firefox, Chrome pas (chrome), ni opéra, ni Android.