---
titulo: "Códigos correctores: Hamming, códigos lineales y Reed-Solomon"
curso: "Teoría de la información"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Códigos correctores: Hamming, códigos lineales y Reed-Solomon

*El capítulo 10 demostró que existen códigos que cruzan un canal con ruido sin errores si la tasa queda por debajo de la capacidad, pero no construyó ninguno. Este capítulo construye los primeros, con álgebra: Hamming (1950) para corregir un error, los códigos lineales que lo generalizan, la comprobación cíclica que revisa cada trama de una red local y Reed-Solomon, que corrige ráfagas en los discos, los QR y los sistemas de almacenamiento. Al final, el compresor del curso recibe su versión 5: el archivo comprimido cruza un canal con ruido, primero desnudo y después protegido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Detectar y corregir: la distancia de Hamming y las esferas alrededor de cada palabra

El teorema del [capítulo 10](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html) trabaja con bloques largos y códigos sorteados al azar. Para construir uno de verdad hace falta una idea geométrica: **separar las palabras del código lo suficiente para que el ruido no las confunda**. Un código binario de longitud $n$ es un subconjunto $\mathcal{C} \subseteq \{0,1\}^n$. Sus elementos son las **palabras de código** (*codewords*); si llega otra secuencia, delata un error.

**Definición 11.1** (distancia de Hamming y distancia mínima). La **distancia de Hamming** (*Hamming distance*) $d(x,y)$ entre dos secuencias del mismo largo es el número de posiciones en que difieren. La **distancia mínima** de un código es $d = \min_{x\neq y \in \mathcal{C}} d(x,y)$. Un código con $M$ palabras y largo $n$ tiene **tasa** $R = \frac{\log_2 M}{n}$; se escribe $(n,k,d)$ si $M = 2^k$.

> **Imagínalo así.** Imagina que las palabras válidas de un idioma fueran muy pocas y muy distintas entre sí. Si lees «gato» con una letra cambiada, «gaso», sabes que hubo un error (no es una palabra) y, si solo «gato» queda cerca, hasta sabes cuál era. Lo que hace funcionar la corrección es que las palabras válidas estén **lejos unas de otras**. Los idiomas reales son un mal código: «gato» y «pato» difieren en una letra, y un error entre ellas es indetectable. Un buen código se diseña para que eso no pase.

**Teorema 11.2** (detectar y corregir según la distancia). Un código de distancia mínima $d$ puede **detectar** hasta $d-1$ errores y **corregir** hasta $t = \lfloor (d-1)/2 \rfloor$ errores.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-capacidad).** *Detectar.* Si se voltean entre 1 y $d-1$ bits de una palabra, lo recibido está a distancia menor que $d$ de ella, así que no puede ser otra palabra (todas las demás están a distancia al menos $d$): el receptor sabe que algo falló.

*Corregir.* Alrededor de cada palabra $c$ se dibuja la **esfera de Hamming** de radio $t$, $B_t(c) = \{y : d(y,c) \le t\}$. Si $t = \lfloor (d-1)/2\rfloor$, las esferas de dos palabras distintas son disjuntas: si $y$ estuviera en las dos, la desigualdad triangular (que la distancia de Hamming cumple) daría $d(c,c') \le d(c,y) + d(y,c') \le 2t \le d-1 < d$, contradicción. Entonces, si hubo a lo sumo $t$ errores, lo recibido está dentro de la esfera de la palabra enviada y de ninguna otra, y el decodificador de **distancia mínima** (elegir la palabra más cercana) acierta.

∎

*Diagrama: **Distancia y esferas.** A la izquierda, el cubo de las palabras de 3 bits: el código de repetición $\{000, 111\}$ tiene $d = 3$ y las esferas de radio 1 (cada palabra con sus tres vecinas) no se tocan. A la derecha, tres códigos en una línea: con $d=2$ solo se detecta; con $d=3$ las esferas de radio 1 son disjuntas; con $d=5$ lo son las de radio 2.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-diagrama-1))

Tres casos. La **paridad simple** (agregar un bit para que el número de unos sea par) es un código $(n, n-1, 2)$: detecta un error, no lo corrige, y se usa desde los puertos serie hasta las memorias. El **código de repetición** ×3 del capítulo 10 es $(3,1,3)$: corrige uno. Y entre los dos hay un código mucho mejor, que Richard Hamming publicó en 1950 porque su computadora en los Laboratorios Bell se detenía los fines de semana al encontrar un error en una tarjeta perforada y no había nadie para reiniciarla.

## El código de Hamming (7,4) y el síndrome

La repetición ×3 gasta tres bits por bit. Hamming preguntó: ¿se puede corregir un error con mucho menos? Con 4 bits de datos y 3 de paridad se cubren 7 posiciones, y las $2^3 = 8$ respuestas posibles de «qué paridades fallan» alcanzan justo para decir «ningún error» o «el error está en una de las 7 posiciones». Es el código **(7,4)**: tasa $4/7 = 0{,}571$ y distancia 3.

Las posiciones se numeran del 1 al 7. Las **paridades** van en las potencias de 2 (posiciones 1, 2 y 4) y los datos en las demás, como en el curso: $p_1\,p_2\,d_1\,p_3\,d_2\,d_3\,d_4$. Cada paridad vigila las posiciones cuyo número en binario tiene un 1 en su bit:

- $p_1$ (posición 1) vigila las posiciones 1, 3, 5, 7: $\;p_1 = d_1 \oplus d_2 \oplus d_4$.
- $p_2$ (posición 2) vigila 2, 3, 6, 7: $\;p_2 = d_1 \oplus d_3 \oplus d_4$.
- $p_3$ (posición 4) vigila 4, 5, 6, 7: $\;p_3 = d_2 \oplus d_3 \oplus d_4$.

Con los datos `1011`: $p_1 = 1\oplus0\oplus1 = 0$, $p_2 = 1\oplus1\oplus1 = 1$, $p_3 = 0\oplus1\oplus1 = 0$, y la palabra de código es **`0110011`**. Cada círculo del diagrama de Venn de la figura es una de las tres ecuaciones, y cada región es una posición.

*Diagrama: **El Venn del Hamming (7,4).** Tres círculos, tres paridades; siete regiones, siete bits. Cada dato cae en la intersección de dos o tres círculos y cada paridad en uno solo. Con la palabra `0110011` los tres círculos suman un número par de unos. Si se voltea la posición 5, quedan impares exactamente los círculos que la contienen (p1 y p3) y el síndrome `101` dice 5.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-diagrama-2))

La decodificación es lo elegante. El receptor recalcula las tres paridades sobre lo que llegó y arma el **síndrome** (*syndrome*) $s = (s_3\, s_2\, s_1)$, donde $s_j = 1$ si la ecuación $j$ **falla**. Si no hubo errores, $s = 000$. Si hubo un error, ¿qué círculos quedan impares? Justo los que contienen la posición del error. Pero esos círculos, leídos como un número en binario, son **el número de la posición**: por eso las paridades se pusieron en las potencias de 2. Si se voltea la posición 5 de `0110011`, queda `0110111`: fallan $p_1$ y $p_3$, $s = 101 = 5$. Se voltea la posición 5 y listo.

