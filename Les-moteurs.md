Les moteurs du robot sont actuellement des [dynamixels](http://www.robotis.com/xe/dynamixel_en). En plus d'être précis et puissant, ils présentent l'avantage d'avoir deux modes de fonctionnement : un mode normal pour contrôler les moteurs logiciellement, et un mode compliant dans lequel les moteurs sont souples et non résistants, ce qui permet de pouvoir les positionner à la main.

# Les moteurs dans Poppy
Les moteurs de poppy ont tous un nom et un id.


Voici Poppy-humanoïde avec tout ses moteurs.
![Moteurs de Poppy](http://image.noelshack.com/fichiers/2015/28/1436345522-moteurs.png)

Cependant, nous avons un Poppy-Torso, ce qui implique que nous n'avons pas tout les moteurs. (il nous manquent ceux des jambes, et les deux du bas du torse, abs_x et abs_y)

Vous pouvez avoir accès à la liste des moteurs du robot en tapant par exemple :

`{(m.name, m.id) for m in cherry.robot.motors}`

Ainsi, nous pouvons y avoir accès et les contrôler :

dans la suite, `m` désignera `cherry.robot.motor_name`

* Changer le mode de compliance : `m.compliant = True`
* Le controler en position : `m.goal_position = 40`
* Le controler en vitesse : `m.goal_speed = -20`
* Récupérer la position : `m.present_position`
* Fixer une vitesse limite : `m.moving_speed = 70` (0 pour enlever la limite de vitesse)

Ceci est une liste non exhaustive, pour plus d'informations allez voir [la documentation pypot](https://poppy-project.github.io/pypot/pypot.dynamixel.html#module-pypot.dynamixel.motor) sur ces moteurs.