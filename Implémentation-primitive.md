Ici nous allons voir comment implémenter une [primitive](Les primitives) plus précisément, étape par étape.
N'oubliez pas d’aller voir sur cette [primitive](https://github.com/Cherry-project/cherry-software/blob/master/src/behavior/showLeft.py) et cette [loopPrimitive](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/runLook.py) comme exemple de base.

# Création de la classe

Tout d'abord, créez un fichier, pour l'instant dans [ce dossier](https://github.com/Cherry-project/cherry-software/tree/master/src/behavior), en essayant de respecter la même convention d'écriture que les autres nom de fichier.

Ensuite, ne pas oublier d'importer les primitives de pypot : `import pypot.primitive`

Après, il faut créer la classe en elle même, dérivant de la classe Primitive (ou LoopPrimitive) :
`class NomDeClasse(pypot.primitive.Primitive):`

# Implémentation des méthodes

Il faut maintenant pouvoir instancier ces classes en ré implémentant au moins les méthodes abstraite en y mettant le code désirée pour faire ce que l'on veux, c'est à dire la méthode *run()* pour les primitives, et la méthode *update()* pour les loopPrimitives.

De même, de nombreuses autre méthode peuvent être surcharger, allez voir la page wiki des [primitives](Les primitives) ou la [documentation officiel](https://poppy-project.github.io/pypot/pypot.primitive.html) pour plus d'informations sur ces autres méthodes.


# Liaison avec le robot et appel

Une fois la primitive créer, il faut ensuite pouvoir la lier au robot afin de pouvoir l'utiliser.

Pour cela, il faut aller dans le fichier [*attach_primitive.py*](https://github.com/Cherry-project/cherry-software/blob/master/src/attach_primitive.py), et d'insérer les lignes, conformément aux autres :

`from nomDeFichier import NomDeClasse`
`robot.attach_primitive(NomDeClasse(params), "nom_de_primitive")`

Voilà, la primitive est attaché au robot Cherry lors de son instanciation.

Ensuite, si vous voulez l'utiliser, dans un notebook ou directement en code, il faut alors taper :
`cherry.robot.nom_de_primitive.start()`