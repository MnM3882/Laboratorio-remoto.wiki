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