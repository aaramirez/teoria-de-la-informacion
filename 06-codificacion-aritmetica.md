---
titulo: "Codificación aritmética y ANS"
curso: "Teoría de la información"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Codificación aritmética y ANS

*Huffman, en el capítulo 5, llegó a un 0,8 % de la entropía en el libro, pero se queda en 1 bit por símbolo cuando uno domina, porque cada letra paga un número entero de bits. Este capítulo rompe esa regla: el mensaje entero pasa a ser un número dentro de un intervalo, y las letras pagan fracciones de bit. Con eso el compresor llega a su versión 2, un codificador aritmético con modelo adaptativo, y el curso aprende lo más importante de la compresión moderna: separar quien predice las probabilidades (el modelo) de quien las convierte en bits (el codificador).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html.

El material de Computación está en proceso de curado: puede tener errores.

## El mensaje como un subintervalo de [0, 1)

La demostración de Kraft del [capítulo 4](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html) repartía el intervalo $[0, 1)$ entre las **palabras** de un código: una palabra de largo $\ell$ se llevaba un trozo de longitud $2^{-\ell}$. La codificación aritmética (*arithmetic coding*) hace lo mismo con **mensajes enteros**, y los trozos ya no tienen que ser potencias de $\tfrac12$: el trozo de un mensaje mide exactamente su probabilidad.

> **Imagínalo así.** Una biblioteca con un número de entrada para cada libro. Para localizar un libro no se anota su título sino la posición en que se lo encuentra al ir dividiendo la biblioteca: «la mitad de la izquierda, luego el tercio del medio, luego…». Cada paso estrecha el rango de estantes; al final queda un rango tan pequeño que apunta a un solo libro. El mensaje se identifica con la dirección, y las divisiones se hacen proporcionales a lo probable que es cada opción: lo común ocupa un trozo grande y apenas estrecha el rango, lo raro ocupa uno pequeño y lo estrecha mucho.

El procedimiento es este. Se empieza con el intervalo $[0, 1)$ y se reparte entre los símbolos en el orden de la tabla, cada uno con un trozo del ancho de su probabilidad. Para codificar el primer símbolo se queda uno con su trozo, que pasa a ser el intervalo actual. Para el segundo, se vuelve a repartir **ese** intervalo en las mismas proporciones y se elige el trozo del segundo símbolo. Y así hasta el final del mensaje. Con ABRACADABRA, cuyas probabilidades son A $\tfrac{5}{11}$, B $\tfrac{2}{11}$, C $\tfrac{1}{11}$, D $\tfrac{1}{11}$ y R $\tfrac{2}{11}$, repartidas en orden alfabético:

- la A deja $[0;\ 0{,}454545)$, de ancho $\tfrac{5}{11}$;
- la B, dentro de él, deja $[0{,}206612;\ 0{,}289256)$, de ancho $\tfrac{5}{11}\cdot\tfrac{2}{11} = 0{,}082645$;
- la R deja $[0{,}274230;\ 0{,}289256)$;
- la segunda A deja $[0{,}274230;\ 0{,}281060)$…

*Diagrama: **El intervalo que se encoge.** Cada franja es el intervalo actual ampliado al ancho completo y dividido en cinco partes proporcionales a las probabilidades, en el orden A, B, C, D, R. Se elige la parte de la letra del mensaje (en azul) y se pasa a la franja siguiente: un trapecio lleva ese trozo a toda la anchura. A la derecha, el ancho en cada paso y su equivalente en bits de sorpresa.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-diagrama-1))

Tras las once letras, el ancho del intervalo es el producto de todas las probabilidades, $\prod p = \tfrac{5^5 \cdot 2^2 \cdot 2^2 \cdot 1 \cdot 1}{11^{11}} = 1{,}7525\cdot10^{-7}$, y su sorpresa $-\log_2$ vale 22,44 bits: la suma de las sorpresas de las letras. El intervalo final es $[0{,}27878865;\ 0{,}27878883)$. Cualquier número dentro de él **identifica el mensaje**. Para enviarlo basta escoger un número binario corto que caiga dentro, y esa es la compresión.

**¿Cuántos bits?** Un número de $k$ bits es de la forma $m/2^k$ y ocupa en realidad el intervalo $[m/2^k,\ (m+1)/2^k)$ de ancho $2^{-k}$, por si el decodificador sigue leyendo ceros. Hay que escoger $k$ de modo que algún intervalo de esa forma quepa dentro del del mensaje, de ancho $w$. Con $k = \lceil -\log_2 w \rceil + 1$ la cuadrícula tiene paso $2^{-k} \le w/2$, así que siempre cae un punto de ella dentro del intervalo (y su trozo, de ancho $2^{-k}$, no se sale). Para ABRACADABRA, $k = \lceil 22{,}44 \rceil + 1 = 24$ y la palabra es `010001110101111010110010` (en este caso concreto un bit menos bastaba). Compárese con los 23 de Huffman: Huffman ganó por un bit (23 contra 24), pero eso se arregla con más texto, como se verá.

**Decodificar** es la misma operación al revés. El receptor tiene el número, por ejemplo $0{,}2788$, y la misma tabla. Ve en qué trozo de $[0, 1)$ cae: está en $[0;\ 0{,}4545)$, la A. Reescala (resta el inicio del trozo y divide entre su ancho): $0{,}2788 / 0{,}4545 = 0{,}6134$, que cae en $[0{,}4545;\ 0{,}6364)$, la B. Reescala otra vez: $(0{,}6134 - 0{,}4545)/0{,}1818 = 0{,}874$, que cae en la R. Y así hasta decodificar todas las letras. Hay que saber cuándo parar: los scripts guardan el largo del mensaje al principio (4 bytes), y otros formatos usan un símbolo especial de fin.

