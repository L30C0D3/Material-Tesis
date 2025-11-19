## Abstract
- Se inicia el abstract mencionando que el paper entrega evidencia de que romper LE-RSA (*Low Exponent RSA*) no puede ser equivalente a factorizar números enteros.
- Se menciona que muestran que una **reducción algebráica** del problema de factorización al problema de romper LE-RSA puede convertirse en un algoritmo de factorización eficiente. como tal, no hace falta la presencia de un **oráculo** que rompa RSA para la factorización de números enteros.
- Los resultados presentados no muestran ninguna falla o debilidad específica del criptosistema RSA.

## Introducción
- Existen dos problemas abiertos en el campo de la criptografía: demostrar o refutar que romper RSA es tan difícil como factorizar números enteros; y que romper el protocolo Diffie-Hellman es tan difícil como computar el logaritmo discreto. Este paper trabaja una versión más compleja del primer problema: **¿Romper LE-RSA es tan difícil como la factorización?**
- Este tipo de reducciones son deseables dado que demuestran que la seguridad de RSA recae en la dificultad del problema de la factorización.