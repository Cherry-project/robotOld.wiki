La vision est un élément très important de l'interaction de Cherry avec son environnement.

# Objectif

Ici, le but est de pouvoir detecter les visages et de les suivre pour ensuite les identifier pour savoir à qui Cherry parle.

# Détection

Pour la détection du visage, nous utilisont la méthode de [Viola and Jones](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_Viola_et_Jones).Découverte en 2001, c'est une méthode très largement utilisée pour la détection d'objet.

Elle utilise des classifieurs entrainés, qui sont directement présent dans OpenCV.
Nous utilisont pour l'instant un classifieur de Haart, mais peux être changé dans le fichier [cherry.py](https://github.com/Cherry-project/cherry-software/blob/master/src/cherry.py), en changeant le _cascadePath_ dans la méthode *\_\_init\_\_()* de la classe Cherry.

La detection de visage ne pose pas de problème et est assez robuste aux changements de luminosité.

Nous la lançons grâce à la [[LoopPrimitive|Les Primitives]] _run\_look_, qui lance à une fréquence de 50Hz des fonctions présentes dans [_camera.py_](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/camera.py), principalement la méthode _runCaptureLoop2_.

# Tracking

Ici, il faut s'assurer que le visage détecté est au centre de la caméra. Pour l'instant c'est une [[LoopPrimitive|Les Primitives]] qui corrige le placement en récupérant les attributs de la classe caméra, eux-même mis à jour par les fonctions de détection (présente dans [_camera.py_](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/camera.py)).

A l'avenir, la mise en place d'un vrai [PID](https://fr.wikipedia.org/wiki/R%C3%A9gulateur_PID) est à envisager pour plus de fluidité.

# Identification

Pour l'identification, nous utilisons un modèle de reconnaissance de face, implémenté dans OpenCV, qui marche en prenant et en stockant plusieurs photos, pour ensuite faire des comparaisons. Ces comparaisons se font aussi dans le fichier [_camera.py_](https://github.com/Cherry-project/cherry-software/blob/master/src/vision/camera.py), (aussi dans la méthode _runCaptureLoop2_).

Pour l'instant, nous stockons nos photos en local, dans le dossier [img](https://github.com/Cherry-project/cherry-software/tree/master/utils/img). Ce système devra surement être changé par la suite, afin d'éviter le surchargement de la carte odroid, qui est déjà limité en place.
De plus, une séparation plus claire du code entre la détection et la reconnaissance du visage est peut-être aussi envisageable pour plus de lisibilité du code.

## Apprentissage
Ainsi, afin qu'il puisse reconnaitre la personne, il faut qu'il y ai une phase d'apprentissage avant.

Pour cela, il faut aller dans le dossier [vision](https://github.com/Cherry-project/cherry-software/tree/da8c1d1cda27e010079dd3795a91aeb97ab314d9/src/vision), pour y lancer le main, en lançant en console `python main.py`.
Il y a alors une interface en console pour enregistrer des photos.