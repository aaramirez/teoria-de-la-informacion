---
titulo: "Compresión por diccionario y por contexto: LZ, DEFLATE y PPM"
curso: "Teoría de la información"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Compresión por diccionario y por contexto: LZ, DEFLATE y PPM

*El compresor del capítulo 6 ya es casi óptimo en un sentido muy estrecho: cuenta cuántas veces sale cada byte y gasta bits en proporción a su sorpresa, 4,529 bits por byte sobre el Quijote. Pero ese modelo no ve que «de la Mancha» ya apareció, ni que después de «qu» casi siempre viene una «e». Este capítulo le agrega a la v2 dos maneras de mirar atrás: la que copia lo repetido (Lempel-Ziv, DEFLATE, LZW), la que reordena el texto para que los contextos iguales queden juntos (Burrows-Wheeler) y la que predice con el contexto (PPM). Al final, la versión 3 del compresor descompone el libro en ternas de LZ77 y las codifica con el aritmético de la v2.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html.

El material de Computación está en proceso de curado: puede tener errores.

## LZ77: referencias a lo que ya se vio, con ventana deslizante

> **Imagínalo así.** Alguien te dicta un texto por teléfono. Cuando una frase ya la dictó antes, no la repite: dice «escribe lo mismo que hace tres renglones, las primeras cinco palabras» y sigue. Cuanto más se repite un texto, más corto es el dictado. Con eso basta para entender LZ77: **lo repetido se describe con una referencia a la primera vez**.

En 1977, Abraham Lempel y Jacob Ziv publicaron «A Universal Algorithm for Sequential Data Compression» (*IEEE Transactions on Information Theory*, 23(3)). La idea se llama hoy **LZ77** (por Lempel y Ziv, 1977). El compresor lleva una **ventana deslizante** (*sliding window*): los últimos $W$ símbolos que ya salieron. Para lo que viene, busca en la ventana la coincidencia más larga con el comienzo del texto restante y escribe una **terna** (*triple*)

$$
(d,\ \ell,\ c)
$$

que significa: «retrocede $d$ posiciones, copia $\ell$ símbolos y escribe después el símbolo nuevo $c$». Si no hay coincidencia, la terna es $(0, 0, c)$. El decodificador es casi trivial: copia y pega. La regla del curso es siempre la misma: la coincidencia más larga dentro de la ventana (4.096 por omisión) y, en empate, la más cercana.

El texto corto del curso, `ABRACADABRA`, queda en seis ternas: $(0,0,\mathrm{A})$, $(0,0,\mathrm{B})$, $(0,0,\mathrm{R})$, $(3,1,\mathrm{C})$, $(2,1,\mathrm{D})$ y $(7,3,\mathrm{A})$. Mira la última: en la posición 7 el texto sigue con `ABRA`; hacia atrás, a siete posiciones, está `ABR`, así que se copian tres letras y se agrega la `A`.

*Diagrama: **El último paso de LZ77 sobre ABRACADABRA.** Lo ya codificado (posiciones 0 a 6) es la ventana. La coincidencia más larga con lo que viene empieza en la posición 0 y mide tres letras; el arco muestra la copia, siete posiciones atrás. La letra nueva, en naranja, es lo único que se escribe literalmente. Abajo, las seis ternas del texto completo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-diagrama-1))

Dos detalles importan. Primero, **la coincidencia puede solaparse** con lo que se está escribiendo: la cadena `AAAAAAAA` sale como $(0,0,\mathrm{A})$ y $(1,6,\mathrm{A})$, porque a un paso de distancia el decodificador va copiando letras que acaba de escribir. Por eso el decodificador copia símbolo a símbolo y no de golpe. Segundo, **el tamaño de la ventana es una decisión**: una ventana grande encuentra más coincidencias pero hace la distancia más cara (hacen falta $\log_2 W$ bits para decir «hasta dónde») y la búsqueda más lenta. La búsqueda ingenua prueba las $W$ posiciones para cada símbolo; los compresores reales guardan, para cada trío de símbolos, la lista de posiciones donde apareció (una **cadena de *hash*** —*hash chain*; un *hash* es un número que se calcula a partir de unos pocos símbolos y sirve para encontrar enseguida su lista—) y prueban solo unos pocos candidatos. Es el mismo problema que la búsqueda de subcadenas de [Algoritmos, cap. 13](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html).

> **Laboratorio interactivo: LZ77 animado: mira la ventana, las coincidencias y las ternas (distancia, largo, siguiente) que salen de tu texto**
>
> El laboratorio parte tu texto (por omisión, el párrafo del curso) en ternas, un paso a la vez. En azul claro, la ventana; en verde, de dónde se copia y lo copiado; en naranja, la letra nueva. Pulsa «ABRACADABRA» para ver las seis ternas de arriba. Con el párrafo y una ventana de 4.096, salen 184 ternas, 166 con coincidencia y la más larga de 8 caracteres. Baja la ventana a 8 y mira cuántas coincidencias se pierden. Fíjate también en el costo con campos fijos (13 bits de distancia, 8 de largo y 8 de letra, 29 bits por terna): 184 ternas cuestan 5.336 bits, más que los 4.432 del texto sin comprimir. Las ternas solas no bastan con textos cortos; hace falta un codificador de entropía detrás.
>
> Cada paso busca, en la ventana, la coincidencia más larga con lo que viene (si hay empate, la más cercana; puede solaparse con el texto que se está codificando) y escribe una terna. Sin coincidencia la terna es (0, 0, letra). El costo con campos fijos suma ⌈log₂(ventana + 1)⌉ bits para la distancia, 8 para el largo y 8 para la letra (letras de un byte): con textos cortos las ternas solas no ganan, y por eso la v3 del compresor las pasa por el codificador aritmético. El texto se queda en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-lab-1

Ese último punto es la clave del capítulo. LZ77 no es un código: es una **transformación** que convierte el texto en una secuencia de ternas, muchas de ellas con distancias y largos repetidos y con letras sin ningún orden. Lo que decide cuánto se ahorra es el codificador que viene después. DEFLATE le pone Huffman; la versión 3 de nuestro compresor le pone el aritmético.

