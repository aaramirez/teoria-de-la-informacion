---
titulo: "Códigos de fuente y el primer teorema de Shannon"
curso: "Teoría de la información"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Códigos de fuente y el primer teorema de Shannon

*El compresor del capítulo 1 solo contaba letras, y el del capítulo 2 midió cuántos bits pide cada una en promedio: la entropía. Falta la pregunta del ingeniero: ¿existe un código que de verdad gaste esa cantidad, y se puede gastar menos? Este capítulo no agrega código al compresor, le fija las reglas del juego: qué es un código que se pueda leer sin ambigüedad, cuánto «presupuesto de palabras cortas» hay (la desigualdad de Kraft), por qué ningún código baja de la entropía y cómo, codificando por bloques, se llega tan cerca como se quiera. Los capítulos 5 y 6 construyen los códigos que apuntan ahí.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html.

El material de Computación está en proceso de curado: puede tener errores.

## Códigos de longitud fija y variable: el Morse como ejemplo

Un **código de fuente** (*source code*) asigna a cada símbolo de una fuente una cadena de bits, su **palabra de código** (*codeword*). Dicho con precisión: si la fuente emite símbolos de un alfabeto $\mathcal{X}$ con probabilidades $p(x)$, un código es una función $C$ que a cada $x$ le da una cadena binaria $C(x)$ de largo $\ell(x)$, y su **longitud media** (*expected length*) es

$$
L(C) = \sum_{x \in \mathcal{X}} p(x)\,\ell(x).
$$

$L$ se mide en bits por símbolo, la misma unidad que la entropía $H$ del [capítulo 2](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html), y por eso se pueden comparar: el curso entero gira alrededor de esa comparación.

El código más simple es el de **longitud fija**: con $K$ símbolos distintos, cada uno recibe $\lceil \log_2 K \rceil$ bits. Los 34 caracteres del párrafo del curso (el comienzo del Quijote) caben en 6 bits cada uno; los 256 valores de un byte, en 8. Es fácil de leer (se corta cada 6 bits) pero ignora cuánto se usa cada símbolo, y el párrafo tiene una entropía de orden 0 de 4,198 bits por carácter, mucho menos que 6.

> **Imagínalo así.** En un chat escribes «xq» o «tqm» para lo que dices todos los días y deletreas completa la palabra rara. Las lenguas hacen lo mismo sin que nadie lo decida: «y», «de» y «la» son cortísimas y «electroencefalograma» es larguísima porque casi nunca se dice. Un código de **longitud variable** (*variable-length code*) aplica esa economía a los bits: lo frecuente se acorta, lo raro se alarga, y el promedio baja.

El ejemplo histórico es el código Morse. Alfred Vail, que trabajó con Samuel Morse en el telégrafo, lo diseñó hacia 1840 de modo que las letras más usadas del inglés tuvieran las señales más cortas: la `E` es un solo punto (`·`), la `T` una sola raya (`−`), y la `Q` (`− − · −`) o la `Z` (`− − · ·`) cuestan cuatro señales. Sobre las 1,67 millones de letras de `quijote.txt` (sin tildes y con la ñ como n), el Morse gasta **2,57 señales por letra** en promedio, contra las 5 que exigiría un código de longitud fija con puntos y rayas (porque $2^5 = 32 \ge 26$). El Morse también delata que se pensó para otro idioma: en el Quijote la `q` (1,96 % de las letras, por «que») es unas cinco veces más frecuente que la `z` (0,39 %), y las dos cuestan cuatro señales.

Veamos la idea en pequeño, con una fuente de cuatro símbolos de probabilidades $\tfrac12, \tfrac14, \tfrac18, \tfrac18$.

*Diagrama: **Longitud fija contra longitud variable.** El código de dos bits gasta 2 bits por símbolo. El de longitud variable (`0`, `10`, `110`, `111`) le da a la `A`, que sale la mitad de las veces, una sola cifra, y gasta en promedio $\tfrac12 \cdot 1 + \tfrac14 \cdot 2 + \tfrac18 \cdot 3 + \tfrac18 \cdot 3 = 1{,}75$ bits. Es exactamente la entropía de la fuente: no hay manera de bajar más.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-diagrama-1))

El precio de la longitud variable es un problema que la longitud fija no tiene: ¿cómo sabe el receptor dónde termina una palabra y empieza la siguiente? El Morse lo resuelve con **silencios** entre letras, es decir, con un tercer símbolo además del punto y la raya, y por eso no es un código binario puro. En un archivo no hay silencios: solo ceros y unos. La siguiente sección dice qué hay que exigirle a un código para poder leerlo sin ellos.

## Códigos unívocamente decodificables y códigos prefijo

Una **secuencia de símbolos** se codifica pegando las palabras una tras otra. Un código es **unívocamente decodificable** (*uniquely decodable*, UD) si dos secuencias distintas de símbolos nunca producen la misma cadena de bits: de la cadena se puede recuperar el mensaje, sin separadores. Algunos códigos fallan en eso, y otros cumplen pero con una incomodidad:

