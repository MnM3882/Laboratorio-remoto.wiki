Para poder controlar las funciones del experimento, mover detector, seleccionar obstáculo, digitalización de señales, almacenamiento de datos fue necesaria la elaboración de un código que permitiera llevan a cabo todos los procesos. A continuación se muestra el diagrama de flujo del código implementado.

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/Flujograma.png"  alt= "Flujograma" height="800" width = "700"> 

El código es una máquina de estado cuyos estados son:
* ESPERAR
* MEDIR
* ENVIAR
* MOVER_ZAHLROHR
* MOVER_OBSTACULO

Cada milisegundo ocurre una interrupción en la que si se han ejecutado todas las tareas en la máquina de estados entonces se vuelve a empezar el ciclo.

  - _**Estado ESPERAR**_

   Estado al que el microcontrolador llega una vez culminadas las tareas, si se encuentra en este estado y ocurre una interrupción empieza nuevamente el ciclo de trabajo.

  - _**Estado MEDIR**_

   Se almacena en variables lo digitalizado por el ADC de los sensores analógicos y lo leido desde los bits conectados a sensores digitales.

  - _**Estado ENVIAR**_

   Se arma el arreglo de bits que se va a enviar por puerto serial (trama) y efectivamente se envía

  - _**Estado MOVER_ZAHLROHR**_

   Dependiendo de lo que el usuario haya enviado desde la computadora respecto a la posicion a la que desea llevar el detector se le envía a los motores la indicación hasta donde deben moverse. Esta desición se toma con respecto a lectura del sensor de proximidad.

  - _**Estado MOVER_OBSTACULO**_

   Dependiendo de lo que el usuario haya enviado desde la computadora respecto al obstáculo que desea interponer entre el detector y la muestra se le envía al motor designado cuantos pasos debe dar para llegar a la posición deseada.