## LZ78 y LZW: el diccionario que se construye solo (y la historia de la patente del GIF)

Un año después, Lempel y Ziv propusieron otra familia, **LZ78** («Compression of Individual Sequences via Variable-Rate Coding», 1978). No hay ventana: el compresor va armando un **diccionario** (*dictionary*) de frases. Cada paso lee la frase más larga que ya está en el diccionario y escribe un par (índice de esa frase, símbolo que sigue); la frase más ese símbolo pasa a ser una entrada nueva. Con `ABRACADABRA` salen las frases A, B, R, AC, AD, AB, RA, es decir, siete pares: $(0,\mathrm{A})$, $(0,\mathrm{B})$, $(0,\mathrm{R})$, $(1,\mathrm{C})$, $(1,\mathrm{D})$, $(1,\mathrm{B})$ y $(3,\mathrm{A})$. El decodificador reconstruye el mismo diccionario sin que nadie se lo envíe.

Terry Welch simplificó el esquema en 1984 («A Technique for High-Performance Data Compression», *IEEE Computer*, 17(6)): el diccionario **empieza ya lleno con todos los símbolos individuales** y el compresor solo escribe el índice, sin el símbolo extra. Es **LZW** (por Lempel, Ziv y Welch). La figura sigue `ABRACADABRA` con el diccionario inicial A=0, B=1, C=2, D=3, R=4: salen los nueve códigos `0 1 4 0 2 0 3 5 7`.

*Diagrama: **LZW sobre ABRACADABRA.** Cada fila es un paso: se mantiene la cadena conocida más larga; cuando la letra siguiente la hace desconocida, se emite el código de la cadena y se agrega la cadena más esa letra al diccionario. A la derecha, el diccionario final: 5 entradas iniciales y 8 aprendidas. El decodificador lo reconstruye sin verlo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-diagrama-2))

Hay un caso curioso en el decodificador: puede leer un código que **todavía no existe** en su diccionario. Con `ABABABA` salen los códigos `0 1 2 4`; al leer el 4, el decodificador solo tiene entradas hasta la 3. La entrada 4 es siempre la frase anterior más su propia primera letra (`AB` + `A` = `ABA`), y esa regla lo resuelve.

> **Un caso real.** **La patente del GIF.** CompuServe publicó el formato **GIF** (*Graphics Interchange Format*, formato de intercambio de gráficos) en 1987, con LZW. Welch trabajaba en Sperry (después Unisys), y su patente de LZW se había solicitado el 20 de junio de 1983 (patente estadounidense 4.558.302). A principios de los años noventa, Unisys empezó a exigir licencias a los programas que producían GIF; la disputa de 1993-1994 con CompuServe fue una de las razones por las que nació **PNG**, un formato de imágenes (*Portable Network Graphics*, gráficos de red portátiles) libre de patentes que usa DEFLATE en lugar de LZW (1995-1996). La patente venció el 20 de junio de 2003 en Estados Unidos y en 2004 en el resto del mundo. Un buen ejemplo de que un algoritmo de compresión también es una decisión de licencias: el DEFLATE de la sección siguiente se hizo famoso en parte por no tener ese problema. LZW sigue vivo en el formato **TIFF** (*Tagged Image File Format*), en **PDF** (*Portable Document Format*, formato de documento portátil) y en la antigua utilidad `compress` de Unix.

## DEFLATE: LZ77 más Huffman, en ZIP, gzip y PNG

**DEFLATE** combina las dos ideas del curso hasta aquí: LZ77 saca los repetidos y Huffman ([capítulo 5](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html)) codifica lo que queda. Phil Katz lo diseñó para **PKZIP** 2.0 (1993), el programa de compresión de su empresa, PKWARE; se publicó como [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951) en 1996 (las **RFC**, *Request for Comments*, son los documentos que estandarizan Internet) y es el compresor que más archivos ha tocado en la historia: lo usan **ZIP** (el contenedor de PKWARE, y por él los documentos de Office y los APK de Android (*Android Package*)), **gzip** ([RFC 1952](https://www.rfc-editor.org/rfc/rfc1952); Jean-loup Gailly y Mark Adler, 1992), la biblioteca **zlib** ([RFC 1950](https://www.rfc-editor.org/rfc/rfc1950)), **PNG** y el `Content-Encoding: gzip` de **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto).

Los parámetros de DEFLATE:

- La **ventana** es de 32 KiB (32.768 bytes): las distancias van de 1 a 32.768.
- Las coincidencias miden de 3 a 258 bytes. Una coincidencia de menos de 3 no se usa: costaría más que los literales.
- Los datos salen en **bloques**. Cada bloque tiene una cabecera de tres bits que dice si es sin comprimir, con Huffman fijo o con **Huffman dinámico**.
- En un bloque dinámico hay **dos** códigos de Huffman: uno para el alfabeto de «literales y largos» (286 símbolos: los 256 bytes, un símbolo de fin de bloque y 29 códigos de largo) y otro para las **distancias** (30 códigos). Los largos y las distancias se parten en un código más unos bits extra que se escriben tal cual.
- Los códigos de Huffman no viajan completos: viajan sus **longitudes**, y los dos extremos reconstruyen el código canónico ([capítulo 5](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html)). Las propias longitudes se comprimen con un tercer código de Huffman.

*Diagrama: **DEFLATE.** El texto pasa por LZ77 (ventana de 32 KiB, largos de 3 a 258) y queda como una secuencia de literales y de pares largo-distancia; esos símbolos se codifican con dos códigos de Huffman, uno para literales y largos y otro para distancias, cuyas longitudes viajan en la cabecera del bloque. El resultado se envuelve en gzip, ZIP, PNG o HTTP. Abajo, un fragmento de ejemplo símbolo a símbolo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-diagrama-3))

Un bloque nuevo puede cambiar de códigos, así que DEFLATE se adapta al archivo por trozos. Lo que **no** hace es modelar el contexto: los literales se codifican con Huffman de orden 0, como en el capítulo 5. Por eso en texto queda por detrás de bzip2 y de los compresores con aritmético. Lo compensa con una velocidad enorme y con memoria casi nula.