- $\{0,\ 01,\ 10\}$ **no** es UD. Si `A = 0`, `B = 01` y `C = 10`, la cadena `010` puede ser `AC` (`0`, `10`) o `BA` (`01`, `0`).
- $\{0,\ 01,\ 011\}$ **sí** es UD: cada palabra empieza en `0` y los unos que siguen pertenecen a ella, así que se corta justo antes de cada `0` nuevo. Pero para saber que `0` era una `A` hay que mirar el bit siguiente: el decodificador tiene que esperar.
- $\{0,\ 10,\ 110,\ 111\}$ es un **código prefijo** (*prefix code*): ninguna palabra es el comienzo de otra. En cuanto llegan los bits de una palabra, se sabe que terminó, sin mirar adelante. Por eso también se llaman **instantáneos** (*instantaneous codes*).

*Diagrama: **Cuatro familias anidadas.** Un código puede ser tan malo que dos símbolos compartan palabra (un código **singular**, *singular code*; los demás son **no singulares**, *non-singular*); puede dar palabras distintas pero ser ambiguo al pegarlas; puede ser decodificable pero con espera; o puede ser prefijo. Cada familia es más exigente que la anterior y las contiene dentro. Los ejemplos de cada anillo son los del texto.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-diagrama-2))

La decodificación de un código prefijo es mecánica: se recorre un árbol desde la raíz, bit por bit, y al llegar a una hoja se emite el símbolo y se vuelve a la raíz. Esa sencillez cuesta, en principio, algo: ¿no habrá códigos UD con longitudes medias mejores que cualquier prefijo? La próxima sección responde que no, y lo demuestra: **para todo lo que importa en este curso basta con los códigos prefijo**.

## Los árboles de código y la desigualdad de Kraft-McMillan

Todo código binario se dibuja en un árbol binario: de cada nodo salen dos ramas, `0` y `1`, y cada palabra es el camino de la raíz a un nodo. Un código es prefijo exactamente cuando todas sus palabras son **hojas**: si una palabra estuviera en un nodo interno, sería el comienzo de las palabras que cuelgan de él. Una palabra de largo $\ell$ «consume» el subárbol que cuelga de ella, y ese subárbol es mayor cuanto más corta es la palabra. La **desigualdad de Kraft** (*Kraft inequality*) pone la contabilidad exacta de esa competencia.

**Teorema 4.1** (desigualdad de Kraft (1949)). Dados largos enteros positivos $\ell_1, \dots, \ell_m$, existe un código binario prefijo con esos largos si y solo si

$$
\sum_{i=1}^{m} 2^{-\ell_i} \le 1.
$$

**Demostración · [Teorema 4.1](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#c4-kraft).** La idea es leer cada palabra como un intervalo. A una palabra $c = c_1 c_2 \cdots c_\ell$ le corresponde el intervalo de $[0, 1)$ de números cuya expansión binaria empieza por $0{,}c_1 c_2 \cdots c_\ell$, es decir,

$$
I(c) = \bigl[\,0{,}c_1\cdots c_\ell,\ 0{,}c_1\cdots c_\ell + 2^{-\ell}\bigr),
$$

un intervalo de longitud $2^{-\ell}$. La palabra $c'$ extiende a $c$ si y solo si $I(c') \subseteq I(c)$, y dos de estos intervalos o están uno dentro del otro o son disjuntos. Por lo tanto: *un conjunto de palabras es prefijo si y solo si sus intervalos son disjuntos.*

($\Rightarrow$) Si el código es prefijo, los intervalos $I(c_1), \dots, I(c_m)$ son disjuntos y caben dentro de $[0, 1)$, que mide 1. La suma de sus longitudes no puede pasar de 1: $\sum 2^{-\ell_i} \le 1$.

($\Leftarrow$) Supón $\sum 2^{-\ell_i} \le 1$ y ordena los largos de menor a mayor: $\ell_1 \le \ell_2 \le \dots \le \ell_m$. Coloca los intervalos uno a continuación del otro, de izquierda a derecha, empezando en 0: el $i$-ésimo comienza en $a_i = \sum_{j<i} 2^{-\ell_j}$ y mide $2^{-\ell_i}$. Todos caben porque la suma total es $\le 1$, y son disjuntos por construcción. Falta ver que cada uno es un intervalo de la forma $I(c)$ para alguna palabra $c$ de largo $\ell_i$, y eso pasa cuando $a_i$ es múltiplo de $2^{-\ell_i}$. Lo es: cada sumando $2^{-\ell_j}$ con $j < i$ es múltiplo de $2^{-\ell_i}$ porque $\ell_j \le \ell_i$. La palabra $c_i$ son los primeros $\ell_i$ dígitos binarios de $a_i$. Como los intervalos son disjuntos, el código es prefijo. $\blacksquare$

∎

La demostración es también un **algoritmo**: ordenar los largos y escribir $a_i$ en binario da el código. Es exactamente lo que hace la función `codigo_prefijo` de la práctica de este capítulo, y la asignación «canónica» del capítulo 5. Y la imagen de los intervalos, repartir $[0,1)$ en trozos de longitud $2^{-\ell}$, reaparecerá en el capítulo 6, donde ya no serán las palabras sino mensajes enteros los que se reparten el intervalo.

*Diagrama: **La construcción como algoritmo.** A la izquierda, los cuatro pasos: ordenar los largos, empezar con $a = 0$, escribir como palabra los primeros $\ell$ dígitos binarios de $a$ y avanzar $a$ en $2^{-\ell}$, mientras queden largos (la flecha azul vuelve al paso 3). A la derecha, la corrida con los largos 1, 2, 3 y 3: $a$ pasa por $0$, $\tfrac12$, $\tfrac34$ y $\tfrac78$ y las palabras salen `0`, `10`, `110` y `111`. Para leerlo, sigue una fila de la tabla: es una vuelta de los pasos 3 y 4.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-diagrama-6))