> **Laboratorio interactivo: Hamming (7,4): escribe cuatro bits, voltea uno de los siete y mira cómo el síndrome señala cuál fue**
>
> Cambia los cuatro bits de datos y mira la palabra de siete bits que sale. Después pulsa cualquier bit de la palabra para voltearlo, como haría el ruido: los círculos del diagrama cuyas paridades fallan se pintan de naranja y el síndrome, leído en binario, es el número de la posición culpable. Voltea cada una de las siete posiciones, incluidas las de paridad, y comprueba que siempre acierta. Después voltea **dos** bits: el síndrome apunta a una posición equivocada, el decodificador «corrige» donde no debía y entrega datos erróneos sin avisar. Con $d=3$ se corrige uno y no más.
>
> Las posiciones 1, 2 y 4 llevan paridades: p1 cubre las posiciones 1, 3, 5 y 7; p2 cubre 2, 3, 6 y 7; p3 cubre 4, 5, 6 y 7. El síndrome es (s3 s2 s1): cada s dice si el círculo correspondiente quedó con paridad impar. Leído en binario, es la posición del bit volteado (0 = ningún error). Con un solo error el decodificador siempre acierta; con dos, *cree* corregir y deja el mensaje mal sin avisar. El azar usa `mulberry32` con semilla 42.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-lab-1

Si se agrega un bit de paridad global se obtiene el código **(8,4,4)** de Hamming extendido: corrige uno y **detecta** dos. Con el mismo truco, la memoria con **ECC** (*error-correcting code*, código corrector de errores) de los servidores usa un código extendido (72,64): 64 bits de datos, 8 de comprobación.

## Códigos lineales: matriz generadora, matriz de control y decodificación por síndrome

El Hamming (7,4) es un caso de una familia donde todo se calcula con álgebra lineal sobre el campo de dos elementos, $\mathbb{F}_2 = \{0,1\}$, con suma **XOR** (*exclusive or*, o exclusivo) y producto AND (*y*).

**Definición 11.3** (código lineal). Un código $[n,k]$ **lineal** es un subespacio de dimensión $k$ de $\mathbb{F}_2^n$: la suma de dos palabras de código es otra palabra de código. Tiene $2^k$ palabras. Se describe de dos maneras equivalentes:

- por una **matriz generadora** $G$ de $k \times n$, cuyas filas son una base: $c = d\,G$ para los datos $d \in \mathbb{F}_2^k$;
- por una **matriz de control de paridad** $H$ de $(n-k)\times n$: $c$ es palabra de código si y solo si $H c^{\mathsf T} = 0$. Se cumple $G H^{\mathsf T} = 0$.

Para el (7,4), con el orden $p_1\,p_2\,d_1\,p_3\,d_2\,d_3\,d_4$ del curso:

$$
H = \begin{pmatrix} 1&0&1&0&1&0&1\\ 0&1&1&0&0&1&1\\ 0&0&0&1&1&1&1\end{pmatrix}, \qquad G = \begin{pmatrix} 1&1&1&0&0&0&0\\ 1&0&0&1&1&0&0\\ 0&1&0&1&0&1&0\\ 1&1&0&1&0&0&1\end{pmatrix}.
$$

La columna $j$ de $H$ es el número $j$ escrito en binario (la fila de abajo es el bit más significativo). Cada fila de $G$ es la palabra que sale de un solo dato en uno: la primera, de $d = 1000$. Con $d = 1011$ se suman las filas 1, 3 y 4: $1110000 \oplus 0101010 \oplus 1101001 = 0110011$, la palabra del ejemplo.

Una consecuencia inmediata de la linealidad es que **la distancia mínima es el peso mínimo**: $d(c,c') = \text{peso}(c\oplus c')$ y $c\oplus c'$ es otra palabra, así que $d = \min\{\text{peso}(c) : c \neq 0\}$. En el (7,4) hay 1 palabra de peso 0, 7 de peso 3, 7 de peso 4 y 1 de peso 7, y la distancia es 3. Otra forma de leerla:

**Teorema 11.4** (la distancia mínima desde la matriz de control). La distancia mínima de un código lineal es el menor número de columnas de $H$ que son linealmente dependientes (suman cero).

**Demostración · [Teorema 11.4](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-dmin).** Una palabra $c$ de peso $w$ con unos en las posiciones $j_1,\ldots,j_w$ cumple $Hc^{\mathsf T} = 0$ si y solo si $h_{j_1} \oplus \cdots \oplus h_{j_w} = 0$, con $h_j$ la columna $j$. Entonces hay una palabra de peso $w$ exactamente cuando hay $w$ columnas que suman cero, y la distancia es el menor $w$ para el que eso ocurre.

∎

Esto explica los códigos de Hamming. Si las columnas de $H$ son **todos los vectores no nulos** de $r$ bits (hay $2^r - 1$, las posiciones $1,\ldots, 2^r-1$), ninguna columna es cero (no hay palabra de peso 1) y no hay dos iguales (no hay de peso 2), pero $h_1\oplus h_2\oplus h_3 = 0$ (peso 3): $d = 3$. Se obtiene un código $[2^r-1,\ 2^r-1-r,\ 3]$ para cada $r$: (7,4), (15,11), (31,26), (63,57), (127,120)… Su tasa sube hacia 1 con $r$, y todos corrigen un error por bloque.

La decodificación se llama **por síndrome**. Si se envía $c$ y llega $y = c \oplus e$, con $e$ el patrón de errores, el síndrome es

$$
s = H y^{\mathsf T} = H c^{\mathsf T} \oplus H e^{\mathsf T} = H e^{\mathsf T}.
$$

**No depende de la palabra enviada, solo del error.** Como hay $2^{n-k}$ síndromes posibles, la receta general es: guardar, para cada síndrome, el patrón de error de menor peso que lo produce (el **líder de la clase**, *coset leader*) y restárselo a lo recibido. Para un código de Hamming, el líder del síndrome $s \ne 0$ es el vector con un solo uno en la posición cuya columna de $H$ es $s$; con las columnas ordenadas como números binarios, esa columna es el número $s$, y de ahí sale la regla «el síndrome es la posición».

**Teorema 11.5** (decodificación del Hamming (7,4)). Con a lo sumo un error en la palabra recibida, el síndrome vale 0 si no hubo error y, si lo hubo, es el número (en binario) de la posición volteada.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-sindrome).** Si ocurrió un único error en la posición $j$, $e$ es el vector con un 1 en $j$ y $H e^{\mathsf T} = h_j$, que es el número $j$ en binario. Entonces $s = j$. Todo síndrome distinto de cero lo produce exactamente un patrón de peso 1, y el síndrome cero, el de peso 0: los $1 + 7 = 8$ síndromes están cubiertos por patrones de a lo sumo un error. Corregir es voltear la posición $s$.