PNG le agrega un paso antes de DEFLATE: un **filtro** por línea de píxeles (cada píxel se reemplaza por su diferencia con el vecino de la izquierda, el de arriba, el promedio de ambos o el mejor de los tres, el filtro de Paeth). El filtro no comprime, pero convierte zonas suaves en ceros y números chicos, que DEFLATE entiende bien: es la misma idea de «primero predice, después codifica» que cierra el capítulo 9. Lo que usa cada familia hoy:

| Formato o programa | Ventana o bloque | Qué hace después de buscar repetidos |
|---|---|---|
| gzip, ZIP, PNG, zlib (DEFLATE) | 32 KiB | Huffman dinámico |
| bzip2 | bloques de 100 a 900 KB | Burrows-Wheeler, mover al frente, Huffman |
| xz y 7-Zip (**LZMA**, *Lempel-Ziv-Markov chain algorithm*) | hasta decenas o cientos de MiB | modelo de contexto con codificador aritmético por rangos |
| Zstandard o zstd ([RFC 8878](https://www.rfc-editor.org/rfc/rfc8878)) | ajustable, de KiB a cientos de MiB | ANS (en su variante **FSE**, *Finite State Entropy*, entropía de estados finitos) para largos y distancias; los literales siguen con Huffman |
| Brotli ([RFC 7932](https://www.rfc-editor.org/rfc/rfc7932)) | hasta 16 MiB | Huffman con contexto y un diccionario de palabras web |

Observa que el esquema «LZ77 y después un codificador aritmético» de la v3 no es un juguete: es, en lo esencial, lo que hace LZMA (que además modela el contexto de cada bit), y Zstandard usa **ANS** (*Asymmetric Numeral Systems*, sistemas numéricos asimétricos; [capítulo 6](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html)) para los largos y las distancias, con lo que gana velocidad sin perder la eficiencia del aritmético (los literales siguen con Huffman).

## Universalidad: por qué Lempel-Ziv alcanza la tasa de entropía de cualquier fuente estacionaria

LZ77 y LZ78 **no usan probabilidades**. No hay un modelo de la fuente, ni conteos, ni una tabla de frecuencias que Alicia y Beto tengan que acordar. Y sin embargo, Ziv y Lempel demostraron algo notable: para cualquier fuente **estacionaria** (*stationary*: sus estadísticas no cambian con el tiempo) y **ergódica** (*ergodic*: un solo texto largo basta para estimarlas), la longitud del archivo comprimido por símbolo tiende a la **tasa de entropía** $H$ del capítulo 2. Un código con esa propiedad se llama **universal** (*universal*).

El enunciado, para LZ78 (el más fácil de analizar): si $x_1^n$ viene de una fuente estacionaria y ergódica con tasa de entropía $H$ y el parseo produce $c(n)$ frases distintas, la longitud del código $\ell(x_1^n)$ cumple, con probabilidad 1,

$$
\lim_{n \to \infty} \frac{\ell(x_1^n)}{n} = H.
$$

Sin la demostración entera (está en Cover y Thomas, sección 13.5), el camino tiene cuatro pasos, y los dos primeros se pueden hacer completos.

**1. Cuánto cuesta cada frase.** Cada frase del parseo de LZ78 es una frase anterior (a lo sumo $c$ posibilidades) más un símbolo (de un alfabeto de $K$): cuesta $\log c + \log K$ bits, y el código completo, $\ell \approx c \log c + c \log K$. Todo se reduce a contar frases.

**2. Hay pocas frases.** Las $c$ frases son **distintas**, y de largo $l$ hay a lo sumo $K^l$. Entonces las frases de largo a lo sumo $L$ no pasan de $\sum_{l \le L} K^l \le 2K^L$. Con $L = \lfloor \log_K (c/4) \rfloor$ son a lo sumo $c/2$, así que **al menos la mitad** de las frases mide más de $L$, y el texto cumple $n \ge \tfrac{c}{2}(L+1) \ge \tfrac{c}{2}\log_K \tfrac{c}{4}$. Despejando, $c \log c = O(n)$ y, en particular, $c = O(n / \log n)$: el número de frases crece más lento que el texto. (Con más cuidado se llega a $c \le \frac{n}{(1-\varepsilon)\log_K n}$.) Moraleja: LZ78 nunca expande más que un factor constante, y el costo $c \log K$ de los símbolos nuevos es $o(n)$.

**3. La desigualdad de Ziv.** Para cualquier modelo de Markov $Q_k$ de orden $k$ (un modelo que predice cada símbolo con los $k$ anteriores), vale

$$
c \log c \ \le\ -\log Q_k(x_1^n \mid \text{estado inicial}) + n\,\varepsilon_k(n), \qquad \varepsilon_k(n) \to 0.
$$

Es el paso con el cálculo: se agrupan las frases por su contexto de $k$ símbolos, se usa que son distintas (la suma de las probabilidades de frases distintas bajo un mismo contexto no pasa de 1) y se cierra con la desigualdad de Jensen. **Lo que dice** es poderoso: LZ78 gasta, a lo sumo, lo mismo que el *mejor* modelo de Markov de orden $k$ (el que ya sabe la fuente) más un término que desaparece.

**4. Cerrar.** El teorema ergódico dice que, para el modelo de Markov de orden $k$ que mejor aproxima la fuente, $-\frac{1}{n}\log Q_k(x_1^n) \to H_k$, la entropía condicional de orden $k$ del capítulo 2, y que $H_k \downarrow H$ al subir $k$. Como $c = o(n)$ y el resto de los términos también, $\limsup \ell/n \le H_k$ para todo $k$, luego $\le H$. La otra desigualdad, $\ell/n \ge H$, es el teorema de codificación de fuente ([capítulo 4](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html)).

La advertencia: la convergencia es lentísima, del orden de $\log\log n/\log n$ en la redundancia. Por eso, en el texto real, **LZ no llega ni cerca de la entropía condicional**: el libro tiene $H_3 \approx 2{,}17$ bits por byte y nuestra v3 gasta 3,63. LZ77 solo ve repeticiones exactas; no aprende que después de «qu» viene casi siempre una «e».

## La transformada de Burrows-Wheeler y bzip2

Michael Burrows y David Wheeler, en un informe del laboratorio SRC (*Systems Research Center*) de DEC (*Digital Equipment Corporation*) de 1994 («A Block-Sorting Lossless Data Compression Algorithm»), propusieron algo que parece magia: **reordenar** el texto, sin perder nada, para que quede mucho más fácil de comprimir. La **transformada de Burrows-Wheeler** (*Burrows-Wheeler transform*, BWT) hace tres cosas:

1. Se agrega al final un **centinela** (*sentinel*, una marca de fin que no aparece en el texto) `$`, menor que cualquier letra, para marcar dónde acaba el texto.
2. Se escriben **todas las rotaciones** del texto (la palabra con la primera letra pasada al final, una y otra vez) y se **ordenan** alfabéticamente.
3. Se guarda solo la **última columna** de esa tabla (más un número: en qué fila quedó el texto original).

La figura lo hace con `ABRACADABRA$`: la transformada es `ARD$RCAAAABB`.

*Diagrama: **La BWT de ABRACADABRA.** Las doce rotaciones ordenadas, con $ menor que todo. La primera columna (F, azul) está ordenada; la última (L, naranja) es lo que se guarda: `ARD$RCAAAABB`. La fila 4 (verde) es el texto original. A la derecha, por qué ayuda y por qué se puede deshacer.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-diagrama-4))

¿Por qué ayuda? Fíjate en las filas ordenadas: las que están una junto a otra empiezan con el mismo contexto (por ejemplo, todas las rotaciones que comienzan con `ABRA`). La última letra de cada una es la que **precede** a ese contexto en el texto. Y en un texto en español, lo que precede a «ción» casi siempre es «a» o «i»: las letras que vienen antes de contextos iguales se parecen, y quedan **agrupadas en rachas**. Es una forma de traer el modelado de contexto a un compresor sin modelo.

¿Y por qué se puede deshacer? Las letras de la primera columna son las mismas que las de la última, ordenadas. Y la n-ésima `A` de la primera columna es la misma `A` del texto que la n-ésima de la última. Sabiendo eso, se parte de la fila del `$` y se va siguiendo la cadena de letras hasta recuperar el texto entero.

**bzip2** (Julian Seward, 1996) aprovecha las rachas en cuatro pasos: parte el archivo en bloques de 100 a 900 KB, aplica la BWT, hace **mover al frente** (*move-to-front*: cada letra se reemplaza por su posición en una lista que se reordena poniendo al frente la última letra vista, de modo que las rachas se vuelven ceros), agrupa los ceros y aplica Huffman. En texto es el mejor de los cuatro compresores de la práctica: sobre el Quijote, 605.962 bytes, 2,18 bits por byte.

> **Laboratorio interactivo: La transformada de Burrows-Wheeler: escribe una palabra, mira la tabla de rotaciones ordenadas y cómo la última columna agrupa letras iguales**
>
> Escribe una palabra o una frase corta (por omisión, `ABRACADABRA`) y mira las rotaciones ordenadas, la última columna, el resultado de mover al frente y el texto recuperado al deshacerla. Prueba `BANANA`, el comienzo del párrafo del curso y, con «Mezclar las letras», el mismo texto sin estructura: las rachas desaparecen y la transformada deja de ayudar. Cuenta cuántas rachas tiene el original y cuántas la última columna.
>
> La transformada de Burrows-Wheeler no comprime: reordena. Escribe todas las rotaciones del texto con $ al final, las ordena y se queda con la última columna. Letras que vienen después de contextos parecidos quedan juntas, y «mover al frente» (el paso siguiente de bzip2) convierte las rachas en ceros, que Huffman o el aritmético codifican casi gratis. Para deshacerla basta la última columna: cada letra se ordena y se sigue la cadena de posiciones. El texto se queda en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-lab-2

Una nota sobre el costo: ordenar $n$ rotaciones por separado costaría $O(n^2 \log n)$ en el peor caso. En la práctica se calcula con un **arreglo de sufijos** (*suffix array*) en tiempo casi lineal. La BWT salió del mundo de la compresión: es la base del **índice FM** (de Ferragina y Manzini) y de los alineadores de secuencias de **ADN** (ácido desoxirribonucleico) que buscan un fragmento en un genoma de miles de millones de letras sin recorrerlo (por ejemplo, BWA y Bowtie).

## Modelado de contexto: PPM y la mezcla de contextos

Hay otra manera de usar el contexto, directa. En lugar de reordenar el texto, **predecir** la siguiente letra con las anteriores y pasar esa predicción al codificador aritmético, la misma separación entre modelo y codificador del capítulo 6. En 1984, John Cleary e Ian Witten publicaron **PPM** (*Prediction by Partial Matching*, predicción por coincidencia parcial). La idea: para cada contexto de $k$ letras se guarda cuántas veces fue seguido por cada letra. Para predecir, se mira el contexto más largo; si la letra que sale **no** apareció nunca después de él, el modelo emite un símbolo de **escape** (*escape*) y repite la pregunta con un contexto más corto, hasta el orden 0 y, si hace falta, hasta el alfabeto completo.

La pregunta de diseño es cuánta probabilidad se reserva para el escape. La regla de Witten y Bell («The zero-frequency problem», 1991) dice: si un contexto se vio $n$ veces con $d$ letras distintas, la letra $s$ vista $c(s)$ veces recibe $c(s)/(n+d)$ y el escape recibe $d/(n+d)$. Mientras más variados los seguidores, más probable un escape. Si se mezclan los órdenes, la probabilidad final queda

$$
P_k(s) = \frac{c_k(s)}{n_k + d_k} + \frac{d_k}{n_k + d_k}\,P_{k-1}(s),
$$

y $P_{-1}$ es uniforme sobre el alfabeto. Es una **mezcla** (*blending*): cada orden aporta lo que sabe y deja pasar el resto.

*Diagrama: **Mezcla de contextos al estilo PPM (Witten-Bell).** De arriba abajo: cada orden reparte su probabilidad entre las letras que vio y un escape que pasa al orden siguiente. Con estas cuentas de ejemplo, la probabilidad de «a» es la suma de sus tres partes, unos 0,62, y costaría 0,68 bits.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-diagrama-5))