*Diagrama: **Kraft en el árbol y en el intervalo.** Arriba, el código `A = 0`, `B = 10`, `C = 110`, `D = 111` como hojas de un árbol de profundidad 3; lo que cuelga de una hoja queda prohibido. Abajo, las mismas palabras como trozos de $[0, 1)$: una palabra de largo $\ell$ gasta $2^{-\ell}$ del presupuesto de 1. Aquí se gasta entero ($\tfrac12 + \tfrac14 + \tfrac18 + \tfrac18 = 1$): el código es **completo** (*complete code*: no sobra presupuesto).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-diagrama-3))

> **Laboratorio interactivo: Arma un código prefijo sobre un árbol: coloca cada símbolo en un nodo y mira la suma de Kraft, la longitud media y la entropía**
>
> Elige una fuente, toca un símbolo y toca (o arrastra el símbolo a) un nodo del árbol de profundidad 5. El laboratorio no te deja poner una palabra bajo otra ya colocada ni sobre ella: así el código sale siempre prefijo. Debajo ves el intervalo $[0,1)$ con lo que gastaste, la suma $\sum 2^{-\ell}$ y la longitud media contra la entropía. Prueba con $\tfrac12, \tfrac14, \tfrac18, \tfrac18$: se puede llegar a $L = H = 1{,}75$. Prueba con cuatro símbolos iguales y mira por qué dos bits para todos es lo mejor posible. Con ABRACADABRA el árbol se llena (Kraft = 1) y aun así $L = 2{,}09 > H = 2{,}04$: las probabilidades no son potencias de $\tfrac12$.
>
> Un nodo se puede usar como palabra si ninguna palabra ya puesta es su prefijo ni él es prefijo de una de ellas: así el código queda siempre «prefijo». Los nodos apagados cuelgan de una palabra y ya no sirven. Cada palabra de largo *l* gasta 2^−*l* del intervalo [0, 1): cuando la suma llega a 1 no cabe nada más. Con el botón «Asignar con la construcción de Kraft» el laboratorio pone, de los largos más cortos a los más largos, las palabras ⌈−log₂ *p*⌉ de la demostración.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-lab-1

Hasta aquí, solo se ha hablado de códigos prefijo. ¿Y los UD que no son prefijo, como $\{0, 01, 011\}$? McMillan (1956) probó que no abren más posibilidades: cumplen la misma desigualdad.

**Teorema 4.2** (McMillan (1956)). Todo código binario unívocamente decodificable, con largos $\ell_1, \dots, \ell_m$, cumple $\sum_{i} 2^{-\ell_i} \le 1$.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#c4-mcmillan).** Sea $S = \sum_i 2^{-\ell_i}$ y $\ell_{\max}$ el mayor largo. Elevemos $S$ a una potencia $k$ y desarrollemos el producto: cada término corresponde a elegir $k$ palabras (con repetición, en orden), $x_1, \dots, x_k$, y vale $2^{-(\ell(x_1) + \cdots + \ell(x_k))}$:

$$
S^k = \sum_{x_1, \dots, x_k} 2^{-(\ell(x_1) + \cdots + \ell(x_k))} = \sum_{m = k}^{k\,\ell_{\max}} A_k(m)\, 2^{-m},
$$

donde $A_k(m)$ cuenta las $k$-tuplas de palabras cuyo largo total es $m$. Cada tupla, al pegar sus palabras, da una cadena de exactamente $m$ bits; como el código es UD, **dos tuplas distintas dan cadenas distintas**. Pero solo hay $2^m$ cadenas de $m$ bits, así que $A_k(m) \le 2^m$. Entonces cada término vale a lo sumo 1, y hay a lo sumo $k\,\ell_{\max}$ términos:

$$
S^k \le k\,\ell_{\max} \quad\Longrightarrow\quad S \le (k\,\ell_{\max})^{1/k}.
$$

Esto vale para **todo** $k$. Cuando $k \to \infty$, $(k\,\ell_{\max})^{1/k} = e^{\ln(k\ell_{\max})/k} \to 1$. Luego $S \le 1$. $\blacksquare$

∎

La consecuencia práctica es limpia. Si un código UD tiene ciertos largos, esos largos cumplen Kraft, y por el teorema de Kraft existe un código **prefijo** con los mismos largos y por lo tanto la misma longitud media. No se pierde nada pidiendo que sea prefijo, y se gana decodificación instantánea. De aquí en adelante, «código» quiere decir código prefijo.

## La cota inferior: la longitud media nunca es menor que la entropía, con la demostración

Ahora sí la pregunta central: ¿cuánto puede bajar $L$? La respuesta es la entropía, y ocupa unas pocas líneas.

**Teorema 4.3** (cota inferior de la longitud media). Todo código binario UD para una fuente con probabilidades $p_1, \dots, p_m$ cumple $L \ge H(p)$. La igualdad vale si y solo si $p_i = 2^{-\ell_i}$ para todo $i$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#c4-cota).** Sea $S = \sum_i 2^{-\ell_i}$, que por McMillan cumple $S \le 1$, y defínase una distribución $r_i = 2^{-\ell_i}/S$ (suma 1). Entonces $\ell_i = -\log_2 (r_i S)$ y

