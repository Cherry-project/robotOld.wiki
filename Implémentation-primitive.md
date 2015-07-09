Ici nous allons voir comment implémenter une [primitive](Les primitives) plus précisément, étape par étape.
N'oubliez pas d’aller voir sur cette [primitive](https://github.com/Cherry-project/cherry-software/blob/master/src/behavior/showLeft.py) et cette [loopPrimitive](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/runLook.py) comme exemple de base.

# Création de la classe

Tout d'abord, créez un fichier, pour l'instant dans [ce dossier](https://github.com/Cherry-project/cherry-software/tree/master/src/behavior), en essayant de respecter la même convention d'écriture que les autres nom de fichier.

Ensuite, ne pas oublier d'importer les primitives de pypot : `import pypot.primitive`

Après, il faut créer la classe en elle même, dérivant de la classe Primitive (ou LoopPrimitive) :
`class NomDeClasse(pypot.primitive.Primitive):`

# Implémentation des méthodes

# Liaison avec le robot

# Appel