Los compresores de la familia PPM fueron durante años los mejores en texto (PPMd, de Dmitry Shkarin, está en 7-Zip y en WinRAR), y de ellos salieron los compresores de «mezcla de contextos» como **PAQ** (de Matt Mahoney, una familia de compresores de mezcla de contextos), que combinan las predicciones de decenas de modelos con una pequeña red neuronal. Cuestan tiempo y memoria, y por eso no son el `gzip` de nadie. Pero tienen la idea más importante del capítulo: **si predices mejor, comprimes mejor**. El capítulo 9 la lleva hasta los modelos de lenguaje; allí está la versión 4 del compresor, que es una mezcla de este tipo.

Un recordatorio de lo que vimos con cuentas: en el párrafo del curso, con 554 caracteres, los contextos largos **no pagan** (el orden 3 sale peor que el orden 0, 4,880 contra 4,360 bits por carácter con conteos de Laplace) porque casi no se repiten. En el libro entero las entropías condicionales empíricas bajan a $H_1 = 3{,}203$, $H_2 = 2{,}678$ y $H_3 = 2{,}172$ bits por byte, aunque esas estimaciones están sesgadas a la baja porque hay pocos datos por contexto largo. El contexto paga si hay suficiente texto.

### Práctica (en la terminal): Comprime el mismo archivo con gzip, bzip2, xz y zstd y compara con la entropía