$$
L - H = \sum_i p_i \ell_i + \sum_i p_i \log_2 p_i = \sum_i p_i \log_2 \frac{p_i}{r_i} + \log_2 \frac{1}{S} = D(p \,\|\, r) + \log_2 \frac{1}{S}.
$$

El primer sumando es la **divergencia de Kullback-Leibler** (*Kullback-Leibler divergence*, la «distancia» asimétrica entre dos distribuciones), que no es negativa por la desigualdad de Gibbs del [capítulo 3](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html). (Una prueba directa: con $\ln x \le x - 1$, $-D(p\|r) = \sum p_i \log_2 \tfrac{r_i}{p_i} \le \log_2 e \sum p_i\bigl(\tfrac{r_i}{p_i} - 1\bigr) = \log_2 e\,(\sum r_i - 1) \le 0$.) El segundo es no negativo porque $S \le 1$. Por tanto $L - H \ge 0$.

La igualdad exige $D(p\|r) = 0$, o sea $p = r$, y $S = 1$; juntas dan $p_i = r_i = 2^{-\ell_i}$. $\blacksquare$

∎

Hay que leer lo que dice. Cada símbolo debería pagar su **sorpresa** (*surprisal*, la información de un suceso), $-\log_2 p_i$ bits ([capítulo 1](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html)): ni un bit menos. Un código solo puede pagar bits enteros, y solo paga exactamente la sorpresa cuando es un número entero, es decir, cuando $p_i$ es una potencia de $\tfrac12$. En el ejemplo de la sección 1, $\tfrac12, \tfrac14, \tfrac18, \tfrac18$ lo son, y el código llega a $H = 1{,}75$. En cualquier otro caso queda un sobrante, y el siguiente resultado dice que se puede mantener a menos de un bit.

**Teorema 4.4** (el código de Shannon). Existe un código prefijo con $H \le L < H + 1$.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#c4-shannon).** Redondea cada sorpresa hacia arriba: $\ell_i = \lceil -\log_2 p_i \rceil$. Entonces $2^{-\ell_i} \le p_i$, y

$$
\sum_i 2^{-\ell_i} \le \sum_i p_i = 1,
$$

así que por Kraft existe un código prefijo con esos largos. Como $\ell_i < -\log_2 p_i + 1$, multiplicando por $p_i$ y sumando, $L < H + 1$. La cota inferior es el teorema anterior. $\blacksquare$

∎

Al código con largos $\lceil -\log_2 p \rceil$ se le llama **código de Shannon**, y aparece en su artículo de 1948. Con ABRACADABRA (A 5, B 2, R 2, C 1, D 1, de 11), los largos son 2, 3, 3, 4 y 4: la media es 2,73 bits, dentro de $[H, H+1) = [2{,}04;\ 3{,}04)$ pero lejos de lo posible, como verás en el capítulo 5, donde Huffman logra 2,09. Con los bytes de `quijote.txt`, el de Shannon gasta 4,995 bits por byte contra $H_0 = 4{,}527$: sobra casi medio bit por símbolo. Es una cota, no una receta: sirve para saber que el óptimo vive en $[H, H+1)$, y por eso, al final, el óptimo se acerca a $H$ por la derecha y nunca por la izquierda.

## El teorema de codificación de fuente: codificar por bloques para acercarse a H

Un bit de sobrante por símbolo es mucho cuando la entropía es pequeña. Una moneda que cae cara el 90 % de las veces tiene $H = 0{,}469$ bits, y cualquier código símbolo a símbolo gasta al menos **1 bit** (no se puede dar una palabra de menos de un bit). Es más del doble. La salida de Shannon es no codificar símbolos sino **bloques** de $n$ símbolos como si fueran uno solo.

Si la fuente es sin memoria ($X_1, X_2, \dots$ independientes con la misma distribución, el caso de este capítulo), la entropía del bloque $X^n = (X_1, \dots, X_n)$ es $H(X^n) = nH$ por la aditividad del [capítulo 2](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html). Un código óptimo para los bloques, con largo medio $L_n$ bits **por bloque**, cumple por las dos cotas anteriores $nH \le L_n < nH + 1$, y dividiendo entre $n$:

$$
H \;\le\; \frac{L_n}{n} \;<\; H + \frac{1}{n}.
$$

El sobrante de un bit se reparte entre los $n$ símbolos del bloque y se hace tan pequeño como se quiera. Eso es el teorema de Shannon de 1948, el **primer teorema de Shannon** o teorema de codificación de fuente sin ruido (*source coding theorem*).

**Teorema 4.5** (primer teorema de Shannon (codificación de fuente)). Sea una fuente sin memoria con entropía $H$. (1) Para todo $n$ y todo código UD sobre bloques de $n$ símbolos, $L_n / n \ge H$. (2) Para todo $\varepsilon > 0$ existe $n$ y un código prefijo sobre bloques de $n$ símbolos con $L_n / n < H + \varepsilon$: basta $n > 1/\varepsilon$. En palabras: **la entropía es la tasa mínima de compresión sin pérdida, y se puede alcanzar tanto como se quiera.**

La demostración es lo que acabas de leer: (1) es la cota inferior aplicada a $X^n$, y (2) es el código de Shannon para $X^n$ con $n > 1/\varepsilon$. Para una fuente con memoria vale lo mismo con la **tasa de entropía** (*entropy rate*, la entropía por símbolo a largo plazo) del capítulo 2, el límite de $H(X^n)/n$.