∎

## Las cotas: de Hamming (códigos perfectos), de Singleton y de Gilbert-Varshamov

¿Qué tan bueno puede ser un código? Tres cotas lo acotan, dos por arriba y una por abajo, y cada una tiene una demostración corta. Sea $V(n,t) = \sum_{i=0}^{t}\binom{n}{i}$ el volumen de una esfera de radio $t$.

**Teorema 11.6** (cota de Hamming (empaquetado de esferas)). Un código binario de largo $n$ que corrige $t$ errores tiene $M \le \dfrac{2^n}{V(n,t)}$ palabras.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-hamming).** Las esferas de radio $t$ alrededor de las $M$ palabras son disjuntas (teorema de la sección 1) y cada una contiene $V(n,t)$ secuencias. Juntas no pueden pasar de las $2^n$ secuencias que existen: $M\,V(n,t) \le 2^n$.

∎

Cuando hay igualdad, las esferas llenan **todo** el espacio sin dejar huecos y el código se llama **perfecto**. El Hamming (7,4) lo es: $16\cdot V(7,1) = 16\cdot 8 = 128 = 2^7$. También lo son todos los de Hamming (en el (15,11): $2^{11}\cdot 16 = 2^{15}$), el de repetición de largo impar y el **código de Golay** $(23,12,7)$ de 1949, que corrige tres errores: $2^{12}\cdot(1 + 23 + 253 + 1771) = 2^{12}\cdot 2^{11} = 2^{23}$. Se sabe, por van Lint (1971) y Tietäväinen (1973), que no hay más códigos perfectos binarios que esos. Un código perfecto no tiene síndromes desperdiciados: cada uno corresponde a un patrón de error corregible. Es el decodificador sin sobras.

**Teorema 11.7** (cota de Singleton). Un código de largo $n$ y distancia mínima $d$ sobre un alfabeto de $q$ símbolos tiene $M \le q^{\,n-d+1}$ palabras; si es lineal $[n,k,d]$, $k \le n - d + 1$.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-singleton).** Borra las últimas $d-1$ posiciones de cada palabra. Dos palabras distintas difieren en al menos $d$ posiciones, así que después de borrar $d-1$ siguen difiriendo en al menos una: las palabras acortadas son todas distintas. Pero las acortadas son secuencias de largo $n-d+1$, y solo hay $q^{n-d+1}$. Por tanto $M \le q^{n-d+1}$. $\square$

∎

Los códigos que alcanzan la igualdad, $k = n-d+1$, se llaman **MDS** (*maximum distance separable*, de distancia máxima separable). Para códigos binarios son triviales; el mejor ejemplo son los Reed-Solomon de la sección 6, que operan sobre alfabetos grandes.

Por debajo, la cota de existencia, que dice que los buenos códigos **sí están**:

**Teorema 11.8** (cota de Gilbert-Varshamov (versión lineal)). Si $V(n-1,\,d-2) < 2^{\,n-k}$, existe un código lineal binario $[n,k]$ con distancia mínima al menos $d$.

**Demostración · [Teorema 11.8](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-gv).** Por el teorema de la distancia mínima, basta construir una matriz $H$ de $(n-k)\times n$ en la que **cualesquiera $d-1$ columnas** sean linealmente independientes. Se eligen las columnas una por una. Cuando ya hay $i < n$ columnas elegidas, la siguiente solo tiene que evitar las sumas de $d-2$ o menos de ellas (de lo contrario aparecería una dependencia entre $d-1$ columnas): hay a lo sumo $\sum_{j=0}^{d-2}\binom{i}{j} = V(i, d-2) \le V(n-1,d-2)$ vectores prohibidos. Si ese número es menor que $2^{n-k}$, que son todos los vectores de $n-k$ bits, queda uno permitido y se puede seguir hasta $i = n$.

∎

La demostración no construye nada eficiente, pero afirma que hay códigos lineales con $R \ge 1 - h(\delta)$ para $\delta = d/n$ cuando $n$ es grande. Compárala con la de Hamming, $R \le 1 - h(\delta/2)$: entre las dos vive todo código posible, y hasta hoy nadie sabe cuál es la verdad. La de Singleton es muy generosa para binarios y justa para alfabetos grandes.

*Diagrama: **Tasa contra distancia relativa para códigos binarios largos.** Los códigos que existen caben entre la curva de Gilbert-Varshamov (abajo: existen) y la de Hamming (arriba: no pueden pasar). La recta de Singleton queda aún más arriba para binarios. Se marca el Reed-Solomon (255,223), que sobre bytes sí toca la cota de Singleton. Los códigos cortos, como el Hamming (7,4) ($\delta = 3/7$, $R = 0{,}57$), no se marcan: las curvas son asintóticas (largo que tiende a infinito) y a largo fijo un código puede quedar muy por encima de la cota de Hamming de la figura, que en $\delta = 3/7$ vale apenas 0,25. Que un código corto sea perfecto se juzga con la fórmula exacta del texto, no con esta curva.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-diagrama-3))

Un ejemplo: para largo 23 y distancia 7 garantiza $k \ge 7$, y el código de Golay logra $k = 12$.

## Códigos cíclicos y la comprobación de redundancia cíclica como código de detección (su uso en las tramas está en Redes de computadoras)

Para detectar errores en cada trama de **Ethernet** (la tecnología de las redes locales cableadas) no se usa una matriz de $H$ de varios miles de columnas: se usa un código **cíclico**, que se codifica y comprueba con un registro de desplazamiento. Un código es **cíclico** (*cyclic code*) si el desplazamiento circular de cualquier palabra es otra palabra. La clave es escribir las palabras como polinomios: $c = (c_0,\ldots,c_{n-1}) \leftrightarrow c(x) = c_0 + c_1 x + \cdots + c_{n-1}x^{n-1}$ con coeficientes en $\mathbb{F}_2$. Desplazar una posición equivale a multiplicar por $x$ módulo $x^n - 1$.

**Teorema 11.9** (los códigos cíclicos son múltiplos de un generador). En un código cíclico lineal no trivial existe un único polinomio $g(x)$ mónico de grado mínimo $r = n - k$; el código son exactamente los múltiplos de $g(x)$ de grado menor que $n$, y $g(x)$ divide a $x^n - 1$.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-ciclico).** Si $c(x)$ es palabra, también lo es $x\,c(x) \bmod (x^n-1)$ y, sumando, cualquier múltiplo $a(x)c(x)$: el código es un ideal. Sea $g$ la palabra no nula de menor grado $r$ (única, porque la diferencia de dos de ese grado tendría grado menor). Toda palabra $c$ se escribe $c = q g + \rho$ con $\deg\rho < r$; como $\rho = c - qg$ es palabra y $r$ es el mínimo, $\rho = 0$. Así $c$ es múltiplo de $g$. Finalmente, $x^n - 1 = q g + \rho$ con $\rho = (x^n-1) \bmod g$, y $\rho$ es palabra (es un múltiplo de $g$ módulo $x^n - 1$), de grado menor que $r$, luego $\rho = 0$ y $g \mid x^n-1$.

