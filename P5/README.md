# Práctica 6 - Montecarlo Laser Loc (AMCL)

Esta práctica consiste en programar un robot aspirador para que sepa dónde está dentro de una casa usando el mapa, su sensor láser y la odometría (que tiene ruido). Para conseguirlo hemos implementado un filtro de partículas adaptativo (AMCL) junto con un movimiento sencillo para que el robot vaya explorando las habitaciones sin chocarse.

---

## Funcionamiento General

### Mapa y puntos libres

Cargamos la imagen de la casa, la pasamos a escala de grises y nos quedamos con los píxeles claros (por encima de 230) para saber por dónde puede pasar el robot y dónde hay paredes.

Como el filtro trabaja en metros y el mapa en píxeles, usamos la conversión del simulador para pasar de coordenadas $(x, y)$ a fila y columna. Antes de empezar el bucle, recorremos el mapa cada 25 cm y guardamos los puntos que caen en zona libre, asegurándonos de que no nazcan partículas dentro de las paredes ni fuera de la casa.

### Movimiento y actualización de partículas

Al principio el robot no sabe dónde está, así que repartimos 800 partículas por los puntos libres con orientaciones aleatorias.

En cada vuelta miramos cuánto ha avanzado y girado el robot según la odometría y aplicamos ese mismo movimiento a todas las partículas. Como la odometría no es exacta, les sumamos un pequeño ruido proporcional al movimiento, comprobando siempre que no se metan dentro de un muro.

### Sensor láser y pesos

Para saber qué partículas están bien situadas, cogemos 13 rayos repartidos de los 180 que da el láser. Para cada partícula trazamos esos rayos sobre el mapa en pasos de 12 cm hasta chocar con una pared o llegar al máximo de 10 metros.

Después comparamos las distancias simuladas con las que mide el robot de verdad usando el error cuadrático medio y calculamos el peso de cada partícula con una campana de Gauss:

<img width="349" height="107" alt="image" src="https://github.com/user-attachments/assets/7774e7f4-08a2-453f-8e46-8e06b58025c1" />



Así, las partículas cuya vista coincide con la del robot reciben pesos altos y las demás van perdiendo peso.

### Ruleta adaptativa

Normalizamos los pesos y, cuando el robot se ha movido o girado algo, aplicamos el algoritmo de la ruleta para duplicar las partículas con más peso y eliminar las peores, añadiéndoles una pequeña variación alrededor:

* **Si está perdido o muy disperso:** Mantenemos 800 partículas y metemos un 25 % de partículas nuevas al azar por toda la casa para que pueda recuperarse si se ha ido a una habitación equivocada.
* **Si ya está localizado:** Bajamos a 200 partículas para que vaya más fluido y metemos solo un 2 % de partículas aleatorias por seguridad.

### Posición estimada y visualización

Como en la casa hay zonas parecidas, las partículas pueden juntarse en dos sitios a la vez. Para evitar que la media caiga en medio de una pared, buscamos la partícula con más peso y calculamos la posición estimada (la flecha verde) haciendo la media solo con las partículas que estén a menos de 1,2 metros de ella.

Además, pintamos cada partícula en el mapa con una opacidad proporcional a su peso (entre 0,25 y 1) para que las más probables se vean más oscuras y las de peso cero desaparezcan.

### Movimiento para explorar

Para que el robot recorra la casa, miramos los rayos del láser a izquierda y derecha del frente en un ángulo de $30^\circ$. Si detecta una pared a menos de 0,8 metros a la izquierda, gira a la derecha; si la tiene a la derecha, gira a la izquierda; y si tiene el camino libre, avanza recto.

---

## Problemas encontrados

* **Partículas dentro de los muros y error en la pose estimada:** Al principio, al pasar de metros a píxeles, teníamos invertidos los índices de fila y columna de la imagen. Eso hacía que se generaran partículas en las zonas negras fuera del plano y que la pose estimada (la flecha verde) apareciera siempre muy lejos de la posición real del robot (la flecha roja). Lo arreglamos corrigiendo el orden de fila y columna y guardando una lista previa de puntos libres comprobados.



---

## Conclusión

Con este filtro de partículas el robot consigue ubicarse en la casa usando solo el mapa y el láser, ajustando el número de partículas según si está perdido o ya localizado para que la pose estimada acabe clavándose sobre la posición real.

---

## Vídeo de la solución

[Video del funcionamiento](https://youtu.be/V1bwxU9dBeI)