*Diagrama: **La franja se estrecha.** Para una moneda con $p = 0{,}9$, la entropía es 0,469 bits. Codificar de a un símbolo gasta 1 bit, más del doble. Con bloques de $n$ símbolos el largo medio por símbolo cae en la franja entre $H$ y $H + 1/n$ (en azul); los puntos verdes son lo que logra de verdad el código de Huffman del capítulo 5 sobre bloques. Con $n = 12$ ya está a 0,001 bits de la entropía. Nunca cruza la línea de $H$ hacia la izquierda.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-diagrama-4))

La cuenta tiene su trampa práctica. Con bloques de $n$ símbolos hay $|\mathcal{X}|^n$ palabras: para 256 bytes y $n = 4$, cuatro mil millones de entradas. Y hay que esperar a que se completen $n$ símbolos antes de emitir nada. El teorema dice que se puede; no dice que sea barato. Por eso el [capítulo 6](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html) es tan importante: un codificador aritmético se comporta como un código de bloque de longitud $n$ = todo el mensaje, sin construir nunca una tabla de bloques.

## Secuencias típicas y la propiedad de equipartición asintótica

Hay otra manera de ver por qué la entropía es el límite, y es la que se generaliza al canal con ruido en el [capítulo 10](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html): contar cuántas secuencias importan de verdad. Imagina una moneda cargada, $p(1) = 0{,}11$, lanzada $n = 1000$ veces. Hay $2^{1000}$ secuencias posibles, pero una que esté llena de unos, o una llena de ceros, casi nunca sale. Lo que sale es una secuencia con **aproximadamente 110 unos**, y de esas hay muchísimas menos. Se llaman *típicas*.

Para decirlo con precisión se usa una observación sencilla. La probabilidad de la secuencia $x^n = (x_1, \dots, x_n)$ es el producto $p(x^n) = \prod_i p(x_i)$, así que su sorpresa por símbolo es un promedio:

$$
-\frac{1}{n}\log_2 p(x^n) = \frac{1}{n}\sum_{i=1}^{n} \bigl(-\log_2 p(x_i)\bigr).
$$

Cada $Y_i = -\log_2 p(X_i)$ es una variable aleatoria, independiente y con la misma distribución, de media $E[Y_i] = H$ (esa es la definición de entropía) y acotada, porque el alfabeto es finito. Por la **ley de los grandes números** (*law of large numbers*: el promedio de muchas repeticiones se acerca a la media; [probabilidad discreta](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html)), el promedio converge a la media. A ese resultado, aplicado a la sorpresa de una secuencia, se le llama **AEP** (*Asymptotic Equipartition Property*, propiedad de equipartición asintótica).

**Teorema 4.6** (propiedad de equipartición asintótica (AEP)). Si $X_1, X_2, \dots$ son independientes con la misma distribución y entropía $H$, entonces $-\frac{1}{n}\log_2 p(X_1, \dots, X_n) \to H$ en probabilidad.

Con eso se define el **conjunto típico** (*typical set*) $A_\varepsilon^{(n)}$: las secuencias cuya sorpresa por símbolo está a menos de $\varepsilon$ de $H$,

$$
A_\varepsilon^{(n)} = \Bigl\{\,x^n :\ \bigl|-\tfrac{1}{n}\log_2 p(x^n) - H\bigr| \le \varepsilon \Bigr\}, \qquad\text{es decir}\qquad 2^{-n(H+\varepsilon)} \le p(x^n) \le 2^{-n(H-\varepsilon)}.
$$

Todas las típicas son (casi) **equiprobables**, de ahí el nombre. Y el conjunto cumple cuatro cosas:

**Teorema 4.7** (propiedades del conjunto típico). Para todo $\varepsilon > 0$: (a) $P\bigl(A_\varepsilon^{(n)}\bigr) > 1 - \varepsilon$ si $n$ es suficientemente grande; (b) $\bigl|A_\varepsilon^{(n)}\bigr| \le 2^{n(H+\varepsilon)}$; (c) $\bigl|A_\varepsilon^{(n)}\bigr| \ge (1-\varepsilon)\,2^{n(H-\varepsilon)}$ si $n$ es suficientemente grande.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#c4-tipico).** (a) Es el AEP: la probabilidad de que el promedio se aleje de $H$ en más de $\varepsilon$ tiende a 0, así que la del conjunto típico tiende a 1. (Con la desigualdad de Chebyshev (*Chebyshev's inequality*) se ve cuánto: si $\sigma^2$ es la varianza de $Y_i$, la probabilidad de salir de $A_\varepsilon^{(n)}$ es a lo sumo $\sigma^2/(n\varepsilon^2)$.)

(b) Cada secuencia típica pesa al menos $2^{-n(H+\varepsilon)}$ y todas juntas pesan a lo sumo 1:

$$
1 \ge \sum_{x^n \in A} p(x^n) \ge |A|\,2^{-n(H+\varepsilon)}.
$$

(c) Cada típica pesa a lo sumo $2^{-n(H-\varepsilon)}$ y, por (a), todas juntas pesan más de $1-\varepsilon$ para $n$ grande:

$$
1 - \varepsilon < P(A) \le |A|\,2^{-n(H-\varepsilon)}. \qquad\blacksquare
$$

∎

