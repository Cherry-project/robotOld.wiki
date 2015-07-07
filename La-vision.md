La vision est un élément très important de l'interaction

# Objectifs

Ici, le but est de pouvoir detecter les visages, les suivre pour ensuite les identifier pour savoir à qui Cherry parle.

# Détection

Pour la détection du visage, nous utilisont la méthode de [Viola and Jones](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_Viola_et_Jones), une méthode découverte en 2001, et très largement utilisé pour la détection d'objet.

Elle utilise des classifieurs entrainés, qui sont directement présent dans OpenCV.
Nous utilisont pour l'instant un classifieur de haart, mais peux être changé dans le fichier [cherry.py](https://github.com/Cherry-project/cherry-software/blob/master/src/cherry.py), en changeant le _cascadePath_ dans la méthode *\_\_init\_\_()* de la classe Cherry.

La detection de visage ne pose pas de problème et est assez robuste aux changements de luminosité.

Nous la lançons grâce à la [[LoopPrimitive|Les Primitives]] _run\_look_, qui lance à une fréquence de 50Hz des fonctions présentes dans _camera.py_

# Tracking

Ici, il faut s'assurer que le visage détecté est au centre de la caméra. Pour l'instant c'est une [[LoopPrimitive|Les Primitives]] qui corrige le placement en récupérant les attributs de la classe caméra, eux même mis à jour par les fonctions de détection (présente dans [_camera.py_](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/camera.py)).

A l'avenir, la mise en place d'un vrai [PID](https://fr.wikipedia.org/wiki/R%C3%A9gulateur_PID) est à envisager pour plus de fluidité

# Identification