Vas a comprimir `quijote.txt` (el Quijote completo del Proyecto Gutenberg, 2.225.777 bytes, el de la práctica del capítulo 1) con cuatro compresores y a calcular los bits por byte de cada uno. Trabaja en la carpeta `informacion`. Los programas de la terminal no cambian el original: crean copias comprimidas. Instálalos primero (en Windows no hace falta: más abajo hay un programa de Python que hace lo mismo):

```
# macOS
brew install xz zstd

# Linux
sudo apt install zstd xz-utils bzip2
```

```
# Windows
# (los programas de arriba no vienen con Windows: usa el programa de Python de abajo)
Set-Location $HOME\informacion
Get-ChildItem quijote.txt*

# macOS y Linux
cd ~/informacion
gzip -9 -k -f quijote.txt
bzip2 -9 -k -f quijote.txt
xz -9 -k -f quijote.txt
zstd -19 -f quijote.txt
ls -l quijote.txt quijote.txt.gz quijote.txt.bz2 quijote.txt.xz quijote.txt.zst
```

(`-k` conserva el original. En macOS el `gzip` y el `bzip2` ya vienen con el sistema; en Windows, usa el programa de Python.) En cualquier sistema, el programa siguiente comprime con los módulos `gzip`, `bz2` y `lzma` de la biblioteca estándar de Python y, si lo tienes (`pip install zstandard`), también con `zstandard`. Guárdalo como `compresores.py` en la carpeta `informacion`:

```
# compresores.py
"""Práctica del capítulo 7: los compresores de siempre contra la entropía.

Comprime un archivo con gzip (DEFLATE), bzip2 (BWT), xz (LZMA) y, si está instalado `zstandard`,
con zstd, y muestra tamaño, bits por byte y tiempo. Usa los módulos de la biblioteca estándar de
Python, así que sirve igual en Windows, macOS y Linux.

Uso:  python compresores.py quijote.txt
"""
import bz2
import collections
import gzip
import lzma
import math
import sys
import time

try:
    import zstandard
except ImportError:
    zstandard = None

def entropia0(datos: bytes) -> float:
    cuentas = collections.Counter(datos)
    n = len(datos)
    return -sum(c / n * math.log2(c / n) for c in cuentas.values())

COMPRESORES = [
    ("gzip -9 (DEFLATE)", lambda d: gzip.compress(d, 9)),
    ("bzip2 -9 (BWT)", lambda d: bz2.compress(d, 9)),
    ("xz -9 (LZMA)", lambda d: lzma.compress(d, preset=9)),
]
if zstandard:
    COMPRESORES += [
        ("zstd -3", lambda d: zstandard.ZstdCompressor(level=3).compress(d)),
        ("zstd -19", lambda d: zstandard.ZstdCompressor(level=19).compress(d)),
    ]

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    n = len(datos)
    print(f"{'archivo':<22}{n:>10} bytes   H0 = {entropia0(datos):.3f} bits/byte")
    for nombre, f in COMPRESORES:
        t0 = time.time()
        c = f(datos)
        print(f"{nombre:<22}{len(c):>10} bytes   {8 * len(c) / n:.3f} bits/byte   {time.time() - t0:5.1f} s")
```

Ejecútalo con el libro (en Windows, si prefieres un programa con interfaz, `winget install 7zip.7zip` instala 7-Zip, que comprime en gzip, bzip2 y xz):

```
# Windows
Set-Location $HOME\informacion
py compresores.py quijote.txt

# macOS y Linux
cd ~/informacion
python3 compresores.py quijote.txt
```

**Qué observar:** la primera línea da la entropía de orden 0, $H_0$ = 4,527 bits por byte, la del capítulo 2. Con el compresor de Python, `gzip -9` queda en 814.889 bytes (2,929 bits por byte; con el programa `gzip` de la terminal, 814.130 bytes, 2,93 bits), `bzip2 -9` en 605.962 (2,178), `xz -9` en 634.316 (2,280; en la terminal, 634.324) y `zstd` en 795.563 con nivel 3 (2,859) y 640.092 con nivel 19 (2,301). Todos bajan de $H_0$, que es el piso de un modelo de orden 0, uno que no mira repeticiones ni contexto, y **bzip2 gana**: el ordenamiento de la BWT aprovecha el contexto sin que nadie lo modele a mano. Compara con la versión 2 del compresor (4,529 bits por byte) y con la entropía condicional $H_3$ = 2,172 que calculaste en el capítulo 2. Los tiempos cambian de un equipo a otro: gzip y zstd terminan en una fracción de segundo y xz en un par de segundos.

## Complejidad de Kolmogorov: el límite que no se puede calcular (la computabilidad está en Teoría de la computación)