Las cifras para la moneda de $p = 0{,}11$ (cuya entropía es $H = 0{,}4999 \approx 0{,}5$) y $\varepsilon = 0{,}1$ muestran qué tan rápido ocurre (se calculan exactamente en la práctica):

| $n$ | probabilidad del conjunto típico | $\log_2 \lvert A \rvert$ | $nH$ | $n$ (las $2^n$ posibles) |
|---|---|---|---|---|
| 50 | 0,635 | 26,8 | 25,0 | 50 |
| 100 | 0,739 | 55,5 | 50,0 | 100 |
| 250 | 0,895 | 142,5 | 125,0 | 250 |
| 500 | 0,982 | 290,7 | 250,0 | 500 |
| 1.000 | 0,9993 | 587,5 | 499,9 | 1.000 |

Con $n = 1000$ las típicas son $2^{587{,}5}$ de $2^{1000}$ posibles (una parte en $2^{412}$) y reúnen el 99,93 % de la probabilidad. Chebyshev, que es pesimista, pide $n \ge 891$ para garantizar el 90 % (con $\sigma^2 = 0{,}8907$, $n \ge \sigma^2/(0{,}1 \cdot 0{,}1^2) = 890{,}7$); en realidad con $n = 250$ ya se pasa de 0,89.

*Diagrama: **El conjunto típico.** A la izquierda, de todas las secuencias posibles, el conjunto típico es una fracción minúscula, pero tiene casi toda la probabilidad; la secuencia individual más probable (todo ceros) ni siquiera está dentro. A la derecha, la fracción de unos que sale al lanzar $n = 10, 100$ y $1000$ veces una moneda con $p = 0{,}11$ se concentra alrededor de $p$, y la franja verde (sorpresa a menos de $\varepsilon = 0{,}1$ de $H$) recoge cada vez más masa.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-diagrama-5))

> **Laboratorio interactivo: Secuencias típicas: lanza monedas cargadas de largo creciente y mira cómo casi toda la probabilidad se concentra en unas 2^(nH) secuencias**
>
> Mueve $p$, el largo $n$ y la tolerancia $\varepsilon$. El laboratorio dibuja, con binomiales exactos, cómo se reparte la probabilidad según la sorpresa por símbolo de la secuencia, marca la franja típica alrededor de $H$ y la compara con 300 secuencias que lanza de verdad. Con $p = 0{,}11$ y $n$ de 10 a 2.000 la masa se aprieta contra la entropía. Con $p = 0{,}5$ todas las secuencias valen lo mismo: no hay nada que comprimir. Lee en la lectura cuántas secuencias típicas hay, qué fracción del total son y cuánto costaría codificar solo esas.
>
> Cada secuencia de largo *n* tiene probabilidad *p*^k(1−*p*)^n−k si trae *k* unos, así que su sorpresa por símbolo solo depende de *k*. «Típica» quiere decir que esa sorpresa cae a menos de ε de la entropía *H*. Los conteos y las probabilidades del conjunto típico son exactos (se suman los binomiales); el naranja sale de lanzar monedas con el generador `mulberry32` y la semilla 42 por omisión. Prueba *p* = 0,50: todas las secuencias son típicas y no se puede comprimir nada.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html#04-lab-2

El AEP da una segunda demostración del teorema de codificación de fuente, y más intuitiva. Se numeran las secuencias típicas, que son a lo sumo $2^{n(H+\varepsilon)}$, y cada una se escribe con $\lceil n(H+\varepsilon) \rceil \le n(H+\varepsilon) + 1$ bits más una marca `0` («típica»). Las demás, que son pocas y raras, se escriben tal cual con $\lceil n \log_2 |\mathcal{X}| \rceil$ bits más una marca `1`. El largo medio es

$$
E[\ell] \le P(A)\bigl(n(H+\varepsilon) + 2\bigr) + P(A^c)\bigl(n\log_2|\mathcal{X}| + 2\bigr) \le n(H+\varepsilon) + \varepsilon\, n\log_2|\mathcal{X}| + 2,
$$

o sea $E[\ell]/n \le H + \varepsilon'$ con $\varepsilon' = \varepsilon + \varepsilon\log_2|\mathcal{X}| + 2/n$, tan pequeño como se quiera. Es un código horrible para usar (hay que numerar $2^{500}$ secuencias) y una prueba hermosa: **la entropía es el logaritmo de cuántas secuencias importan, dividido entre $n$.** Esa lectura, contar mensajes en vez de promediar largos, es la que en el capítulo 10 convierte la capacidad de un canal en cuántas palabras distinguibles caben en él.

### Práctica (en la terminal): Comprueba Kraft, el código de Shannon y las secuencias típicas con kraft.py

Vas a comprobar en tu computador tres cosas del capítulo: la suma de Kraft, el código de Shannon sobre los bytes de `quijote.txt` y el tamaño exacto del conjunto típico. Usa la carpeta `informacion` y el `quijote.txt` del capítulo 1; el script solo usa la biblioteca estándar de Python e importa `frecuencias` y `entropia` del `contar.py` del capítulo 1.

```
# Windows (PowerShell)
Set-Location $HOME\informacion

# macOS y Linux
cd ~/informacion
```

Guarda este programa como `kraft.py` en esa carpeta:

