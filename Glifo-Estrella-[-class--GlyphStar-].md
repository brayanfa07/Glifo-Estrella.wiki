**Concepto**: El glifo en forma de estrella, crea para cada ítem de datos, N rayos que se distribuyen en igual ángulo de separación desde el centro de la gráfica. El largo de cada rayo es determinado por el valor del dato para esa dimensión. Una polilínea es luego generada para unir los rayos, formando una figura cerrada. El tamaño de cada rayo representa el valor máximo de la dimensión y el centro del círculo representa el valor mínimo de la dimensión. Una gráfica de glifos de estrella, generalmente, ordenada los glifos de forma uniforme en el espacio. Para ello se utilizan dos de las dimensiones para controlar su posición.

![enter image description here](http://fotos.subefotos.com/70b9e278571c719219b1574b5fd558f5o.png)

##Antecedentes, implementación y parámetros de configuración

**Antecedentes**: La clase GlyphStar se basa en la clase **VisualStruct**, la cual es la que se emplea como base para generar las formas, por ejemplo, círculos, líneas, etiquetas, entre otros.

**Implementación**: Se crea la clase **GlyphStar**. Como características se mencionan:

 - Ventana con un máximo de 8 glifos.
 - Cada glifo posee un área y un color definido.
 - No existe un máximo para la cantidad de rayos por glifo. Entre menos rayos se le agreguen, mejor se logran apreciar las etiquetas por rayo.
 - Un rayo representa una característica de un objeto o instancia. La proporción de cada rayo se calcula individualmente. El valor máximo de cada rayo representado por el objeto que posee mayor valor en dicha característica. 

**Parámetros de configuración**

Para ejecutar la aplicación, es necesario cambiar las líneas de código, tal y como aparece en la imagen.
Es decir, para ejecutar el ejemplo n, para n = {1, 2, 3}, hay que cambiar las líneas donde aparece

    rayos = rayos[inserte número]

    estrellas = estrellas[inserte número]

    valores = valores[inserte número]

![enter image description here](http://fotos.subefotos.com/e6248847b6c03f50935c0eff24dcfb45o.png)




**Referencia Bibliográfica**


[Acceso al Proyecto en *bl.ocks.org*](http://bl.ocks.org/brayanfa07/1e477984524d61298aa7f3d94d2784d9)

[Para acceder directamente al gráfico generado para el proyecto, dar clic aquí](http://bl.ocks.org/brayanfa07/raw/1e477984524d61298aa7f3d94d2784d9/)