∎

Sobre $\mathbb{F}_2$, $x^7 - 1 = (x+1)(x^3+x+1)(x^3+x^2+1)$, y con $g(x) = x^3 + x + 1$ se obtiene un código cíclico $(7,4)$ con 16 palabras de peso mínimo 3: **un Hamming (7,4)** escondido, escrito con otras posiciones. Los códigos de Hamming son cíclicos.

**El CRC** (*cyclic redundancy check*, comprobación de redundancia cíclica; Peterson y Brown, 1961) usa la misma idea para **detectar**. Alicia toma el mensaje $m(x)$, lo desplaza $r$ lugares ($x^r m(x)$) y calcula el resto de dividirlo entre $g(x)$; el resto es el CRC, de $r$ bits, y lo pega al final. La palabra $c(x) = x^r m(x) + \big(x^r m(x) \bmod g\big)$ es múltiplo de $g$. Beto divide lo que recibe entre $g$: resto cero, todo bien; resto distinto de cero, hubo un error. Como la división es sobre $\mathbb{F}_2$, no hay acarreos: cada resta es un XOR.

Un ejemplo con $g(x) = x^3 + x + 1$, es decir `1011`, y el mensaje `1101`. Se calcula el resto de `1101000` entre `1011`, restando (con XOR) el divisor debajo de cada 1 inicial:

*Diagrama: **Un CRC de 3 bits a mano.** El mensaje `1101` se completa con tres ceros. Cada paso alinea el divisor `1011` con el primer 1 y lo suma con XOR. Después de cuatro pasos el resto es `001`, y la palabra enviada es `1101001`. El receptor repite la división sobre la palabra recibida: el resto cero indica que no se detectó error. Este es, además, el algoritmo de un registro de desplazamiento con una compuerta XOR por cada término de $g(x)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-diagrama-4))

¿Qué errores detecta? Sea $e(x)$ el polinomio de errores: lo recibido es $c(x) + e(x)$ y el resto es el de $e(x)$ entre $g(x)$, así que **un error pasa inadvertido si y solo si $g$ divide a $e$**. Eso da la teoría completa de qué se detecta:

- **Un bit.** $e = x^i$ no es múltiplo de $g$ si $g$ tiene dos o más términos.
- **Una ráfaga** (*burst*) **de largo $\le r$.** $e(x) = x^i b(x)$ con $\deg b < r$ y $b(0) = 1$. Si $g(0) = 1$, $g$ no comparte factores con $x^i$; entonces $g \mid e$ implicaría $g \mid b$, imposible porque $b \ne 0$ tiene grado menor que $g$. **Se detectan todas las ráfagas de hasta $r$ bits.** Las de largo exactamente $r+1$ fallan solo si $b = g$ (probabilidad $2^{-(r-1)}$) y las más largas, con probabilidad $2^{-r}$.
- **Cantidad impar de errores**, si $g$ es múltiplo de $x+1$ (porque entonces $g(1)=0$, y todo múltiplo de $g$ tiene un número par de términos).

Para Ethernet, $r = 32$ y $g(x) = x^{32}+x^{26}+x^{23}+x^{22}+x^{16}+x^{12}+x^{11}+x^{10}+x^8+x^7+x^5+x^4+x^2+x+1$, que en hexadecimal sin el término $x^{32}$ es `0x04C11DB7`. Detecta toda ráfaga de hasta 32 bits y deja pasar un error aleatorio largo con probabilidad $2^{-32} \approx 2{,}3\cdot10^{-10}$. Cómo lo usa la capa de enlace (cada trama lleva su **FCS** (*frame check sequence*, secuencia de verificación de la trama) y se descarta si no cuadra) está en [Redes de computadoras, capítulo 3](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html). El mismo polinomio revisa los archivos ZIP y las imágenes PNG (*Portable Network Graphics*).

### Práctica (en la terminal): Comprueba con Python que el CRC-32 detecta todas las ráfagas cortas y que es lineal

Vas a usar el CRC-32 que trae Python en el módulo `zlib` (el mismo polinomio de Ethernet) para probar sus propiedades con un mensaje corto. Solo usa la biblioteca estándar. Guarda este programa como `crc.py` en la carpeta `informacion`:

```
"""crc.py: el CRC-32 detecta todo error de una ráfaga corta (capítulo 11)."""
import random
import zlib

mensaje = b"ABRACADABRA"
crc = zlib.crc32(mensaje)
print(f"CRC-32 de {mensaje.decode()}: {crc:08x}")
print(f"CRC-32 de 123456789 (valor de referencia): {zlib.crc32(b'123456789'):08x}")

def voltear(datos: bytes, bits: list) -> bytes:
    d = bytearray(datos)
    for b in bits:
        d[b // 8] ^= 1 << (b % 8)
    return bytes(d)

n = 8 * len(mensaje)
malos = sum(zlib.crc32(voltear(mensaje, [i])) == crc for i in range(n))
print(f"errores de 1 bit sin detectar: {malos} de {n}")

azar = random.Random(42)
sin_detectar = 0
for _ in range(100_000):
    largo = azar.randint(2, 32)  # una ráfaga: primero y último bit dañados, el resto al azar
    patron = [1] + [azar.randint(0, 1) for _ in range(largo - 2)] + [1]
    inicio = azar.randint(0, n - largo)
    bits = [inicio + i for i, b in enumerate(patron) if b]
    sin_detectar += zlib.crc32(voltear(mensaje, bits)) == crc
print(f"ráfagas de hasta 32 bits sin detectar: {sin_detectar} de 100000")

# El CRC es lineal (afín): crc(a) ^ crc(b) ^ crc(ceros) == crc(a ^ b)
a, b = b"ABRACADABRA", b"abracadabra"
ceros = bytes(len(a))
xor = bytes(x ^ y for x, y in zip(a, b))
print("linealidad:", zlib.crc32(a) ^ zlib.crc32(b) ^ zlib.crc32(ceros) == zlib.crc32(xor))

# Dos errores cualesquiera: el CRC-32 detecta todo error doble en mensajes cortos (hasta unos 91.000 bits).
sin_detectar = 0
for _ in range(200_000):
    i, j = azar.sample(range(n), 2)
    sin_detectar += zlib.crc32(voltear(mensaje, [i, j])) == crc
print(f"errores de 2 bits sin detectar: {sin_detectar} de 200000")
```

Actívalo y ejecútalo:

```
# Windows
cd $HOME\informacion
.venv\Scripts\activate
python crc.py

# macOS y Linux
cd ~/informacion
source .venv/bin/activate
python3 crc.py
```