```
"""Capítulo 4: la desigualdad de Kraft, el código de Shannon y las secuencias típicas.

Uso: python kraft.py quijote.txt
"""
import math
import sys

from contar import entropia, frecuencias

def suma_kraft(largos) -> float:
    """Suma de 2^-l. Un código prefijo con esos largos existe si y solo si es <= 1."""
    return sum(2.0 ** -l for l in largos)

def codigo_prefijo(largos):
    """La construcción de la demostración de Kraft: de los largos más cortos a los más largos,
    cada palabra es el siguiente número binario libre. Devuelve una lista de cadenas de bits
    (en el mismo orden que `largos`) o None si la suma de Kraft pasa de 1."""
    if suma_kraft(largos) > 1 + 1e-12:
        return None
    codigos, cod, prev = [None] * len(largos), 0, None
    for i in sorted(range(len(largos)), key=lambda i: largos[i]):
        l = largos[i]
        if prev is not None:
            cod = (cod + 1) << (l - prev)
        prev = l
        codigos[i] = format(cod, "0%db" % l)
    return codigos

def largos_shannon(probs):
    """Código de Shannon: l = ceil(-log2 p). Siempre cumple Kraft y H <= L < H + 1."""
    return [math.ceil(-math.log2(p)) for p in probs]

def conjunto_tipico(p, n, eps):
    """Fuente binaria (1 con probabilidad p), secuencias de largo n. Cuenta, sin enumerarlas,
    las secuencias con |-(1/n) log2 P(x) - H| <= eps. Devuelve (probabilidad, cantidad, H)."""
    h = -p * math.log2(p) - (1 - p) * math.log2(1 - p)
    prob, cantidad = 0.0, 0
    for k in range(n + 1):  # k unos
        sorpresa = -(k * math.log2(p) + (n - k) * math.log2(1 - p)) / n
        if abs(sorpresa - h) <= eps:
            cantidad += math.comb(n, k)
            prob += math.exp(math.lgamma(n + 1) - math.lgamma(k + 1) - math.lgamma(n - k + 1)
                             + k * math.log(p) + (n - k) * math.log(1 - p))
    return prob, cantidad, h

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    frec = frecuencias(datos)
    n = len(datos)
    probs = {s: c / n for s, c in frec.items()}
    H = entropia(frec)

    print("1) Código de Shannon sobre los bytes del libro")
    largos = {s: l for s, l in zip(probs, largos_shannon(probs.values()))}
    media = sum(probs[s] * largos[s] for s in probs)
    print(f"   H0 = {H:.4f}  largo medio = {media:.4f}  (debe estar entre H y H + 1)")
    print(f"   suma de Kraft = {suma_kraft(largos.values()):.4f}  (<= 1: el código existe)")
    print(f"   largos de {min(largos.values())} a {max(largos.values())} bits; un código fijo de 7 bits cubre los {len(frec)} bytes distintos")

    print("\n2) Kraft en pequeño")
    for ls in ([1, 2, 3, 3], [2, 2, 2, 3], [1, 1, 2]):
        print(f"   largos {ls}: suma {suma_kraft(ls)}  código {codigo_prefijo(ls)}")

    print("\n3) Secuencias típicas de una moneda cargada (p = 0.11, eps = 0.1)")
    print("        n   P(conjunto típico)   log2 |típicas|   n*H   n (los 2^n posibles)")
    for m in (10, 50, 100, 250, 500, 1000):
        prob, cuantas, h = conjunto_tipico(0.11, m, 0.1)
        print(f"   {m:5d}   {prob:18.4f}   {math.log2(cuantas):14.2f}   {m * h:5.1f}   {m}")
```

Y ejecútalo:

```
# Windows
py kraft.py quijote.txt

# macOS y Linux
python3 kraft.py quijote.txt
```

**Qué observar:** el bloque 1 imprime $H_0 = 4{,}5271$ y un largo medio de 4,9952 bits por byte (entre $H$ y $H+1$), con suma de Kraft 0,7328 (menor que 1: sobran ramas, el código de Shannon desperdicia presupuesto) y largos de 3 a 22 bits. El bloque 2 muestra que $\{1, 2, 3, 3\}$ suma exactamente 1 y da `0`, `10`, `110`, `111`, mientras que $\{1, 1, 2\}$ suma 1,25 y no tiene código (`None`). El bloque 3 reproduce la tabla del capítulo: con $n = 1000$, $\log_2|A| = 587{,}51$ contra $nH = 499{,}9$ y una probabilidad de 0,9993. Cambia `0.11` por `0.5` y verás que todo el espacio es típico: $\log_2|A| = n$. El código de Shannon de este bloque es el que Huffman va a mejorar en el capítulo 5.

> **En la práctica.** Los códigos prefijo están en todas partes aunque no los llames así. **UTF-8** (*Unicode Transformation Format* de 8 bits, la codificación de texto de casi toda la web, diseñada en 1992 por Ken Thompson y Rob Pike), es un código prefijo de longitud variable: los caracteres de **ASCII** (*American Standard Code for Information Interchange*, el código de 128 caracteres del inglés) usan un byte (`0xxxxxxx`), las vocales con tilde como la «á» usan dos (`110xxxxx 10xxxxxx`: `C3 A1`) y los demás, hasta cuatro. El primer byte dice cuántos siguen, así que se lee sin mirar adelante; por eso las cifras del compresor en bytes y en caracteres difieren en este curso. Los códigos de Huffman de **DEFLATE** (el método de compresión de gzip, ZIP y PNG, que combina búsqueda de repeticiones con Huffman) y de **JPEG** (*Joint Photographic Experts Group*, el formato de fotografías) son prefijo y obedecen Kraft: sus cabeceras solo guardan los largos y el decodificador reconstruye las palabras con la misma construcción de la demostración.

