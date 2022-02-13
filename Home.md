# Sustentación de la evaluación #1 
### _Realizada por Juan Fernando López Rodríguez_


***
Representación del programa en lenguaje de alto nivel

![](https://github.com/jfUPB/sc202210u1e1-Gotensfer/blob/master/AltoNivelExplicaci%C3%B3n.PNG)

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
@4          //Apuntar al inicio del ciclo
D;JGT       //y saltar si se cumple que ya terminamos de llenar la pantalla

//Al ocurrir 'if (RAM[24576] == 67' 
@4         //Apuntar al inicio del ciclo
D;JNE      //y saltar si detectamos que no estaba la C en el input

//Al ocurrir 'while (pixActual <= 24575) en el segundo if
@4        //Apuntar al inicio del ciclo
D;JGT     //y saltar si se cumple que ya terminamos de limpiar la pantalla
```