**Qué observar:** el CRC-32 de `123456789` es `cbf43926`, el valor de referencia que usan todas las implementaciones (el de `ABRACADABRA` es `9ae96b5f`). Los 88 errores de un bit se detectan (0 sin detectar), y también las 100.000 ráfagas de hasta 32 bits y las 200.000 parejas de errores: ninguno pasa, lo que confirma la demostración (que se le escape una ráfaga larga cuesta una probabilidad de uno en 4.300 millones: no esperes verlo). La línea `linealidad: True` es la propiedad del capítulo: el CRC de un XOR de mensajes es el XOR de los CRC (con el ajuste del CRC de ceros por el valor inicial), porque el CRC es un resto de división entre un polinomio, una operación lineal sobre $\mathbb{F}_2$.

## Campos finitos en lo justo y Reed-Solomon: corregir ráfagas en CD, QR y discos

Los códigos binarios corrigen bits sueltos. Pero los errores reales llegan en **ráfagas**: un rayón en un CD borra miles de bits seguidos, una mancha en un **QR** (*Quick Response*, respuesta rápida) tapa un cuadrado, un sector de disco falla entero. Para ellos conviene un código que trate **bytes** como símbolos: un byte con 8 bits dañados cuenta como un solo error. Eso es Reed-Solomon (Irving Reed y Gustave Solomon, 1960), y necesita aritmética sobre bytes con suma, resta, producto y división, es decir, un **campo finito** (*finite field*).

**Campos finitos en lo justo.** Un campo es un conjunto con suma, resta, producto y división (menos por cero) que se portan como los números racionales. Hay uno de $p$ elementos para cada primo $p$ (los enteros módulo $p$) y, más en general, uno de $q = p^m$ elementos, único salvo renombrar elementos, que se escribe $\mathrm{GF}(q)$ (por Évariste Galois, *Galois field*). Para $q = 2^m$ los elementos son polinomios de grado menor que $m$ con coeficientes en $\mathbb{F}_2$; se suman con XOR y se multiplican módulo un polinomio irreducible. Un ejemplo pequeño, $\mathrm{GF}(8)$ con $x^3+x+1$: sea $\alpha$ la clase de $x$. Entonces $\alpha^3 = \alpha + 1$ y las potencias $\alpha^0,\ldots,\alpha^6$ recorren los siete elementos no nulos ($\alpha^7 = 1$). Multiplicar es sumar exponentes ($\alpha^5\cdot\alpha^4 = \alpha^9 = \alpha^2$) y por eso las implementaciones usan tablas de logaritmos. El campo de los bytes es $\mathrm{GF}(256)$ con el polinomio $x^8+x^4+x^3+x^2+1$ (`0x11D`), el de los códigos QR y de los arreglos de discos redundantes de Linux (**AES**, *Advanced Encryption Standard*, que ya vimos en Criptografía, usa otro, `0x11B`).

**Reed-Solomon.** Se tienen $n$ puntos distintos $a_1,\ldots,a_n$ del campo ($n\le q$) y un mensaje de $k$ símbolos que se toma como los coeficientes de un polinomio $f(x)$ de grado menor que $k$. La palabra de código es la lista de sus valores: $c = \big(f(a_1), \ldots, f(a_n)\big)$. (Es la versión de «evaluación»; los estándares usan la equivalente que fija $f$ por sus raíces.)

**Teorema 11.10** (Reed-Solomon es MDS). El código de Reed-Solomon $(n,k)$ sobre $\mathrm{GF}(q)$ tiene distancia mínima $d = n - k + 1$: alcanza la cota de Singleton y corrige $t = \lfloor (n-k)/2 \rfloor$ símbolos.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#c11-rs).** Un polinomio no nulo de grado menor que $k$ tiene a lo sumo $k-1$ raíces. Dos palabras distintas son las evaluaciones de $f\neq f'$; su diferencia $f - f'$ es un polinomio no nulo de grado menor que $k$, así que se anula en a lo sumo $k-1$ de los $n$ puntos: las palabras coinciden en a lo sumo $k-1$ posiciones y difieren en al menos $n-k+1$. Esto da $d \ge n-k+1$, y la cota de Singleton da $d \le n-k+1$. $\square$

∎

**Corregir.** Con $t$ errores hay que encontrar $f$ a partir de una lista $r_i$ donde $t$ valores están mal. El método de Berlekamp-Welch lo plantea como álgebra lineal: busca un polinomio $E(x)$ mónico de grado $t$ (el **localizador de errores**: se anula donde hay errores) y un polinomio $Q(x)$ de grado menor que $t+k$ tales que $Q(a_i) = r_i\,E(a_i)$ para todo $i$. La ecuación es **cierta** si $Q = f\cdot E$, porque donde $r_i = f(a_i)$ vale por definición y donde $r_i \neq f(a_i)$ vale porque $E(a_i)=0$. Son $2t+k \le n$ incógnitas y $n$ ecuaciones lineales, y cualquier solución cumple $Q/E = f$ (la diferencia $Q_1 E_2 - Q_2 E_1$ tiene grado menor que $2t + k \le n$ y se anula en $n$ puntos, luego es cero). Un ejemplo mínimo en $\mathrm{GF}(5)$: $k=2$, $n=4$, $t=1$. El mensaje $(2,3)$ es $f(x) = 2+3x$ y la palabra es $(f(0),f(1),f(2),f(3)) = (2,0,3,1)$. Si llega $(2,0,4,1)$ (error en $x=2$), $E(x) = x-2$ y $Q(x) = 3x^2+x+1$ cumplen las cuatro ecuaciones, y $Q/E = 3x+2 = f$ (mod 5), con lo que se recupera el mensaje. Los decodificadores reales, como los del laboratorio de esta sección, usan el algoritmo de Berlekamp-Massey (1968-1969) para hallar $E$ en tiempo cuadrático, evalúan sus raíces (búsqueda de Chien) y calculan el valor de cada error (fórmula de Forney). Cuando se **sabe** dónde están los símbolos malos (los borrados, como en el canal de borrado del capítulo 10) alcanza con $n - k$ de ellos: la capacidad es $e$ errores y $s$ borrados siempre que $2e + s \le n-k$.

*Diagrama: **Por qué Reed-Solomon y el intercalado corrigen ráfagas.** Arriba, cuatro palabras transmitidas una tras otra: una ráfaga de cuatro símbolos cae casi toda en una sola palabra y la desborda. Abajo, las mismas palabras intercaladas: la misma ráfaga reparte un símbolo dañado por palabra y cada una lo corrige.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-diagrama-5))

Dónde vive Reed-Solomon:

- **CD.** El disco compacto usa **CIRC** (*Cross-Interleaved Reed-Solomon Coding*): dos códigos sobre bytes, (32,28) y (28,24), con intercalado. Corrige ráfagas de unos 4.000 bits (2,5 mm de pista) y disimula las de hasta 12.000.
- **Códigos QR.** Cada QR guarda su texto y, junto a él, símbolos de Reed-Solomon sobre $\mathrm{GF}(256)$. El estándar **ISO/IEC** 18004 (*International Organization for Standardization / International Electrotechnical Commission*) define cuatro niveles: **L**, **M**, **Q** y **H**, que pueden recuperar nominalmente el 7 %, 15 %, 25 % y 30 % de las palabras del símbolo. Un QR de versión 2 tiene 44 palabras de 8 bits; con el nivel H son 16 de datos y 28 de corrección, que corrigen hasta 14 palabras dañadas ($14/44 = 31{,}8\ \%$; los porcentajes de L, M, Q y H son aproximados y varían con la versión).
- **Almacenamiento.** **RAID** 6 (*Redundant Array of Independent Disks*, conjunto redundante de discos independientes) y el borrado codificado (*erasure coding*) guardan bloques de paridad que son símbolos de Reed-Solomon: con dos de paridad se sobrevive a la caída de dos discos.