¿Cuál es el mejor compresor posible para **un** archivo en particular? La respuesta tiene nombre. Andréi Kolmogorov (1965), Ray Solomonoff (1964) y Gregory Chaitin (1966) definieron, cada uno por su lado, la **complejidad de Kolmogorov** (*Kolmogorov complexity*) de una cadena $x$ como el largo del programa más corto que, ejecutado en una máquina universal $U$ fija, imprime $x$ y se detiene:

$$
K(x) = \min\{\, |p| : U(p) = x \,\}.
$$

Un teorema de invarianza dice que cambiar de máquina universal solo cambia $K(x)$ en una constante que no depende de $x$. Con ella se definen la aleatoriedad y la información sin hablar de probabilidades: una cadena es **incompresible** (*incompressible*) cuando $K(x) \ge |x|$ salvo una constante, es decir, cuando ningún programa es más corto que ella misma.

*Diagrama: **Complejidad de Kolmogorov.** A la izquierda, una cadena con estructura («01» mil veces) tiene un programa de unos pocos bits; mil bits de una moneda no tienen otro programa que escribirlos. A la derecha, el argumento de conteo que lo explica. Abajo, la relación con los compresores: la salida de cualquier compresor más el tamaño de su descompresor es una cota superior de $K(x)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html#07-diagrama-6))

Tres hechos, el primero con su demostración:

- **Casi nada se comprime.** Hay $2^n$ cadenas de $n$ bits y menos de $2^{n-k}$ programas de menos de $n-k$ bits. Por lo tanto, a lo sumo una fracción $2^{-k}$ de las cadenas de $n$ bits tiene $K(x) < n - k$: con $k = 10$, menos del 0,1 % ahorra diez bits. Es el mismo argumento de conteo que explica por qué ningún compresor sin pérdida comprime todos los archivos.
- **Es cota de lo que hacen los compresores.** Si un compresor lleva $x$ a $C(x)$, entonces $K(x) \le |C(x)| + c$, con $c$ el tamaño del descompresor. El mejor compresor de nuestro libro da una cota superior de $K(\text{Quijote})$, sin saber si está cerca.
- **Con la entropía.** Para una fuente de símbolos independientes de entropía $H$, el valor esperado de $K(X_1^n)$ es $nH$ más un término del orden de $\log n$: lo que la entropía mide en promedio, $K$ lo mide por cadena. Es la misma frontera de Shannon, vista cadena por cadena.

El problema es que **$K$ no se puede calcular**: no existe ningún programa que, dada $x$, devuelva $K(x)$. Se puede acotar desde arriba (cada compresor lo hace) pero no se sabe cuán lejos se está del valor verdadero. Esa demostración es de Teoría de la computación: sale de la misma familia de argumentos que el problema de la parada, y está en [Teoría de la computación, cap. 10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html) (reducciones). Aquí basta lo siguiente: el «compresor perfecto» no existe, y cada compresor del capítulo es un intento de acercarse desde arriba.

Una aplicación sorprendente es la **distancia de compresión normalizada**: para medir cuánto se parecen dos archivos $x$ e $y$ se compara el tamaño comprimido de cada uno con el de los dos pegados, $\mathrm{NCD}(x,y) = \frac{C(xy) - \min\{C(x), C(y)\}}{\max\{C(x), C(y)\}}$. Cilibrasi y Vitányi (2005) la usaron para agrupar textos, genomas y música con solo un compresor corriente.

## El compresor, versión 3: LZ77 con el codificador aritmético

La v3 hace exactamente lo que dice el título: parte el archivo en ternas de LZ77 y las codifica con el `aritmetico.py` de la v2, **sin tocarlo**. Para eso cada terna se aplana en una lista de números menores que 256: el largo, (si el largo no es cero) la distancia menos 1 en dos bytes y el byte siguiente. Y el modelo que se enchufa al codificador es una pequeña máquina de cuatro fases: cada campo (largo, byte alto de la distancia, byte bajo, byte siguiente) tiene sus propias frecuencias adaptativas, y la fase avanza según lo que se acaba de codificar. Es la separación del capítulo 6 en acción: el codificador no sabe qué son los números; el modelo sí.

Guarda este programa como `lz77.py` en la carpeta `informacion`, junto a `aritmetico.py` (el del capítulo 6, del que importa `Fenwick`, `comprimir_aritmetico` y `descomprimir_aritmetico`):

