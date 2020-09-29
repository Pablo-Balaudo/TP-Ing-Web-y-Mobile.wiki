# Diagrama modelo de datos

[![Modelo.png](https://i.postimg.cc/YSqgQypQ/Modelo.png)](https://postimg.cc/75dfk9JL)

# Diagrama flujo de estados
### Diagrama lienzo
![](https://i.postimg.cc/mrwxw8C3/Diagrama-Lienzo.png)

### Diagrama HP del pixel
![](https://i.ibb.co/4V78np0/HP-Pixel.png)
* Al empezar una ronda, el pixel cuenta con 1 punto de vida (HP), el cual irá variando en función de las acciones de pintar de los usuarios. El HP máximo que podrá alcanzar un pixel será 5.
* Sin importar el HP que posea un pixel, una vez que se reinicie el lienzo y empiece otra ronda, todos pasaran a tener 1 HP.
* Las transiciones del "Pixel (HP = 1)" al "Pixel (HP = 2)", y viceversa, se aplican de igual forma para los demás estados. Por motivos de visualización colocamos "...".

### Diagrama dueño del pixel
![](https://i.postimg.cc/G2hWSGxW/Diagrama-Pixel-Due-o.png)

## Diagramas de habilidades
ACLARACIÓN: Los usuarios pueden utilizar habilidades para tener mayor incidencia sobre el lienzo. Sin embargo, para premiar a aquellos que utilicen la página regularmente, las mismas deben desbloquearse/potenciarse en función de los puntos que se consigan por acciones de pintar. Al inicio de una ronda, todos los usuarios tendrán únicamente la habilidad "Time is Money" que le permite pintar un pixel cada 24 horas.

### Diagrama de Pixel of Life:
![](https://i.ibb.co/17FhGzx/Diagrama-Pixel-of-Life.png)

### Diagrama de Pixel Rush:
![](https://i.ibb.co/WHnPhCW/Diagrama-Pixel-Rush.png)

### Diagrama de Time is Money:
![](https://i.ibb.co/87N2xk7/Diagrama-Time-is-Money.png)

### Diagrama de We Are Legion:
![](https://i.ibb.co/CWqgnsT/Diagrama-We-Are-Legion.png)

# Diagrama de paginas
![](https://i.ibb.co/K29gcT7/Flujo-p-ginas.png)
* Para todas estas acciones, el usuario debe estar logueado.
* Las acciones de pintar serán limitadas cada 24 horas por usuario. Por cada acción de pintar, los usuarios ganan 1 punto.
* Para resetear el lienzo, se requiere que el usuario sea administrador.
* _Time is Money:_ habilidad que puede ser intercambiada por puntos para reducir a la mitad el tiempo mínimo actual que tiene un usuario para pintar, hasta llegar a 1h. Es actualizable 5 veces (24hs/12hs/6hs/3hs/1:30h/1h) y no necesita activarse.
* _Pixel Rush:_ habilidad que permite pintar más de 1 casilla a la vez durante 1 minuto. Es actualizable 4 veces (hasta 5 minutos) y el usuario necesita activarla.
* _Pixel of Life:_ habilidad que permite pintar una casilla siendo dueño (condición necesaria) para otorgarle 1 punto de vida. No es actualizable, sólo se desbloquea, y no necesita activarse
* _We are Legion:_ habilidad que permite pintar una casilla sin ser el dueño para otorgarle 1 punto de vida. No es actualizable, sólo se desbloquea, y no necesita activarse.