**De dónde viene.** La idea de usar un intervalo como código se atribuye a Peter Elias, que no la publicó: la cita como suya el libro de Abramson (1963) y la desarrolló Jelinek (1968). La versión con enteros de tamaño fijo, la que se puede programar, la dieron por separado Richard Pasco y Jorma Rissanen en 1976, y Witten, Neal y Cleary la popularizaron en 1987.

*Diagrama: **El decodificador paso a paso.** Dos participantes: el receptor, que tiene el número 0,2788, y la tabla de probabilidades. Cada letra son tres movimientos numerados (1 a 3 para la primera, 4 a 6 para la segunda): el receptor pregunta en qué trozo cae el número, la tabla responde con el trozo y la letra, y el receptor reescala, es decir, resta el inicio del trozo y divide entre su ancho; con el resultado empieza la letra siguiente. Las flechas azules son preguntas y las verdes, respuestas; a la derecha se marca qué letra se decodifica en cada tramo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-diagrama-6))

> **Laboratorio interactivo: El intervalo que se encoge: escribe una palabra y mira cada letra estrechar el intervalo, con los bits que ya quedan fijos**
>
> Escribe un texto o pulsa «ABRACADABRA» y avanza letra por letra. Arriba ves $[0, 1)$ con el intervalo actual en naranja; abajo, el mismo intervalo ampliado y dividido en partes proporcionales a las letras, con la siguiente en azul. A un lado, los **bits que ya no cambian**: los que comparten el extremo bajo y el alto. Las cuentas son exactas, con enteros grandes. Al final lee cuántos bits bastan (24 para ABRACADABRA), compáralos con los 23 de Huffman y con la entropía, y prueba con el párrafo del curso: ahí el aritmético queda dentro de 2 bits de $n \cdot H$.
>
> Modelo estático: la probabilidad de cada letra es su frecuencia en el propio texto y los intervalos acumulados siguen el orden de los símbolos (por punto de código). Las cuentas son exactas (números enteros grandes, sin errores de redondeo): la letra con frecuencia *f* de un total *N* deja el ancho multiplicado por *f*/*N*. Los bits fijos son los que comparten el extremo bajo y el alto, y ya no pueden cambiar sin importar lo que venga. Para señalar un punto dentro del intervalo bastan ⌈−log₂ ancho⌉ + 1 bits. No se cuenta la tabla de frecuencias, que el receptor también necesita. Tu texto no sale del navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-lab-1

## Codificar y decodificar con precisión finita: renormalizar el intervalo

La descripción de arriba tiene un problema práctico: el intervalo se hace cada vez más pequeño, y hay que representarlo con muchísima precisión. Para un mensaje de un millón de letras habría que manejar números con millones de dígitos. La solución, de Witten, Neal y Cleary (1987, en *Communications of the ACM*), usa enteros de tamaño fijo y *va soltando bits* a medida que se decide su valor. Ese ajuste se llama **renormalización** (*renormalization*): ampliar el intervalo y soltar los bits que ya no cambian.

Se trabaja con dos enteros de 32 bits, `bajo` y `alto`, que representan el intervalo $[0,\ 1)$ escalado a $[0,\ 2^{32})$ (el límite `alto` es inclusivo). Para cada símbolo el modelo da tres números enteros: el acumulado de los símbolos anteriores `a`, el acumulado hasta él inclusive `b`, y el `total`. El intervalo se estrecha con la misma regla de siempre, solo que con enteros:

```
rango = alto - bajo + 1
alto  = bajo + rango * b // total - 1
bajo  = bajo + rango * a // total
```

Después viene la renormalización, que se repite mientras se pueda:

- Si `alto < MITAD`, el intervalo cae entero en la mitad baja: el primer bit del número final **es un 0**, sin importar lo que siga. Se emite un 0 y se amplía el intervalo al doble (`bajo`, `alto` $\to$ $2\cdot$`bajo`, $2\cdot$`alto` $+ 1$): se ve la mitad baja con una lupa.
- Si `bajo >= MITAD`, cae entero en la mitad alta: se emite un 1, se resta `MITAD` y se amplía.
- Si `bajo >= CUARTO` y `alto < MITAD + CUARTO`, el intervalo cruza el punto medio pero está metido en el cuarto central: todavía **no se sabe** si el próximo bit será 0 o 1, pero se sabe que el siguiente dirá lo contrario. Se amplía alrededor del centro y se anota un **bit pendiente** (*pending bit*, un bit por decidir). Cuando por fin se decide un bit, se emite seguido de tantos bits opuestos como pendientes haya.

*Diagrama: **Las tres ampliaciones.** El intervalo $[\text{bajo}, \text{alto}]$ de arriba se ensancha hasta el de abajo. En las dos mitades se emite el bit ya decidido; en el cuarto central se pospone la decisión con un contador de bits pendientes. Con cada ampliación el intervalo vuelve a ocupar entre un cuarto y todo el rango, que es lo que garantiza que quepan 32 bits de precisión.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-diagrama-2))

Después de renormalizar, el rango siempre es mayor que un cuarto de $2^{32}$, es decir, mayor que $2^{30}$. Si el modelo mantiene su `total` por debajo de $2^{16}$, cada símbolo con al menos una cuenta recibe un trozo de al menos $2^{30}/2^{16} - 1 > 0$ valores enteros: nunca se queda vacío. El redondeo de las divisiones enteras cuesta menos de $2^{16}/2^{30} = 2^{-14}$ de eficiencia por símbolo, una fracción despreciable. Por eso el modelo de este capítulo divide sus conteos entre 2 al pasar de 65.536.

Al final, tras el último símbolo, se emite un bit más (más los pendientes) que identifica un punto dentro del intervalo final, y se rellena con ceros hasta completar el byte. El decodificador hace el espejo: lee 32 bits para empezar, y para cada símbolo calcula en qué parte del rango cae su valor (con una división), actualiza `bajo`, `alto` y `valor` igual que el codificador, y desplaza hacia adentro un bit nuevo cada vez que el codificador habría emitido uno. El `valor` siempre vive dentro de $[\text{bajo}, \text{alto}]$, el mismo intervalo que tiene el codificador.

## Por qué se acerca a la entropía incluso con probabilidades sesgadas

Aquí está la ganancia sobre Huffman, y se demuestra en dos líneas.

**Teorema 6.1** (longitud de la codificación aritmética). Sea $P(x^n) = \prod_{i} p(x_i)$ la probabilidad del mensaje bajo el modelo. La codificación aritmética lo escribe con a lo sumo $-\log_2 P(x^n) + 2$ bits.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#c6-aritmetico).** El intervalo final tiene ancho $w = P(x^n)$ (cada símbolo lo multiplicó por su probabilidad). Se envía un número de $k = \lceil -\log_2 w \rceil + 1$ bits, que basta por el argumento de la sección anterior. Entonces

$$
k < -\log_2 w + 1 + 1 = -\log_2 P(x^n) + 2.\qquad\blacksquare
$$

∎

Cuando los símbolos son independientes con entropía $H$, el valor esperado de $-\log_2 P(X^n)$ es $nH$, así que la longitud esperada es a lo sumo $nH + 2$ bits para el **mensaje entero**, y por símbolo,

$$
\frac{L_n}{n} \;\le\; H + \frac{2}{n}.
$$

Compárese con Huffman: $H + 1$ por **símbolo**. La codificación aritmética paga el redondeo **una vez por mensaje**, no una vez por letra: con mil símbolos son dos milésimas de bit por símbolo, y con un archivo de millones, nada. No hace falta codificar por bloques ni construir tablas de $2^n$ palabras: el intervalo ya es un código de bloque del mensaje completo, que se construye sin enumerar nada.

*Diagrama: **Con un símbolo dominante.** En la fuente de tres símbolos con probabilidades 0,9, 0,05 y 0,05, Huffman gasta 1,100 bits y el aritmético, según la cota $H + 2/n$ con mil símbolos, 0,571, casi la entropía (0,569). En la moneda con $p = 0{,}99$ la diferencia es la de 1 bit contra 0,083 (esa misma cota; la entropía es $h(0{,}99) = 0{,}081$). Son valores esperados, no una medición: el laboratorio de arriba cuenta sobre una muestra concreta y sus cifras salen un poco distintas.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-diagrama-4))

> **Laboratorio interactivo: Huffman frente a aritmético en un texto con una letra muy frecuente: mira los bits por símbolo de cada uno contra la entropía**
>
> Elige una fuente sintética con una letra dominante (mueve su probabilidad de 0,3 a 0,995, con 2, 3, 4 u 8 letras) o pega tu propio texto. El laboratorio calcula sobre la misma muestra la entropía, el largo medio de Huffman, el costo del aritmético si conociera las frecuencias y el del aritmético **adaptativo** que va aprendiendo, y dibuja cómo baja este último a medida que codifica. Con $p = 0{,}99$ y dos letras, Huffman gasta 1 bit contra una entropía de 0,08. Con el párrafo del curso, los tres quedan cerca, porque las probabilidades ya no son extremas.
>
> Todos trabajan con la misma muestra. **Huffman**: el largo medio del código óptimo de las frecuencias de la muestra (la tabla no se cuenta). **Aritmético estático**: conoce las frecuencias; gasta ⌈−log₂ de la probabilidad del mensaje⌉ + 1 bits. **Aritmético adaptativo**: empieza sin saber nada (conteos 1 para cada letra) y aprende mientras codifica con la regla de sucesión de Laplace (cuenta inicial 1, incremento 1; el `aritmetico.py` del capítulo usa una variante con incremento 32); el costo es la suma de −log₂ de la probabilidad que el modelo daba a cada letra. La curva azul empieza alta y baja hacia la entropía. Muestras con `mulberry32` y semilla 42; «Otra muestra» cambia la semilla.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-lab-2

Dos precauciones. La cota $H + 2/n$ supone que el **modelo** acierta con las probabilidades: si el modelo cree que $q(x)$ y la fuente real es $p(x)$, lo que se paga por símbolo es la **entropía cruzada** (*cross-entropy*) $H(p, q) = H(p) + D(p \,\|\, q)$ del [capítulo 3](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html), y el excedente es la divergencia $D(p\|q)$. Y el costo de $n \to \infty$ no es gratis en la práctica: el codificador necesita aritmética de enteros, una multiplicación y una división por símbolo, bastante más que mirar una tabla de Huffman. Eso explica por qué se siguen usando los dos.

## Separar el modelo del codificador: la idea más importante de la compresión moderna

Hasta ahora, la codificación aritmética se presentó con probabilidades fijas, la tabla del texto. Pero el codificador solo necesita, en cada paso, tres enteros: $(a, b, \text{total})$ para el símbolo que va a codificar. No le importa de dónde salen. Puede ser una tabla fija, una cuenta que se actualiza con cada símbolo, la predicción de un modelo de contexto, o la salida de una red neuronal que mira los 2.000 símbolos anteriores. **El codificador es una pieza genérica, y toda la inteligencia está en el modelo.**

*Diagrama: **Dos piezas con una interfaz mínima.** Para comprimir, el codificador le pide al modelo el intervalo del símbolo, `intervalo(s)`, y después le avisa con `actualizar(s)`. Para descomprimir, el decodificador le pasa un valor objetivo y el modelo responde qué símbolo corresponde, `simbolo(objetivo)`; luego también actualiza. Como las dos copias del modelo reciben los mismos símbolos en el mismo orden, siempre están en el mismo estado.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-diagrama-3))

La interfaz es la del script de este capítulo, y tiene cuatro funciones: `intervalo(s)` (el $(a, b, \text{total})$ del símbolo $s$), `simbolo(objetivo)` (qué símbolo contiene el valor), `actualizar(s)` y el atributo `total`. Cambiar de modelo es cambiar una clase, sin tocar el codificador. El capítulo 9 enchufará un modelo de contexto con **esa misma interfaz**, y se verá que la compresión mejora solo porque la predicción mejora.

Lo que el codificador garantiza es esto: si el modelo le da al mensaje la probabilidad $Q(x^n) = \prod_i q(x_i \mid x_1 \dots x_{i-1})$ (por la regla de la cadena, cualquier modelo que prediga letra a letra define una probabilidad para el mensaje entero), el archivo mide $-\log_2 Q(x^n) + 2$ bits. Cuanto mejor prediga, más corto queda. **Mejorar la compresión es mejorar la predicción**: con la misma máquina de intervalos, solo cambia quién da los números.

En la práctica esta separación se nota por todas partes. La versión de bytes del algoritmo, el **codificador de rango** (*range coder*, de Martin, 1979), es el que usan **LZMA** (*Lempel-Ziv-Markov chain Algorithm*, el método de xz y 7-Zip) con modelos binarios adaptativos; los estándares de video **H.264** (*Advanced Video Coding*) y **HEVC** (*High Efficiency Video Coding*, H.265) usan **CABAC** (*Context-Adaptive Binary Arithmetic Coding*, codificación aritmética binaria adaptativa al contexto). El **JPEG** (*Joint Photographic Experts Group*, el formato de fotografías) original admite codificación aritmética en lugar de Huffman, pero casi ninguna aplicación la implementa: la técnica estuvo cubierta por patentes de IBM durante años, y por esa razón bzip2 abandonó la aritmética por Huffman (las patentes ya expiraron).

## Modelos adaptativos: aprender las probabilidades mientras se comprime

Un modelo estático necesita las probabilidades antes de empezar (y mandarlas). Uno **adaptativo** (*adaptive model*) las aprende sobre la marcha, como el espejo de Huffman adaptativo en el capítulo 5: empieza sin saber nada y, después de cada símbolo, sube su cuenta. El codificador y el decodificador hacen lo mismo con los mismos símbolos, así que sus tablas coinciden.

El modelo del compresor del curso es de orden 0 (cada byte se mira solo) y tiene tres reglas:

- **Todos empiezan con cuenta 1.** Si una letra empezara con cuenta 0 tendría probabilidad 0, un intervalo vacío, y no se podría codificar cuando apareciera. La cuenta inicial 1, sumando 1 por cada símbolo visto, es la **regla de sucesión de Laplace** (*Laplace's rule of succession*): la probabilidad de $s$ tras $i$ símbolos con $K$ posibles es $(c_s + 1)/(i + K)$. Resuelve el «problema de la frecuencia cero» (*zero-frequency problem*).
- **Cada símbolo visto suma 32** a su cuenta. Es una variante de la regla de Laplace, que suma 1: así el script aprende más rápido de la experiencia. Es la manera de que la experiencia pese más que el valor inicial: tras ver una vez una letra, su cuenta es 33, contra 1 de cada letra no vista.
- **Al pasar el total de 65.536, todas las cuentas se dividen entre 2.** Mantiene el total dentro de lo que cabe en la precisión de 32 bits, y de paso olvida lentamente lo antiguo: el modelo se adapta si las estadísticas cambian a mitad del archivo.

La estructura de datos que pide el codificador es: dado un símbolo $s$, la **suma de las cuentas de los menores** (para `bajo`), y dado un valor, el símbolo cuyo rango lo contiene. Hacerlo con un arreglo cuesta recorrer 256 posiciones. El script usa un **árbol de Fenwick** (*Fenwick tree*, o árbol indexado binario, Fenwick 1994, inventado justo para tablas de frecuencias acumuladas en codificación aritmética): las dos operaciones cuestan $O(\log 256) = 8$ pasos.

¿Cuánto cuesta aprender? Sobre el párrafo del curso (554 caracteres, 34 símbolos), un modelo con la regla de Laplace pura (cuentas $+1$, que es la que usa el laboratorio del capítulo) gasta **4,360 bits por carácter**, contra los 4,198 de la entropía del propio texto y los 4,240 de Huffman con su tabla ya conocida. El sobrante, unos 90 bits en total, es el precio de no conocer las frecuencias; crece como el logaritmo de la longitud (del orden de $\tfrac{K-1}{2}\log_2 n$ bits en el peor caso), y sobre un archivo largo se vuelve invisible. Con textos cortos es otra historia: el modelo del script, que aprende 256 bytes en vez de 34 letras, gasta 335 bytes para los 566 del párrafo (4,735 bits por byte), y sobre ABRACADABRA, 12 bytes, de los cuales 4 son el largo del mensaje. Y el contexto, que se verá en el capítulo siguiente, no paga con poco texto: sobre el párrafo, un modelo adaptativo de orden 1 da 4,289, uno de orden 2 empeora a 4,681 y uno de orden 3, a 4,880 bits por carácter (las cuatro cifras, con incremento 1; el script, con incremento 32, da otras), porque los contextos largos casi nunca se repiten en 554 letras.

## Sistemas numéricos asimétricos (ANS, Duda): la velocidad de Huffman con la eficiencia aritmética, en zstd

El aritmético comprime mejor, pero cada símbolo cuesta una multiplicación y una división sobre dos enteros que dependen del símbolo anterior. Huffman es una consulta a una tabla. En 2009, Jarek Duda, entonces en la Universidad Jaguelónica de Cracovia, publicó una idea que reúne lo mejor: los **sistemas numéricos asimétricos** (*Asymmetric Numeral Systems*, ANS; arXiv 0902.0271, y la versión completa de 2013, arXiv 1311.2540).

La idea parte de algo conocido, el cambio de base. Si los $M$ símbolos son igual de probables, codificar $s$ en un número $x$ es $x' = x \cdot M + s$: se agrega $s$ como un dígito en base $M$. Con probabilidades distintas, Duda reparte las **posiciones** de los naturales: en cada bloque de $M$ posiciones consecutivas, el símbolo $s$ ocupa $f_s$ de ellas (donde $f_s / M$ es su probabilidad), consecutivas, a partir de $c_s$ (la suma de las $f$ de los símbolos anteriores). Codificar $s$ sobre el estado $x$ es **tomar la $x$-ésima posición marcada con $s$**:

$$
x' = C(s, x) = \left\lfloor \frac{x}{f_s} \right\rfloor \cdot M + c_s + (x \bmod f_s).
$$

Como cada $M$ posiciones hay $f_s$ marcadas con $s$, el número crece en un factor de aproximadamente $M/f_s = 1/p_s$: suma $-\log_2 p_s$ bits al tamaño de $x$. Como en la aritmética, el costo es la sorpresa. Y decodificar es mirar la marca: la posición $x'$ tiene la etiqueta de la ranura $r = x' \bmod M$, y el $x$ anterior se recupera contando cuántas posiciones con esa etiqueta hay antes:

$$
s = \text{la etiqueta de } (x' \bmod M),\qquad x = f_s \cdot \lfloor x'/M \rfloor + (x' \bmod M) - c_s.
$$

Esta es la variante **rANS** (*range ANS*). Para ABRACADABRA, con $f = (5, 2, 1, 1, 2)$ y $M = 11$, y empezando en $x = 1$, las once letras llevan el estado a $5.173.729$, que se escribe con 23 bits (la sorpresa total es 22,44).

*Diagrama: **rANS de ABRACADABRA.** Se codifica de la última letra a la primera, y en cada paso $x$ crece por la regla de arriba. El estado final, $5.173.729$, contiene todo el mensaje. A la derecha, el decodificador lo desenrolla: primero la última letra que entró, que es la primera del mensaje.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html#06-diagrama-5))

Hay dos detalles. ANS es una **pila**: el último símbolo que entra es el primero que sale, así que se codifica de atrás hacia adelante para decodificar en el orden natural. Y para que $x$ no crezca sin límite, un compresor real lo mantiene en un rango fijo emitiendo bits o bytes cuando se pasa (la renormalización de ANS), de modo que el estado cabe en un entero de 32 o 64 bits. Una versión con tablas, la **tANS** (*tabled ANS*), precalcula toda la transición de estados en una tabla, y entonces codificar y decodificar es mirar la tabla y avanzar: ni una multiplicación. Es lo que hace **FSE** (*Finite State Entropy*, de Yann Collet), que está en **zstd** (*Zstandard*, junto a Huffman, que se usa para los literales), en **LZFSE**, el compresor de Apple (*Lempel-Ziv* más FSE), y en JPEG XL, el formato de imagen sucesor de JPEG, con rANS.

La compresión es la de la aritmética y la velocidad es la de Huffman, con un detalle más: ANS ha sido tema de una polémica, porque se intentó patentar usos de la técnica que su autor había pretendido de dominio público.

### Práctica (en la terminal): Codifica un texto con rANS y comprueba que el estado vuelve a 1

Vas a ejecutar rANS en veinte líneas de Python sobre ABRACADABRA y sobre el comienzo del libro. El script usa enteros de tamaño ilimitado de Python (sin renormalizar), así que es solo para ver la idea: con un archivo grande se vuelve cuadrático. Guarda esto como `rans.py` en la carpeta `informacion`, junto al `contar.py` del capítulo 1:

```
"""ANS en pequeño: rANS con un entero de tamaño ilimitado (capítulo 6).

Uso: python rans.py archivo [cuantos_bytes]
"""
import math
import sys

from contar import entropia, frecuencias

def tablas(datos):
    """f[s] = frecuencia de s; c[s] = suma de las frecuencias de los símbolos menores; M = total."""
    f = frecuencias(datos)
    c, acum = {}, 0
    for s in sorted(f):
        c[s] = acum
        acum += f[s]
    return f, c, acum

def codificar(datos, f, c, M):
    """x empieza en 1. Se codifica de atrás hacia adelante: el último en entrar es el primero en salir."""
    x = 1
    for s in reversed(datos):
        x = (x // f[s]) * M + c[s] + (x % f[s])
    return x

def decodificar(x, n, f, c, M):
    letra_de = {}
    for s in f:
        for r in range(c[s], c[s] + f[s]):
            letra_de[r] = s
    salida = bytearray()
    for _ in range(n):
        r = x % M
        s = letra_de[r]
        x = f[s] * (x // M) + r - c[s]
        salida.append(s)
    return bytes(salida), x

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    if len(sys.argv) > 2:
        datos = datos[: int(sys.argv[2])]
    f, c, M = tablas(datos)
    x = codificar(datos, f, c, M)
    bits = x.bit_length()
    n = len(datos)
    print(f"{n} bytes, M = {M}, x necesita {bits} bits = {bits / n:.4f} bits/byte")
    print(f"entropía H0 = {entropia(f):.4f} bits/byte  (n·H0 = {n * entropia(f):.1f} bits)")
    salida, resto = decodificar(x, n, f, c, M)
    assert salida == datos and resto == 1
    print("decodificar(codificar(x)) == x y el estado vuelve a 1: correcto")
    if n < 30:
        print(f"x = {x}")
```

Y ejecútalo con la palabra corta (el `abra.txt` del capítulo 5) y con los primeros 20.000 bytes del libro:

```
# Windows
py rans.py abra.txt
py rans.py quijote.txt 20000

# macOS y Linux
python3 rans.py abra.txt
python3 rans.py quijote.txt 20000
```

**Qué observar:** con `abra.txt` imprime `x = 5173729`, que necesita 23 bits, el número del diagrama; la entropía da 22,4 bits y la verificación del final confirma que decodificar devuelve el texto y el estado vuelve a 1. Con los primeros 20.000 bytes del libro, el estado necesita unos 89.928 bits (4,4964 bits por byte) contra $n \cdot H_0 = 89.918$: dentro de 10 bits, es decir, a la altura de la aritmética, sin intervalos ni acarreos. El truco de una consulta por símbolo (la tabla `letra_de`) es, en esencia, lo que hace la versión rápida de zstd. Pasa de 20.000 a 100.000 bytes y verás el costo cuadrático de usar enteros enormes (unos 35 s): por eso los compresores reales renormalizan.

## El compresor, versión 2: codificador aritmético con modelo adaptativo

Con todo lo anterior se arma la versión 2. El script `aritmetico.py` tiene cuatro piezas, las que describen las secciones anteriores: `Fenwick` (sumas acumuladas en $O(\log n)$), `ModeloAdaptativo` (orden 0, cuentas $+1$, incremento de 32 y mitad al pasar de 65.536), y `comprimir_aritmetico` y `descomprimir_aritmetico` (el codificador entero de 32 bits con bits pendientes). Ambos reciben un `modelo` opcional con la interfaz de la sección 4, así que el capítulo 9 podrá cambiarlo sin tocar el resto. El archivo comprimido es el largo original en 4 bytes y los bits del código, sin tablas.

### Práctica (en la terminal): Comprime `quijote.txt` con el codificador aritmético adaptativo y compáralo con Huffman y con la entropía

Ejecutarás la versión 2 sobre el libro. Usa la carpeta `informacion`, el `quijote.txt` del capítulo 1 y el `contar.py` ya escrito (`aritmetico.py` importa de él `frecuencias` y `entropia`). Guarda este programa como `aritmetico.py` (solo biblioteca estándar):

```
"""Compresor v2: codificador aritmético entero de 32 bits con modelo adaptativo de orden 0 (capítulo 6).

Uso: python aritmetico.py quijote.txt     (tarda unos 30 segundos)
"""
import struct
import sys

from contar import entropia, frecuencias

class Fenwick:
    """Sumas acumuladas en O(log n): el modelo pregunta «cuánto suman los símbolos menores que s»."""

    def __init__(self, n):
        self.n, self.t = n, [0] * (n + 1)

    def sumar(self, i, v):
        i += 1
        while i <= self.n:
            self.t[i] += v
            i += i & -i

    def acumulado(self, i):  # suma de los símbolos 0..i-1
        s = 0
        while i > 0:
            s += self.t[i]
            i -= i & -i
        return s

    def buscar(self, objetivo):  # el símbolo s con acumulado(s) <= objetivo < acumulado(s+1)
        pos, paso = 0, 1 << self.n.bit_length()
        while paso:
            if pos + paso <= self.n and self.t[pos + paso] <= objetivo:
                pos += paso
                objetivo -= self.t[pos]
            paso >>= 1
        return pos

class ModeloAdaptativo:
    """Orden 0: empieza con conteo 1 para los 256 bytes y suma INCREMENTO a cada byte visto.
    Si el total pasa de LIMITE, divide todos los conteos entre 2 (redondeando hacia arriba)."""

    INCREMENTO, LIMITE = 32, 1 << 16

    def __init__(self):
        self.f = Fenwick(256)
        self.c = [1] * 256
        for s in range(256):
            self.f.sumar(s, 1)
        self.total = 256

    def intervalo(self, s):
        bajo = self.f.acumulado(s)
        return bajo, bajo + self.c[s], self.total

    def simbolo(self, objetivo):
        return self.f.buscar(objetivo)

    def actualizar(self, s):
        self.c[s] += self.INCREMENTO
        self.f.sumar(s, self.INCREMENTO)
        self.total += self.INCREMENTO
        if self.total > self.LIMITE:
            self.f, self.total = Fenwick(256), 0
            for i in range(256):
                self.c[i] = (self.c[i] + 1) // 2
                self.f.sumar(i, self.c[i])
                self.total += self.c[i]

BITS = 32
TOPE, MITAD, CUARTO = (1 << BITS) - 1, 1 << (BITS - 1), 1 << (BITS - 2)

def comprimir_aritmetico(datos: bytes, modelo=None) -> bytes:
    """Codificador aritmético entero de 32 bits (Witten, Neal y Cleary, 1987)."""
    modelo = modelo or ModeloAdaptativo()
    bajo, alto, pendientes, salida = 0, TOPE, 0, []

    def emitir(bit):
        nonlocal pendientes
        salida.append(bit)
        salida.extend([1 - bit] * pendientes)
        pendientes = 0

    for s in datos:
        a, b, total = modelo.intervalo(s)
        rango = alto - bajo + 1
        alto = bajo + rango * b // total - 1
        bajo = bajo + rango * a // total
        while True:
            if alto < MITAD:
                emitir(0)
            elif bajo >= MITAD:
                emitir(1)
                bajo -= MITAD
                alto -= MITAD
            elif bajo >= CUARTO and alto < MITAD + CUARTO:
                pendientes += 1
                bajo -= CUARTO
                alto -= CUARTO
            else:
                break
            bajo, alto = 2 * bajo, 2 * alto + 1
        modelo.actualizar(s)
    pendientes += 1
    emitir(0 if bajo < CUARTO else 1)
    salida += [0] * (-len(salida) % 8)
    cuerpo = int("".join(map(str, salida)), 2).to_bytes(len(salida) // 8, "big")
    return struct.pack(">I", len(datos)) + cuerpo

def descomprimir_aritmetico(paquete: bytes, modelo=None) -> bytes:
    modelo = modelo or ModeloAdaptativo()
    n = struct.unpack(">I", paquete[:4])[0]
    bits = iter(format(int.from_bytes(paquete[4:], "big"), "0%db" % (8 * (len(paquete) - 4))))
    siguiente = lambda: int(next(bits, "0"))
    bajo, alto, valor = 0, TOPE, 0
    for _ in range(BITS):
        valor = 2 * valor + siguiente()
    salida = bytearray()
    for _ in range(n):
        total = modelo.total
        rango = alto - bajo + 1
        objetivo = ((valor - bajo + 1) * total - 1) // rango
        s = modelo.simbolo(objetivo)
        a, b, total = modelo.intervalo(s)
        alto = bajo + rango * b // total - 1
        bajo = bajo + rango * a // total
        while True:
            if alto < MITAD:
                pass
            elif bajo >= MITAD:
                bajo, alto, valor = bajo - MITAD, alto - MITAD, valor - MITAD
            elif bajo >= CUARTO and alto < MITAD + CUARTO:
                bajo, alto, valor = bajo - CUARTO, alto - CUARTO, valor - CUARTO
            else:
                break
            bajo, alto, valor = 2 * bajo, 2 * alto + 1, 2 * valor + siguiente()
        salida.append(s)
        modelo.actualizar(s)
    return bytes(salida)

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    n = len(datos)
    print(f"original: {n} bytes; H0 = {entropia(frecuencias(datos)):.4f} bits/byte")
    paquete = comprimir_aritmetico(datos)
    print(f"comprimido: {len(paquete)} bytes ({8 * len(paquete) / n:.4f} bits/byte)")
    assert descomprimir_aritmetico(paquete) == datos
    print("descomprimir(comprimir(x)) == x: correcto")
```

Y ejecútalo, primero con la palabra corta y luego con el libro (el segundo tarda cerca de medio minuto, porque Python hace en cada byte unas decenas de operaciones):

```
# Windows
py aritmetico.py abra.txt
py aritmetico.py quijote.txt

# macOS y Linux
python3 aritmetico.py abra.txt
python3 aritmetico.py quijote.txt
```

**Qué observar:** `abra.txt` queda en **12 bytes** (4 del largo y 8 del código, sin tabla de 260 bytes como Huffman, que daba 263) y el programa confirma que se recupera el texto. Con `quijote.txt`: $H_0 = 4{,}5271$ bits por byte y un archivo de **1.259.918 bytes**, 4,5285 bits por byte, contra los 1.270.179 de Huffman (4,5653). Son 10.261 bytes menos, el 0,8 %: lo que Huffman pagaba de redondeo, y algo más del orden de 384 bytes por encima de $n \cdot H_0 / 8 = 1.259.534$, que es lo que cuesta aprender las frecuencias y los 4 del encabezado. Con un modelo de orden 0 el aritmético gana poco sobre Huffman, porque el libro no tiene un símbolo dominante: el límite lo pone el modelo, no el codificador.

Con esto, la tabla del compresor sobre `quijote.txt` (2.225.777 bytes, 8 bits por byte al empezar):

| versión | qué hace | tamaño | bits por byte |
|---|---|---|---|
| v0 (`contar.py`) | mide $H_0$, no comprime | límite del orden 0 | 4,527 |
| v1 (`huffman.py`) | Huffman canónico | 1.270.179 | 4,565 |
| v2 (`aritmetico.py`) | aritmético adaptativo, orden 0 | 1.259.918 | 4,529 |

La v2 llega a $H_0$, el límite del capítulo 4 para este modelo, y en este texto no pasa de ahí (un modelo adaptativo sí podría bajar de $H_0$ en una fuente cuyas estadísticas cambian con el tiempo): queda lejos de `gzip -9` (814.130 bytes, 2,93 bits por byte) o de `bzip2` (605.962, 2,18), que no se contentan con mirar un byte a la vez. **El codificador ya está resuelto; falta el modelo.** El capítulo 7 le enseña a ver lo repetido (diccionarios) y el contexto, y el capítulo 9 le enchufa un predictor de verdad.

> **En la práctica.** La separación de modelo y codificador es la forma de todos los compresores modernos. En **zstd** y **LZFSE** el codificador es ANS, que está en la ruta caliente de decodificar gigabytes por segundo; en **xz** y **7-Zip** (LZMA) es un codificador de rango con probabilidades binarias que se actualizan bit a bit; en el video **H.264/HEVC** es CABAC. Cuando se comprime texto con un modelo de lenguaje (capítulo 9), el codificador aritmético es el mismo del script de este capítulo y el modelo es una red neuronal: el tamaño del archivo es, bit a bit, la entropía cruzada del modelo sobre el texto.

## La idea clave

Un mensaje entero se codifica como un número dentro de un intervalo cuyo ancho es su probabilidad: cuesta $-\log_2 P$ bits más dos de redondeo para **todo** el mensaje, no uno por letra, y por eso se acerca a la entropía incluso con probabilidades extremas, donde Huffman pierde hasta un bit por símbolo. El codificador solo necesita tres números por símbolo, así que quien predice (el modelo) y quien convierte en bits (el codificador) son piezas independientes. **Separar el modelo, que predice probabilidades, del codificador, que las convierte en bits: mejorar la compresión es mejorar la predicción.** ANS da la misma eficiencia a la velocidad de una tabla. El capítulo 7 empieza a mejorar el modelo.

## Pruébate

### Pruébate

- **¿Cuántos bits bastan para enviar un mensaje de probabilidad $2^{-30}$ con codificación aritmética?**
  Respuesta: $\lceil 30 \rceil + 1 = 31$ bits como máximo (el ancho del intervalo es $2^{-30}$, la sorpresa es 30 y hay un bit de margen).
- **¿Por qué la codificación aritmética no pierde «un bit por símbolo» como Huffman cuando un símbolo domina?**
  Respuesta: Porque no asigna una palabra entera a cada símbolo: el intervalo final mide exactamente la probabilidad del mensaje y el redondeo a bits se paga una sola vez por mensaje, no por letra. Cuesta $H + 2/n$ por símbolo.
- **¿Para qué sirven los bits pendientes en la renormalización?**
  Respuesta: Cuando el intervalo cruza el punto medio pero está en el cuarto central, todavía no se sabe qué será el próximo bit, solo que el siguiente será su opuesto. Se cuenta cuántos están pendientes y se emiten juntos cuando el intervalo por fin cae a un lado.
- **¿Por qué el modelo adaptativo empieza con cuenta 1 y no 0 para cada byte?**
  Respuesta: Con cuenta 0, la probabilidad de un byte aún no visto sería 0 y su intervalo vacío: no se podría codificar. Con 1, cualquier byte tiene una probabilidad positiva desde el principio.
- **¿Qué pasaría si el codificador actualizara su modelo y el decodificador no?**
  Respuesta: Dejarían de coincidir: el decodificador interpretaría el número con probabilidades distintas a las que usó el codificador, y decodificaría basura a partir del primer símbolo en que difieran.
- **Con $M = 4$, $f_A = 3$, $c_A = 0$, $f_B = 1$, $c_B = 3$, codifica con rANS el mensaje `AB` empezando en $x = 1$ y decodifícalo.**
  Respuesta: Se codifica la B primero: $x = (1 // 1) \cdot 4 + 3 + 0 = 7$; luego la A: $x = (7 // 3) \cdot 4 + 0 + (7 \bmod 3) = 9$. Para decodificar: $9 \bmod 4 = 1$ cae en $[0, 3)$, así que es A, y $x = 3 \cdot 2 + 1 - 0 = 7$; $7 \bmod 4 = 3$ es B y $x = 1 \cdot 1 + 3 - 3 = 1$. Sale `AB`, y el estado vuelve a 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Un **codificador de rango** (*range coder*) trabaja con bytes en vez de bits. ¿En qué se diferencia de la codificación aritmética y cómo resuelve el acarreo (*carry propagation*) del intervalo?
   Pista: busca «range coder carry propagation Subbotin» y «Martin 1979 range encoding».
2. **CABAC** convierte cada símbolo en una cadena de bits y codifica cada bit con una probabilidad que depende del contexto. ¿Cómo se actualiza esa probabilidad y por qué es más rápido que un aritmético multi-símbolo?
   Pista: busca «CABAC H.264 context modeling binarization».
3. ¿Qué es el estimador de Krichevsky-Trofimov y por qué usa 1/2 en vez de 1 como cuenta inicial?
   Pista: busca «Krichevsky-Trofimov estimator» y «add-half estimator».
4. ANS se decodifica por sí solo en orden inverso. ¿Cómo se entrelazan varios flujos de rANS para decodificar en paralelo con instrucciones vectoriales (**SIMD**, *Single Instruction, Multiple Data*: una instrucción que opera sobre varios datos a la vez)?
   Pista: busca «interleaved rANS Giesen SIMD».
5. ¿Cuáles eran exactamente las patentes de la codificación aritmética (por ejemplo las de IBM sobre el Q-coder) y en qué año expiró cada una?
   Pista: busca «arithmetic coding patents expired IBM Q-coder».

## Para saber más

### Para saber más

- [Witten, Neal y Cleary, «Arithmetic Coding for Data Compression» (1987)](https://web.stanford.edu/class/ee398a/handouts/papers/WittenACM87ArithmCoding.pdf) · el artículo con el algoritmo de enteros y bits pendientes, con el código en C, en inglés
- [Duda, «Asymmetric numeral systems: entropy coding combining speed of Huffman coding with compression rate of arithmetic coding» (2013)](https://arxiv.org/abs/1311.2540) · el artículo de ANS, en inglés
- [Fabian Giesen, «rANS notes»](https://fgiesen.wordpress.com/2014/02/02/rans-notes/) · una explicación práctica de rANS con su renormalización, en inglés
- [MacKay, Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/) · el capítulo 6 (códigos de flujo: aritmético y lempel-ziv), libro gratuito, en inglés
- [RFC (Request for Comments) 8878: Zstandard](https://www.rfc-editor.org/rfc/rfc8878) · cómo zstd combina Huffman para los literales y FSE para el resto, en inglés
- [Finite State Entropy (Yann Collet)](https://github.com/Cyan4973/FiniteStateEntropy) · la implementación de tANS que usan zstd y otros, en inglés