```
# lz77.py
"""Compresor v3: LZ77 con el codificador aritmético (capítulo 7).

LZ77 parte el archivo en ternas (distancia, largo, siguiente): «copia `largo` bytes desde
`distancia` atrás y después escribe el byte `siguiente`». Las ternas se aplanan en una lista de
números menores que 256 y se codifican con `aritmetico.py` (el de la v2), que no se toca: lo único
que hace falta es un modelo con su misma interfaz (`total`, `intervalo`, `simbolo`, `actualizar`).
Aquí es un modelo que cambia de fase: primero el largo, luego (si hay coincidencia) los dos bytes
de la distancia y al final el byte siguiente, cada campo con sus propias frecuencias adaptativas.

Uso:  python lz77.py quijote.txt            (mide la v3 y comprueba que se descomprime igual)
      python lz77.py quijote.txt 32768      (con otra ventana)
"""
import sys
import time

from aritmetico import Fenwick, comprimir_aritmetico, descomprimir_aritmetico

VENTANA = 4096        # cuántos bytes hacia atrás se miran
MAX_LARGO = 255       # una coincidencia cabe en un byte
MINIMO = 3            # coincidencias más cortas no pagan su distancia: se escriben como letras
CADENA = 64           # candidatos que se prueban por posición (como zlib: no es la búsqueda exhaustiva)

def ternas(datos: bytes, ventana=VENTANA, minimo=MINIMO, cadena=CADENA):
    """Lista de (distancia, largo, siguiente). Coincidencia más larga dentro de la ventana; en
    empate, la más cercana; puede solaparse con lo que se está codificando. Sin coincidencia:
    (0, 0, byte). Siempre queda un «siguiente»: si la coincidencia llegara al final, se acorta.
    Con `cadena=None` la búsqueda es exhaustiva; con `minimo=1` da las mismas ternas que el
    laboratorio del capítulo."""
    n = len(datos)
    cabezas = {}                       # primeros `minimo` bytes -> posiciones donde empiezan
    salida, i = [], 0
    while i < n:
        mejor_l, mejor_d = 0, 0
        limite = min(MAX_LARGO, n - 1 - i)
        if limite >= minimo:
            lista = cabezas.get(datos[i:i + minimo])
            if lista:
                probados = 0
                for k in range(len(lista) - 1, -1, -1):       # de la más cercana a la más lejana
                    j = lista[k]
                    if i - j > ventana or (cadena is not None and probados >= cadena):
                        break
                    probados += 1
                    if mejor_l and datos[j + mejor_l] != datos[i + mejor_l]:
                        continue                              # no supera a la mejor: ni se mide
                    largo = minimo
                    while largo < limite and datos[j + largo] == datos[i + largo]:
                        largo += 1
                    if largo > mejor_l:
                        mejor_l, mejor_d = largo, i - j
                        if largo == limite:
                            break
        if mejor_l >= minimo:
            salida.append((mejor_d, mejor_l, datos[i + mejor_l]))
            paso = mejor_l + 1
        else:
            salida.append((0, 0, datos[i]))
            paso = 1
        for p in range(i, min(i + paso, n - minimo + 1)):     # todo lo que se pasó queda en la ventana
            cabezas.setdefault(datos[p:p + minimo], []).append(p)
        i += paso
    return salida

def reconstruir(lista) -> bytes:
    """Deshace las ternas. Copiar byte a byte permite que la coincidencia se solape."""
    salida = bytearray()
    for distancia, largo, siguiente in lista:
        for _ in range(largo):
            salida.append(salida[-distancia])
        salida.append(siguiente)
    return bytes(salida)

class ModeloAlfabeto:
    """Frecuencias adaptativas sobre `n` símbolos, con la interfaz del modelo de aritmetico.py."""

    INCREMENTO, LIMITE = 32, 1 << 16

    def __init__(self, n):
        self.n = n
        self.f = Fenwick(n)
        self.c = [1] * n
        for s in range(n):
            self.f.sumar(s, 1)
        self.total = n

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
            self.f, self.total = Fenwick(self.n), 0
            for i in range(self.n):
                self.c[i] = (self.c[i] + 1) // 2
                self.f.sumar(i, self.c[i])
                self.total += self.c[i]

class ModeloTernas:
    """Cuatro modelos y una fase: largo -> (distancia alta, distancia baja) -> siguiente.
    Si el largo es 0 no hay distancia y se salta directo al byte siguiente."""

    LARGO, ALTA, BAJA, SIGUIENTE = range(4)

    def __init__(self):
        self.m = [ModeloAlfabeto(256) for _ in range(4)]
        self.fase = self.LARGO

    @property
    def total(self):
        return self.m[self.fase].total

    def intervalo(self, s):
        return self.m[self.fase].intervalo(s)

    def simbolo(self, objetivo):
        return self.m[self.fase].simbolo(objetivo)

    def actualizar(self, s):
        self.m[self.fase].actualizar(s)
        if self.fase == self.LARGO:
            self.fase = self.ALTA if s else self.SIGUIENTE
        elif self.fase == self.SIGUIENTE:
            self.fase = self.LARGO
        else:
            self.fase += 1

def aplanar(lista) -> bytes:
    """(d, l, c) -> l, [(d-1) >> 8, (d-1) & 255], c. La distancia 1..65536 se guarda como d-1 en dos bytes."""
    plano = bytearray()
    for d, l, c in lista:
        plano.append(l)
        if l:
            plano += bytes(((d - 1) >> 8, (d - 1) & 255))
        plano.append(c)
    return bytes(plano)

def desaplanar(plano: bytes):
    lista, i = [], 0
    while i < len(plano):
        l = plano[i]
        if l:
            d = ((plano[i + 1] << 8) | plano[i + 2]) + 1
            lista.append((d, l, plano[i + 3]))
            i += 4
        else:
            lista.append((0, 0, plano[i + 1]))
            i += 2
    return lista

def comprimir(datos: bytes, ventana=VENTANA) -> bytes:
    """v3. La distancia ocupa dos bytes, así que la ventana llega hasta 65536."""
    assert ventana <= 65536, "la distancia se guarda en 16 bits"
    return comprimir_aritmetico(aplanar(ternas(datos, ventana)), ModeloTernas())

def descomprimir(paquete: bytes) -> bytes:
    return reconstruir(desaplanar(descomprimir_aritmetico(paquete, ModeloTernas())))

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    ventana = int(sys.argv[2]) if len(sys.argv) > 2 else VENTANA
    t0 = time.time()
    lista = ternas(datos, ventana)
    con = sum(1 for t in lista if t[1])
    print(f"original: {len(datos)} bytes")
    print(f"ternas: {len(lista)} ({con} con coincidencia, largo medio {sum(t[1] for t in lista) / max(con, 1):.2f}); {time.time() - t0:.1f} s")
    paquete = comprimir(datos, ventana)
    print(f"v3 LZ77 + aritmético: {len(paquete)} bytes ({8 * len(paquete) / len(datos):.4f} bits/byte); {time.time() - t0:.1f} s")
    assert descomprimir(paquete) == datos
    print(f"descomprime igual al original; {time.time() - t0:.1f} s en total")
```

Algunas decisiones, para que se vean: la ventana por omisión es de 4.096 bytes; no se usan coincidencias de menos de 3 bytes; y por velocidad, de cada posición solo se prueban los 64 candidatos más cercanos de la cadena de *hash*, como hace zlib, de modo que la «coincidencia más larga» es la más larga **entre esos candidatos**. Con `cadena=None` y `minimo=1`, el mismo código da exactamente las ternas del laboratorio, incluidas las seis de `ABRACADABRA`.

### Práctica (en la terminal): Mide la versión 3 sobre el libro completo y mira el efecto de la ventana

Con `aritmetico.py`, `lz77.py` y `quijote.txt` en la carpeta `informacion`, ejecuta el script con la ventana por omisión y con otras dos. Cada corrida tarda unos 20 a 40 segundos (comprime y comprueba que al descomprimir sale el mismo archivo).

