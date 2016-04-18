Voilà un rapide tutorial de ce qu'il faut installer pour faire fonctionner Cherry sur windows.

D'abord vous pouvez trouver tout ce qu'il faut pour faire fonctionner Poppy sur cette [page](https://forum.poppy-project.org/t/poppy-on-windows-all-you-need-to-do/392/) du forum du Poppy Project.

Attention à bien installer la version 2.7 32 bits de Python


### Installation de Cherry

Télécharger le projet en ZIP via la page d'accueil sur github (https://github.com/Cherry-project/primitiveWS).

Ouvrir ensuite une console dans le projet Dézippé, pour taper la commande `python setup.py install`

Votre robot peux maintenant fonctionner grâce à 
`from cherry import Cherry`
`robot = Cherry()`

### Modules propres à Cherry

[Pygame](http://www.pygame.org/download.shtml)

Pour la parole.

[gTTS](https://pypi.python.org/pypi/gTTS/1.0.2)

Le module de Text-to-speech de google.

[Speech-recognition](https://github.com/Uberi/speech_recognition)

Une bibliothèque pour le Speech-to-text et l'enregistrement vocal.

