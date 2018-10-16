El proceso de migración a Arduino no ha sido completado para la fecha (16/10/2018).

En este apartado se presentan los errores que arroja la implementación del Firmware en Arduino además de sus posibles soluciones, que por motivos de tiempo no pudieron ser probadas.

* El optoacoplador dejó de funcionar, no enciende.

* Se le hicieron modificaciones al [código][código] que lleva a cabo lo que el usuario solicita a través de la [interfaz de usuario][interfaz de usuario] para que fuese compatible con el nuevo código [Lab_remoto.ino][Lab_remoto.ino], sin embargo, no es posible controlar el sistema desde la app de usuario.

* Para poder probar si el arduino ejecuta las acciones que debe, dependiendo del comando recibido, se envió directamente (por medio de la aplicación RealTerm) los comandos para que moviera la noria o el carro.
  
  * El sistema no responde cuando se le envian comandos desde el monitor de IDE Arduino, por eso se utilizó RealTerm.
 
  * El carro sólo da un paso y luego no más, pude deberse al sensor dañado puesto que la señal que recibe ahora le indica que el carro está un el extremo del carril y no debe moverse más.

  * La noria gira cuando se le indica, sin embargo, no se detiene aún cuando en el comando enviado se le especifica que debe detenerse en un obstáculo determinado. 

  El fototransistor se debe conectar en dos puestos del Arduino, uno para producir interrupciones externas cada vez que se detecte un cambio de nivel (H ó L) y otro para llevar la cuenta de cuantos pasos ha dado el motor con el fototransistor iluminado. Para el momento en que se probó el código solo se había conectado el sensor al puerto de interrupciones, no obstante, se le hicieron modificaciones al código para habilitar el 2do puerto, aunque no fue probado ya existe la modificación en la versión actual del código.


* Cuando se tiene Realterm abierto, sin haberle indicado nada al Arduino y a 115200 Baut rate, la tarjeta envía "?" continuamente.  

* Se le puede enviar al Arduino instrucciones una sola vez, de querer enviar otra se debe reiniciar el sistema.


[código]:https://github.com/MnM3882/Laboratorio-remoto/blob/master/Firmware/Arduino/demoscope3.py
[interfaz de usuario]:https://github.com/MnM3882/Laboratorio-remoto/blob/master/Firmware/Arduino/Lab_remoto.py
[Lab_remoto.ino]:https://github.com/MnM3882/Laboratorio-remoto/blob/master/Firmware/Arduino/Lab_remoto.ino