```
# Windows
Set-Location $HOME\informacion
py lz77.py quijote.txt
py lz77.py quijote.txt 1024
py lz77.py quijote.txt 32768

# macOS y Linux
cd ~/informacion
python3 lz77.py quijote.txt
python3 lz77.py quijote.txt 1024
python3 lz77.py quijote.txt 32768
```

**Qué observar:** con la ventana de 4.096, el programa dice que el libro se parte en 489.149 ternas (362.947 con coincidencia, de largo medio 4,78) y que la v3 ocupa **1.011.059 bytes**, 3,634 bits por byte. La v2 (aritmético de orden 0) daba 1.259.918 bytes, 4,529 bits por byte: ver lo repetido ahorra casi el 20 %. Con la ventana de 1.024 sube a 1.084.453 bytes (3,898) y con la de 32.768 baja a 919.445 (3,305): una ventana más grande encuentra más repetidos, aunque cada distancia cuesta más bits. Pero la v3 queda por detrás de `gzip -9` (814.130 bytes, 2,93), porque DEFLATE usa la misma ventana de 32 KiB y una cadena de candidatos más profunda, y de `bzip2`. Y sobre el párrafo corto (566 bytes), la v3 da 349 bytes: **peor** que la v2 (335 bytes), porque con tan poco texto hay casi nada que copiar y el modelo no alcanza a aprender las frecuencias de las ternas.

La v3 no gana por una razón profunda sino por estructura: separa lo que es **repetición exacta** (LZ77) de lo que es **estadística** (el aritmético), y cada pieza hace lo que sabe. La v4, en el capítulo 9, hace la apuesta contraria: no copia, **predice** con el contexto, y con eso baja a menos de lo que logra bzip2.

## La idea clave

Lo repetido se describe con una referencia a la primera vez (LZ77, LZ78, LZW, DEFLATE), y el contexto hace que lo siguiente sea más predecible (BWT, PPM). **Lempel-Ziv no necesita saber nada de la fuente y aun así tiende a la entropía, pero lentamente: por eso en texto ganan los compresores que modelan el contexto.** Quedan dos puertas abiertas: el capítulo 8 acepta perder algo para comprimir mucho más, y el capítulo 9 lleva la predicción hasta sus últimas consecuencias.

## Pruébate

### Pruébate

- **¿Qué terna produce LZ77 para la última `A` de `ABRACADABRA` y qué significa cada número?**
  Respuesta: $(7, 3, \mathrm{A})$: retrocede 7 posiciones, copia 3 letras (`ABR`) y escribe la `A`.
- **¿Por qué el decodificador de LZ77 copia símbolo por símbolo y no de golpe?**
  Respuesta: Porque la coincidencia puede solaparse con lo que se está escribiendo: en $(1, 6, \mathrm{A})$ se copian letras que se acaban de escribir en el mismo paso.
- **En LZW, ¿por qué el diccionario no se envía?**
  Respuesta: Porque empieza con los símbolos individuales y cada código que se emite agrega exactamente una entrada, con la misma regla en los dos extremos: el decodificador la reconstruye.
- **¿Por qué DEFLATE no llega a bzip2 ni a xz en texto, si usa LZ77 y Huffman?**
  Respuesta: Porque Huffman codifica los literales con orden 0, sin contexto, y porque su ventana es de solo 32 KiB; bzip2 y los aritméticos con contexto aprovechan lo que precede a cada símbolo.
- **¿Qué es lo que hace que la BWT se pueda deshacer con solo la última columna y un número?**
  Respuesta: Que la primera columna son las mismas letras ordenadas, y la n-ésima aparición de una letra en la primera columna es la misma aparición que la n-ésima en la última. Siguiendo esa correspondencia desde el `$` se recorre el texto.
- **Si Lempel-Ziv es universal, ¿por qué la v3 gasta 3,63 bits por byte con $H_3 \approx 2{,}17$?**
  Respuesta: Porque la convergencia a la entropía es muy lenta (redundancia del orden de $\log\log n / \log n$) y LZ77 solo ve repeticiones exactas; la estructura estadística del texto vive en el contexto.
- **¿Por qué no existe un compresor perfecto que logre $K(x)$ para todo archivo?**
  Respuesta: Porque $K$ no es computable: se puede acotar desde arriba con cualquier compresor, pero ningún programa calcula su valor.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona un arreglo de sufijos y por qué permite calcular la BWT sin ordenar todas las rotaciones?
   Pista: busca «suffix array Burrows-Wheeler transform».
2. ¿Qué son la «evaluación perezosa» (*lazy matching*) y los niveles 1 a 9 de zlib, y qué parámetros cambian entre un nivel y otro?
   Pista: busca «zlib deflate_lazy lazy matching».
3. ¿Qué es la «mezcla logística» (*logistic mixing*) y por qué PAQ prefiere sumar logaritmos de probabilidades en lugar de promediar probabilidades?
   Pista: busca «logistic mixing paq Mahoney stretch squash».
4. ¿Qué es una «bomba zip» (*zip bomb*) y por qué se puede construir con DEFLATE?
   Pista: piensa en qué pasa con una ventana que se copia a sí misma una y otra vez.
5. ¿Qué es el índice FM y cómo busca un patrón en un texto usando solo la BWT?
   Pista: busca «FM-index backward search».

## Para saber más

### Para saber más

- [RFC 1951: DEFLATE Compressed Data Format Specification](https://www.rfc-editor.org/rfc/rfc1951) · la especificación completa y corta de DEFLATE, en inglés
- [RFC 8878: Zstandard Compression and the application/zstd Media Type](https://www.rfc-editor.org/rfc/rfc8878) · cómo funciona zstd, con ANS, en inglés
- [Matt Mahoney: Data Compression Explained](http://mattmahoney.net/dc/dce.html) · LZ, BWT, PPM y mezcla de contextos, libro gratuito en inglés
- [Large Text Compression Benchmark](http://mattmahoney.net/dc/text.html) · cuánto comprime cada programa un texto de 1 GB, en inglés
- [David MacKay, Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/) · los capítulos 6 y 7 sobre códigos de flujo, gratis, en inglés
