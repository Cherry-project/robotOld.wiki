Afin de pouvoir lier tous ces modules en même temps, une architecture simple à été mis en place.

Une classe Cherry est créée et a pour agrégats :
* Robot, une classe de pypot.robot permettant d’avoir accès aux moteurs et aux primitives
* Camera, une classe permettant de gérer la caméra

Grâce à cette architecture, il est alors simple de pouvoir ajouter d’autres modules, comme par exemple l’écran, le micro ou les hauts parleurs par la suite, en fessant d’autre agrégat sur la classe Cherry.

Ensuite nous développons nos comportements en utilisant les classes abstraites [primitive et primitiveLoop](Les primitives), en créant des classes qui seront ensuite utilisé par le robot, il y a donc une relation de dépendance. 
Ceci est résumé sur le diagramme de classe suivant :


![architecture](http://image.noelshack.com/fichiers/2015/28/1436344901-class-diagram.png)