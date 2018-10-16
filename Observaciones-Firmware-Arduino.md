El proceso de migración a Arduino no ha sido completado para la fecha (16/10/2018).

En este apartado se presentan los errores que arroja la implementación del Firmware en Arduino además de sus posibles soluciones, que por motivos de tiempo no pudieron ser probadas.

* El optoacoplador dejó de funcionar, no enciende.

* Se le hicieron modificaciones al [código][código] que lleva a cabo lo que el usuario solicita a través de la [interfaz de usuario][interfaz de usuario] para que fuese compatible con el nuevo código [Lab_remoto.ino][Lab_remoto.ino], sin embargo, no era posible controlar el sistema desde la app de usuario.

* Para poder probar si el arduino ejecutaba las acciones que debía dependiendo de el comando recibido, se envió directamente (por medio de la aplicación RealTerm) los comandos para que moviera la noria o el carro.
 
  * El carro sólo daba un paso al motor y luego no más, pude deberse al sensor dañado puesto que la señal que recibe ahora le indica que está en el extremo del carril y no debe moverse más.

  *   


[código]:(https://github.com/MnM3882/Laboratorio-remoto/blob/master/Firmware/Arduino/demoscope3.py)
[interfaz de usuario]:(https://github.com/MnM3882/Laboratorio-remoto/blob/master/Firmware/Arduino/Lab_remoto.py)
[Lab_remoto.ino]:(https://github.com/MnM3882/Laboratorio-remoto/blob/master/Firmware/Arduino/Lab_remoto.ino)