> **Laboratorio interactivo: Un código QR que se ensucia: tapa una parte creciente y mira hasta dónde Reed-Solomon lo recupera según el nivel de corrección**
>
> El laboratorio genera un QR verdadero de versión 2 (puedes cambiar el texto) con un codificador Reed-Solomon sobre $\mathrm{GF}(256)$ y lo lee con un decodificador Reed-Solomon propio. Elige el nivel (L, M, Q, H), una esquina o el centro, y agranda el cuadrado que lo tapa: los módulos tapados se leen al azar, la fila de abajo pinta de naranja las palabras de código dañadas y el laboratorio dice si el mensaje se recupera. Compara los cuatro niveles con la tapa del mismo tamaño y mira que el límite real depende de cuántas palabras toca la mancha, no del área: los módulos de una palabra están repartidos por el código. Tapa también un patrón de búsqueda (un cuadro grande de una esquina) y comprueba que ahí un teléfono ni siquiera encontraría el código.
>
> El código es un QR real de versión 2 (25 × 25 módulos), en modo byte y con una sola tanda de Reed-Solomon sobre GF(256). La mancha es un cuadrado: sus módulos se leen con valores al azar (semilla 42; cambia con «Otra semilla»), y el decodificador de Reed-Solomon del laboratorio, con síndromes, Berlekamp-Massey, Chien y Forney, intenta recuperar el texto. Con el 0 % el código no tiene daño. Una palabra cuenta como dañada si al menos uno de sus bits quedó distinto. La tabla da la cifra teórica ⌊ecc/2⌋: con posiciones desconocidas, un código con *ecc* palabras de corrección arregla hasta la mitad. El estándar anuncia 7, 15, 25 y 30 %, porcentajes aproximados que varían con la versión. Si la mancha cubre más de la cuarta parte de un patrón de búsqueda (las tres esquinas), se avisa: un teléfono ni siquiera encontraría el código, aunque la matemática de Reed-Solomon todavía alcance. Ningún dato sale de tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-lab-2

### Práctica (en el navegador): Genera un QR en los cuatro niveles de corrección, tápale una esquina y léelo con el teléfono

