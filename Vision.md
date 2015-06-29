La vision est un élément très important de l'interaction

# Buts

Ici, le but est de pouvoir detecter les visages, les suivre pour ensuite les identifier pour savoir à qui Cherry parle.

# Détection

Pour la détection du visage, nous utilisont la méthode de [Viola and Jones](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_Viola_et_Jones), une méthode découverte en 2001, et très largement utilisé pour la détection d'objet.

Elle utilise des classifieurs entrainés, qui sont directement présent dans OpenCV.
Nous utilisont pour l'instant "**Mettre le nom**", mais peux être changé dans le fichier cherry.py, ligne **Mettre**.

La detection de visage ne pose pas de problème et est assez robuste aux changements de luminosité.

Nous la lançons grâce à la primitive _run\_look_

# Tracking

Ici, il faut s'assurer que le visage détecté est au centre de la caméra