# Metodología  

Lo primero que se logró la digitalización de las señales provenientes de los sensores y el envío de éstas a la computadora para ser almacenadas y procesadas. La digitalización de las señales analógicas se realizó con la utilización del ADC del microcontrolador, un canal para cada señal, y las señales digitales fueron entradas de un bit.

Luego fue necesaria la interpretación de esas señales, que significado tenía cada nivel de voltaje en los sensores analógicos y cada secuencia binaria en los sensores digitales. Para trabajar con el sensor de distancia Sharp se realizó una calibración distancia vs voltaje, durante un segundo el ADC tomó medidas cada 1ms y estas fueron promediadas para obtener, luego de 16 distancias diferentes, la siguiente curva.

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/sharp-VvsD.png" alt="sharp_curva_caracteristica" height="400" width = "600"> 

A esta curva se le ajusta bastante bien una exponencial con un R^2=0.9985, estos datos fueron utilizados para calibrar al sensor Sharp para que al alcanzar cierto voltaje el microcontrolador detuviera el movimiento del motor que desplazaba al detector en el riel. 

La siguiente calibración necesaria fue la cantidad de cuentas por segundo (cps) registradas en función del voltaje en el galvanómetro. La tasa de dosis equivalente es una medida de la cantidad de radiación ionizante recibida por un material y más específicamente por un tejido o un ser vivo por unidad de tiempo, sus unidades son Joul/Kg.s, como cada fotón es una unidad de energía, la cantidad de fotones que llegan por segundo es una medida de la cantidad de energía recibida por segundo y es preciso saber que relación guardan las cps y el voltaje en el galvanómetro a diferentes distancias entre el detector y la muestra. Cada medida 

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/CvsV.png" alt="cps vs Vg" height="400" width = "600">

Como se observa un ajuste lineal se aproxima bastante bien al fenómeno con un r^2= 0.867, es decir, el voltaje en el galvanómetro es proporcional a al número de fotones que llegan por segundo al detector. Sin embargo, existe un punto que no se ha considerado en el ajuste, este punto corresponde a la medida realizada a la menor distancia, este comportamiento puede deberse al tiempo de recuperación del detector, cuando son tantos fotones casi simultáneos la ionización es tal que el campo electrico en el ánodo es apantallado por los iones negativos, la velocidad que alcanzan los iones disminuye, es menor el número de ionizaciones y menor la carga colectada por ende menor voltaje en el galvanómetro. 