Vas a usar el servicio público y gratuito de [goqr.me](https://goqr.me/api/) (sin registro) para crear el mismo QR con los niveles L, M, Q y H. Abre las cuatro direcciones, una en cada pestaña; cada una muestra una imagen PNG con un código que apunta a la página del curso:

```
https://api.qrserver.com/v1/create-qr-code/?data=https%3A%2F%2Faaramirez.github.io%2Fteoria-de-la-informacion%2F&ecc=L&size=500x500&margin=20
https://api.qrserver.com/v1/create-qr-code/?data=https%3A%2F%2Faaramirez.github.io%2Fteoria-de-la-informacion%2F&ecc=M&size=500x500&margin=20
https://api.qrserver.com/v1/create-qr-code/?data=https%3A%2F%2Faaramirez.github.io%2Fteoria-de-la-informacion%2F&ecc=Q&size=500x500&margin=20
https://api.qrserver.com/v1/create-qr-code/?data=https%3A%2F%2Faaramirez.github.io%2Fteoria-de-la-informacion%2F&ecc=H&size=500x500&margin=20
```

1. Cuenta los módulos de cada uno: a mayor nivel, el servicio escoge una versión más grande (más módulos), porque necesita sitio para más símbolos de corrección.
2. En el computador, lee cada código con la cámara de tu teléfono para comprobar que dice lo mismo.
3. Con un papel (o la mano) tapa la **esquina inferior derecha**, la que no tiene el cuadro grande de búsqueda, con un cuadrado que crece poco a poco. Anota hasta qué fracción del código puedes tapar y todavía leerlo, en cada nivel.
4. Repite tapando una de las otras tres esquinas, o el centro.

Sin servicio externo, `pip install qrcode` permite elegir el nivel con `qrcode.constants.ERROR_CORRECT_L`, `_M`, `_Q` y `_H`.

**Qué observar:** el límite crece con el nivel. En mis pruebas con un decodificador de OpenCV y este mismo texto, un cuadrado en la esquina inferior derecha deja de leerse alrededor del 8 % del área en el nivel L, el 14 % en M, el 20 % en Q y el 25 % en H (tu teléfono, con otras tolerancias, dará cifras parecidas pero no iguales, y por debajo de las nominales 7, 15, 25 y 30 %, porque un cuadrado toca más palabras que su fracción de área). Si tapas una esquina que lleva uno de los tres cuadros de búsqueda, el código **no se lee ni con el nivel H**: Reed-Solomon repara datos, pero el lector necesita primero localizar y orientar el código.

## El compresor protegido, versión 5: el archivo comprimido cruza un canal con ruido

El compresor v2 ([capítulo 6](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html)) deja un archivo de 4,53 bits por byte para el libro: casi sin redundancia. Eso es peligroso. En un código aritmético cada bit depende de todos los anteriores: **un solo bit volteado desincroniza al decodificador y todo lo que sigue sale mal**. La compresión hizo al archivo más pequeño y más frágil, porque ya no sobran bits para equivocarse.

*Diagrama: **El compresor v5.** El texto se comprime a unos 4,53 bits por byte (cerca de $H$), se protege con Hamming (7,4) hasta 7,92 bits por byte, cruza un canal binario simétrico, se corrige y se descomprime. Los dos recuadros de abajo son los dos límites: $H$ dice cuánto se puede achicar el archivo; $C$ dice cuánto hay que agregarle, como mínimo, para que cruce el canal.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/11-codigos-algebraicos.html#11-diagrama-6))

El programa `hamming.py` generaliza el código al Hamming de $r$ bits de paridad (el (7,4) es $r=3$) y usa `aritmetico.py` (v2) y `canal.py` (capítulo 10). Se publica entero:

```
"""hamming.py (capítulo 11): el compresor protegido, versión 5.

El archivo que sale de `aritmetico.py` (v2) cruza un canal binario simétrico (`canal.py`),
primero tal cual y después protegido con un código de Hamming de r bits de paridad:
(7,4) con r = 3, (15,11) con r = 4, (31,26) con r = 5, (127,120) con r = 7.

Uso:
    python hamming.py quijote.txt            # p = 0,0001, r = 3, primeros 100.000 bytes
    python hamming.py quijote.txt 0.0005 4  # p = 0,0005 y Hamming (15,11)
    python hamming.py quijote.txt 0.0001 3 0 # el libro entero (0 = sin recorte; tarda más)
"""
import sys

from aritmetico import comprimir_aritmetico, descomprimir_aritmetico
from canal import bsc, distancia

# --------------------------------------------------------------------------- el código
def parametros(r: int):
    """n = 2^r - 1 posiciones numeradas 1..n; las paridades van en las potencias de 2,
    los datos en las demás: así el síndrome, leído en binario, es la posición del error."""
    n = (1 << r) - 1
    posiciones_datos = [i for i in range(1, n + 1) if i & (i - 1)]
    return n, len(posiciones_datos), posiciones_datos

def bits_de(datos: bytes) -> list:
    return [int(b) for byte in datos for b in format(byte, "08b")]

def bytes_de(bits: list) -> bytes:
    bits = bits + [0] * (-len(bits) % 8)
    return bytes(int("".join(map(str, bits[i:i + 8])), 2) for i in range(0, len(bits), 8))

def codificar(datos: bytes, r: int = 3) -> bytes:
    """Cada k bits de datos se vuelven una palabra de n bits. Si sobran bits, se rellena con ceros."""
    n, k, pos_datos = parametros(r)
    bits = bits_de(datos)
    bits += [0] * (-len(bits) % k)
    salida = []
    for i in range(0, len(bits), k):
        c = [0] * (n + 1)  # c[1..n]
        for pos, bit in zip(pos_datos, bits[i:i + k]):
            c[pos] = bit
        for j in range(r):
            p = 1 << j
            c[p] = sum(c[x] for x in range(1, n + 1) if x & p) & 1
        salida.extend(c[1:])
    return bytes_de(salida)

def decodificar(recibido: bytes, largo: int, r: int = 3):
    """Devuelve (datos, palabras_corregidas). `largo` es el número de bytes de los datos originales
    (en un protocolo real viaja en el encabezado de la trama)."""
    n, k, pos_datos = parametros(r)
    bits = bits_de(recibido)
    bloques = -(-8 * largo // k)
    salida, corregidas = [], 0
    for b in range(bloques):
        c = [0] + bits[b * n:(b + 1) * n]
        sindrome = 0
        for x in range(1, n + 1):
            if c[x]:
                sindrome ^= x
        if sindrome:
            c[sindrome] ^= 1
            corregidas += 1
        salida.extend(c[x] for x in pos_datos)
    return bytes_de(salida[:8 * largo]), corregidas

# --------------------------------------------------------------------------- la prueba
def descomprimir_seguro(paquete: bytes, n_original: int):
    """El receptor conoce el largo original (si no, un encabezado dañado pediría miles de millones
    de símbolos). Devuelve los bytes que logró reconstruir."""
    paquete = n_original.to_bytes(4, "big") + paquete[4:]
    try:
        return descomprimir_aritmetico(paquete)
    except Exception:  # un flujo dañado puede llevar al decodificador a un estado imposible
        return b""

def primer_error(a: bytes, b: bytes) -> int:
    for i, (x, y) in enumerate(zip(a, b)):
        if x != y:
            return i
    return -1 if len(a) == len(b) else min(len(a), len(b))

def informe(original: bytes, recuperado: bytes) -> str:
    n = len(original)
    if recuperado == original:
        return "idéntico al original"
    i = primer_error(original, recuperado)
    iguales = sum(x == y for x, y in zip(original, recuperado))
    return f"distinto: el primer byte malo es el {i} y coinciden {iguales / n:.1%} de los bytes"

if __name__ == "__main__":
    ruta = sys.argv[1] if len(sys.argv) > 1 else "quijote.txt"
    p = float(sys.argv[2]) if len(sys.argv) > 2 else 0.0001
    r = int(sys.argv[3]) if len(sys.argv) > 3 else 3
    recorte = int(sys.argv[4]) if len(sys.argv) > 4 else 100_000
    original = open(ruta, "rb").read()
    if recorte:
        original = original[:recorte]
    n, k, _ = parametros(r)

    paquete = comprimir_aritmetico(original)
    print(f"original: {len(original)} bytes; comprimido (v2): {len(paquete)} bytes = {8 * len(paquete) / len(original):.3f} bits/byte")
    print(f"canal: binario simétrico con p = {p}\n")

    # 1. Sin protección
    recibido = bsc(paquete, p)
    print("sin protección")
    print(f"  bits volteados en el archivo comprimido: {distancia(paquete, recibido)} de {8 * len(paquete)}")
    print("  descomprimido:", informe(original, descomprimir_seguro(recibido, len(original))))

    # 2. Con Hamming (n, k)
    protegido = codificar(paquete, r)
    recibido = bsc(protegido, p)
    datos, corregidas = decodificar(recibido, len(paquete), r)
    print(f"\ncon Hamming ({n},{k}), tasa {k / n:.3f}")
    print(f"  se envían {len(protegido)} bytes = {8 * len(protegido) / len(original):.3f} bits por byte original")
    print(f"  bits volteados por el canal: {distancia(protegido, recibido)} de {8 * len(protegido)}; palabras corregidas: {corregidas}")
    print(f"  bits malos que quedan en el archivo comprimido: {distancia(paquete, datos)}")
    print("  descomprimido:", informe(original, descomprimir_seguro(datos, len(original))))
```

Guárdalo en la carpeta `informacion`, junto a `aritmetico.py`, `contar.py` y `canal.py`.

### Práctica (en la terminal): Manda el libro comprimido por un canal con ruido, con y sin Hamming

Vas a comprimir los primeros 100.000 bytes de `quijote.txt` con la v2 y a mandar el archivo por un canal binario simétrico (*binary symmetric channel*, BSC) con la semilla 42: primero tal cual, luego protegido. Se usa el prefijo del libro para que corra en segundos; con el cuarto argumento en `0` se usa el libro entero (unos minutos).

```
# Windows
cd $HOME\informacion
.venv\Scripts\activate
python hamming.py quijote.txt 0.0001 3
python hamming.py quijote.txt 0.0005 3
python hamming.py quijote.txt 0.0005 4

# macOS y Linux
cd ~/informacion
source .venv/bin/activate
python3 hamming.py quijote.txt 0.0001 3
python3 hamming.py quijote.txt 0.0005 3
python3 hamming.py quijote.txt 0.0005 4
```

**Qué observar:** con $p = 0{,}0001$, el canal voltea 54 de los 452.568 bits del archivo comprimido y **el texto se rompe en el byte 2.068**: de ahí en adelante solo coincide el 5,9 % de los bytes, por casualidad. Con Hamming (7,4) se envían 792.000 bits (7,920 por byte original), el canal voltea 86, el decodificador corrige las 86 palabras y el texto llega **idéntico**. Con $p = 0{,}0005$ el Hamming (7,4) corrige 365 palabras pero deja **un** bit malo: el texto se rompe en el byte 31.154. Con (15,11), más económico (6,172 bits por byte), quedan cinco malos y se rompe en el byte 39.577. Un solo bit sin corregir destruye el archivo; el Hamming reduce los errores en uno o dos órdenes de magnitud pero no los elimina; y cuanto más ruido, más paridad hace falta.

Mira la tabla de lo que cuesta cada protección, para los primeros 100.000 bytes del libro y $p = 0{,}0001$:

| Qué se envía | Bits por byte original | ¿Llega bien? |
|---|---|---|
| Sin comprimir y sin proteger | 8,000 | casi: unas 80 letras cambian de 100.000, pero el texto sigue legible |
| Comprimido (v2) sin proteger | 4,526 | no: se rompe en el byte 2.068 |
| Comprimido y Hamming (7,4) | 7,920 | sí |
| Comprimido y Hamming (15,11) | 6,172 | sí |
| Mínimo posible según Shannon, $4{,}526/C$ con $C = 0{,}9985$ | 4,533 | sí, con un código que no tenemos aún |

La fila de abajo es el mensaje del capítulo: con $p = 0{,}0001$ el canal casi no destruye información (su capacidad es 0,9985 bits por uso), y en teoría bastaría agregar un 0,15 % para cruzarlo sin errores. El Hamming (7,4) agrega un 75 %, y deja el archivo comprimido casi tan grande como el original. Peor: el texto sin comprimir y sin proteger **se lee** aunque el canal voltee 1 bit de cada 10.000 (unas 8 letras de cada 10.000), porque cada error daña una letra. Los sistemas de verdad comprimen **por bloques independientes** (un error daña un bloque y no el resto) y detectan los daños: Ethernet descarta la trama cuyo CRC no cuadra y **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) retransmite el segmento que su suma de verificación delata; o protegen con un código cercano a la capacidad: los del capítulo siguiente.

