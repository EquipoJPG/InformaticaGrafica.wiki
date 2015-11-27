# Cosas que hay que hacer/mirar:

* Reincorporar antialiasing
* Incorporar las bounding boxes de Jaime
* Rayo refractado
* Saber cuándo estamos dentro de un objeto para lanzar el refractado solo (si es transparente)
* La cámara funciona mágicamente, pero no con las fórmulas del profesor

# Cosas hechas: solución

* La iluminacion difusa en las esferas muestra puntos negros rarísimos: un epsilon muy pequeño para el rayo sombra. Hace que tome la intersección con el propio punto de intersección. Un epsilon de 1e-6 soluciona este problema (probados 1e-12, 1e-6, 1e-3, 1)

# El trazador estará listo cuando:

* Haya bounding boxes
* No haya ningún número en el código (todo en ficheros aparte)
* Haya 2-3 esferas
* Haya 2-3 triángulos
* Haya 2-3 planos
* Haya una figura medianamente sencilla (se engloba dentro de los triángulos)
* A todos los objetos de la escena se le apliquen matrices de transformación
* Funcione la luz ambiente
* Funcione la componente difusa
* Funcione la componente especular
* Funcione la componente reflejada
* Funcione la componente refractada/transmitida
* Puedan ponerse varias luces (no tiene porqué haber varias, tan solo que esté el bucle de recorrer las luces)
* Haya antialiasing (funcionando)