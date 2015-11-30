# Cosas que hay que hacer/mirar:

* Reincorporar antialiasing
* Rayo refractado (averiguar índice de refracción de salida)
* Saber cuándo estamos dentro de un objeto para lanzar el refractado solo (si es transparente)
* La cámara funciona mágicamente, pero no con las fórmulas del profesor

# Cosas hechas: solución

* La iluminacion difusa en las esferas muestra puntos negros rarísimos: un epsilon muy pequeño para el rayo sombra. Hace que tome la intersección con el propio punto de intersección. Un epsilon de 1e-6 soluciona este problema (probados 1e-12, 1e-6, 1e-3, 1)
* Las bounding boxes: Se han introducido métodos en cada uno de los de los objetos para que devuelvan sus esquinas inferior y superior de tal forma que cada objeto primitivo (esfera, plano y triángulo) esté correctamente delimitado por una "caja" individual (imaginaria). Una forma compleja de tipo Figura, tendrá sus esquinas inferior y superior delimitadas por la mínima y la máxima de los objetos primitivos que contiene. Como una caja tiene como atributo privado una Figura, únicamente llamará a los métodos asociados a esta para obtener sus esquinas.
De esta forma la caja tiene sus esquinas con las que comprobar si intersecta con un rayo dado. Si un rayo está dentro de las esquinas directamente se considera que intersecta con la caja. Se ha creado la clase adicional TrazadorCaja, en caso de que Trazador funcione y TrazadorCaja no, se puede distinguir si es problema de las cajas o del trazador normal.
* Para mejorar la efectividad de las cajas (y del sistema en general) se ha hecho que el método interseccion e interseccionSombra devuelvan un nuevo tipo de objeto: Par. Este nuevo objeto contiene dos objetos dentro de él: una landa (Double) y un objeto con el que intersecciona (Objeto). Tal y como está programado, el Objeto de un Par solo puede ser un Triangulo, un Plano o una Esfera, ya que las Figuras y las Cajas llaman a cada uno de los objetos que contienen, nunca se devuelven a sí mismas (a diferencia de los objetos primitivos).
* Se ha introducido un cronómetro para que cronometre la ejecución de el trazador en su totalidad. El método main ha sido renombrado a mainWork y el main se encarga de cronometrar a mainWork.
* Se ha arreglado la chapuza de programación hecha para activar los flags de la clase Trazador desde una clase ajena asignando los valores a las variables públicas de la clase Trazador, así como usar el Epsilon de una clase ajena, de la siguiente forma: 1) El método rayoReflejado ahora recibe el épsilon como parámetro. 2) El método setFlags de la clase XMLFormatter ahora devuelve un array de booleanos con los flags, que se activarán en el Trazador o en el TrazadorCaja.
* Se ha agregado al material un nuevo atributo para indicar el indice de refraccion. Hay que usarlo en Rayo Refractado.
* Rayo refractado no funcionaba, los objetos transparentes se veían opacos. Esto era debido a que el rayo transimitido lanzado desde el segundo punto de intersección de una esfera (la salida) se obtenía con la normal utilizada en la entrada, así el rayo obtenido volvía al punto del que vino y devolvía el color del propio objeto. La solución ha sido utilizar la normal negada.
* Se veía una sombra a través de los objetos transparentes. La solución es ignorar las intersecciones con objetos transparentes en el momento de lanzar el rayo sombra hacia las fuentes de luz.

# El trazador estará listo cuando:

* Haya bounding boxes
* No haya ningún número en el código (todo en ficheros aparte)
* Haya 2-3 esferas
* Haya 2-3 triángulos
* Haya 2-3 planos
* Haya una figura medianamente sencilla (se engloba dentro de los triángulos)
* A todos los objetos de la escena se le apliquen matrices de transformación afines
* Funcione la luz ambiente
* Funcione la componente difusa
* Funcione la componente especular
* Funcione la componente reflejada
* Funcione la componente refractada/transmitida
* Puedan ponerse varias luces (no tiene porqué haber varias, tan solo que esté el bucle de recorrer las luces)
* Haya antialiasing (funcionando)