> **En la práctica.** Los discos, las memorias, los QR, los enlaces satelitales y las tramas de red se protegen con la combinación que este capítulo mostró: un **CRC** para saber si algo llegó mal y un código corrector (Hamming extendido en memorias ECC, Reed-Solomon en discos, QR y almacenamiento, y los códigos del capítulo 12 en Wi-Fi y 5G) para repararlo sin pedirlo de nuevo. Un enlace de ida y vuelta lenta, como un satélite, prefiere corregir; una red local rápida, detectar con CRC y reenviar.

## La idea clave

Un código corrector es un conjunto de palabras separadas por una distancia mínima $d$: con ella se detectan $d-1$ errores y se corrigen $\lfloor (d-1)/2\rfloor$, porque las esferas de ese radio no se tocan. Los códigos lineales lo vuelven álgebra (la distancia es el peso mínimo, el síndrome $He^{\mathsf T}$ no depende de lo enviado), Hamming es el perfecto de un error, el CRC es un código cíclico que se calcula dividiendo polinomios, y Reed-Solomon, con símbolos de un byte, alcanza la cota de Singleton y corrige ráfagas. **Separar las palabras del código lo suficiente: con distancia mínima $d$ se corrigen $\lfloor (d-1)/2\rfloor$ errores.** Pero ninguno de estos códigos se acerca a la capacidad con poco gasto: el capítulo 12 muestra cómo se llegó a ella.

## Pruébate

### Pruébate

- **¿Cuántos errores detecta y cuántos corrige un código de distancia mínima 5?**
  Respuesta: Detecta hasta 4 y corrige hasta 2, porque $\lfloor (5-1)/2\rfloor = 2$.
- **¿Por qué el síndrome de Hamming (7,4) es la posición del error?**
  Respuesta: Porque las columnas de $H$ son los números del 1 al 7 en binario, y un error en la posición $j$ produce el síndrome $He^{\mathsf T}$ igual a la columna $j$, es decir, el número $j$.
- **¿Qué pasa si en el Hamming (7,4) se voltean dos bits?**
  Respuesta: El síndrome es la suma de dos columnas, que es otra columna distinta de las dos, y apunta a una tercera posición: el decodificador la voltea y deja tres errores sin avisar. La distancia 3 corrige un error y no más.
- **Un código de longitud 15 corrige 1 error y tiene $M = 2^{11}$ palabras. ¿Cumple la cota de Hamming con igualdad?**
  Respuesta: $V(15,1) = 16$ y $2^{11}\cdot 16 = 2^{15}$: sí, es perfecto (el Hamming (15,11)).
- **¿Por qué un CRC de 32 bits detecta toda ráfaga de hasta 32 bits?**
  Respuesta: Porque la ráfaga es $x^i b(x)$ con $\deg b<32$, y un generador con término constante no comparte factores con $x^i$; para que dividiera a la ráfaga tendría que dividir a $b$, imposible por grado.
- **¿Qué distancia mínima tiene un Reed-Solomon (255,223) y cuántos bytes corrige?**
  Respuesta: $d = 255-223+1 = 33$, corrige $\lfloor 32/2\rfloor = 16$ bytes (hasta 128 bits dañados, siempre que caigan en 16 bytes).
- **¿Por qué un archivo comprimido sin proteger es frágil frente a un solo bit volteado?**
  Respuesta: Porque el código aritmético (o Huffman) carece de redundancia y de marcas: cada bit decide cómo se interpretan los siguientes, y un error desincroniza al decodificador desde ese punto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los códigos BCH (por Bose, Ray-Chaudhuri y Hocquenghem) y cómo generalizan a Hamming para corregir más de un error?
   Pista: busca «BCH code Bose Ray-Chaudhuri Hocquenghem».
2. ¿Qué relación tienen el código de Golay binario y su extendido (24,12,8) con la teoría de grupos?
   Pista: busca «binary Golay code Mathieu group».
3. ¿Cómo hace el estándar de los QR para repartir los bloques de Reed-Solomon de una versión grande?
   Pista: busca «QR code error correction blocks interleaving ISO 18004».
4. ¿Cómo reducen los códigos de reparación local (*locally repairable codes*, LRC) el costo de reparar un disco caído, frente a Reed-Solomon?
   Pista: busca «locally repairable codes repair bandwidth storage».
5. ¿Qué es la decodificación en lista (*list decoding*) y cómo permite corregir más de $(n-k)/2$ errores en Reed-Solomon?
   Pista: busca «Guruswami Sudan list decoding Reed-Solomon».

## Para saber más

### Para saber más

- [Hamming code (Wikipedia)](https://en.wikipedia.org/wiki/Hamming_code) · la historia y la teoría, en inglés
- [Reed-Solomon (Wikipedia)](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction) · teoría y aplicaciones, en inglés
- [MacKay: Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/book.html) · los capítulos 1, 11 y 13 cubren Hamming, los códigos lineales y las cotas, libro gratuito en inglés
- [Redes de computadoras: enlace y Ethernet](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html) · cómo usa el CRC la capa de enlace
- [Computación cuántica: corrección de errores](https://aaramirez.github.io/computacion-cuantica/11-correccion-de-errores.html) · el código de Steane sale del Hamming (7,4)