## La idea clave

Ningún código sin pérdida baja de la entropía, porque cada símbolo debe pagar su sorpresa $-\log_2 p$ y los largos de un código decodificable deben caber en el presupuesto de Kraft, $\sum 2^{-\ell} \le 1$. Y codificando por bloques (o, mejor, mensajes enteros) el sobrante de un bit se reparte y se puede llegar tan cerca como se quiera. **Ningún código sin pérdida baja de la entropía, y codificando por bloques se puede llegar tan cerca como se quiera.** El capítulo 5 construye el código óptimo símbolo a símbolo, el de Huffman, y la primera versión real del compresor.

## Pruébate

### Pruébate

- **¿Por qué $\{0, 01, 10\}$ no es unívocamente decodificable y $\{0, 01, 011\}$ sí?**
  Respuesta: En el primero la cadena `010` se puede leer como `0`+`10` o como `01`+`0`. En el segundo, cada palabra empieza en `0` y los unos que siguen son suyos, así que siempre se corta antes del siguiente `0`; solo que hay que mirar un bit adelante, por eso no es prefijo.
- **¿Existe un código prefijo binario con palabras de largos 1, 2, 2 y 3?**
  Respuesta: No: $\tfrac12 + \tfrac14 + \tfrac14 + \tfrac18 = 1{,}125 > 1$. Con $\{1, 2, 3, 3\}$ la suma es 1 y sí existe.
- **En la demostración de McMillan, ¿por qué se eleva $S$ a la potencia $k$ y se hace crecer $k$?**
  Respuesta: Porque cada término de $S^k$ cuenta secuencias de $k$ palabras, y unicidad de la decodificación limita a $2^m$ las secuencias de $m$ bits, lo que acota $S^k$ por algo que crece solo linealmente en $k$. Una cota lineal en $k$ obliga a $S \le 1$, porque si $S > 1$ la potencia $S^k$ crece exponencialmente.
- **Una fuente tiene $p = (0{,}5;\ 0{,}25;\ 0{,}25)$. ¿Qué longitud media alcanza un código prefijo óptimo, y por qué no puede ser menor?**
  Respuesta: Los largos 1, 2, 2 dan $L = 1{,}5$, que es $H$: las probabilidades son potencias de $\tfrac12$ y no hay sobrante. Menor es imposible porque $L \ge H$ con igualdad solo ahí.
- **Una moneda tiene $p = 0{,}99$. ¿Cuántos bits por lanzamiento gasta un código símbolo a símbolo y cuántos pide la entropía? ¿Cómo se acerca?**
  Respuesta: Un código símbolo a símbolo gasta 1 bit; la entropía es 0,081. Codificando bloques de $n$ lanzamientos el sobrante de un bit se reparte entre los $n$: $L_n/n < H + 1/n$.
- **¿Qué es una secuencia típica y por qué la más probable no lo es?**
  Respuesta: Una cuya sorpresa por símbolo está cerca de $H$. La más probable (todo ceros si $p < \tfrac12$) tiene sorpresa $-\log_2(1-p)$, que suele estar lejos de $H$; pesa mucho individualmente, pero son pocas secuencias así y su masa total es despreciable frente a la de las típicas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La desigualdad de Kraft se enunció para alfabetos de código de $D$ símbolos, no solo binarios. ¿Cómo cambia, y qué pasa con el código de Shannon?
   Pista: busca «Kraft inequality D-ary» y «ternary Huffman».
2. Los códigos de Shannon-Fano-Elias asignan a cada símbolo un número dentro de su trozo de $[0,1)$. ¿En qué se parecen a la demostración de Kraft y cuánto se pierden respecto de $H$?
   Pista: busca «Shannon-Fano-Elias coding Cover Thomas».
3. ¿Qué dice el teorema de Shannon-McMillan-Breiman sobre el AEP para fuentes con memoria (ergódicas)?
   Pista: busca «Shannon-McMillan-Breiman theorem entropy rate».
4. Un código es **autosincronizante** si, tras un error o al empezar a leer a la mitad, se recupera solo. ¿Lo son UTF-8 y los códigos de Huffman?
   Pista: busca «self-synchronizing code UTF-8 continuation bytes» y «Huffman synchronization».
5. El «método de los tipos» cuenta las secuencias según su histograma, no según cada símbolo. ¿Qué demuestra de manera más corta que el AEP?
   Pista: busca «method of types Csiszár Körner».

## Para saber más

### Para saber más

- [Shannon, «A Mathematical Theory of Communication» (1948)](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) · el artículo original; el teorema de codificación de fuente y el código de Shannon están en la parte I, en inglés
- [MacKay, Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/) · los capítulos 4 y 5 (el teorema de codificación de fuente y los códigos de símbolos), libro gratuito, en inglés
- [Desigualdad de Kraft-McMillan (Wikipedia)](https://en.wikipedia.org/wiki/Kraft%E2%80%93McMillan_inequality) · el enunciado general, la historia (Kraft 1949, McMillan 1956) y las demostraciones, en inglés
- [Cómo funciona un telco: señales, bits y medios](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html) · de dónde vienen los bits que este curso comprime
