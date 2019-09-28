## Movimiento de las articulaciones del brazo robótico:
Un usuario puede seleccionar un bloque (del 0 al 5), conformado por articulaciones del modelo 3D del robot haciendo click en uno de los botones de "Bloque X" y realizar una serie de movimientos haciendo uso de las teclas left y right del teclado.

Condición de entrada | Tipo | Clase Equivalencia | Clase Equivalencia No Válida |
-|-|-|-|
Botón Bloque X | Lógica | 1: Click en botón "Bloque X" | 2: Click en un botón que no sea "Bloque X"
Tecla izquierda | Lógica | 3: keyCode 37 | 4: keyCode != 37 
Tecla derecha | Lógica | 5: keyCode 39 | 6: keyCode != 39

