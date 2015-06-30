Les primitives sont la bases de tout comportement du robot.

Une primitive est une classe abstraite de la bibliothèque pypot.
Elles implémentent des threads, ce qui permet d'en lancer plusieurs en parralèle sur le robot, tout en gardant la main.
Pypot dispose d'un _Primitive Manager_, qui se charge de cette exécution parallèle.

# Fonctionnement

## Fonctionnement général

Les primitives sont des classes abstraites comportant plusieurs méthodes :
* *\_\_init\_\_()*, permettant d’initialiser cette classe avec différents paramètres
* _start()_, qui lance cette primitive en appelant la méthode run()
* _stop()_, qui arrête cette primitive
* _setup()_, qui est toujours lancée lors de l’appel de la méthode start(), afin de fixer différents paramètres.
* _teardown()_, qui est appelée lors de la fin de la primitive, soit si stop() est appelée, soit lorsque la primitive est finie.
* _run()_, méthode abstraite, comportant le corps et les actions de la primitive à exécuter.

Ainsi, pour créer notre propre primitive, il faut dériver cette classe, et au moins réimlémenter la méthode _run()_ où l'on met le code à exécuter.

## Exemple

[Ici](https://github.com/tlelepvriercussol/cherry-project/blob/master/src/behavior/showLeft.py) un exemple d'une primitive qui lance un mouvement sur les bras du robot

## Pour allez plus loin

[Voici la documentation des primitives](https://poppy-project.github.io/pypot/pypot.primitive.html) dans pypot pour des utilisations plus poussés

# Utilisation

## Attachement au robot
Pour pouvoir l'utiliser par la suite, il faut alors instancier cette classe pour ensuite la passer en paramêtre à la méthode _attach\_primitive()_ du robot, en lui mettant un nom pour l'utiliser par la suite :
`robot.attach_primitive(NomClasse(), nom)`

## Lancement de la primitive
l'attachement au robot grâce à la méthode précédente crée un agrégat à la classe _robot_. Il faut alors lancer la méthode _start()_ de cet agrégat :
`robot.nom.start()`

# LoopPrimitive

Des dérivés des primitives peuvent être faite. En effet, il existe aussi des _LoopPrimitive_, qui permettent d'avoir une primitive qui tourne en boucle, et non pas qui a une seule utilisation 