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
