# Sustentación de la evaluación #1 
### _Realizada por Juan Fernando López Rodríguez_


***
Representación del programa en lenguaje de alto nivel

![](https://github.com/jfUPB/sc202210u1e1-Gotensfer/blob/master/AltoNivelExplicaci%C3%B3n.PNG)

```
pixInicial = 16384;

while (true)
   {
      pixActual = pixInicial;
      
      if (RAM[24576] == 70)
         {
            while (pixActual <= 24575)
            {
               RAM[pixActual] = -1;
               pixActual++;
            }
         }
      else if (RAM[24576] == 67)
         {
            while (pixActual <= 24575)
            {
               RAM[pixActual] = 0;
               pixActual++;
            }
         }
   }

```

La traducción en Bajo nivel de cada parte del alto nivel es el siguiente:

``pixInicial = 16384;``

```
@16384   // Preparar el valor
D=A      // en D.
@1       // Apuntar al lugar donde guardará
M=D      // y guardarlo.
```

``while (true)``

```
//Hay 3 ocasiones en las que se controla el regreso al ciclo true

//Al ocurrir 'while (pixActual <= 24575) en el primer if
@4          // Apuntar al inicio del ciclo
D;JGT       // y saltar si se cumple que ya terminamos de llenar la pantalla

//Al ocurrir 'if (RAM[24576] == 67' 
@4         // Apuntar al inicio del ciclo
D;JNE      // y saltar si detectamos que no estaba la C en el input

//Al ocurrir 'while (pixActual <= 24575) en el segundo if
@4        // Apuntar al inicio del ciclo
D;JGT     // y saltar si se cumple que ya terminamos de limpiar la pantalla
```

``pixActual = pixInicial``

```
@1    // Preparar el valor que sacará desde pixInicial
D=M   // en D.
@2    // Apuntar el lugar donde se guardará
M=D   // y guardarlo.
```

``if (RAM[24576] == 70)``

```
@24576  // Apuntar a la dirección del input
D=M     // y guardar el input.
@70     // Preparar el valor de 70 para la operación
D=D-A   // de, código en input - código de la tecla F, donde si el resultado da 0 significa que tengo el input es la tecla F.
@27     // Apunto al 'else if (RAM[24576] == 67)' 
D;JNE   // y salto si encuentro que no tengo la tecla F
```

``while (pixActual <= 24575)``

```
@2     // Apuntar a pixActual
D=M    // y preparar la dirección guardada ahí en D.
@24575 // Preparar el valor de la dirección del ultimo pixel de la pantalla
D=D-A  // hacer la operación de, pixActual - ultimo pixel de la pantalla, donde si el resultado da 0 significa que ya llegue al final de la pantalla.
@4     // Apunto al inicio del ciclo principal
D;JGT  // y salto si encuentro que ya llegue al final de la pantalla
```

``RAM[pixActual] = -1;``

```
@2    // Apuntar a pixActual
A=M   // y preparar la dirección guardada ahí en D.
M=-1  // Guardar un -1 en el pixel correcto
```

``pixActual++;``

```
@2     // Apuntar a pixActual
M=M+1  // y guardar lo que ya esté en pixActual + 1, es decir guardar la dirección del pixel siguiente.
@14    // Apuntar a 'while (pixActual <= 24575)'
0;JMP  // y saltar.
```





