Lo primero que se logró la digitalización de las señales provenientes de los sensores y el envío de éstas a la computadora para ser almacenadas y procesadas. La digitalización de las señales analógicas se realizó con la utilización del ADC del microcontrolador, un canal para cada señal, y las señales digitales fueron entradas de un bit.

Luego fue necesaria la interpretación de esas señales, que significado tenía cada nivel de voltaje en los sensores analógicos y cada secuencia binaria en los sensores digitales. Para trabajar con el sensor de distancia Sharp se realizó una calibración distancia vs voltaje, durante un segundo el ADC tomó medidas cada 1ms y estas fueron promediadas para obtener, luego de 16 distancias diferentes, la siguiente curva.

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/sharp-VvsD.png" alt="sharp_curva_caracteristica" height="400" width = "800"> 

A esta curva se le ajusta bastante bien una exponencial con un r^2=0.9985, estos datos fueron utilizados para calibrar al sensor Sharp para que al alcanzar cierto voltaje el microcontrolador detuviera el movimiento del motor que desplazaba al detector en el riel. 

La siguiente calibración necesaria fue la cantidad de cuentas por segundo (cps) registradas en función del voltaje en el galvanómetro (Vg). La tasa de dosis equivalente es una medida de la cantidad de radiación ionizante recibida por un material y más específicamente por un tejido o un ser vivo por unidad de tiempo, sus unidades son Joul/Kg.s, como cada fotón es una unidad de energía, la cantidad de fotones que llegan por segundo es una medida de la cantidad de energía recibida por segundo y es preciso saber que relación guardan las cps y el Vg a diferentes distancias entre el detector y la muestra (d). Cada medida se realizó durante 5 minutos para obtener una mejor estadistica, menor dispersión entorno a la media. 

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/CvsV.png" alt="cps vs Vg" height="400" width = "800">

Como se observa, un ajuste lineal se aproxima bastante bien al fenómeno con un r^2= 0.867, es decir, Vg es proporcional al número de fotones que llegan por segundo al detector. Sin embargo, existe un punto que no se ha considerado en el ajuste, este punto corresponde a la medida realizada a la menor distancia, este comportamiento puede deberse al tiempo de recuperación del detector, cuando llegan tantos fotones casi simultáneos la ionización es tal que el campo electrico en el ánodo es apantallado por los iones negativos, la velocidad que alcanzan los iones disminuye, es menor el número de ionizaciones y menor la carga colectada por ende menor Vg. 

Ahora bien, sabiendo que cps es una medida de la intensidad de la radiactividad y a su vez el Vg es también una medida de la intensidad se grafica el Vg y cps en función de d.

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/CVvsD.png" alt="cps y Vg vs distancia" height="400" width = "800">

Se observa que el fenómeno se corresponde con un decaimiento de 1/x^2 con un r^2 de 0.998 en cps vs d  y 0.778 en Vg vs d, efectivamente es lo que se esperaba encontrar puesto que al tratarse a la muestra radiactiva como una fuente puntual la intensidad debe disminuir cono 1/x^2 con la distancia, ley del inverso cuadrado.

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/inverso cuadrado.png" alt="inverso cuadrado" height="350" width = "400">

De la gráfica anterior también puede comentarse que efectivamente el punto discordante en la gráfica anterior se debe al tiempo de respuesta del detector ya que en la gráfica de Vg vs d vuelve a haber un punto que no corresponde al comportamiento del resto. 

Conocido que para la geometría de este experimento la intensidad cumple con la ley de inversos cuadrados, la tasa de dosis para las distintas distancias se calcula como dD/dt= AG/d^2 (A es la actividad de la muestra y G es una constante que depende de la fuente radiactiva) y se conoce la correspondencia entre Vg y la dD/dt indicada asi como la correspondencia entre cps y dD/dt. 

<img src="https://github.com/MnM3882/Laboratorio-remoto/blob/master/Wiki/imagenes_wiki/CVvsDo.png" alt="cps y Vg vs d" height="400" width = "800">

Los resultados del segundo experimento no pudieron obtenerse ya que la actividad de la fuente utilizada no permitió que al interponer un blindaje entre la muestra y el detector se pudiese distinguir entre los niveles de radiactividad del fondo y la muestra. Los procedimientos de medida se realizarán posteriormente con una fuente de mayor actividad.


