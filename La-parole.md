Nous voulons que Cherry soit un véritable outil de communication pour tous ses utilisateurs. Qu’il puisse s’adapter au besoin de chacun, qu’ils soient des professionnels de la santé, des enseignants ou même les proches de l’enfant. Il est important qu’ils puissent choisir le discours du robot.

Une base de phrases préenregistrées, aussi large soit elle, est bien trop limitante dans ce contexte. Nous avons préféré nous tourner vers une solution de text-to-speech : le robot vocalise un texte qui lui est fourni. De la sorte, tout utilisateur est libre de générer ses propres discours. Cherry peut alors parfaitement s’intégrer à la situation. Il peut délivrer des informations relatives à la pathologie particulière de son petit compagnon, lui raconter son histoire préférée, adapter son vocabulaire à son niveau de langage…

La création d’un module de text-to-speech constitue un projet d’envergure à elle toute seule et ce n’est pas l’objectif de Cherry. Nous avons choisi d’utiliser un module préexistant gratuit : gTTS (Google Text to Speech). Il est disponible en français et compatible avec le langage Python.

# Fonctionnement gTTS
On fournit un texte à gTTS. Celui-ci l’envoie via internet au module Google dédié qui retourne un fichier audio en format “*.mp3”.
A partir de là, on fait appel à une autre bibliothèque, “mp3player”, qui gère les fichiers “*.mp3” en Python. Il ne reste qu’à lire le fichier audio avec cette bibliothèque.

Cependant, de longs textes posaient deux problèmes : tout d'abord, l'API Google étant limité à 100 caractères, ces longs textes ne passaient pas. De plus, en chargeant tout d'un coup, cela faisait parfois de trop gros temps de chargement pour de longue phrases. Ainsi nous avons découpé ces textes phrase par phrase. On obtient alors une expression régulière et on évite la surcharge de gTTS en les passant une par une.

Le code est dans [speak.py](https://github.com/Cherry-project/cherry-software/blob/master/src/textToSpeech/speak.py), et le découpage est dans [say_text.py](https://github.com/Cherry-project/cherry-software/blob/master/src/textToSpeech/say_text.py)

# Utilisation

Pour que n'importe qui puisse entrer ses textes facilement, nous avons une [primitive](Les primitives) récupérant un fichier texte pour le lire comme indiqué précédemment : [say_text.py](https://github.com/Cherry-project/cherry-software/blob/master/src/textToSpeech/say_text.py). Ce fichier se passe en argument de la méthode _start()_ de cette fonction.

# Voxygen

Le problème avec la voix de Google, c'est que nous n'avons pas vraiment de choix sur la voix choisie, ni le contrôle sur ses intonations. C'est pourquoi nous allons peut-être passer par Voxygen, mais cela est encore en étude. Tout le code de Voxygen se trouve [ici](https://github.com/Cherry-project/cherry-software/tree/master/src/textToSpeech/Poppyvoxygen).