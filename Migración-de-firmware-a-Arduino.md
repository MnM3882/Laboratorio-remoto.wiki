El microcontrolador utilizado hasta ahora había sido el Demo EQ de freescale. Sin embargo, fue necesario el cambio del mismo por ser propiedad de otro departamento de la universidad que también lo necesitaba.

El microcontrolador que se decidió utilizar fue un [Arduino Genuino UNO](https://www.arduino.cc/en/Guide/BoardAnatomy).

El sistema funciona como una máquina de estados cuyo proceso se interrumpe de acuerdo a interrupciones temporales (cada 1ms) y por aquellas producidas por eventos externos, para verificar el estado actual de la máquina de estados, ademas de leer, almacenar y enviar la información registrada por los sensores según sea el caso.

# Descripción de estados
  ## **ESPERAR**
  Es el estado base de la máquina. Luego de completada cualquier función, la máquina de estados llega a ESPERAR para que en la siguiente interrupción temporal (cada 1ms) se vuelva a empezar el proceso.

```c
void Timer_int(void)
{
  if (estado==ESPERAR){
      estado=MEDIR;
    }
}
.
.
.

case ESPERAR:      
      break;
```

## MEDIR
 En este estado de realiza la lectura del ADC, a este puerto solo está conectado el galvanómetro del Geiger-Müller (GM). Además se realiza la lectura de lo enviado desde la computadora, la variable "modo", en los últimos tre bits de esta variable se almacena el estado que sigue a continuación en la máquina de estados (cambiar de obstáculo, cambiar distancia GM- muestra o enviar a la computadora la cantidad de pulsos registrados hasta el momento)

 Lo leído del ADC se guarda en una variable de tipo UNION, esta variable puede ser tratada de dos formas:

  - Como un entero (2 Bytes)

  - Como un arreglo de dimensión dos (2 Bytes)

```c
typedef union{
unsigned char u8[2];  // char 1 Byte
unsigned int u16;     // int 2 Bytes
}AMPLITUD;
.
.
.
volatile AMPLITUD iADC1;
```
   iADC.u8[1] almacena el byte mas significativo de la lectura del ADC y iADC.u8[2] el menos significativo

```c
case MEDIR:
      iADC1.u16 = analogRead(ADC1);               // Lectura de ADC
      if (Serial.available() > 0)   // Si hay datos en el buffer
      {
        //modo = Serial.read();
	      Serial.readBytes(&modo, 1);
        Serial.write(modo);         
      }
      estado = modo & 0x07;   //0x07=0000 0111
      break;
```
El puerto analógico utilizado es el puerto 1, aunque es indiferente su elección.

## ENVIAR
 En este estado de arma la trama de datos que se va a enviar a la computadora y se apagan los motores.

 La lectura del ADC ocupa 10 bits (de 0 a 1023), es decir, dos bytes bastan para enviar la información completa y quedan 6 bits para agregar la lectura de los sensores digitales y un par de bits de control y revisión de errores.

 La trama de organiza de la siguiente forma:

 - En el primer elemento del arreglo dTrama ( dTrama[0], 1 Byte) inicia con el bit más significativo HIGH, seguido de dos bits LOW, los siguientes dos bit están destinados para lectura de los sensores digitales de final de carrera (d2 optoacoplador y d3 switch) y los últimos 3 bits corresponden a los 3 bits más significativos de la lectura del ADC (iADC.u8[1]).

 - En dTrama[1] se almacenan los 7 bits restantes de la lectura del ADC (iADC.u8[0]), el primer bit de este byte inicia en HIGH. 

```C
case ENVIAR:
    //Trama 1_0_d1_d2_d3_x_x_x   0_x_x_x_x_x_x_x
    //x son bits de lectura ADC
    //di son bits destinados a los sensores digitales

      digitalWrite(M2_VB, LOW);
      digitalWrite(M2_R, LOW);
      digitalWrite(M2_V, LOW);
      digitalWrite(M2_RB, LOW);

      digitalWrite(M1_VB, LOW);
      digitalWrite(M1_R, LOW);
      digitalWrite(M1_V, LOW);
      digitalWrite(M1_RB, LOW);
    
      if((modo >> 4) == 0)
      {
        iADC1.u16 = npulsos;      
      }

      npulsos = 0;
    //Se ensambla la trama que se enviara por serial
    //iADC.u8[1] almacena el byte mas significativo de la lectura del ADC
      dTrama[0] = (iADC1.u8[1] & 0x03) << 1;      //  0x03=0000 0011
      dTrama[0] += ((iADC1.u8[0] & 0x80) >> 7);   //  0x80=1000 0000
      dTrama[0] += 0x80; //0x80=1000 0000
    //iADC.u8[0] almacena el byte menos significativo de la lectura del ADC
      dTrama[1] = (iADC1.u8[0] & 0x7F);           //  0x7F=0111 1111
    //Lectura de los sensores digitales
      if(!digitalRead(eOptico))
      {
        dTrama[0]+=0x20;                            //0x20=0010 0000                            
      }
      if(!digitalRead(eMecanico))
      {
        dTrama[0]+=0x10;                            //0x20=0001 0000                            
      }
      for (int i = 0; i < 2; i++)
      {
        Serial.write(dTrama,2);
      }
      estado=ESPERAR;
    break;
```

## MOVER_ZAHLROHR_POR_PASOS

 En este estado se mueve el detector GM hacia adelante o hacia atrás dependiendo de la distancia estipulada por el usuario. El usuario tiene una lista determinada de posibles distancias, cada una de ellas corresponde a una serie de pasos que debe girar el motor hasta alcanzarla. Es por esto que se tiene un arreglo con la cantidad de pasos a dar antes de lograr la distancia deseada y un contador de los pasos que ha dado el motor.

```c
unsigned int distpasos[17] = {0, 39, 78, 117, 156, 195, 234, 273, 312, 351, 390, 429, 468, 507, 546, 585, 624};
```
 Entonces, si el motor avanza hacia atrás se pregunta si ya se han dado los pasos necesarios y si aun no se ha llegado al final del carril, esto de hace como medida de seguridad para que el motor no siga girando si ha llegado al borde:

```c
if( (pasos) < distpasos[modo >> 4] && digitalRead(eMecanico))
```
 Si el motor gira hacia adelante se procede de la misma forma:
```c
else if( (pasos) > distpasos[modo >> 4] && digitalRead(eOptico))
```
La variable **_modo_** almacena en sus 4 primeros bits la posicion deseada del arreglo **_distpasos[]_ **

El control de velocidad de motor se realiza con un contador **_i_**. Cada vez que ocurre la interrupción temporal y la maquina de estado sigue en el estado descrito en esta sección, se pregunta si ya han pasado 50ms, de no ser así el contador se incrementa en uno y el estado continua siendo el mismo, hasta que el valor de **_i_** no sea 50 el motor no avanza.

```c
if(i==0)
{
.
.
.
Avanzar hacia adelante o hacia atrás
.
.
.
}

i = (i+1)%50;

```
## MOVER_OBSTACULO

La llegar a este estado se define el obstáculo que se va a interponer entre la muestra y el detector. Al igual que en el caso del estado anterior, se tiene un arreglo de la cantidad de pasos que debe dar el motor para que se tenga el obstáculo deseado. Sin embargo, la posición inicial se define de otra forma en vista de que en este caso no se cuenta con un límite o final de carrera.

![Noria de frente](https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/Exp5.jpg)

Como se observa en la imagen, la noria tiene un corte en forma triangular y pequeños agujeros (uno por cada obstáculo) en los bordes. Además, la noria se interpone entre un láser y un foto transistor dejando pasar luz cuando aparecen las discontinuidades de la lámina. Cuando el fototransistor se ilumina por primera vez se activa una interrupción y se comienza a contar los pasos que da el motor mientras el fototransistor está iluminado, si los pasos son más de 6 entonces se está atravesando la sección triangular de la lámina, entonces se reinicia el contador de pasos y se inicia el conteo de pasos para llegar al obstáculo deseado.

El control de velocidad de realiza igual que en el caso del desplaza miento del detector acercándose o alejándose de la muestra, se da un paso cada 70ms en función del  contador **_i_**

```c

unsigned int obs_arr[9] = {13, 37, 61, 87, 111, 136, 161, 187, 4095};
.
.
.
      if(obsid != obs_arr[modo >> 4])
        // Si aun no se han dado los pasos necesarios para llegar al obstaculo deseado
      {
                
        if(i==0)
        { 
          if(!digitalRead(Noria))
          {
            light++;
          }
{. . .
          Movimiento de motores
. . .}

        obsid++;
      
        if(light > 6)
        {
          obsid = 0;
        }
      }     
      i = (i+1)%70;

      else
      {
      modo = ENVIAR;
      }
                    
      estado = ESPERAR;

```



 