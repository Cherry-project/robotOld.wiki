Ici nous allons voir comment implémenter une [primitive](Les primitives) plus précisément, étape par étape.
N'oubliez pas d’aller voir cette [primitive](https://github.com/Cherry-project/cherry-software/blob/master/src/behavior/showLeft.py) et cette [loopPrimitive](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/runLook.py) qui servent d'exemple de base.

# Création de la classe

Tout d'abord, créez un fichier, pour l'instant dans [ce dossier](https://github.com/Cherry-project/cherry-software/tree/master/src/behavior), en essayant de respecter la même convention d'écriture que les autres nom de fichier.

Ne pas oublier d'importer les primitives de pypot : `import pypot.primitive`

Ensuite, il faut créer la classe en elle même, une dérivée de la classe Primitive (ou LoopPrimitive) :
`class NomDeClasse(pypot.primitive.Primitive):`

# Implémentation des méthodes

Il faut maintenant pouvoir instancier ces classes en ré implémentant au moins les méthodes abstraites en y mettant le code désiré pour faire ce que l'on veux, c'est à dire la méthode *run()* pour les primitives, et la méthode *update()* pour les loopPrimitives.

De même, de nombreuses autres méthodes peuvent être surchargées, allez voir la page wiki des [primitives](Les primitives) ou la [documentation officiel](https://poppy-project.github.io/pypot/pypot.primitive.html) pour plus d'informations sur ces autres méthodes.


# Liaison avec le robot et appel

Une fois la primitive créée, il faut pouvoir la lier au robot afin de pouvoir l'utiliser.

Pour cela, il faut aller dans le fichier [*attach_primitive.py*](https://github.com/Cherry-project/cherry-software/blob/master/src/attach_primitive.py) et insérer les lignes suivantes, conformément aux autres :

`from nomDeFichier import NomDeClasse`
`robot.attach_primitive(NomDeClasse(params), "nom_de_primitive")`

Voilà, la primitive est attachée au robot Cherry lors de son instanciation.

Ensuite, si vous voulez l'utiliser, dans un notebook ou directement en code, il suffit de taper :
`cherry.robot.nom_de_primitive.start()`