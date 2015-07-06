Les moteurs du robot sont actuellement des [dynamixels](http://www.robotis.com/xe/dynamixel_en), et ont pour avantage, en plus d'être précis et puissant, d'avoir deux modes de fonctionnement, un mode normal pour contrôler les moteurs logiciellement, et un mode compliant où les moteurs sont souples et non résistant, ce qui permet de pouvoir leurs donner l'angle voulu à la main.

# Les moteurs dans Poppy

(Mettre une photo de poppy avec ses moteurs, leurs nom et leurs id ?)

Les moteurs de poppy ont tous un nom et un id.
Vous pouvez avoir accès à la liste des moteurs du robot en tapant par exemple :

`{(m.name, m.id) for m in cherry.robot.motors}`

Ainsi, nous pouvons y avoir accès et les contrôler :

dans la suite, `m` désignera `cherry.robot.motor_name`

* Changer le mode de compliance : `m.compliant = True`
* Le controler en position : `m.goal_position = 40`
* Le controler en vitesse : `m.goal_speed = -20`
* Récupérer la position : `m.present_position`
* Fixer une vitesse limite : `m.moving_speed = 70` (0 pour enlever la limite de vitesse)

Et d'autres choses, pour plus d'information, allez voir [la documentation pypot](https://poppy-project.github.io/pypot/pypot.dynamixel.html#module-pypot.dynamixel.motor) sur ces moteurs