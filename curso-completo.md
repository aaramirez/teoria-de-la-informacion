# Teoría de la información

> La medida de Shannon y lo que permite: entropía, información mutua, compresión con Huffman, codificación aritmética y LZ, compresión con pérdida, capacidad de canal y códigos correctores de Hamming a LDPC, con un compresor que se construye en el curso.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/teoria-de-la-informacion/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Medir la información

Una sola definición, la sorpresa de un evento, y todo lo que se deriva de ella.

### 01. Qué es la información: la medida de Shannon

La sorpresa de un evento, el bit como unidad y por qué el significado no entra en la cuenta.

- El problema de la comunicación según Shannon (1948): fuente, codificador, canal y receptor
- Información sin significado: lo que se mide es la incertidumbre
- La sorpresa de un evento: −log p, y por qué tiene que ser un logaritmo
- El bit, el nat y el dígito decimal
- Veinte preguntas: la información como número de preguntas de sí o no
- El compresor, versión 0: contar las letras de un texto

**Laboratorios**

- Adivina un número con preguntas de sí o no: compara tu estrategia con la búsqueda binaria y con el mínimo log₂ n
- Pega un texto y mira la frecuencia y la sorpresa de cada letra, de la «e» a la «w»

**La idea clave:** La información de un evento es cuánto te sorprende: −log₂ p bits.

### 02. Entropía: la sorpresa promedio

La entropía de una fuente, sus propiedades, la entropía conjunta y condicional, y la tasa de entropía de un idioma.

- La entropía como sorpresa esperada, y el teorema de unicidad de Shannon
- Propiedades: no negativa, máxima con la distribución uniforme
- La entropía binaria y su curva
- Entropía conjunta, condicional y la regla de la cadena
- Fuentes con memoria: cadenas de Markov y tasa de entropía
- La entropía del español: el juego de adivinar la siguiente letra

**Laboratorios**

- Mueve las probabilidades de una distribución de cuatro símbolos y mira la entropía y el punto donde es máxima
- Adivina la siguiente letra de una frase: el laboratorio estima la entropía del idioma con tus aciertos

**La idea clave:** La entropía es el promedio de bits por símbolo que hacen falta, como mínimo, para describir una fuente.

### 03. Información mutua, divergencia KL y entropía cruzada

Cuánto dice una variable de otra, cuánto cuesta usar la distribución equivocada y la desigualdad del procesamiento de datos.

- Información mutua: lo que se reduce la incertidumbre de X al conocer Y
- El diagrama de Venn de la información, y dónde engaña
- Divergencia de Kullback-Leibler y la desigualdad de Gibbs, con la demostración por Jensen
- Entropía cruzada: los bits que gastas al codificar con la distribución equivocada
- La desigualdad del procesamiento de datos: procesar no crea información
- Su uso como función de pérdida para entrenar modelos está en Aprendizaje automático

**Laboratorios**

- Dos variables con una tabla de probabilidad conjunta que editas: mira H(X), H(Y), H(X|Y) e I(X;Y) en el diagrama
- Codifica un texto con la distribución de letras de otro idioma: mira los bits de más, que son exactamente la divergencia KL

**La idea clave:** Usar la distribución equivocada cuesta D(p‖q) bits de más por símbolo; la divergencia KL es ese sobrecosto.

## Parte 2 · Comprimir sin perder

El primer límite de Shannon y los códigos que se le acercan, del árbol de Huffman al modelado de contexto.

### 04. Códigos de fuente y el primer teorema de Shannon

Códigos prefijo, la desigualdad de Kraft-McMillan y por qué nadie comprime por debajo de la entropía.

- Códigos de longitud fija y variable: el Morse como ejemplo
- Códigos unívocamente decodificables y códigos prefijo
- Los árboles de código y la desigualdad de Kraft-McMillan
- La cota inferior: la longitud media nunca es menor que la entropía, con la demostración
- El teorema de codificación de fuente: codificar por bloques para acercarse a H
- Secuencias típicas y la propiedad de equipartición asintótica

**Laboratorios**

- Arma un código prefijo arrastrando símbolos a un árbol: mira la suma de Kraft, la longitud media y la entropía
- Secuencias típicas: lanza monedas cargadas de largo n creciente y mira cómo casi toda la probabilidad se concentra en 2^(nH) secuencias

**La idea clave:** Ningún código sin pérdida baja de la entropía, y codificando por bloques se puede llegar tan cerca como se quiera.

### 05. El código de Huffman

El algoritmo de Huffman, su demostración de optimalidad y el compresor que gana su primera versión real.

- El trabajo de curso de Huffman (1952) y el código de Shannon-Fano que superó
- El algoritmo: unir siempre los dos menos probables
- La demostración de optimalidad por intercambio e inducción
- Huffman canónico: guardar el código con solo las longitudes
- Huffman adaptativo: sin pasar dos veces por el archivo
- El límite: hasta un bit de más por símbolo cuando una probabilidad es grande
- El compresor, versión 1: comprimir y descomprimir un texto con Huffman

**Laboratorios**

- Construye el árbol de Huffman paso a paso con las frecuencias de tu texto y mira el código de cada letra
- Sube la probabilidad de un símbolo hacia 1 y mira la distancia entre la longitud de Huffman y la entropía

**La idea clave:** Codicioso y óptimo: unir siempre los dos menos probables da el mejor código prefijo símbolo a símbolo.

### 06. Codificación aritmética y ANS

Un mensaje entero como un número en un intervalo, la separación entre modelo y codificador, y los sistemas numéricos asimétricos.

- El mensaje como un subintervalo de [0, 1)
- Codificar y decodificar con precisión finita: renormalizar el intervalo
- Por qué se acerca a la entropía incluso con probabilidades sesgadas
- Separar el modelo del codificador: la idea más importante de la compresión moderna
- Modelos adaptativos: aprender las probabilidades mientras se comprime
- Sistemas numéricos asimétricos (ANS, Duda): la velocidad de Huffman con la eficiencia aritmética, en zstd
- El compresor, versión 2: codificador aritmético con modelo adaptativo

**Laboratorios**

- El intervalo que se encoge: escribe una palabra y mira cada letra estrechar el intervalo, con los bits que ya quedan fijos
- Huffman frente a aritmético en un texto con una letra muy frecuente: mira los bits por símbolo de cada uno contra la entropía

**La idea clave:** Separar el modelo, que predice probabilidades, del codificador, que las convierte en bits: mejorar la compresión es mejorar la predicción.

### 07. Compresión por diccionario y por contexto: LZ, DEFLATE y PPM

Lempel-Ziv, DEFLATE, la transformada de Burrows-Wheeler y el modelado de contexto, con lo que usan ZIP, PNG y zstd.

- LZ77: referencias a lo que ya se vio, con ventana deslizante
- LZ78 y LZW: el diccionario que se construye solo (y la historia de la patente del GIF)
- DEFLATE: LZ77 más Huffman, en ZIP, gzip y PNG
- Universalidad: por qué Lempel-Ziv alcanza la tasa de entropía de cualquier fuente estacionaria
- La transformada de Burrows-Wheeler y bzip2
- Modelado de contexto: PPM y la mezcla de contextos
- Complejidad de Kolmogorov: el límite que no se puede calcular (la computabilidad está en Teoría de la computación)
- El compresor, versión 3: LZ77 con el codificador aritmético

**Laboratorios**

- LZ77 animado: mira la ventana, las coincidencias y las ternas (distancia, largo, siguiente) que salen de tu texto
- La transformada de Burrows-Wheeler: escribe una palabra, mira la tabla de rotaciones ordenadas y cómo la última columna agrupa letras iguales

**Prácticas**

- Comprime el mismo archivo de texto con `gzip`, `bzip2`, `xz` y `zstd` (en Windows, con 7-Zip) y compara tamaños y tiempos. Qué observar: los bits por carácter de cada uno contra la entropía de orden 0 que calculaste en el capítulo 2

**La idea clave:** Lo repetido se describe con una referencia a la primera vez; el contexto hace que lo siguiente sea más predecible.

## Parte 3 · Predecir y perder

Cuando se acepta perder algo, y cuando el mejor compresor resulta ser el mejor predictor.

### 08. Compresión con pérdida: tasa-distorsión, cuantización y transformadas

La función tasa-distorsión, la cuantización escalar y vectorial, y la codificación por transformada de JPEG y del audio.

- Qué se puede perder: distorsión medida y distorsión percibida
- La función tasa-distorsión de Shannon y su ejemplo gaussiano
- Cuantización escalar y el algoritmo de Lloyd-Max
- Cuantización vectorial y la relación con k-medias
- Codificación por transformada: la DCT concentra la energía
- JPEG por dentro: bloques, DCT, cuantización y Huffman
- Audio y video en una línea: modelos psicoacústicos y predicción de movimiento

**Laboratorios**

- Comprime una imagen tuya con JPEG hecho en la página: mueve la calidad y mira los coeficientes DCT que se anulan, el tamaño y el error
- La curva tasa-distorsión de una fuente gaussiana: cuantiza con más o menos niveles y mira qué tan cerca quedas de la curva teórica

**La idea clave:** Con pérdida se elige el punto de la curva tasa-distorsión: menos bits a cambio de un error que se mide o que no se nota.

### 09. Comprimir es predecir: información y aprendizaje automático

Por qué un buen modelo de probabilidad es un buen compresor, y las ideas de la información que usa el aprendizaje automático.

- La equivalencia: un modelo que asigna probabilidades define un código, y viceversa
- Bits por carácter y perplejidad: la misma medida con otro nombre
- Un modelo de lenguaje como compresor: el compresor, versión 4
- Longitud mínima de descripción (MDL): elegir el modelo que más comprime los datos
- El cuello de botella de la información
- Lo que es del aprendizaje automático (la entropía cruzada como pérdida, los árboles con ganancia de información) se usa allá y se enlaza aquí

**Laboratorios**

- Tres predictores de la siguiente letra (frecuencias, orden 2 y una red pequeña) conectados al mismo codificador aritmético: mira los bits por carácter de cada uno
- MDL: ajusta polinomios de grado creciente a unos puntos y mira cuándo el costo del modelo más el de los errores deja de bajar

**La idea clave:** Comprimir y predecir son el mismo problema: cada bit que ahorras es una predicción que acertaste.

## Parte 4 · Comunicar con ruido

El segundo límite de Shannon: cuánto se puede enviar sin errores por un canal que se equivoca, y los códigos que se le acercan.

### 10. Capacidad de canal y el teorema de Shannon

Canales discretos sin memoria, la capacidad como máximo de la información mutua y el teorema de codificación de canal.

- El canal como probabilidad condicional: el binario simétrico y el de borrado
- La capacidad: el máximo de I(X;Y) sobre las entradas
- Repetir no basta: la tasa se va a cero
- El teorema de codificación de canal: por debajo de la capacidad, el error puede ser tan pequeño como se quiera
- La demostración con códigos al azar y decodificación por secuencias típicas, y el inverso con Fano
- El canal gaussiano y la fórmula de Shannon-Hartley: C = B log₂(1 + S/N) (las señales y los medios físicos están en Cómo funciona un telco)

**Laboratorios**

- Un canal binario simétrico: mueve la probabilidad de error y mira la capacidad, y compara con la tasa de un código de repetición
- Shannon-Hartley: cambia el ancho de banda y la relación señal-ruido y mira la capacidad, con la frontera que ningún sistema cruza

**La idea clave:** Todo canal con ruido tiene una capacidad: por debajo de ella se puede comunicar casi sin errores, por encima es imposible.

### 11. Códigos correctores: Hamming, códigos lineales y Reed-Solomon

Distancia mínima, códigos lineales con matrices generadora y de control, Hamming, CRC y Reed-Solomon en los QR.

- Detectar y corregir: la distancia de Hamming y las esferas alrededor de cada palabra
- El código de Hamming (7,4) y el síndrome
- Códigos lineales: matriz generadora, matriz de control y decodificación por síndrome
- Las cotas: de Hamming (códigos perfectos), de Singleton y de Gilbert-Varshamov
- Códigos cíclicos y el CRC como código de detección (su uso en las tramas está en Redes de computadoras)
- Campos finitos en lo justo y Reed-Solomon: corregir ráfagas en CD, QR y discos
- El compresor protegido, versión 5: el archivo comprimido cruza un canal con ruido

**Laboratorios**

- Hamming (7,4): escribe cuatro bits, voltea uno de los siete y mira cómo el síndrome señala cuál fue
- Un código QR que se ensucia: tapa una parte creciente y mira hasta dónde Reed-Solomon lo recupera según el nivel de corrección

**Prácticas**

- Genera un código QR con una herramienta pública gratuita en los cuatro niveles de corrección (L, M, Q, H), tápale una esquina y léelo con el teléfono. Qué observar: desde qué porcentaje tapado deja de leerse en cada nivel

**La idea clave:** Separar las palabras del código lo suficiente: con distancia mínima d se corrigen ⌊(d−1)/2⌋ errores.

### 12. Códigos modernos: LDPC, turbo y polares, a un paso de la capacidad

Decodificación iterativa en grafos, los códigos que redescubrieron a Gallager y los polares que alcanzan la capacidad.

- Códigos convolucionales y el algoritmo de Viterbi
- Los códigos turbo (1993): la sorpresa de quedar a 0,5 dB del límite
- Códigos LDPC (Gallager, 1962): matrices de control dispersas y grafos de Tanner
- Decodificación por propagación de creencias: mensajes entre nodos de variable y de control
- Códigos polares (Arıkan, 2009): la polarización del canal y la primera construcción que alcanza la capacidad
- Dónde están: Wi-Fi, 5G, discos y comunicaciones espaciales (las redes móviles están en Cómo funciona un telco)
- Cierre: el compresor y el código, los dos límites de Shannon en un mismo sistema

**Laboratorios**

- Viterbi en un trellis: envía una secuencia con errores y mira el camino de menor costo que elige el decodificador
- Propagación de creencias en un grafo de Tanner: avanza iteración por iteración y mira cómo los bits dudosos se corrigen
- Curvas de tasa de error: compara Hamming, un código de repetición, LDPC y el límite de Shannon al subir el ruido

**La idea clave:** Decodificar iterando sobre un grafo disperso, con probabilidades y no con decisiones duras, es lo que llevó los códigos hasta la capacidad.

---

# Qué es la información: la medida de Shannon

*Alicia quiere enviarle a Beto un párrafo del Quijote y quiere saber cuánto cuesta enviarlo: cuántos bits, como mínimo. Para contestar hay que medir la información, y en 1948 Claude Shannon la midió con una sola idea: la sorpresa de un evento, −log₂ p. Este capítulo la define, demuestra por qué tiene que ser un logaritmo, la convierte en el juego de las veinte preguntas y escribe la versión 0 del compresor del curso, que todavía no comprime nada: solo cuenta las letras de un texto y mide cuánto sorprende cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema de la comunicación según Shannon (1948): fuente, codificador, canal y receptor

En julio y octubre de 1948, Claude Shannon, un matemático de los **Laboratorios Bell** (*Bell Telephone Laboratories*, el centro de investigación de la compañía telefónica de Estados Unidos), publicó en dos entregas de la revista *Bell System Technical Journal* un artículo de unas 80 páginas: «A Mathematical Theory of Communication» («Una teoría matemática de la comunicación»). Abre con una frase que resume el curso entero: el problema fundamental de la comunicación es reproducir en un punto, de forma exacta o aproximada, un mensaje elegido en otro punto.

Para atacar ese problema, Shannon lo dibujó como cinco piezas en fila, una imagen que hoy está en todos los libros de telecomunicaciones. En este curso las usamos con dos personajes: **Alicia** envía y **Beto** recibe.

*Diagrama: **El esquema de Shannon.** La **fuente** (*information source*) elige un mensaje; el **codificador** (*transmitter*) lo traduce a señales, aquí bits; el **canal** (*channel*) los transporta y es donde entra el **ruido** (*noise*); el **decodificador** (*receiver*) deshace la traducción y el **destino** (*destination*) lee el mensaje. Abajo, los dos límites que dan forma al curso: la **entropía** (*entropy*) de la fuente, el mínimo de bits por símbolo que hacen falta para describirla, es decir, cuánto se puede comprimir; y la **capacidad** (*capacity*) del canal, la cantidad máxima de información por uso que se puede enviar sin errores.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#01-diagrama-1))

La figura tiene una virtud: separa dos problemas que antes se mezclaban. El primero vive del lado de la fuente: **¿cuántos bits hacen falta, como mínimo, para describir lo que la fuente produce?** Es el problema de la **compresión** (*compression*), y su respuesta es la entropía, que se define en el capítulo 2. El segundo vive del lado del canal: **¿cuántos bits por segundo se pueden enviar sin que el ruido los dañe?** Es el problema de la **corrección de errores** (*error correction*), y su respuesta es la capacidad, del capítulo 10. Shannon demostró que cada pregunta tiene una respuesta exacta y que los dos problemas se pueden resolver por separado sin perder nada. Por eso el curso tiene dos mitades: comprimir primero, proteger después.

Un detalle que conviene tener presente desde ya: el canal puede ser un cable, una fibra, el aire entre una antena y un teléfono, un disco duro o una hoja de papel con un código **QR** (*Quick Response*, respuesta rápida). Todo lo que guarda o transporta datos es un canal para Shannon. La parte física (cómo se codifican los bits en ondas o en luz) está en [Cómo funciona un telco](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html); aquí el canal es una caja que a veces se equivoca.

## Información sin significado: lo que se mide es la incertidumbre

Shannon fue tajante: los mensajes suelen tener significado, pero los aspectos semánticos de la comunicación son irrelevantes para el problema de ingeniería. Una línea telefónica cuesta lo mismo si la conversación es una declaración de amor o una lista de compras. Lo único que le importa a la teoría es que el mensaje **se eligió entre varios posibles**: si el receptor ya sabía cuál iba a ser, el mensaje no le dice nada.

> **Imagínalo así.** Piensa en un telegrama cobrado por palabra. Un servicio de alerta le envía a un guardabosques, cada día, un mensaje: «no hay novedad». Todos los días, durante años. El día que llega «hay incendio», ese mensaje vale muchísimo más que los mil anteriores, aunque tenga las mismas palabras de largo. La información no está en las letras: está en **cuánto te sorprende** el mensaje, es decir, en cuánto descarta de lo que podía haber pasado.

Eso permite poner números. Supón que el 99 % de los días no hay novedad y el 1 % hay incendio. «No hay novedad» casi no sorprende; «hay incendio» sorprende mucho. Más adelante este capítulo dará la fórmula exacta; por ahora basta el resultado: «no hay novedad» aporta 0,0145 bits y «hay incendio», 6,64 bits. El promedio diario es apenas 0,081 bits: un registro de años de partes meteorológicos casi vacíos se comprime a casi nada, y eso es precisamente lo que hace un **compresor** (*compressor*), un programa que codifica un archivo en menos bits y puede devolver el original.

Hay una consecuencia que choca con la intuición. Una frase con sentido como «el sol sale por el este» tiene poca información (todos la podían prever), y una cadena de letras al azar como `xqzv wdkp` tiene mucha, porque cada letra era imprevisible. La teoría de la información no mide si algo es **importante** ni **verdadero**, sino si era **predecible**. Tampoco mide el tamaño del mensaje: un archivo de un gigabyte lleno de ceros tiene casi cero información, y 16 bytes de una clave criptográfica aleatoria tienen 128 bits completos.

## La sorpresa de un evento: −log p, y por qué tiene que ser un logaritmo

Queremos una función $I(p)$ que dé la **información** (o **sorpresa**, *surprisal*) de un evento de probabilidad $p$. Pidámosle lo mínimo que exige el sentido común:

1. **Un evento seguro no sorprende:** $I(1) = 0$, y $I(p) \ge 0$ para toda $p$.
2. **Lo menos probable sorprende más:** si $p < p'$, entonces $I(p) > I(p')$, es decir, $I$ decrece con $p$.
3. **Un cambio pequeño de la probabilidad es un cambio pequeño de la sorpresa:** $I$ es continua en $(0, 1]$.
4. **La sorpresa de eventos independientes se suma:** si $A$ y $B$ son independientes, enterarse de que ocurrieron los dos sorprende lo que sorprende $A$ más lo que sorprende $B$. Como la probabilidad de los dos es $p\,q$, pedimos $I(p\,q) = I(p) + I(q)$.

La cuarta es la que decide todo. Se justifica con un ejemplo: lanzar dos monedas. Cada una da el mismo mensaje y cada una cuesta lo mismo; recibir las dos resultados debe costar el doble. Pero las probabilidades no se suman, se **multiplican** (la de los dos resultados es $\frac12 \cdot \frac12 = \frac14$). Lo único que convierte productos en sumas es el logaritmo.

**Teorema 1.1** (la sorpresa es un logaritmo). Una función $I:(0,1] \to [0,\infty)$ continua, estrictamente decreciente y con $I(p\,q) = I(p) + I(q)$ para todo $p, q \in (0,1]$ es de la forma

$$
I(p) = -k \log p \qquad \text{con } k > 0.
$$

**Demostración · [Teorema 1.1](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#c1-sorpresa).** Cambiamos de variable para pasar de productos a sumas. Sea $g(x) = I(e^{-x})$ para $x \ge 0$. Como $e^{-(x+y)} = e^{-x} e^{-y}$, la propiedad 4 se vuelve

$$
g(x + y) = g(x) + g(y) \qquad \text{para todo } x, y \ge 0,
$$

y $g$ es continua (composición de continuas) y estrictamente creciente (porque $I$ es estrictamente decreciente y $e^{-x}$ también).

*Paso 1: los enteros.* Aplicando la ecuación $n$ veces, $g(n x) = n\,g(x)$ para todo entero $n \ge 1$. En particular, $g(0) = g(0) + g(0)$ da $g(0) = 0$.

*Paso 2: los racionales.* Sea $c = g(1)$. Para un entero $n \ge 1$, $c = g(1) = g\!\left(n \cdot \tfrac1n\right) = n\,g\!\left(\tfrac1n\right)$, así que $g(1/n) = c/n$. Entonces $g(m/n) = m\,g(1/n) = c\,m/n$: para todo racional $r \ge 0$, $g(r) = c\,r$.

*Paso 3: los reales.* Dado un real $x \ge 0$, existe una sucesión de racionales $r_j \to x$. Por continuidad, $g(x) = \lim g(r_j) = \lim c\,r_j = c\,x$.

*Paso 4: de vuelta a $I$.* Como $g$ es estrictamente creciente y $g(1) > g(0) = 0$, se tiene $c = g(1) > 0$ (con una función solo no estricta podría ser $c = 0$, es decir, $I$ idénticamente cero, que cumple todo lo demás y no mide nada). Para $p \in (0,1]$ escribimos $p = e^{-x}$ con $x = -\ln p$, y entonces

$$
I(p) = g(-\ln p) = -c \ln p.
$$

Como $\ln p = \ln 2 \cdot \log_2 p$, también es $I(p) = -(c \ln 2)\log_2 p$. El valor de la constante $k = c \ln 2$ solo elige la unidad.

∎

La constante $k$ no tiene contenido matemático: elegirla es elegir la unidad. Con $k = 1$ y logaritmo en base 2 se define el **bit**, y esa es la convención de todo el curso:

$$
\boxed{\,I(p) = -\log_2 p = \log_2 \frac{1}{p}\,\text{ bits.}\,}
$$

Un evento de probabilidad $1/2$ aporta exactamente 1 bit; uno de $1/4$, 2 bits; uno de $1/8$, 3 bits. Cada vez que la probabilidad se divide entre 2, la sorpresa sube un bit.

*Diagrama: **La curva de la sorpresa.** Eje horizontal: la probabilidad $p$ del evento. Eje vertical: su sorpresa $-\log_2 p$ en bits. Lo seguro ($p=1$) no sorprende nada; cada mitad de probabilidad suma un bit; lo muy raro, como la letra «w» en el Quijote ($p = 0{,}000125$), sorprende casi 13 bits. Los puntos rojos son letras del Quijote completo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#01-diagrama-2))

Algunas sorpresas conocidas, con el logaritmo calculado:

| Evento | Probabilidad | Sorpresa |
|---|---|---|
| Sale cara en una moneda | 1/2 | 1 bit |
| Sale un 4 en un dado | 1/6 | 2,585 bits |
| Sale el as de picas de un mazo de 52 | 1/52 | 5,700 bits |
| Un cumpleaños dado (un día de 365) | 1/365 | 8,512 bits |
| Ganar una rifa de un millón de boletos | 1/1.000.000 | 19,932 bits |
| La letra «e» en el Quijote | 0,1005 | 3,315 bits |

El logaritmo tampoco es un capricho: un mensaje de $n$ bits es una elección entre $2^n$ posibilidades, e invertir esa relación da $n = \log_2 (2^n)$. La información de un evento que es una elección equiprobable entre $N$ casos es, entonces, $\log_2 N$ bits. Eso ya lo había propuesto en 1928 Ralph Hartley, de los mismos laboratorios Bell, para medir cuánto se puede enviar por un telégrafo con $N$ símbolos distintos. Lo que agrega Shannon es el caso en que los símbolos no son igual de probables, y con eso aparece la entropía del capítulo siguiente.

## El bit, el nat y el dígito decimal

El logaritmo de la fórmula puede tener cualquier base. La base solo cambia la unidad, igual que medir en metros o en pies:

| Base | Unidad | Cuándo se usa | En bits |
|---|---|---|---|
| 2 | **bit** (*binary digit*, dígito binario) | comunicaciones, compresión, computación | 1 |
| $e$ | **nat** (*natural unit*, unidad natural) | física, estadística y las funciones de pérdida del aprendizaje automático | $1/\ln 2 = 1{,}4427$ |
| 10 | **hartley** o **dígito decimal** (*decimal digit*, *dit*) | historia, cálculo a mano | $\log_2 10 = 3{,}3219$ |

La palabra «bit» (contracción de *binary digit*) se usa en el artículo de 1948, y Shannon atribuye la sugerencia a su colega John W. Tukey. El **hartley** recuerda a Hartley, y el nat existe porque en cálculo y en física el logaritmo natural es el cómodo. Para pasar de una unidad a otra se multiplica: un nat son 1,4427 bits, y un dígito decimal son 3,3219 bits. Un **PIN** (*Personal Identification Number*, número de identificación personal) de cuatro dígitos escogido al azar tiene entonces $4 \times 3{,}3219 = 13{,}29$ bits; una contraseña de ocho letras minúsculas al azar, $8 \log_2 26 = 37{,}6$ bits.

Un aviso de uso: en este curso «log» sin base es $\log_2$, y los bits de la información **no** son los mismos bits que un archivo guarda. Un archivo de un bit que siempre vale 1 ocupa un bit en el disco pero lleva cero bits de información. La diferencia entre el tamaño del archivo y su información es lo que la compresión aprovecha.

## Veinte preguntas: la información como número de preguntas de sí o no

Hay un juego que es, en el fondo, esta teoría: yo pienso en un número del 1 al 8 y tú lo adivinas con preguntas de sí o no. La mejor estrategia no es preguntar «¿es el 1? ¿es el 2?…»; es **partir en mitades**, lo que en computación se llama **búsqueda binaria** (*binary search*): «¿es menor o igual que 4?», luego «¿menor o igual que 2?», y así. Con tres preguntas siempre se llega, y $3 = \log_2 8$.

*Diagrama: **El árbol de las veinte preguntas con ocho números.** Cada pregunta divide los candidatos en dos mitades; tras tres preguntas queda uno. Un árbol de profundidad $d$ tiene a lo sumo $2^d$ hojas, así que distinguir $n$ casos exige $d \ge \log_2 n$ preguntas: ningún orden de preguntas lo mejora.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#01-diagrama-3))

El razonamiento es una cota firme, no una costumbre. Cada pregunta de sí o no tiene dos respuestas, así que $d$ preguntas distinguen a lo sumo $2^d$ casos. Para $n$ casos hacen falta $2^d \ge n$, es decir, $d \ge \lceil \log_2 n \rceil$. Con 20 preguntas distingues $2^{20} = 1.048.576$ casos: elegir una persona entre un millón. Con 33, a los ocho mil millones de personas del mundo ($\log_2 (8 \cdot 10^9) = 32{,}9$). **Un bit es lo que informa una respuesta de sí o no cuando las dos respuestas son igual de probables.** Esa es la definición de bit más útil, porque dice qué es: una pregunta bien hecha.

> **Laboratorio interactivo: Adivina un número con preguntas de sí o no: compara tu estrategia con la búsqueda binaria y con el mínimo log₂ n**
>
> El laboratorio piensa un número del 1 al $n$ (8, 16, 100, 1.000 o 1.000.000). Tú preguntas «¿es ≤ x?» o «¿es exactamente x?», y una barra muestra los candidatos que quedan y los bits de información que llevas. Con $n = 100$ el mínimo en el peor caso es 7 preguntas; con un millón, 20. Pulsa «Poner x en la mitad» para hacer búsqueda binaria a mano, o «Búsqueda binaria automática» para verla jugar sola, y compara con preguntar al azar o con adivinar números sueltos.
>
> Cada respuesta de sí o no puede dar, como mucho, 1 bit: parte los candidatos en dos. Con n candidatos hacen falta al menos log₂ n bits, es decir, ⌈log₂ n⌉ preguntas en el peor caso. La búsqueda binaria (preguntar siempre por la mitad) llega justo a ese mínimo. Una pregunta «¿es exactamente x?» casi siempre elimina un solo candidato y da muy poca información. El número secreto sale de un generador con semilla (42 al principio): «Otro número» cambia la semilla.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#01-lab-1

Dos observaciones salen de jugar. Primera: preguntar «¿es el 37?» casi nunca sirve (casi siempre la respuesta es no y solo descarta un candidato: aporta muy poca información). Segunda: **si no todos los casos son igual de probables, se puede hacer mejor que $\log_2 n$ en promedio**. Si sabes que el número secreto es el 1 la mitad de las veces, empieza por «¿es el 1?». La respuesta es la entropía del capítulo 2, y construir ese árbol de preguntas óptimo es el código de Huffman del capítulo 5.

## El compresor, versión 0: contar las letras de un texto

El hilo del curso es un compresor, el programa que ya describimos: toma un archivo, lo codifica en menos bits y puede devolver el archivo original. Crecerá en cada capítulo: la versión 1 usa un código de Huffman (capítulo 5), la 2 un **codificador aritmético** (*arithmetic coder*, que escribe el mensaje entero como un solo número entre 0 y 1; capítulo 6), la 3 agrega referencias al texto ya visto (capítulo 7), la 4 predice con un modelo (capítulo 9) y la 5 viaja protegida por un **código corrector** (*error-correcting code*, que agrega bits de protección para reparar errores; capítulo 11). La **versión 0** es el primer paso, y no comprime nada: solo **cuenta** y **mide**.

La idea es la de este capítulo: si cada símbolo (aquí, cada byte) aparece con una frecuencia $p$, su sorpresa es $-\log_2 p$ bits. Un compresor que gaste esa cantidad de bits en cada aparición, y no más, usaría en promedio $\sum_x p(x)\,(-\log_2 p(x))$ bits por símbolo. Esa suma es la entropía del siguiente capítulo, y aquí, al medir cada símbolo por separado sin mirar los que lo rodean, se llama **entropía de orden 0** (*zero-order entropy*); hoy la calculamos con el programa.

*Diagrama: **El compresor, versión 0.** `frecuencias` cuenta cuántas veces aparece cada byte del archivo; cada conteo entre el total es una probabilidad; la sorpresa de un byte es $-\log_2 p$; el promedio ponderado por $p$ es la entropía de orden 0, el tamaño por byte que tendría el archivo si cada byte se codificara con exactamente su sorpresa. Para el Quijote completo salen 4,5271 bits por byte contra 8 de un byte común y 7 de un código fijo para 114 símbolos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#01-diagrama-4))

Antes del programa, prueba la idea con el párrafo del curso, el comienzo del Quijote (de dominio público): 554 caracteres con 34 símbolos distintos. El espacio aparece 97 veces ($p = 0{,}1751$, sorpresa 2,514 bits), la «a» 56 veces (3,306 bits), la «e» 43 veces (3,687 bits). La «j» aparece una sola vez, así que cuesta $\log_2 554 = 9{,}114$ bits cuando aparece. Con las 34 frecuencias, el promedio es de **4,198 bits por carácter**: el texto entero cabe, como mínimo, en 2.325,7 bits (unos 291 bytes) con un modelo que mira cada letra por separado, contra 6 bits por carácter de un código de largo fijo para 34 símbolos (3.324 bits). El ahorro es del 30 %, y sale de una sola idea: las letras frecuentes sorprenden poco, así que deben costar poco.

> **Laboratorio interactivo: Pega un texto y mira la frecuencia y la sorpresa de cada letra, de la «e» a la «w»**
>
> El laboratorio cuenta los caracteres de tu texto (por omisión, el párrafo del curso) y dibuja, para los 16 símbolos más frecuentes, una barra azul con su frecuencia y una roja con su sorpresa: cuanto más larga la azul, más corta la roja. Debajo, el texto se tiñe de rojo según lo que sorprende cada carácter. Escribe «e» o «w» en el cuadro de prueba: en el párrafo la «e» cuesta 3,687 bits y la «w» no aparece (sorpresa infinita). Pega un texto en inglés y verás cambiar el orden de las letras.
>
> Pulsa una fila para probar ese carácter.
>
> La frecuencia de un símbolo es su conteo entre el total; su sorpresa es −log₂ de esa frecuencia. El promedio de la sorpresa, ponderado por la frecuencia, es la entropía de orden 0 del texto: el mínimo de bits por símbolo si se codifica cada uno por separado con esas frecuencias. Con pocos caracteres las frecuencias son ruidosas: pega un texto largo y verás que se estabilizan. Cuenta caracteres (puntos de código), no bytes: una «á» es un carácter y dos bytes en UTF-8.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html#01-lab-2

Para que el compresor sea una herramienta y no una fórmula, hace falta un programa. Este es `contar.py`, el primer archivo de la carpeta `informacion` que usará todo el curso. Usa solo la biblioteca estándar de Python, y las dos funciones de arriba, `frecuencias` y `entropia`, son las que reutilizan las versiones siguientes. Trabaja con **bytes**, no con caracteres: la «á» ocupa dos bytes en **UTF-8** (*Unicode Transformation Format*, 8 bits, la codificación de texto más común) y cuenta como dos símbolos, y por eso las cifras en bytes difieren de las de caracteres.

```
"""contar.py: el compresor, versión 0. Cuenta los bytes de un archivo y mide su sorpresa.

Uso: python contar.py quijote.txt
Todavía no comprime nada: solo calcula cuánto PODRÍA ocupar el archivo si cada byte
costara lo que dice su frecuencia (la entropía de orden 0).
"""
import collections
import math
import sys

def frecuencias(datos: bytes) -> collections.Counter:
    """Cuántas veces aparece cada byte."""
    return collections.Counter(datos)

def entropia(conteos) -> float:
    """Entropía de orden 0, en bits por símbolo."""
    total = sum(conteos.values())
    return -sum(c / total * math.log2(c / total) for c in conteos.values() if c)

def sorpresa(conteos, simbolo) -> float:
    """-log2 p del símbolo, en bits (infinita si nunca apareció)."""
    total = sum(conteos.values())
    c = conteos.get(simbolo, 0)
    return math.inf if c == 0 else -math.log2(c / total)

def miles(x: float) -> str:
    """12345 -> 12.345 (punto como separador de miles)."""
    return f"{x:,.0f}".replace(",", ".")

def principal(ruta: str) -> None:
    datos = open(ruta, "rb").read()
    conteos = frecuencias(datos)
    n = len(datos)
    h0 = entropia(conteos)
    print(f"{ruta}: {miles(n)} bytes, {len(conteos)} bytes distintos")
    print(f"{'byte':>6} {'veces':>9} {'p':>8} {'sorpresa':>9}")
    for b, c in conteos.most_common(10):
        nombre = repr(chr(b)) if 32 <= b < 127 else f"0x{b:02x}"
        print(f"{nombre:>6} {c:>9} {c / n:>8.4f} {sorpresa(conteos, b):>7.3f} b")
    for letra in "wz":
        b = ord(letra)
        print(f"{letra!r:>6} {conteos[b]:>9} {conteos[b] / n:>8.5f} {sorpresa(conteos, b):>7.3f} b")
    print(f"entropía de orden 0: {h0:.4f} bits por byte")
    bits_fijos = math.ceil(math.log2(len(conteos)))
    print(f"código fijo de {bits_fijos} bits por byte: {miles(n * bits_fijos / 8)} bytes")
    print(f"n·H0 / 8 = {miles(n * h0 / 8)} bytes: lo mejor que da un modelo de orden 0")

if __name__ == "__main__":
    principal(sys.argv[1] if len(sys.argv) > 1 else "quijote.txt")
```

### Práctica (en la terminal): Descarga el Quijote completo y mide la sorpresa de sus bytes con `contar.py`

Vas a crear la carpeta `informacion` (la usarán todos los capítulos), bajar el Quijote del Proyecto Gutenberg (unos 2,2 MB) y correr la versión 0 del compresor. Guarda el programa de arriba como `contar.py` dentro de esa carpeta. Necesitas Python 3.8 o superior. El archivo trae la cabecera y la licencia de Gutenberg en inglés y los saltos de línea de Windows (dos bytes, `0d 0a`): **no los recortes**, para que tus cifras coincidan con las del curso.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\informacion | Out-Null
Set-Location $HOME\informacion
curl.exe -L -o quijote.txt https://www.gutenberg.org/cache/epub/2000/pg2000.txt
py contar.py quijote.txt

# macOS y Linux
mkdir -p ~/informacion
cd ~/informacion
curl -L -o quijote.txt https://www.gutenberg.org/cache/epub/2000/pg2000.txt
python3 contar.py quijote.txt
```

Comprueba que `quijote.txt` pesa 2.225.777 bytes:

```
# Windows (PowerShell)
(Get-Item quijote.txt).Length

# macOS y Linux
wc -c quijote.txt
```

Después cambia `"wz"` en el programa por otras letras y vuelve a correrlo.

**Qué observar:** la salida empieza así:

```
quijote.txt: 2.225.777 bytes, 114 bytes distintos
  byte     veces        p  sorpresa
   ' '    357678   0.1607   2.638 b
   'e'    223711   0.1005   3.315 b
   'a'    193664   0.0870   3.523 b
```

El espacio es lo más frecuente (16,07 %) y por eso el más barato, 2,638 bits; la «e» cuesta 3,315 y la «w», con solo 279 apariciones, cuesta 12,962 bits. La entropía de orden 0 es de **4,5271 bits por byte**, contra 8 de un byte y 7 de un código fijo para 114 símbolos: con un modelo que solo cuenta letras, el libro cabría en unos 1.259.534 bytes en vez de 2.225.777, el 57 %. Esa cifra es el piso del modelo de orden 0: las versiones 1 y 2 quedan por encima de esos 1.259.534 bytes (se le acercan sin llegar), y los capítulos 7 y 9 lo rebasan hacia abajo porque dejan de mirar cada letra por separado.

> **En la práctica.** Cuando un equipo de datos decide si vale la pena comprimir un archivo, lo primero que mira es su entropía. Un archivo ya cifrado o ya comprimido tiene los 256 valores de byte casi igual de probables: su entropía de orden 0 es cercana a 8 bits por byte y no hay nada que ganar. Esa es una forma barata de detectar que un archivo está cifrado, y de entender por qué intentar comprimir un `.zip` o un `.mp4` casi no ahorra espacio. Los programas de copia de seguridad y de transferencia de archivos suelen probar con una muestra pequeña antes de gastar tiempo comprimiendo.

## La idea clave

La información de un evento no está en su significado sino en cuánto te sorprende: $I(p) = -\log_2 p$ bits, y no puede ser otra cosa si pedimos que la sorpresa sea continua, estrictamente decreciente y se sume entre eventos independientes. Un bit es la información de una pregunta de sí o no con respuestas igual de probables, y $n$ casos necesitan al menos $\log_2 n$ preguntas. **La información de un evento es cuánto te sorprende: −log₂ p bits.** El capítulo 2 pregunta cuánto sorprende, en promedio, una fuente entera, y eso es la entropía.

## Pruébate

### Pruébate

- **Un evento de probabilidad 1/1.024, ¿cuántos bits de información aporta?**
  Respuesta: $-\log_2 (1/1024) = \log_2 2^{10} = 10$ bits. Es la sorpresa de sacar diez caras seguidas con una moneda justa, o de acertar una elección entre 1.024 casos.
- **¿Por qué la sorpresa de dos eventos independientes se suma y sus probabilidades se multiplican, y qué función convierte una cosa en la otra?**
  Respuesta: Porque para que ocurran los dos hay que cumplir primero uno y luego el otro, y las probabilidades se multiplican. La información de «los dos» debe ser la suma de la de cada uno, y el logaritmo es la función continua que convierte productos en sumas: $\log(pq) = \log p + \log q$.
- **¿Cuántas preguntas de sí o no hacen falta como mínimo, en el peor caso, para adivinar una de 1.000 cartas distintas? ¿Y de 1.000.000?**
  Respuesta: $\lceil \log_2 1000 \rceil = 10$ y $\lceil \log_2 10^6 \rceil = 20$. Con $d$ preguntas se distinguen a lo sumo $2^d$ casos, y $2^{10} = 1024 \ge 1000$, mientras que $2^9 = 512 < 1000$.
- **Un mensaje de un gigabyte de ceros, ¿cuánta información tiene? ¿Y 16 bytes de una clave aleatoria?**
  Respuesta: Los ceros casi nada, porque son perfectamente predecibles: el mensaje se describe en una línea («un gigabyte de ceros»). Los 16 bytes aleatorios llevan 128 bits completos, porque cada bit era impredecible. La información no depende del tamaño sino de lo predecible.
- **¿Cuántos bits son 2 nats? ¿Y 1 dígito decimal?**
  Respuesta: $2 \times 1{,}4427 = 2{,}885$ bits, y un dígito decimal es $\log_2 10 = 3{,}322$ bits.
- **En el párrafo del curso, la letra «j» aparece una vez y el espacio 97 veces. ¿Cuál de las dos sorprende más y cuánto?**
  Respuesta: La «j»: $-\log_2(1/554) = 9{,}11$ bits, contra $-\log_2(97/554) = 2{,}51$ bits del espacio. Lo raro sorprende más.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la relación entre la entropía de Shannon y la de Boltzmann y Gibbs de la termodinámica, y qué es el demonio de Maxwell?
   Pista: busca «Landauer principle erasure of one bit» y «Maxwell's demon information».
2. ¿Cómo se mide la información de un mensaje cuando el receptor sabe algo del contexto, y por qué en la práctica los compresores usan «diccionarios» entrenados?
   Pista: busca «zstd dictionary training» y «preset dictionary deflate».
3. ¿Qué es la información de Fisher y en qué se parece y se diferencia de la de Shannon?
   Pista: busca «Fisher information versus Shannon information».
4. Un genoma humano tiene unos 3.100 millones de bases (A, C, G, T): a 2 bits por base son unos 775 MB. ¿Por qué los compresores especializados logran bastante menos?
   Pista: busca «genome compression entropy repeats».
5. ¿Qué aportaron los artículos de Nyquist de 1924 y 1928 sobre la velocidad del telégrafo, y qué parte de la idea de Shannon anticipan?
   Pista: busca «Nyquist 1924 Certain Factors Affecting Telegraph Speed» y «Nyquist 1928 Certain Topics in Telegraph Transmission Theory».

## Para saber más

### Para saber más

- [Shannon, «A Mathematical Theory of Communication» (1948), en archive.org](https://archive.org/details/bstj27-3-379) · la primera parte del artículo original, con el esquema de la comunicación, en inglés
- [El mismo artículo, en una copia completa con texto](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) · las dos partes en un solo PDF, en inglés
- [MacKay, Information Theory, Inference, and Learning Algorithms](http://www.inference.org.uk/mackay/itila/) · el libro gratuito de David MacKay, con el juego de las veinte preguntas en el capítulo 4 («Guessing games»), en inglés
- [Cómo funciona un telco: señales, bits y medios](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html) · el mundo físico del canal
- [Probabilidad discreta, en Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html) · el requisito del curso: eventos, independencia y valor esperado

---

# Entropía: la sorpresa promedio

*En el capítulo 1 cada símbolo tenía su sorpresa, −log₂ p. Un compresor no gasta bits por un símbolo suelto sino por miles de ellos, así que lo que importa es la sorpresa promedio de la fuente: su entropía. Este capítulo la define, demuestra por qué la fórmula de Shannon es la única posible, estudia sus propiedades (máxima con la distribución uniforme), la extiende a dos variables con la regla de la cadena (*chain rule*: la entropía de un par es la de la primera variable más la de la segunda sabiendo la primera) y a fuentes con memoria con la tasa de entropía, y la mide en el Quijote: el segundo script del compresor, entropia.py, calcula cuánto baja la entropía a medida que se conoce más contexto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html.

El material de Computación está en proceso de curado: puede tener errores.

## La entropía como sorpresa esperada, y el teorema de unicidad de Shannon

Una fuente produce símbolos al azar: letras de un texto, valores de un sensor, resultados de una ruleta. Cada símbolo $x$ aparece con probabilidad $p(x)$ y, cuando aparece, sorprende $-\log_2 p(x)$ bits. La **entropía** (*entropy*) de la fuente $X$ es esa sorpresa promediada con las probabilidades, es decir, su **valor esperado** (*expected value*):

$$
H(X) = \mathbb{E}\bigl[-\log_2 p(X)\bigr] = -\sum_{x} p(x)\,\log_2 p(x) \quad\text{bits por símbolo.}
$$

Con la convención $0 \cdot \log_2 0 = 0$, que no es arbitraria: $p \log_2 p \to 0$ cuando $p \to 0$, así que un símbolo imposible no aporta nada.

> **Imagínalo así.** Imagina que juegas todos los días a un juego en que a veces ganas poco y a veces mucho, y te preguntas cuánto ganas **por partida en promedio**. La entropía es lo mismo, pero en lugar de dinero cada resultado paga sorpresa: los resultados comunes pagan poco y los raros pagan mucho. Una fuente es predecible (poca entropía) si casi siempre ocurre lo mismo, e impredecible (mucha) si nadie puede adivinar qué viene. Y como una pregunta de sí o no bien hecha da un bit, la entropía se parece al **número medio de preguntas de sí o no** que hay que hacer para identificar el símbolo: es exacta cuando las probabilidades son potencias de $\tfrac12$ (como en el ejemplo de abajo) y, en general, el mínimo posible queda entre $H$ y $H + 1$ preguntas.

Con la fuente de cuatro símbolos de $(\tfrac12, \tfrac14, \tfrac18, \tfrac18)$ la cuenta sale exacta:

*Diagrama: **La entropía como sorpresa esperada.** A, con probabilidad $1/2$, sorprende 1 bit y aporta $0{,}5$ al promedio; B ($1/4$), 2 bits y $0{,}5$; C y D ($1/8$ cada uno), 3 bits y $0{,}375$ cada uno. La suma es $1{,}75$ bits. A la derecha, el árbol de preguntas que identifica el símbolo: «¿es A?», y si no, «¿es B?», y si no, «¿es C?». Gasta 1, 2, 3 y 3 preguntas, que en promedio son otra vez $1{,}75$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-diagrama-1))

$H = 0{,}5 \cdot 1 + 0{,}25 \cdot 2 + 0{,}125 \cdot 3 + 0{,}125 \cdot 3 = 1{,}75$ bits. Una fuente de cuatro símbolos de la que se esperarían 2 bits (porque $\log_2 4 = 2$) tiene solo 1,75 porque no son equiprobables. Esa diferencia, 0,25 bits por símbolo, es lo que un compresor puede ganar. En el capítulo 4 se demuestra que **ningún código sin pérdida gasta, en promedio, menos que $H$ bits por símbolo**, y que se puede llegar tan cerca como se quiera: por eso la entropía es *el* número de la compresión.

### ¿Por qué esa fórmula y no otra? El teorema de unicidad

En el capítulo 1 se demostró que la sorpresa de un evento tiene que ser un logaritmo. Pero promediar es una elección: ¿por qué el promedio ponderado por $p$ y no otra medida de «cuánta incertidumbre hay»? Shannon demostró, en el apéndice 2 de su artículo de 1948, que la fórmula es la **única** que cumple tres propiedades de sentido común. Sea $H(p_1, \dots, p_n)$ la incertidumbre de una elección entre $n$ resultados con esas probabilidades.

1. **Continuidad** (*continuity*): $H$ es continua en las $p_i$.
2. **Monotonía** (*monotonicity*): si los $n$ resultados son equiprobables (una **distribución uniforme**, *uniform distribution*, en que todos tienen la misma probabilidad), $A(n) = H(\tfrac1n, \dots, \tfrac1n)$ **crece** con $n$ (más opciones, más incertidumbre).
3. **Composición** (*composition*, o aditividad por etapas): si una elección se descompone en elecciones sucesivas, $H$ original es la **suma ponderada** de las $H$ de cada etapa.

La tercera es la clave. Elegir entre tres resultados con probabilidades $(\tfrac12, \tfrac13, \tfrac16)$ debe valer lo mismo que elegir primero entre «A» y «B o C», con $(\tfrac12,\tfrac12)$, y, solo la mitad de las veces, entre B y C con $(\tfrac23, \tfrac13)$:

*Diagrama: **La regla de composición.** A la izquierda, una elección en un solo paso entre tres resultados; a la derecha, la misma elección en dos pasos. La incertidumbre no puede depender de cómo se cuente la elección, así que $H(\tfrac12,\tfrac13,\tfrac16) = H(\tfrac12,\tfrac12) + \tfrac12\,H(\tfrac23,\tfrac13) = 1 + 0{,}5 \cdot 0{,}9183 = 1{,}459$ bits. La segunda etapa solo ocurre la mitad de las veces, y por eso lleva el peso $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-diagrama-2))

**Teorema 2.1** (unicidad de la entropía (Shannon, 1948)). Una función $H(p_1,\dots,p_n)$ que cumple la continuidad, la monotonía de $A(n)$ y la composición es de la forma

$$
H(p_1, \dots, p_n) = -K \sum_{i=1}^{n} p_i \log p_i \qquad \text{con } K > 0.
$$

**Demostración · [Teorema 2.1](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#c2-unicidad).** *Paso 1: el caso equiprobable.* Una elección entre $s^m$ resultados equiprobables se puede hacer en $m$ etapas de $s$ opciones cada una (como escribir un número en base $s$ con $m$ cifras). Por la composición, cada etapa aporta $A(s)$ y todas se hacen siempre, así que

$$
A(s^m) = m\,A(s).
$$

*Paso 2: $A(n) = K \log n$.* Sean enteros $s, t \ge 2$ y $n \ge 1$. Elegimos $m$ tal que $s^m \le t^n < s^{m+1}$. Por monotonía y por el paso 1,

$$
m\,A(s) \le n\,A(t) \le (m+1)\,A(s) \qquad\Longrightarrow\qquad \frac{m}{n} \le \frac{A(t)}{A(s)} \le \frac{m+1}{n}.
$$

Tomando logaritmos en $s^m \le t^n < s^{m+1}$ se obtiene la misma desigualdad para $\log t/\log s$. Los dos cocientes están en el mismo intervalo de largo $1/n$, así que difieren a lo sumo en $1/n$. Como $n$ es arbitrario, son iguales: $A(t)/A(s) = \log t/\log s$, o sea $A(t) = K\log t$ con $K = A(s)/\log s > 0$.

*Paso 3: probabilidades racionales.* Sean $p_i = n_i/N$ con enteros $n_i$ y $N = \sum n_i$. Una elección entre $N$ resultados equiprobables se puede hacer eligiendo primero un grupo $i$ (con probabilidad $p_i$) y después un elemento dentro del grupo ($n_i$ opciones). Por composición,

$$
A(N) = H(p_1, \dots, p_n) + \sum_i p_i\,A(n_i).
$$

Sustituyendo $A(\cdot) = K \log(\cdot)$ y despejando,

$$
H(p_1,\dots,p_n) = K\log N - K\sum_i p_i \log n_i = -K\sum_i p_i \log \frac{n_i}{N} = -K\sum_i p_i\log p_i.
$$

*Paso 4: probabilidades reales.* Los racionales son densos y $H$ es continua, luego la fórmula vale para todo vector de probabilidades.

∎

La constante $K$ solo elige la unidad (con $K = 1$ y base 2, bits), y la fórmula coincide con el promedio de la sorpresa del capítulo 1. Existen otras axiomatizaciones: la de Khinchin (1957) conserva una forma más fuerte de la composición (la aditividad) y sustituye la monotonía por dos condiciones, que $H$ sea máxima en la distribución uniforme y que agregar un símbolo de probabilidad 0 no la cambie. Todas llegan a la misma expresión: la entropía de Shannon no es una convención entre varias posibles sino la consecuencia de exigir que la incertidumbre se comporte con coherencia.

## Propiedades: no negativa, máxima con la distribución uniforme

Tres propiedades se ven a simple vista y la cuarta requiere demostración.

- **No es negativa:** $H(X) \ge 0$, porque $p(x) \le 1$ implica $-\log p(x) \ge 0$. Y $H(X) = 0$ si y solo si una probabilidad es 1: sin incertidumbre, sin información.
- **No depende de los nombres:** reordenar o renombrar los símbolos no cambia $H$; solo importa la lista de probabilidades.
- **Los símbolos imposibles no cuentan:** agregar un símbolo de probabilidad 0 no cambia $H$.
- **Es máxima con la uniforme:** para una fuente con $n$ símbolos, $H(X) \le \log_2 n$, con igualdad si y solo si $p(x) = 1/n$ para todo $x$.

**Teorema 2.2** (la entropía máxima es log n, y la da la uniforme). Si $X$ toma $n$ valores, $H(X) \le \log_2 n$, con igualdad si y solo si $X$ es uniforme.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#c2-maximo).** La idea es comparar la entropía con $\log_2 n$ y probar que la diferencia no es positiva. Sea $S = \{x : p(x) > 0\}$ el **soporte** (*support*, los símbolos de probabilidad mayor que 0) de $X$, con $|S| \le n$ elementos. Entonces

$$
H(X) - \log_2 n = \sum_{x \in S} p(x)\log_2\frac1{p(x)} - \sum_{x\in S} p(x)\log_2 n = \sum_{x\in S} p(x)\,\log_2 \frac{1}{n\,p(x)}.
$$

Esto es el valor esperado de $\log_2 Y$, con $Y = 1/(n\,p(X))$. El logaritmo es una función **cóncava** (*concave*: la cuerda que une dos puntos de su gráfica queda por debajo de la curva), y para una función cóncava la **desigualdad de Jensen** (*Jensen's inequality*, 1906) dice que $\mathbb{E}[\log Y] \le \log \mathbb{E}[Y]$: el promedio de los logaritmos no pasa del logaritmo del promedio. Aplicada aquí,

$$
H(X) - \log_2 n \;\le\; \log_2 \sum_{x\in S} p(x)\cdot\frac{1}{n\,p(x)} = \log_2\frac{|S|}{n} \;\le\; \log_2 1 = 0.
$$

Para que valgan las igualdades hacen falta dos cosas: $|S| = n$ (ningún símbolo con probabilidad 0) y que $Y$ sea constante, es decir, $p(x) = 1/n$ para todo $x$ (Jensen es estricta si $Y$ no es constante, porque el logaritmo es estrictamente cóncavo).

∎

El resultado dice algo de sentido común hecho exacto: la fuente más impredecible es aquella en que todos los símbolos son igual de probables. Una moneda justa da 1 bit por lanzamiento, un dado justo $\log_2 6 = 2{,}585$ bits, y un texto de 27 símbolos (letras y espacio) a lo sumo $\log_2 27 = 4{,}755$ bits por símbolo: el español real tiene bastante menos, y esa diferencia es compresión.

> **Laboratorio interactivo: Mueve las probabilidades de una distribución de cuatro símbolos y mira la entropía y el punto donde es máxima**
>
> Cuatro deslizadores fijan los pesos de A, B, C y D; el laboratorio los normaliza y dibuja las probabilidades, el aporte $p\,(-\log_2 p)$ de cada símbolo y la entropía frente al máximo de 2 bits. «Uniforme» da exactamente 2; $(\tfrac12,\tfrac14,\tfrac18,\tfrac18)$ da 1,75; «Casi seguro» ($0{,}97$, $0{,}01$, $0{,}01$, $0{,}01$) baja a unos 0,24. «Sortear 1.000 símbolos» saca una muestra con semilla 42 y muestra que el promedio de las sorpresas observadas se acerca a $H$, como dice la **ley de los grandes números** (*law of large numbers*: el promedio de muchas repeticiones se acerca al valor esperado).
>
> Los pesos se normalizan: la probabilidad de cada símbolo es su peso entre la suma de los cuatro. La entropía es H = Σ pᵢ · (−log₂ pᵢ). Su máximo, log₂ 4 = 2 bits, se alcanza solo con las cuatro probabilidades iguales; lo que falta para llegar a 2 es exactamente la divergencia KL respecto de la uniforme (capítulo 3). El botón «Sortear» saca 1.000 símbolos con la distribución que ves (semilla 42): el promedio de sus sorpresas se acerca a H, que es lo que dice la ley de los grandes números.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-lab-1

## La entropía binaria y su curva

El caso más pequeño es el más usado: un símbolo con dos valores, uno con probabilidad $p$ y otro con $1-p$ (una moneda con sesgo). Su entropía es la **función de entropía binaria** (*binary entropy function*):

$$
h(p) = -p\log_2 p - (1-p)\log_2(1-p).
$$

*Diagrama: **La curva de la entropía binaria.** Vale 0 en $p = 0$ y en $p = 1$ (la moneda siempre igual), es simétrica, y alcanza su máximo, 1 bit, en $p = \tfrac12$. Cerca de los extremos sube muy rápido: con $p = 0{,}1$, $h = 0{,}469$ bits y con $p = 0{,}11$, $h = 0{,}4999$, casi medio bit.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-diagrama-3))

Tres lecturas de la curva. Primera, la simetría: $h(p) = h(1-p)$, porque da igual cuál de los dos símbolos llamemos «cara». Segunda, el máximo en $\tfrac12$ es el caso $n = 2$ del teorema anterior. Tercera, la subida abrupta cerca de 0: la pendiente $h'(p) = \log_2\frac{1-p}{p}$ tiende a infinito, así que un poco de desorden en una fuente casi segura aporta mucha incertidumbre. Una moneda que sale cara solo el 11 % de las veces ya tiene casi la mitad de la incertidumbre de una moneda justa. Y se puede **comprimir**: mil lanzamientos con $p = 0{,}1$ necesitan, en promedio y con un código adecuado, unos $1000 \cdot 0{,}469 = 469$ bits, contra los 1.000 de escribirlos tal cual. La curva de $h$ aparece otra vez en el capítulo 10: es la que gobierna la capacidad de un canal con errores.

## Entropía conjunta, condicional y la regla de la cadena

Con dos variables $X$ e $Y$, la **entropía conjunta** (*joint entropy*) es la sorpresa promedio del par:

$$
H(X, Y) = -\sum_{x,y} p(x, y)\log_2 p(x, y).
$$

La **entropía condicional** (*conditional entropy*) $H(Y \mid X)$ es la sorpresa que **queda** en $Y$ cuando ya se conoce $X$: se calcula la entropía de $Y$ para cada valor de $X$ y se promedia con las probabilidades de $X$,

$$
H(Y \mid X) = \sum_x p(x)\,H(Y \mid X = x) = -\sum_{x,y} p(x, y)\log_2 p(y \mid x).
$$

Un ejemplo con números: $X$ es el tiempo de hoy (sol con probabilidad 0,7, lluvia con 0,3) e $Y$ si el vecino sale con paraguas. La probabilidad conjunta es: sol y sin paraguas, 0,60; sol y con paraguas, 0,10; lluvia y sin paraguas, 0,05; lluvia y con paraguas, 0,25. Con eso $H(X) = h(0{,}7) = 0{,}881$ bits, $H(Y) = h(0{,}35) = 0{,}934$ y $H(X, Y) = 1{,}490$. Si hay sol, $Y$ vale «con paraguas» con probabilidad $0{,}1/0{,}7$ y $H(Y\mid\text{sol}) = 0{,}592$; si llueve, $H(Y\mid\text{lluvia}) = h(0{,}25/0{,}3) = 0{,}650$. Promediando, $H(Y \mid X) = 0{,}7\cdot 0{,}592 + 0{,}3 \cdot 0{,}650 = 0{,}609$ bits.

Los números cumplen una identidad que no es casualidad: $H(X, Y) = H(X) + H(Y \mid X)$, o sea $1{,}490 = 0{,}881 + 0{,}609$.

**Teorema 2.3** (regla de la cadena). Para variables aleatorias $X_1, \dots, X_n$,

$$
H(X_1, \dots, X_n) = \sum_{i=1}^{n} H(X_i \mid X_1, \dots, X_{i-1}).
$$

En particular, $H(X, Y) = H(X) + H(Y \mid X) = H(Y) + H(X \mid Y)$.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#c2-cadena).** Dos variables bastan para ver la idea. Por la regla del producto de probabilidades, $p(x, y) = p(x)\,p(y \mid x)$. Tomando $-\log_2$ en los dos lados, el logaritmo de un producto es la suma de los logaritmos:

$$
-\log_2 p(x, y) = -\log_2 p(x) - \log_2 p(y \mid x).
$$

Promediando con $p(x, y)$ (el valor esperado es lineal),

$$
H(X, Y) = \mathbb{E}[-\log_2 p(X)] + \mathbb{E}[-\log_2 p(Y\mid X)] = H(X) + H(Y \mid X).
$$

Para $n$ variables se repite el argumento con $p(x_1,\dots,x_n) = \prod_i p(x_i \mid x_1,\dots,x_{i-1})$, que sale de aplicar la regla del producto una y otra vez.

∎

*Diagrama: **La regla de la cadena con el tiempo y el paraguas.** La barra de arriba es $H(X,Y) = 1{,}490$. Se puede armar en el orden «primero X y luego Y» ($0{,}881 + 0{,}609$) o en el inverso ($0{,}934 + 0{,}556$). Abajo, $H(X) + H(Y) = 1{,}815$ es más largo que $H(X,Y)$: la diferencia, $0{,}325$ bits, es la información que las dos variables comparten y que se cuenta dos veces. Es la **información mutua** (*mutual information*, lo que una variable dice de la otra) del capítulo 3.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-diagrama-4))

En lenguaje de compresión la regla de la cadena dice que describir un par se puede hacer en dos tiempos: primero $X$ y después $Y$ **sabiendo** $X$. Y deja una consecuencia útil: como $H(X, Y) \le H(X) + H(Y)$ con igualdad solo si son independientes (se demuestra en el capítulo 3), conocer una variable nunca aumenta, en promedio, la incertidumbre de la otra: $H(Y \mid X) \le H(Y)$. Aquí, $0{,}609 \le 0{,}934$.

## Fuentes con memoria: cadenas de Markov y tasa de entropía

Un texto no es una lista de letras independientes: después de una «q» casi siempre viene una «u». La fuente tiene **memoria**. El modelo más sencillo de memoria es una **cadena de Markov** (*Markov chain*): el símbolo siguiente depende solo del actual, con **probabilidades de transición** (*transition probabilities*, la de pasar de un estado a otro) $P_{ij} = \Pr[X_{n+1} = j \mid X_n = i]$. Si la cadena lleva tiempo funcionando, la fracción de tiempo que pasa en cada estado converge a una **distribución estacionaria** (*stationary distribution*, el reparto a largo plazo que ya no cambia al dar un paso más) $\pi$ que cumple $\pi P = \pi$.

El ejemplo del tiempo: si hoy hay sol, mañana hay sol con probabilidad 0,9 y lluvia con 0,1; si hoy llueve, mañana hay lluvia con probabilidad 0,5 y sol con 0,5. Las ecuaciones de equilibrio $0{,}1\,\pi_\text{sol} = 0{,}5\,\pi_\text{lluvia}$ dan $\pi = (\tfrac56, \tfrac16)$.

*Diagrama: **Una fuente con memoria.** Dos estados, sol y lluvia, y las probabilidades de pasar de uno a otro. La distribución estacionaria es $(\tfrac56, \tfrac16)$. Un día suelto tiene entropía $h(\tfrac16) = 0{,}650$ bits, pero sabiendo el día anterior solo hay $\tfrac56\,h(0{,}1) + \tfrac16\,h(0{,}5) = 0{,}557$ bits de incertidumbre por día.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-diagrama-5))

¿Cuánta información produce por símbolo una fuente así a largo plazo? Eso mide la **tasa de entropía** (*entropy rate*):

$$
\mathcal{H}(\mathcal{X}) = \lim_{n\to\infty} \frac1n H(X_1,\dots,X_n) = \lim_{n\to\infty} H(X_n \mid X_{n-1}, \dots, X_1)
$$

(el segundo límite existe y es igual al primero para fuentes estacionarias, por la regla de la cadena). Para una cadena de Markov estacionaria, la memoria llega solo un paso atrás, y la tasa se calcula con una suma:

$$
\mathcal{H} = H(X_2 \mid X_1) = \sum_i \pi_i \, H(P_{i\cdot}) = -\sum_i \pi_i \sum_j P_{ij}\log_2 P_{ij}.
$$

Cada estado $i$ aporta la entropía de su fila de transiciones, pesada por el tiempo que la cadena pasa ahí. Con los números del ejemplo, $\mathcal{H} = \tfrac56 \cdot 0{,}469 + \tfrac16 \cdot 1 = 0{,}557$ bits por día. Si se ignorara la memoria y se usara solo la frecuencia de cada estado, el costo sería de 0,650 bits por día, un 17 % más: **la memoria es redundancia, y la redundancia se comprime**. Esa es la razón de ser de los modelos de contexto del capítulo 7 y del 9.

## La entropía del español: el juego de adivinar la siguiente letra

¿Cuál es la entropía del español? Estimarla de verdad es difícil porque el «modelo» de un idioma es todo lo que sabes de él. Shannon, en «Prediction and Entropy of Printed English» (1951), propuso un método ingenioso: **pedir a personas que adivinen la siguiente letra** de un texto, letra por letra, y contar cuántos intentos necesitan. Quien acierta casi siempre al primer intento está ante una fuente muy predecible. Si $q_i$ es la fracción de letras que se adivinaron al intento $i$, la entropía por letra queda entre una cota inferior y otra superior que se calculan con la lista de los $q_i$ (el laboratorio de abajo las calcula). Con contextos de 100 letras, Shannon encontró para el inglés una entropía entre **0,6 y 1,3 bits por letra**, frente a $\log_2 27 = 4{,}755$ de un alfabeto de 26 letras y espacio con símbolos uniformes.

> **Laboratorio interactivo: Adivina la siguiente letra de una frase: el laboratorio estima la entropía del idioma con tus aciertos**
>
> Elige una frase del Quijote (o escribe la tuya, sin tildes) y adivina cada letra con el teclado de pantalla; las primeras letras se regalan como contexto. El laboratorio cuenta cuántos intentos te costó cada letra, dibuja el histograma de intentos y calcula las dos cotas de Shannon para tu entropía por letra. Pulsa «Que juegue la máquina» y compara: usa la letra anterior y las frecuencias de lo ya visto. Con 40 o 50 letras las cotas son ruidosas, y la cota superior sale más alta de lo que sería con más datos.
>
> Es el juego de Shannon (1951). Cada letra te cuesta tantos intentos como el lugar que ocupa la correcta en tu lista de sospechas: si aciertas siempre al primer intento, el idioma es muy predecible. Con las veces que necesitaste 1, 2, 3… intentos (qᵢ), la entropía del idioma por letra queda entre la cota inferior Σ i·(qᵢ − qᵢ₊₁)·log₂ i y la superior −Σ qᵢ·log₂ qᵢ. Con pocas letras esas cotas son muy ruidosas: una sola frase de 50 letras no estima el español. Las primeras letras de cada frase se regalan como contexto. La máquina es un predictor muy simple: pondera la letra anterior, las frecuencias de lo ya visto y las del español (␣ e a o s n r i l d u…). Un lector humano, con contexto, le gana por mucho.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-lab-2

Para un texto concreto podemos hacer el mismo experimento con **estadística** en lugar de personas: estimar las probabilidades de cada letra dado lo que la precede. El capítulo trae el programa `entropia.py`, que mide sobre el Quijote completo cuatro entropías:

- $H_0$: la entropía de orden 0, de la frecuencia de cada byte (la de `contar.py`).
- $H_1$: la entropía de un byte **sabiendo el anterior**, $H(X_n \mid X_{n-1})$.
- $H_2$ y $H_3$: lo mismo con dos y con tres bytes anteriores.

*Diagrama: **La entropía del Quijote según el contexto.** Sin contexto, 4,527 bits por byte; sabiendo un byte, 3,203; dos, 2,678; tres, 2,172. Cada byte de contexto baja la incertidumbre del siguiente, pero con contextos largos hay pocos datos por contexto (unos 205 con tres bytes) y la estimación sale demasiado baja.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html#02-diagrama-6))

Una advertencia que aprenderás a hacer siempre: estas son estimaciones «enchufadas» (*plug-in estimates*), que usan las frecuencias del propio archivo como si fueran las probabilidades verdaderas. Con tres bytes de contexto hay 10.864 contextos distintos para 2,2 millones de datos, unos 205 por contexto. Con tan pocos datos el modelo «memoriza» el libro y la estimación baja más de lo que bajaría la entropía real. Los números de arriba no son por tanto «la entropía del español», sino lo que un modelo de contexto corto sacaría de este libro. Aun así dicen algo cierto: el contexto vale mucho. De 4,527 a 2,678 bits en dos bytes de contexto es un ahorro del 41 %, y un compresor de verdad (`bzip2` llega a 2,18 bits por byte en este libro) explota justo eso.

Este es el segundo script del compresor. Guárdalo como `entropia.py` en la carpeta `informacion`, junto a `contar.py` (importa de allí `frecuencias` y `entropia`):

```
"""entropia.py: la entropía condicional H(X_n | los k bytes anteriores) de un archivo, para k = 0, 1, 2, 3.

Uso: python entropia.py quijote.txt
Son estimaciones «enchufadas» (plug-in): se usan las frecuencias del propio archivo como si
fueran las probabilidades verdaderas. Con contextos largos hay pocos datos por contexto y la
estimación baja de más (ver el capítulo).
"""
import collections
import math
import sys

from contar import entropia, frecuencias

def entropia_condicional(datos: bytes, k: int) -> tuple:
    """H(X_n | X_{n-k} ... X_{n-1}) en bits por byte, y cuántos contextos distintos hay."""
    if k == 0:
        return entropia(frecuencias(datos)), 1
    pares = collections.Counter(datos[i - k:i + 1] for i in range(k, len(datos)))
    contextos = collections.Counter()
    for trozo, c in pares.items():
        contextos[trozo[:-1]] += c
    total = len(datos) - k
    # H(X|C) = -sum p(c, x) log2 [ p(c, x) / p(c) ]
    h = -sum(c * math.log2(c / contextos[trozo[:-1]]) for trozo, c in pares.items()) / total
    return h, len(contextos)

def principal(ruta: str) -> None:
    datos = open(ruta, "rb").read()
    distintos = len(set(datos))
    print(f"{ruta}: {len(datos)} bytes, {distintos} distintos: sin contexto serían, a lo sumo, log2({distintos}) = {math.log2(distintos):.3f} bits por byte")
    print(f"{'k':>2} {'H(X | k anteriores)':>20} {'contextos':>10} {'datos por contexto':>19}")
    for k in range(4):
        h, nc = entropia_condicional(datos, k)
        print(f"{k:>2} {h:>14.4f} bits {nc:>10} {len(datos) / nc:>19.1f}")

if __name__ == "__main__":
    principal(sys.argv[1] if len(sys.argv) > 1 else "quijote.txt")
```

### Práctica (en la terminal): Mide $H_0$, $H_1$, $H_2$ y $H_3$ del Quijote con `entropia.py`

Usa la carpeta `informacion` del capítulo 1, que ya tiene `quijote.txt` y `contar.py`. Guarda el programa de arriba como `entropia.py` en la misma carpeta y córrelo. Tarda unos segundos.

```
# Windows (PowerShell)
Set-Location $HOME\informacion
py entropia.py quijote.txt

# macOS y Linux
cd ~/informacion
python3 entropia.py quijote.txt
```

Después prueba con un texto más corto, las primeras 2.000 líneas del libro (97.750 bytes), y corre `entropia.py` sobre ese `parte.txt`:

```
# Windows (PowerShell)
py -c "open('parte.txt','wb').write(b''.join(open('quijote.txt','rb').readlines()[:2000]))"
py entropia.py parte.txt

# macOS y Linux
python3 -c "open('parte.txt','wb').write(b''.join(open('quijote.txt','rb').readlines()[:2000]))"
python3 entropia.py parte.txt
```

**Qué observar:** la salida del libro completo es

```
quijote.txt: 2225777 bytes, 114 distintos: sin contexto serían, a lo sumo, log2(114) = 6.833 bits por byte
 k  H(X | k anteriores)  contextos  datos por contexto
 0         4.5271 bits          1           2225777.0
 1         3.2027 bits        114             19524.4
 2         2.6775 bits       1853              1201.2
 3         2.1724 bits      10864               204.9
```

Cada byte de contexto baja la entropía: 4,527, 3,203, 2,678, 2,172. Fíjate en la última columna: con $k = 3$ hay unos 205 datos por contexto. En `parte.txt` (97.750 bytes) la entropía $H_3$ cae a 1,971 con solo 19 datos por contexto, **menos** que en el libro entero: casi cada contexto de tres bytes aparece una o dos veces y el siguiente byte parece «predecible». Una estimación con pocos datos miente por optimista. Esa es la razón por la que el capítulo 9 usa un modelo de contexto que **aprende mientras comprime**, y por la que el capítulo 6 nunca asigna probabilidad cero a un símbolo que aún no vio.

> **En la práctica.** Los sistemas de seguridad hablan de entropía cuando generan claves. Una clave de 128 bits solo vale si se saca de una fuente con 128 bits de entropía: si el generador de números aleatorios parte de una semilla con 32 bits de entropía (por ejemplo, la hora del reloj), la clave tiene como mucho 32 bits de seguridad, aunque mida 128. Por eso los sistemas operativos y las bibliotecas criptográficas recogen aleatoriedad de eventos físicos (tiempos entre pulsaciones, ruido de hardware) antes de generar claves. Y es el mismo cálculo de este capítulo: una distribución casi uniforme tiene entropía cercana al máximo, y una sesgada, mucho menos. La relación entre la entropía de la clave y el secreto perfecto está en [Criptografía](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html).

## La idea clave

La entropía $H(X) = -\sum p\log_2 p$ es la sorpresa promedio de una fuente, y es la única medida que cumple continuidad, monotonía y composición. Es no negativa, máxima ($\log_2 n$) con la uniforme, cumple la regla de la cadena $H(X,Y) = H(X) + H(Y\mid X)$ y, en una fuente con memoria, baja cuando se conoce el contexto: la tasa de entropía de una cadena de Markov se promedia por estados. **La entropía es el promedio de bits por símbolo que hacen falta, como mínimo, para describir una fuente.** El capítulo 3 compara dos distribuciones y mide cuánto sabe una variable de otra.

## Pruébate

### Pruébate

- **Calcula la entropía de una fuente con probabilidades $(0{,}5; 0{,}25; 0{,}25)$.**
  Respuesta: $H = 0{,}5\cdot 1 + 0{,}25\cdot 2 + 0{,}25\cdot 2 = 1{,}5$ bits. Es menos que $\log_2 3 = 1{,}585$, el máximo de tres símbolos.
- **¿Por qué $H(X) \le \log_2 n$, y cuándo vale la igualdad?**
  Respuesta: Por la desigualdad de Jensen aplicada al logaritmo (cóncavo): $H(X) - \log_2 n = \mathbb{E}[\log_2 \frac{1}{np(X)}] \le \log_2 \mathbb{E}[\frac{1}{np(X)}] \le 0$. Vale la igualdad solo si la distribución es uniforme sobre los $n$ símbolos.
- **Una moneda sale cara con probabilidad 0,9. ¿Cuántos bits promedio necesitan 1.000 lanzamientos, como mínimo?**
  Respuesta: $1000\cdot h(0{,}9) = 1000 \cdot 0{,}469 = 469$ bits, casi la mitad de los 1.000 que costaría escribirlos tal cual.
- **Si $H(X) = 3$ bits y $H(Y \mid X) = 1$ bit, ¿cuánto vale $H(X, Y)$? ¿Y si $Y$ fuera una función de $X$?**
  Respuesta: $H(X,Y) = 3 + 1 = 4$ bits por la regla de la cadena. Si $Y$ fuera una función de $X$, $H(Y \mid X) = 0$ y $H(X, Y) = H(X) = 3$.
- **En una cadena de Markov con $\pi = (\tfrac12, \tfrac12)$ y filas $(0{,}8; 0{,}2)$ y $(0{,}2; 0{,}8)$, ¿cuál es la tasa de entropía? ¿Es menor que $H(\pi)$?**
  Respuesta: $\mathcal{H} = \tfrac12 h(0{,}2) + \tfrac12 h(0{,}2) = h(0{,}2) = 0{,}722$ bits, menor que $H(\pi) = 1$: la memoria baja la entropía.
- **¿Por qué $H_3 = 2{,}172$ bits por byte sobre el Quijote no es «la entropía del español»?**
  Respuesta: Porque es una estimación enchufada con solo unos 205 datos por contexto: con pocos datos, las frecuencias observadas son demasiado «predecibles» y la estimación sale demasiado baja. Además depende del libro, de su ortografía antigua y de que se miden bytes, no letras.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la entropía de Rényi de orden $\alpha$ y qué valor de $\alpha$ da la entropía de Shannon como caso límite?
   Pista: busca «Rényi entropy min-entropy collision entropy».
2. ¿Qué es la min-entropía y por qué es la medida que usan los estándares de números aleatorios en lugar de la de Shannon?
   Pista: busca «min-entropy randomness sources entropy estimation standard».
3. ¿Qué dice el principio de máxima entropía de Jaynes sobre cómo escoger una distribución cuando solo se conocen unos promedios?
   Pista: busca «Jaynes maximum entropy principle».
4. ¿Por qué la suma que usa Shannon con los intentos de adivinar es de verdad una cota inferior de la entropía?
   Pista: busca «Shannon 1951 Prediction and Entropy of Printed English lower bound proof» y «guessing entropy rearrangement of conditional probabilities».
5. ¿Cómo se estima la entropía de un texto con pocos datos sin que salga sesgada hacia abajo?
   Pista: busca «Miller-Madow bias correction entropy estimator».

## Para saber más

### Para saber más

- [Shannon, «Prediction and Entropy of Printed English» (1951)](https://archive.org/details/bstj30-1-50) · el juego de adivinar la siguiente letra, en inglés
- [Shannon, «A Mathematical Theory of Communication» (1948)](https://archive.org/details/bstj27-3-379) · el apéndice 2 contiene el teorema de unicidad, en inglés
- [MacKay, Information Theory, Inference, and Learning Algorithms](http://www.inference.org.uk/mackay/itila/) · el capítulo 2 trata la entropía y sus propiedades, en inglés
- [Probabilidad discreta, en Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html) · el valor esperado y la probabilidad condicional que usa este capítulo

---

# Información mutua, divergencia KL y entropía cruzada

*Hasta aquí la entropía midió una fuente sola. Este capítulo la usa para comparar. Primero, cuánta información comparten dos variables (la información mutua) y dónde falla la imagen del diagrama de Venn. Después, cuánto cuesta equivocarse de distribución: la divergencia de Kullback-Leibler, su demostración por Jensen y la entropía cruzada. Termina con la desigualdad del procesamiento de datos: ningún cálculo crea información. Para el compresor, la lección es práctica: un código hecho con las frecuencias de otro idioma gasta justo D(p‖q) bits de más por símbolo, y kl.py lo mide con el Quijote.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Información mutua: lo que se reduce la incertidumbre de X al conocer Y

En el capítulo 2, la regla de la cadena dio un número curioso: con el tiempo $X$ y el paraguas $Y$, $H(X) + H(Y) = 1{,}815$ bits pero $H(X, Y) = 1{,}490$. Las dos variables, juntas, cuestan **menos** que por separado, porque una dice algo de la otra. Esa diferencia tiene nombre.

> **Imagínalo así.** Un detective investiga a un sospechoso. Antes de ver pruebas, no sabe si fue él: tiene cierta incertidumbre. Cada pista que encuentra (una huella, una coartada rota) reduce esa incertidumbre. La **información mutua** es lo que una pista le enseña en promedio sobre el culpable: cuánta incertidumbre desaparece al conocerla. Una pista irrelevante no enseña nada (información mutua 0); la confesión enseña todo.

La **información mutua** (*mutual information*) entre $X$ e $Y$ es la reducción de la incertidumbre de $X$ al conocer $Y$:

$$
I(X; Y) = H(X) - H(X \mid Y) = \sum_{x,y} p(x, y)\,\log_2 \frac{p(x, y)}{p(x)\,p(y)}.
$$

Las dos expresiones son iguales: la regla de la cadena da $H(X \mid Y) = H(X, Y) - H(Y)$, y sustituyendo, $I(X;Y) = H(X) + H(Y) - H(X, Y)$, que es simétrica en $X$ e $Y$. Por eso también $I(X; Y) = H(Y) - H(Y \mid X) = I(Y; X)$: lo que $Y$ dice de $X$ es lo que $X$ dice de $Y$. Con el tiempo y el paraguas,

$$
I(X; Y) = 0{,}881 + 0{,}934 - 1{,}490 = 0{,}325 \text{ bits}.
$$

Ver el paraguas rebaja de $0{,}881$ a $0{,}556$ bits la incertidumbre sobre el tiempo: 37 % de la incertidumbre original.

La fórmula de la derecha es la más reveladora. Dentro del logaritmo, $\frac{p(x,y)}{p(x)\,p(y)}$ compara la probabilidad conjunta con lo que valdría **si $X$ e $Y$ fueran independientes** (el producto de las **distribuciones marginales**, *marginal distributions*, las de cada variable por separado). Cada celda de la tabla aporta una parte, positiva si el par ocurre más de lo que pasaría por azar, negativa si menos:

| $x$, $y$ | $p(x,y)$ | $p(x)\,p(y)$ | aporte $p \log_2 \frac{p}{p(x)p(y)}$ |
|---|---|---|---|
| sol, sin paraguas | 0,60 | 0,455 | $+0{,}240$ |
| sol, con paraguas | 0,10 | 0,245 | $-0{,}129$ |
| lluvia, sin paraguas | 0,05 | 0,195 | $-0{,}098$ |
| lluvia, con paraguas | 0,25 | 0,105 | $+0{,}313$ |
| **suma** |  |  | **0,325** |

Los aportes individuales pueden ser negativos, pero la suma no: en la tercera sección se demuestra que $I(X; Y) \ge 0$, con igualdad si y solo si $X$ e $Y$ son independientes. Cuando la información mutua es cero, conocer una variable no enseña nada de la otra.

Otro ejemplo, que será el protagonista del capítulo 10. $X$ es un bit uniforme (0 o 1 con probabilidad $\frac12$) que atraviesa un **canal binario simétrico** (*binary symmetric channel*, BSC: un canal que voltea cada bit con la misma probabilidad, aquí $0{,}1$); $Y$ es lo que sale. $Y$ también es uniforme, así que $H(Y) = 1$, y dado $X$ la incertidumbre de $Y$ es la de «¿se volteó?»: $H(Y \mid X) = h(0{,}1) = 0{,}469$. Entonces

$$
I(X; Y) = 1 - 0{,}469 = 0{,}531 \text{ bits por cada bit enviado.}
$$

Un bit enviado deja pasar 0,531 bits de información: el resto lo come el ruido. Ese número es la capacidad de ese canal.

## El diagrama de Venn de la información, y dónde engaña

Las igualdades entre $H(X)$, $H(Y)$, $H(X, Y)$, las condicionales y la información mutua se leen bien en un diagrama de Venn: cada variable es un círculo cuya área es su entropía.

*Diagrama: **El diagrama de Venn de la información** con el ejemplo del tiempo y el paraguas, con áreas a escala. Cada círculo es la entropía de una variable; la parte compartida es $I(X;Y)$; las partes exclusivas son las entropías condicionales ($H(X \mid Y)$ y $H(Y \mid X)$); la unión es $H(X, Y)$. De la figura se leen las tres formas de la información mutua.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-diagrama-1))

> **Laboratorio interactivo: Dos variables con una tabla de probabilidad conjunta que editas: mira H(X), H(Y), H(X|Y) e I(X;Y) en el diagrama**
>
> Una tabla de 3×3 pesos define la probabilidad conjunta de $X$ (filas) e $Y$ (columnas); el laboratorio la normaliza y dibuja el Venn con áreas a escala, seis barras con $H(X)$, $H(Y)$, $H(X \mid Y)$, $H(Y \mid X)$, $I(X;Y)$ y $H(X,Y)$, y una lectura. «Tiempo y paraguas» da $I = 0{,}325$; «Independientes» da 0 y los círculos se separan; «Copia perfecta» da $I = H(X) = H(Y) = 1{,}585$ y un círculo tapa al otro; «Canal con ruido» deja pasar solo parte de la información. Cambia un peso y mira cuánto se mueve la intersección.
>
> Cada celda es el peso de que X valga la fila y Y valga la columna. Las filas y columnas con peso cero no cuentan. Prueba «Independientes»: la información mutua es 0 y los círculos se separan. «Copia perfecta»: Y repite a X, así que H(X|Y) = 0 y un círculo cubre al otro. En «Canal con ruido» ves cuánto de X sobrevive al ruido. I(X;Y) = H(X) + H(Y) − H(X,Y) = D(p(x,y) ‖ p(x)·p(y)).
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-lab-1

El diagrama es una ayuda excelente para **dos** variables, porque con dos variables todas las regiones son entropías o informaciones que no son negativas. Pero la analogía de «áreas» se rompe con tres. Sea $X$ e $Y$ dos bits al azar, independientes, y $Z = X \oplus Y$ su suma módulo 2 (el **XOR**, *exclusive or*, o exclusivo: vale 1 si los bits son distintos). Cada una de las tres variables vale 1 bit. Cada pareja es independiente, pero **dos cualesquiera determinan la tercera**.

*Diagrama: **Cuando el Venn engaña.** Con tres variables $X$, $Y$ y $Z = X \oplus Y$, cada pareja comparte 0 bits, y sin embargo conocidas dos la tercera queda determinada. En el diagrama de tres círculos, las regiones en las que se solapan solo dos valen $1$ y la región central tiene que valer $-1$: un «área» negativa, que no existe como área.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-diagrama-2))

Para ver por qué hace falta la **información mutua condicional** (*conditional mutual information*): $I(X; Y \mid Z) = H(X \mid Z) - H(X \mid Y, Z)$, la información que $Y$ aporta sobre $X$ cuando ya se sabe $Z$. En el ejemplo, $I(X; Y) = 0$ pero $I(X; Y \mid Z) = 1$: sabiendo $Z$, conocer $Y$ determina $X$ por completo. Información que no existía entre dos variables aparece al saber una tercera. La región central del Venn es $I(X; Y; Z) = I(X;Y) - I(X;Y \mid Z) = 0 - 1 = -1$. No es un error: puede ser negativa, y por eso para tres o más variables el diagrama sirve de memoria, no de demostración. Si lo usas, comprueba la conclusión con las fórmulas.

## Divergencia de Kullback-Leibler y la desigualdad de Gibbs, con la demostración por Jensen

Compara dos distribuciones $p$ y $q$ sobre los mismos símbolos. La **divergencia de Kullback-Leibler** (*Kullback-Leibler divergence*, **KL**; de Solomon Kullback y Richard Leibler, 1951) de $p$ respecto de $q$ es

$$
D(p \,\|\, q) = \sum_x p(x)\,\log_2\frac{p(x)}{q(x)} = \mathbb{E}_{p}\!\left[\log_2 \frac{p(X)}{q(X)}\right].
$$

Con la convención $0 \log \frac{0}{q} = 0$ y $p \log \frac{p}{0} = \infty$ si $p > 0$: si $q$ le da probabilidad cero a algo que $p$ sí produce, la divergencia es infinita. Es el promedio, bajo $p$, de cuánto más sorprende un símbolo con el modelo $q$ que con el real $p$. Con $p = (\tfrac12, \tfrac12)$ y $q = (\tfrac34, \tfrac14)$:

$$
D(p \| q) = \tfrac12\log_2\tfrac{1/2}{3/4} + \tfrac12\log_2\tfrac{1/2}{1/4} = \tfrac12(-0{,}585) + \tfrac12(1) = 0{,}2075 \text{ bits}.
$$

Y al revés, $D(q \| p) = 0{,}1887$ bits. **No es simétrica**, y tampoco cumple la desigualdad triangular, así que no es una distancia: es una medida dirigida de «cuánto cuesta creer $q$ cuando la verdad es $p$». Sí cumple lo esencial, la **desigualdad de Gibbs** (*Gibbs' inequality*): nunca es negativa.

**Teorema 3.1** (desigualdad de Gibbs). Para dos distribuciones $p$ y $q$, $D(p \,\|\, q) \ge 0$, y $D(p \,\|\, q) = 0$ si y solo si $p = q$.

**Demostración · [Teorema 3.1](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#c3-gibbs).** Si $q(x) = 0$ para algún $x$ con $p(x) > 0$, $D = \infty$ y no hay nada que probar. Si no, sea $S = \{x : p(x) > 0\}$. Entonces

$$
-D(p \| q) = \sum_{x\in S} p(x)\log_2\frac{q(x)}{p(x)} = \mathbb{E}_p\!\left[\log_2\frac{q(X)}{p(X)}\right].
$$

Es el promedio de un logaritmo, y el logaritmo es **cóncavo** (*concave*: la cuerda que une dos puntos de su gráfica queda bajo la curva). La **desigualdad de Jensen** (*Jensen's inequality*) dice que el promedio de los logaritmos no pasa del logaritmo del promedio:

$$
-D(p \| q) \;\le\; \log_2 \mathbb{E}_p\!\left[\frac{q(X)}{p(X)}\right] = \log_2\sum_{x\in S} p(x)\,\frac{q(x)}{p(x)} = \log_2 \sum_{x\in S} q(x) \;\le\; \log_2 1 = 0.
$$

Luego $D(p \| q) \ge 0$. La igualdad exige dos cosas: que $\sum_{x \in S} q(x) = 1$ (todo lo que $q$ reparte cae en el soporte de $p$) y que Jensen sea una igualdad, lo que, por ser el logaritmo estrictamente cóncavo, ocurre solo si $q(X)/p(X)$ es constante bajo $p$. Constante y con suma 1 obliga a que $q(x)/p(x) = 1$ para todo $x \in S$, es decir, $p = q$.

∎

*Diagrama: **La demostración de Gibbs, en una gráfica.** La curva es $\log_2 x$, cóncava. Con $p = (\tfrac12,\tfrac12)$ y $q = (\tfrac34,\tfrac14)$ los cocientes $q/p$ valen $1{,}5$ y $0{,}5$. El promedio de sus logaritmos (punto rojo, sobre la cuerda) queda **debajo** del logaritmo de su promedio (punto verde, sobre la curva): la distancia vertical es exactamente $D(p\|q)$, y por eso no puede ser negativa.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-diagrama-3))

De Gibbs salen, casi gratis, resultados que ya usamos sin demostrar:

- **$I(X;Y) \ge 0$**, porque $I(X;Y) = D\bigl(p(x,y) \,\|\, p(x)\,p(y)\bigr)$: la información mutua **es** la divergencia entre la distribución conjunta y el producto de las marginales, la distancia a la independencia. Y es cero si y solo si $p(x, y) = p(x)\,p(y)$, es decir, si son independientes.
- **$H(X \mid Y) \le H(X)$:** conocer algo, en promedio, no aumenta la incertidumbre (es $I(X;Y) \ge 0$ reescrita). Y por tanto $H(X, Y) \le H(X) + H(Y)$.
- **$H(X) \le \log_2 n$:** si $u$ es la uniforme sobre $n$ símbolos, $D(p \| u) = \log_2 n - H(p) \ge 0$. Es la misma demostración del capítulo 2, y la diferencia $\log_2 n - H$ es una divergencia: en el laboratorio del capítulo 2, los bits que «faltan» para llegar al máximo.

## Entropía cruzada: los bits que gastas al codificar con la distribución equivocada

Un compresor necesita un modelo de probabilidades. Si el modelo es $q$ y el código asigna a cada símbolo $x$ unos $-\log_2 q(x)$ bits (así se construye un código óptimo para $q$, como verás en los capítulos 4 y 5), pero los datos reales vienen de $p$, el costo medio por símbolo es la **entropía cruzada** (*cross-entropy*):

$$
H(p, q) = -\sum_x p(x)\,\log_2 q(x) = H(p) + D(p \,\|\, q).
$$

La igualdad es un cálculo de una línea: $-\log q = -\log p + \log\frac{p}{q}$, y se promedia con $p$. Dice algo que conviene fijar: **el costo de usar el modelo equivocado es la entropía verdadera más la divergencia, y la divergencia es exactamente el sobrecosto.** Por Gibbs, $H(p, q) \ge H(p)$: ningún modelo equivocado le gana al correcto, y solo lo iguala si $q = p$.

*Diagrama: **Entropía cruzada = entropía + divergencia.** Arriba, una moneda justa codificada con un código hecho para una con $3/4$ de cara: $1 + 0{,}2075 = 1{,}2075$ bits por lanzamiento. Abajo, el Quijote codificado con las frecuencias de bytes de *Orgullo y prejuicio* (un libro en inglés): $4{,}5271 + 0{,}5913 = 5{,}1183$ bits por byte. Los bits de más son la divergencia, nunca son negativos y son $0{,}59$ por cada byte: unos 164.500 bytes sobre un archivo de 2.225.777.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-diagrama-4))

Esto responde la pregunta práctica: ¿cuánto cuesta equivocarse de idioma? Con el párrafo del curso (541 letras en un alfabeto de 27 símbolos), un código hecho para el inglés gasta unos 0,2 bits de más por **letra**; uno hecho para el alemán, casi 0,4; y uno que supone letras uniformes (sin saber nada), 0,8 bits. Son cifras de ese párrafo, un texto corto, y no valores para el español en general. El laboratorio lo calcula con ese mismo texto.

> **Laboratorio interactivo: Codifica un texto con la distribución de letras de otro idioma: mira los bits de más, que son exactamente la divergencia KL**
>
> Pega un texto (por omisión, el párrafo del curso, de 541 letras tras normalizar) y elige con qué idioma se construye el código: español, inglés, francés, italiano, portugués, alemán, uniforme o tu propio texto. El laboratorio dibuja, para las 27 letras, la frecuencia real y la que el código esperaba, y debajo cuánto aporta cada letra a los bits de más. Con el español, $D = 0{,}041$ bits por letra; con el portugués, $0{,}104$; con el francés, $0{,}136$; con el italiano, $0{,}165$; con el inglés, $0{,}208$; con el alemán, $0{,}374$; con la uniforme, $0{,}793$. Verás que algunas letras aportan negativo y que la suma nunca baja de cero.
>
> Solo se cuentan las letras a–z sin tilde (ñ, á… pasan a n, a…) y los espacios; todo lo demás cuenta como espacio. p es la distribución de ese texto y q la del código. Cada letra aporta p · log₂(p/q) bits de más: positivo si el texto usa la letra más de lo que el código esperaba, negativo si menos. La suma nunca es negativa (desigualdad de Gibbs): esa suma es D(p‖q), los bits de más por letra. Las frecuencias de cada idioma salen de un libro del Proyecto Gutenberg, y las letras que el libro no usa tienen un piso de una en un millón.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-lab-2

El tercer script del compresor, `kl.py`, hace lo mismo con **bytes** y con libros enteros. Guárdalo como `kl.py` en la carpeta `informacion`:

```
"""kl.py: cuánto cuesta codificar un texto con la distribución de otro.

Uso: python kl.py quijote.txt ingles.txt
p = frecuencias de bytes del primer archivo (la fuente real); q = las del segundo (el modelo equivocado).
Para que ningún byte tenga probabilidad cero, al que hace de modelo se le suma 1 a cada uno de los 256 conteos.
"""
import math
import sys

from contar import frecuencias

def distribucion(datos: bytes, suavizar: bool = False) -> list:
    """Probabilidad de cada uno de los 256 bytes. Con suavizar=True, +1 a cada conteo."""
    c = frecuencias(datos)
    extra = 1 if suavizar else 0
    total = len(datos) + 256 * extra
    return [(c.get(b, 0) + extra) / total for b in range(256)]

def entropia_de(p: list) -> float:
    return -sum(x * math.log2(x) for x in p if x > 0)

def entropia_cruzada(p: list, q: list) -> float:
    """H(p, q): bits por símbolo si los datos vienen de p y el código se hizo para q."""
    return -sum(x * math.log2(y) for x, y in zip(p, q) if x > 0)

def kl(p: list, q: list) -> float:
    """D(p || q) = H(p, q) - H(p), en bits por símbolo."""
    return entropia_cruzada(p, q) - entropia_de(p)

def principal(real: str, equivocado: str) -> None:
    a, b = open(real, "rb").read(), open(equivocado, "rb").read()
    p, q = distribucion(a), distribucion(b, True)
    p_modelo = distribucion(a, True)
    print(f"fuente real p: {real} ({len(a)} bytes)   modelo q: {equivocado} ({len(b)} bytes)")
    print(f"H(p)     = {entropia_de(p):.4f} bits por byte  (codificar con el código hecho para p)")
    print(f"H(p, q)  = {entropia_cruzada(p, q):.4f} bits por byte  (codificar con el código hecho para q)")
    print(f"D(p||q)  = {kl(p, q):.4f} bits de más por byte")
    print(f"D(q||p)  = {kl(distribucion(b), p_modelo):.4f} bits de más por byte  (al revés: no es simétrica)")
    print(f"archivo de {len(a)} bytes: sobran {len(a) * kl(p, q) / 8:.0f} bytes por usar el modelo equivocado")

if __name__ == "__main__":
    principal(sys.argv[1], sys.argv[2])
```

### Práctica (en la terminal): Codifica el Quijote con las frecuencias de *Orgullo y prejuicio* y mide el sobrecosto con `kl.py`

Usa la carpeta `informacion` de los capítulos anteriores (con `quijote.txt` y `contar.py`). Descarga el libro en inglés de Proyecto Gutenberg (unos 770 KB), guarda el programa como `kl.py` y corre la comparación en los dos sentidos.

```
# Windows (PowerShell)
Set-Location $HOME\informacion
curl.exe -L -o ingles.txt https://www.gutenberg.org/cache/epub/1342/pg1342.txt
py kl.py quijote.txt ingles.txt
py kl.py ingles.txt quijote.txt

# macOS y Linux
cd ~/informacion
curl -L -o ingles.txt https://www.gutenberg.org/cache/epub/1342/pg1342.txt
python3 kl.py quijote.txt ingles.txt
python3 kl.py ingles.txt quijote.txt
```

**Qué observar:** la primera línea de la salida dice que los datos reales son el Quijote y el modelo es el libro en inglés:

```
H(p)     = 4.5271 bits por byte  (codificar con el código hecho para p)
H(p, q)  = 5.1183 bits por byte  (codificar con el código hecho para q)
D(p||q)  = 0.5913 bits de más por byte
D(q||p)  = 0.4295 bits de más por byte  (al revés: no es simétrica)
archivo de 2225777 bytes: sobran 164504 bytes por usar el modelo equivocado
```

Comprueba la identidad del capítulo: $4{,}5271 + 0{,}5913 = 5{,}1183$. Fíjate en que $D(p\|q) \ne D(q\|p)$ ($0{,}5913$ contra $0{,}4295$): la divergencia no es simétrica, y en el segundo comando los papeles se invierten (el inglés es el real). El **suavizado** (*smoothing*: sumar 1 a cada conteo del modelo) evita que un byte que el modelo nunca vio, como la «ñ» en inglés, cueste infinito: es la razón por la que los modelos adaptativos del capítulo 6 empiezan con todos los símbolos en 1.

## La desigualdad del procesamiento de datos: procesar no crea información

Una intuición que casi todos compartimos: si se procesa un dato (se comprime, se filtra, se redondea, se pasa por una red neuronal), no se obtiene más información sobre su origen, solo se puede perder. Alicia manda $X$; un canal ruidoso entrega $Y$; Beto calcula $Z$ a partir de $Y$ (aplica una función, un filtro, un modelo, cualquier procedimiento aleatorio que **no mira $X$**). Entonces $X \to Y \to Z$ es una **cadena de Markov** (*Markov chain*: cada paso depende solo del anterior): dado $Y$, $Z$ no depende de $X$. El resultado se llama **desigualdad del procesamiento de datos** (*data processing inequality*).

**Teorema 3.2** (desigualdad del procesamiento de datos). Si $X \to Y \to Z$ es una cadena de Markov, entonces $I(X; Z) \le I(X; Y)$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#c3-dpi).** Se usa la **regla de la cadena de la información mutua**, que sale de la de entropía: $I(X; Y, Z) = H(X) - H(X \mid Y, Z)$ se puede partir de dos maneras,

$$
I(X; Y, Z) = I(X; Z) + I(X; Y \mid Z) \qquad\text{y}\qquad I(X; Y, Z) = I(X; Y) + I(X; Z \mid Y).
$$

(La primera: $[H(X) - H(X \mid Z)] + [H(X \mid Z) - H(X \mid Y, Z)]$, que se telescopa; la segunda es igual con los papeles de $Y$ y $Z$ intercambiados.) Igualando,

$$
I(X; Z) + I(X; Y \mid Z) = I(X; Y) + I(X; Z \mid Y).
$$

Ahora dos hechos. Primero, por ser cadena de Markov, dado $Y$ las variables $X$ y $Z$ son independientes, así que $I(X; Z \mid Y) = 0$. Segundo, la información mutua condicional es un promedio, sobre los valores de $Z$, de informaciones mutuas, y cada una es una divergencia KL, luego $I(X; Y \mid Z) \ge 0$ por Gibbs. Sustituyendo,

$$
I(X; Z) = I(X; Y) - I(X; Y \mid Z) \;\le\; I(X; Y).
$$

∎

Dos consecuencias inmediatas. Si $Z = g(Y)$ para cualquier función $g$ (sumar, redondear, quedarse con un trozo), entonces $I(X; g(Y)) \le I(X; Y)$: **ninguna función del dato revela más sobre la fuente que el dato mismo.** Y la igualdad se da justo cuando $g(Y)$ conserva todo lo que $Y$ decía sobre $X$; a un resumen así los estadísticos lo llaman **estadístico suficiente** (*sufficient statistic*).

*Diagrama: **Cada etapa de procesamiento solo pierde.** $X$ es un bit uniforme que pasa por tres canales binarios simétricos (BSC, el de la primera sección) seguidos, cada uno con 10 % de error. Después de uno, la información sobre $X$ es $0{,}531$ bits; después de dos, $0{,}320$ (dos canales de 10 % equivalen a uno de 18 %); después de tres, $0{,}198$ (24,4 %). Nunca sube.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html#03-diagrama-5))

Es lo que ocurre en una cadena de repetidores analógicos que amplifican el ruido junto a la señal, y es por qué la información que pierde una cadena de procesos no se recupera después: se puede **comprimir** sin pérdida y recuperar, pero lo que se descarta se descarta. En el capítulo 9 la desigualdad reaparece como el cuello de botella de la información: comprimir una variable para que conserve lo que importa sobre otra.

## Su uso como función de pérdida para entrenar modelos está en Aprendizaje automático

La entropía cruzada $H(p, q_\theta)$ es, quizás, la fórmula de este curso que más se ejecuta cada día: es la **función de pérdida** (*loss function*, el número que el entrenamiento intenta bajar) con que se entrenan casi todos los clasificadores. Aquí $p$ es la distribución de las etiquetas de los datos y $q_\theta$ la que predice el modelo con sus parámetros $\theta$. Como $H(p, q_\theta) = H(p) + D(p \| q_\theta)$ y $H(p)$ no depende de $\theta$, **minimizar la entropía cruzada es lo mismo que minimizar la divergencia KL entre los datos y el modelo**, y por eso equivale a la **máxima verosimilitud** (*maximum likelihood*: elegir los parámetros que hacen más probables los datos observados). Se usa el logaritmo natural (se mide en nats), con la conversión de 1,4427 bits por nat del capítulo 1. Cómo se calcula, cómo se combina con la función **softmax** (que convierte las puntuaciones del modelo en probabilidades que suman 1) y por qué los árboles de decisión usan la **ganancia de información** (*information gain*, una reducción de entropía, igual que la información mutua de este capítulo) se explica en Aprendizaje automático, [clasificación](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html) y [árboles y ensambles](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html), y en Aprendizaje profundo, [pérdidas y salidas](https://aaramirez.github.io/aprendizaje-profundo/02-perdidas-y-salidas.html). Aquí solo hace falta quedarse con la lectura de información: una pérdida de 0,5 nats por ejemplo es medio nat de sorpresa media del modelo ante las etiquetas verdaderas.

> **En la práctica.** En un sistema real de compresión, la divergencia explica por qué los compresores traen **diccionarios** o modelos preentrenados para tipos de datos concretos. Un compresor de propósito general parte de un modelo uniforme y gasta bits «aprendiendo» las frecuencias de cada archivo; si se le entrega un modelo cercano al tipo de dato (por ejemplo, un diccionario entrenado con cientos de respuestas **JSON**, *JavaScript Object Notation*, notación de objetos de JavaScript, de un servicio), el sobrecosto $D(p\|q)$ baja desde el primer byte, y los archivos pequeños se comprimen mucho mejor. Es la misma idea de este capítulo, aplicada a ahorrar los bits del aprendizaje inicial.

## La idea clave

La información mutua $I(X;Y) = H(X) - H(X \mid Y)$ mide cuánto dice una variable de otra y es la divergencia entre la conjunta y el producto de las marginales; la desigualdad de Gibbs, demostrada con la concavidad del logaritmo (Jensen), asegura que toda divergencia $D(p\|q)$ es no negativa y de ahí salen $I \ge 0$, $H(X\mid Y) \le H(X)$ y $H \le \log n$. La entropía cruzada $H(p,q) = H(p) + D(p\|q)$ es lo que cuesta codificar con el modelo $q$ datos que vienen de $p$, y la desigualdad del procesamiento de datos dice que ningún cálculo crea información. **Usar la distribución equivocada cuesta $D(p\|q)$ bits de más por símbolo; la divergencia KL es ese sobrecosto.** El capítulo 4 usa la entropía para fijar el primer límite: ningún código sin pérdida baja de ella.

## Pruébate

### Pruébate

- **Si $X$ e $Y$ son independientes, ¿cuánto vale $I(X;Y)$ y por qué?**
  Respuesta: Vale 0. Si son independientes, $p(x,y) = p(x)\,p(y)$, así que el cociente dentro del logaritmo es 1 en todas las celdas y todos los aportes son $\log_2 1 = 0$. Equivale a $H(X \mid Y) = H(X)$: conocer $Y$ no reduce la incertidumbre.
- **¿Cuánto vale $I(X;X)$?**
  Respuesta: $I(X;X) = H(X) - H(X \mid X) = H(X) - 0 = H(X)$. La información que una variable tiene sobre sí misma es su propia entropía; por eso la entropía a veces se llama «autoinformación».
- **Calcula $D(p\|q)$ y $D(q\|p)$ para $p = (\tfrac12,\tfrac12)$ y $q = (0{,}9;\, 0{,}1)$. ¿Son iguales?**
  Respuesta: $D(p\|q) = \tfrac12\log_2\tfrac{0{,}5}{0{,}9} + \tfrac12\log_2\tfrac{0{,}5}{0{,}1} = 0{,}737$ bits, y $D(q\|p) = 0{,}9\log_2 1{,}8 + 0{,}1\log_2 0{,}2 = 0{,}531$ bits. No son iguales: la divergencia no es simétrica.
- **Una moneda justa se codifica con un código hecho para una moneda con 90 % de caras. ¿Cuántos bits por lanzamiento gasta?**
  Respuesta: $H(p,q) = -\tfrac12\log_2 0{,}9 - \tfrac12\log_2 0{,}1 = 1{,}737$ bits, contra $H(p) = 1$. Sobran $D(p\|q) = 0{,}737$ bits.
- **En el ejemplo del XOR, ¿por qué $I(X;Y) = 0$ pero $I(X;Y \mid Z) = 1$?**
  Respuesta: Sin $Z$, $X$ e $Y$ son independientes. Pero sabiendo $Z = X \oplus Y$, el valor de $X$ determina el de $Y$ ($Y = X \oplus Z$), así que la información mutua condicional es de 1 bit.
- **Un bit uniforme pasa por dos canales seguidos que lo voltean con 10 % cada uno. ¿Qué dice la desigualdad del procesamiento de datos sobre $I(X;Z)$? ¿Cuánto vale?**
  Respuesta: $I(X;Z) \le I(X;Y)$. Dos canales de 10 % equivalen a uno de $2\cdot0{,}1\cdot0{,}9 = 18$ %, así que $I(X;Z) = 1 - h(0{,}18) = 0{,}320 < 0{,}531 = I(X;Y)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la divergencia de Jensen-Shannon y por qué, a diferencia de la KL, es simétrica y siempre finita?
   Pista: busca «Jensen-Shannon divergence mixture distribution».
2. ¿Qué es la información mutua puntual (*pointwise mutual information*, PMI) y cómo se usa en lingüística computacional para encontrar palabras que van juntas?
   Pista: busca «pointwise mutual information collocations».
3. ¿Cómo se estima la información mutua entre variables continuas cuando no se conoce su densidad?
   Pista: busca «Kraskov Stögbauer Grassberger mutual information nearest neighbors».
4. ¿Qué es una $f$-divergencia y qué otras divergencias conocidas (variación total, $\chi^2$) son casos particulares?
   Pista: busca «Csiszár f-divergence».
5. ¿Qué relación hay entre la divergencia KL y el estadístico G de las pruebas de bondad de ajuste?
   Pista: busca «G-test log-likelihood ratio mutual information contingency table».

## Para saber más

### Para saber más

- [Kullback y Leibler, «On Information and Sufficiency» (1951)](https://projecteuclid.org/journals/annals-of-mathematical-statistics/volume-22/issue-1/On-Information-and-Sufficiency/10.1214/aoms/1177729694.full) · el artículo donde nace la divergencia, en inglés
- [MacKay, Information Theory, Inference, and Learning Algorithms](http://www.inference.org.uk/mackay/itila/) · los capítulos 2 y 8 tratan la entropía, la información mutua (§8.1), la desigualdad de Gibbs y la de Jensen, con ejercicios, en inglés
- [Entropía y clasificación, en Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html) · la entropía cruzada como pérdida
- [Pérdidas y salidas, en Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/02-perdidas-y-salidas.html) · la misma pérdida con redes neuronales
- [Seguridad demostrable, en Criptografía](https://aaramirez.github.io/criptografia/02-seguridad-demostrable.html) · el secreto perfecto de Shannon dicho con información mutua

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

---

# El código de Huffman

*El capítulo 4 dijo que ningún código baja de la entropía y que el mejor código símbolo a símbolo queda a menos de un bit de ella, pero no dijo cómo construirlo. Este capítulo lo construye: el algoritmo de Huffman, que une siempre los dos símbolos menos probables, con sus variantes de uso real (canónico y adaptativo) y su límite. Al final, el compresor del curso pasa de contar letras (versión 0) a comprimir de verdad: la versión 1 convierte `quijote.txt` en un archivo más corto y lo devuelve idéntico.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html.

El material de Computación está en proceso de curado: puede tener errores.

## El trabajo de curso de Huffman (1952) y el código de Shannon-Fano que superó

En 1951, David Huffman era estudiante de doctorado en el MIT y cursaba teoría de la información con Robert Fano, uno de los pioneros del tema. Fano les dio a elegir entre un examen final y un trabajo de curso sobre un problema que él mismo no había resuelto: **encontrar el código binario más eficiente** para una fuente dada. Según lo contó el periodista Gary Stix en un perfil de 1991 (reproducido en el sitio de su sobrino Ken Huffman), David estuvo a punto de rendirse y ponerse a estudiar para el examen cuando se le ocurrió construir el árbol desde las hojas hacia la raíz, y en poco tiempo lo demostró óptimo. El resultado se publicó en 1952 en *Proceedings of the IRE* (la revista del *Institute of Radio Engineers*, antecesor del IEEE) con el título «A Method for the Construction of Minimum-Redundancy Codes», cuatro páginas.

¿Qué había antes? Dos métodos casi simultáneos. Shannon, en su artículo de 1948, ordenaba los símbolos de mayor a menor probabilidad y usaba como palabra los primeros $\lceil -\log_2 p \rceil$ dígitos binarios de la probabilidad acumulada: el código de Shannon del capítulo 4, que garantiza $L < H + 1$ pero no es óptimo. Fano propuso en 1949 una variante de arriba hacia abajo, que es la que se llama **Shannon-Fano** (*Shannon-Fano coding*): ordenar los símbolos por probabilidad, partirlos en dos grupos cuyas probabilidades sumen lo más parecido posible, darle `0` a un grupo y `1` al otro, y repetir dentro de cada grupo hasta que quede un solo símbolo. Es intuitivo y casi siempre bueno, pero no siempre óptimo: partir por arriba es una decisión que no puede deshacerse y a veces la mejor partición no es la más equilibrada.

> **Imagínalo así.** Armar equipos para un torneo. Fano parte el grupo en dos mitades de fuerza parecida y sigue partiendo: si en la primera partición reparte mal, ya no hay vuelta atrás. Huffman va al revés: junta primero a los dos más débiles en un equipo, y trata a ese equipo como un solo jugador; después junta a los dos más débiles que queden, y así hasta tener uno solo. Nadie queda mal repartido porque lo más raro se decide primero, cuando hay más libertad.

Con las probabilidades $(0{,}35;\ 0{,}17;\ 0{,}17;\ 0{,}16;\ 0{,}15)$ se ve la diferencia. Fano parte en $\{0{,}35;\ 0{,}17\}$ y $\{0{,}17;\ 0{,}16;\ 0{,}15\}$ (0,52 contra 0,48) y llega a largos 2, 2, 2, 3, 3: $L = 2{,}31$ bits. Huffman da a la primera un solo bit y a las cuatro restantes tres: $L = 2{,}30$. La entropía es 2,233.

*Diagrama: **Dos maneras de construir un código.** Shannon-Fano (izquierda) reparte de arriba abajo en grupos de suma casi igual; Huffman (derecha) une de abajo arriba los dos menos probables. Con estas cinco probabilidades el segundo gana por una centésima de bit; Huffman, además, **nunca** pierde.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-diagrama-2))

## El algoritmo: unir siempre los dos menos probables

El algoritmo cabe en cuatro líneas. Se parte de un **bosque** (*forest*, un conjunto de árboles sueltos) con un árbol de un solo nodo por símbolo, con su frecuencia como peso. Mientras haya más de un árbol:

1. se sacan los **dos de menor peso**;
2. se unen bajo un nodo nuevo cuyo peso es la suma;
3. el nuevo nodo vuelve al bosque.

Cuando queda uno solo, ese es el árbol del código: la palabra de cada símbolo se lee en el camino de la raíz a su hoja (`0` por una rama, `1` por la otra). Los símbolos raros se unen primero, así que quedan al fondo del árbol con palabras largas; los frecuentes se unen al final y quedan cerca de la raíz.

Con ABRACADABRA (A 5, B 2, R 2, C 1, D 1) los pasos son cuatro. Se unen $C + D = 2$; luego quedan $B = 2$, $R = 2$ y el nodo $CD = 2$, y gana por la regla de desempate $B + R = 4$ (en empate sale primero el de menor «orden»: las hojas por letra, cada nodo nuevo recibe el siguiente número libre); después $CD + BR = 2 + 4 = 6$ y, por último, $A + 6 = 11$. La $A$ queda a un bit de la raíz; las demás letras, a tres. El mensaje de once letras cabe en 23 bits, 2,09 por letra, contra una entropía de 2,04.

*Diagrama: **El árbol de ABRACADABRA.** Los círculos azules son las uniones, numeradas en el orden en que ocurren, con el peso de cada nodo; los recuadros verdes, las letras con su frecuencia. A la derecha, el largo y la palabra de cada letra, tal como salen del árbol y en su forma canónica (sección 4). Abajo, el mensaje codificado: 23 bits.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-diagrama-1))

Hay un atajo de cálculo que vale la pena conocer. Cada vez que se unen dos árboles, **todas las hojas de abajo bajan un nivel**, es decir, ganan un bit en su palabra, y las hojas de abajo pesan justo lo que pesa el nodo nuevo. Por lo tanto el total de bits del mensaje es la suma de los pesos de los nodos internos:

$$
\text{bits} = \sum_{\text{nodos internos}} \text{peso} = 2 + 4 + 6 + 11 = 23.
$$

Es un buen control de la cuenta a mano, y la clave de la demostración de la sección siguiente.

Con una **cola de prioridad** (*priority queue*, una lista de la que siempre sale el menor; se implementa con un **montículo**, *heap*; está en [Montículos, en Algoritmos](https://aaramirez.github.io/algoritmos/07-monticulos.html)) cada unión cuesta $O(\log \sigma)$, y el algoritmo entero $O(\sigma \log \sigma)$ para $\sigma$ símbolos distintos: instantáneo para 256 bytes. El código de Huffman **no es único**: con empates, o intercambiando los `0` y los `1`, hay varios árboles distintos, todos con la misma longitud media. Por eso el curso fija el desempate (el de menor «orden» gana, y el primero que sale es la rama 0), y muestra al lector el código canónico, que es único.

> **Laboratorio interactivo: Construye el árbol de Huffman paso a paso con las frecuencias de tu texto y mira el código de cada letra**
>
> El laboratorio empieza con el párrafo del curso (34 símbolos, 554 caracteres). Pulsa «Paso» para ver cómo la cola de prioridad saca los dos menores y los une, o «Iniciar» para verlo animado, y mira el bosque convertirse en un solo árbol. Al final lee el código canónico de cada letra: el espacio queda con `000`, la `e` con `0101` y la `z` con `11111011`. La longitud media da 4,240 bits por carácter contra una entropía de 4,198 y 6 del código fijo, y la suma de los pesos de los nodos internos coincide con el total de bits. Escribe tu propio texto, o pulsa «ABRACADABRA» para ver los cuatro pasos del texto.
>
> Los símbolos son caracteres (puntos de código), no bytes; el espacio se escribe ␣ y el salto de línea ↵. La cola se ordena por peso y, en empate, por «orden»: las hojas, por punto de código, y cada nodo nuevo recibe el siguiente número libre. El primero que sale de la cola es la rama 0. Al terminar, la tabla muestra el **código canónico**: las mismas longitudes, con las palabras reasignadas por (largo, símbolo). Tu texto no sale del navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-lab-1

## La demostración de optimalidad por intercambio e inducción

¿Por qué ese método tan ingenuo, que siempre toma lo más barato en cada paso, produce el **mejor** código posible? Es un **algoritmo voraz** (*greedy algorithm*), y la demostración de que Huffman es óptimo es uno de los ejemplos clásicos de esa familia. Esa demostración completa, con el árbol de seis categorías, ya está escrita en [Algoritmos voraces, capítulo 11 de Algoritmos](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html), y aquí no se repite. Este es el esquema, para que se vea cómo encaja con lo del capítulo anterior.

Sea $L(T) = \sum_x p(x)\,\text{profundidad}_T(x)$ el costo de un árbol $T$ con las hojas dadas. Dos lemas bastan.

**Lema 1 (la elección voraz es segura).** Si $x$ e $y$ son los dos símbolos menos probables, existe un árbol óptimo en que son **hermanos** en el nivel más profundo. *Idea:* en un árbol óptimo hay dos hojas hermanas en el nivel más profundo (si no, se podría subir una hoja y bajar el costo). Si $a$ y $b$ son esas hojas y no son $x$ e $y$, se intercambia $a$ con $x$: como $p(x) \le p(a)$, $x$ baja a la hoja más profunda y $a$ sube, y el costo cambia en $(p(x) - p(a))(\ell_a - \ell_x)$ hacia $-$ o cero, es decir, no sube. Lo mismo con $b$ e $y$.

**Lema 2 (subestructura óptima).** Sea $T'$ un árbol para el alfabeto donde $x$ e $y$ se reemplazan por un solo símbolo $z$ con $p(z) = p(x) + p(y)$, y sea $T$ el árbol que se obtiene al colgar $x$ e $y$ de la hoja $z$. Entonces

$$
L(T) = L(T') + p(x) + p(y).
$$

La diferencia es la misma para **todo** árbol $T'$ (es el peso del nodo que se abre, igual que en la suma de pesos internos de la sección anterior), así que $T$ es óptimo si y solo si $T'$ lo es.

Por inducción en el número de símbolos: con dos símbolos, el único código es `0` y `1`. Con $n > 2$, por el lema 1 se puede suponer que $x$ e $y$ son hermanos; por el lema 2 el problema se reduce a $n - 1$ símbolos, que por hipótesis resuelve Huffman. $\blacksquare$

Una consecuencia que cierra el círculo con el capítulo 4: Huffman es óptimo y el código de Shannon es *un* código prefijo con $L < H + 1$, así que **Huffman cumple $H \le L_{\text{Huffman}} \le L_{\text{Shannon}} < H + 1$**. Y es óptimo entre los códigos que dan una palabra a cada símbolo, es decir, entre los prefijo (por McMillan, ningún código **UD**, es decir, unívocamente decodificable —*uniquely decodable*, capítulo 4—, lo supera). No lo es entre todos los métodos de compresión: eso se verá con la aritmética.

## Huffman canónico: guardar el código con solo las longitudes

Para descomprimir, el receptor necesita el mismo código. ¿Cómo se lo envía el compresor? Guardar el árbol es caro. Pero el **largo** de cada palabra basta, si el código se reconstruye con una regla fija. Esa regla es el **código canónico** (*canonical Huffman code*): se ordenan los símbolos por (largo, símbolo) y se reparten las palabras así:

- la primera palabra es toda de ceros, del largo que le toque;
- cada palabra siguiente es la anterior **más 1**, leída como número binario;
- cuando el largo crece de $l$ a $l'$, después de sumar 1 se **desplaza** la palabra $l' - l$ lugares a la izquierda (se le agregan ceros).

Es la misma construcción de la demostración de Kraft del capítulo 4, aplicada a los largos de Huffman. Con ABRACADABRA los largos son A 1, B 3, C 3, D 3 y R 3, y el resultado es `A = 0`, `B = 100`, `C = 101`, `D = 110`, `R = 111`.

*Diagrama: **Del largo a la palabra.** El código canónico de ABRACADABRA se calcula con una suma y un desplazamiento a partir de los largos. En el archivo solo hace falta guardar esos largos: cinco números, en vez de un árbol. El decodificador repite la misma cuenta y obtiene las mismas palabras.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-diagrama-3))

Tiene tres ventajas prácticas. La cabecera de un archivo comprimido es una lista de largos (un byte por símbolo es de sobra), no un árbol. El decodificador no necesita un árbol: dentro de cada largo las palabras son números consecutivos, así que le basta guardar, por cada largo, **cuál es la primera palabra** y **cuántas hay**; al leer bits, compara el número leído con ese primer código y, si cae dentro del rango, el símbolo está a esa distancia en la lista ordenada. Y es único: dos compresores que obtienen los mismos largos escriben el mismo archivo, sin importar cómo desempataron.

Es la forma estándar: **DEFLATE** (el método de compresión de gzip, del formato **ZIP** (el de los archivos .zip) y de las imágenes PNG, que combina una búsqueda de repeticiones, **LZ77** —*Lempel-Ziv 1977*, capítulo 7—, con Huffman), definido en la **RFC** (*Request for Comments*, el tipo de documento con que se publican los estándares de internet) número [1951](https://www.rfc-editor.org/rfc/rfc1951), asigna las palabras con exactamente esa regla («los códigos de un mismo largo son consecutivos y los más cortos preceden a los más largos») y solo transmite los largos, además comprimidos con otro Huffman, y limita las palabras a 15 bits. Las tablas de **JPEG** (*Joint Photographic Experts Group*, el formato de fotografías) guardan cuántas palabras hay de cada largo y la lista de símbolos en ese orden, que es lo mismo con otra presentación.

## Huffman adaptativo: sin pasar dos veces por el archivo

El Huffman de arriba es **estático** (*static*: la tabla se fija antes de comprimir): necesita contar todo el archivo antes de comprimir (primera pasada), guardar la tabla y comprimir (segunda). Eso sirve para un archivo en disco, pero no para un flujo que no se puede releer (una llamada, una conexión) ni para uno cuyas estadísticas cambian a mitad de camino. El **Huffman adaptativo** (*adaptive Huffman coding*) comprime en una sola pasada: el árbol empieza vacío y se actualiza después de cada símbolo.

La idea es la del espejo. El codificador y el decodificador mantienen cada uno su propio árbol y lo actualizan con **la misma regla** a partir de lo que ya pasó por el canal. Para codificar el símbolo siguiente, el codificador usa el árbol actual; el decodificador, que tiene el mismo árbol, lo decodifica; y los dos lo actualizan igual. Nunca se envía una tabla.

*Diagrama: **Dos árboles que se mantienen iguales.** Un símbolo nunca visto se envía con el código del nodo «nuevo» seguido del byte sin comprimir; uno ya visto, con su código en el árbol actual. Después los dos lados actualizan su árbol de la misma manera, así que siempre coinciden.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-diagrama-5))

La regla de actualización es lo delicado: al subir en uno el peso de una hoja hay que subir el de sus ancestros y mantener el árbol como un Huffman válido, sin reconstruirlo desde cero. Lo resolvió Faller (1973) y lo mejoró Gallager (1978) con la **propiedad de hermandad** (*sibling property*): un árbol binario con pesos es un árbol de Huffman si y solo si sus nodos se pueden enumerar en orden no decreciente de peso, con cada par de hermanos consecutivo. Knuth (1985) lo perfeccionó (el algoritmo **FGK**, por Faller, Gallager y Knuth) y Vitter (1987) lo refinó para acotar cuánto pierde frente al Huffman estático. Cada actualización cuesta lo que mide el camino, así que va a una fracción de la velocidad de una tabla fija.

En la práctica, casi nadie usa Huffman adaptativo puro. DEFLATE hace una versión barata: divide el archivo en **bloques** y calcula un árbol nuevo para cada uno, con una cabecera corta. Y para adaptarse símbolo a símbolo con muy poco costo está el modelo adaptativo del [capítulo 6](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html), que usa el mismo principio del espejo con un codificador aritmético.

## El límite: hasta un bit de más por símbolo cuando una probabilidad es grande

Huffman es óptimo entre los códigos que asignan una palabra **entera** a cada símbolo, y eso tiene un precio. Las longitudes son enteros; la sorpresa $-\log_2 p$ casi nunca lo es. El capítulo 4 mostró que la redundancia $L - H$ es no negativa y menor que 1, y que vale 0 solo si todas las probabilidades son potencias de $\tfrac12$. Cuánto se acerca a 1 depende de cuánto domine un símbolo.

Si $p_{\max}$ es la probabilidad del símbolo más probable, Gallager demostró en 1978 que

$$
L - H \;<\; p_{\max} + \log_2\frac{2\log_2 e}{e} \;\approx\; p_{\max} + 0{,}086.
$$

Con dos símbolos (la columna $p$ es la probabilidad del dominante) el efecto es el más extremo: Huffman asigna `0` y `1` y gasta siempre 1 bit, aunque la entropía $h(p)$ sea casi cero, así que la redundancia es exactamente $1 - h(p)$:

| $p$ | $H$ | $L$ | $L - H$ | $L / H$ |
|---|---|---|---|---|
| 0,5 | 1,000 | 1,000 | 0,000 | 1,0 |
| 0,7 | 0,881 | 1,000 | 0,119 | 1,1 |
| 0,9 | 0,469 | 1,000 | 0,531 | 2,1 |
| 0,99 | 0,081 | 1,000 | 0,919 | 12,4 |

Una fuente que casi siempre dice lo mismo (una imagen en blanco y negro con mucho blanco, una columna de ceros) es justo lo que más desperdicia Huffman. Hay tres salidas:

- **Bloques**: codificar pares o ternas como si fueran un símbolo, como en el capítulo 4. Para la moneda de $p = 0{,}9$ el diagrama «La franja se estrecha» de ese capítulo pasa de 1,000 a 0,645 con pares y a 0,533 con ternas, con $2^n$ palabras que guardar.
- **Longitudes de racha** (*run-length*): en vez de codificar cada punto, se codifica el largo de cada racha de blancos y de negros. Es lo que hace el fax del grupo 3 (la recomendación [T.4](https://www.itu.int/rec/T-REC-T.4) del **ITU-T**, el sector de normalización de la Unión Internacional de Telecomunicaciones, *International Telecommunication Union - Telecommunication Standardization Sector*): un Huffman sobre largos de racha.
- **Codificación aritmética**: gasta fracciones de bit. Es el capítulo 6.

*Diagrama: **La redundancia de Huffman.** Para una fuente donde un símbolo tiene probabilidad $p$ (y el resto se reparte), la curva azul es $L - H$. Parte de cero cuando $p = \tfrac12$ y sube hasta casi 1 bit; la recta verde es la cota de Gallager. Los dos puntos marcados son los de la tabla.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-diagrama-4))

> **Laboratorio interactivo: Sube la probabilidad de un símbolo hacia 1 y mira la distancia entre la longitud de Huffman y la entropía**
>
> Elige un alfabeto de 2, 3, 4 u 8 símbolos y mueve la probabilidad $p$ de la $A$. El laboratorio calcula en vivo el árbol de Huffman, la entropía y la longitud media, y dibuja la curva completa de la redundancia con la cota de Gallager. Con $p$ cerca de 1, $H$ se desploma y $L$ se queda pegada a 1 bit. Cambia «tamaño de bloque» a 2 o a 3 y mira cómo la curva se aplasta: se codifican varios símbolos juntos a costa de más palabras. Con 8 símbolos y $p$ pequeña, la fuente se parece a una uniforme y la redundancia es casi cero.
>
> El resto de la probabilidad, 1 − p, se reparte entre los demás símbolos como dice el alfabeto elegido. Con bloques de tamaño *b* se construye el árbol de Huffman sobre las *K^b* combinaciones (símbolos independientes) y se divide el largo medio entre *b*. La línea verde es la cota de Gallager (1978): la redundancia nunca pasa de *p*_máx + 0,086.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html#05-lab-2

## El compresor, versión 1: comprimir y descomprimir un texto con Huffman

Es hora de convertir todo eso en código. El compresor del curso, que en la versión 0 solo contaba letras, gana ahora su primera versión funcional: `huffman.py` toma un archivo, calcula las frecuencias de sus bytes (con `frecuencias` y `entropia` del `contar.py` del capítulo 1), construye el código y escribe un archivo más corto. El formato es mínimo:

| campo | tamaño | contenido |
|---|---|---|
| largo original | 4 bytes | número de bytes del archivo, para saber cuándo parar |
| tabla de largos | 256 bytes | el largo de la palabra de cada valor de byte (0 si no aparece) |
| datos | el resto | las palabras pegadas, completadas con ceros hasta un byte |

La tabla guarda **solo los largos**: el código es el canónico de la sección 4. Las funciones son `largos_huffman` (la cola de prioridad y el desempate del curso), `canonico`, `comprimir_huffman` y `descomprimir_huffman`. Trabajan con **bytes**, así que en UTF-8 (la codificación de texto del capítulo 4) las vocales con tilde pesan dos.

### Práctica (en la terminal): Comprime `quijote.txt` con tu propio Huffman y comprueba que la descompresión devuelve el mismo archivo

Vas a ejecutar la versión 1 del compresor sobre ABRACADABRA y sobre el libro. Usa la carpeta `informacion`, el `quijote.txt` del capítulo 1 y el `contar.py` que ya escribiste: `huffman.py` importa de él `frecuencias` y `entropia`. Solo usa la biblioteca estándar de Python. Primero crea el archivo con la palabra corta, sin salto de línea final (si tiene un salto, serán 12 bytes y otro código):

```
# Windows (PowerShell)
Set-Location $HOME\informacion
Set-Content -NoNewline -Encoding ascii -Path abra.txt -Value 'ABRACADABRA'

# macOS y Linux
cd ~/informacion
printf 'ABRACADABRA' > abra.txt
```

Guarda este programa como `huffman.py` en esa carpeta:

```
"""Compresor v1: código de Huffman canónico (capítulo 5).

Uso: python huffman.py quijote.txt
"""
import heapq
import struct
import sys

from contar import entropia, frecuencias

def largos_huffman(frec) -> dict:
    """Largo del código de cada símbolo. Desempate fijo: (peso, orden); las hojas
    reciben orden por valor de byte y cada nodo nuevo el siguiente orden libre."""
    if len(frec) == 1:
        return {next(iter(frec)): 1}
    cola = [(w, i, s) for i, (s, w) in enumerate(sorted(frec.items()))]
    heapq.heapify(cola)
    hijos = {}
    orden = len(cola)
    while len(cola) > 1:
        w0, o0, _ = heapq.heappop(cola)
        w1, o1, _ = heapq.heappop(cola)
        hijos[orden] = (o0, o1)
        heapq.heappush(cola, (w0 + w1, orden, None))
        orden += 1
    hojas = {i: s for i, (s, _) in enumerate(sorted(frec.items()))}
    largos, pila = {}, [(cola[0][1], 0)]
    while pila:
        nodo, d = pila.pop()
        if nodo in hojas:
            largos[hojas[nodo]] = d
        else:
            pila += [(h, d + 1) for h in hijos[nodo]]
    return largos

def canonico(largos: dict) -> dict:
    """Código canónico: se ordena por (largo, símbolo) y se cuenta en binario."""
    codigo, cod, prev = {}, 0, None
    for s, l in sorted(largos.items(), key=lambda x: (x[1], x[0])):
        if prev is not None:
            cod = (cod + 1) << (l - prev)
        prev = l
        codigo[s] = format(cod, "0%db" % l)
    return codigo

def comprimir_huffman(datos: bytes) -> bytes:
    """Cabecera: largo original (4 bytes) + 256 largos (1 byte cada uno). Luego los bits."""
    largos = largos_huffman(frecuencias(datos))
    codigo = canonico(largos)
    bits = "".join(codigo[b] for b in datos)
    bits += "0" * (-len(bits) % 8)
    cabecera = struct.pack(">I", len(datos)) + bytes(largos.get(s, 0) for s in range(256))
    return cabecera + int(bits, 2).to_bytes(len(bits) // 8, "big") if bits else cabecera

def descomprimir_huffman(paquete: bytes) -> bytes:
    n = struct.unpack(">I", paquete[:4])[0]
    largos = {s: l for s, l in enumerate(paquete[4:260]) if l}
    inverso = {c: s for s, c in canonico(largos).items()}
    salida, actual = bytearray(), ""
    for byte in paquete[260:]:
        for bit in format(byte, "08b"):
            actual += bit
            if actual in inverso:
                salida.append(inverso[actual])
                actual = ""
                if len(salida) == n:
                    return bytes(salida)
    return bytes(salida)

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    n = len(datos)
    frec = frecuencias(datos)
    largos = largos_huffman(frec)
    media = sum(frec[s] * largos[s] for s in frec) / n
    print(f"original: {n} bytes, {len(frec)} bytes distintos")
    print(f"entropia H0       = {entropia(frec):.4f} bits/byte")
    print(f"largo medio Huffman = {media:.4f} bits/byte")
    print(f"suma de Kraft     = {sum(2.0 ** -l for l in largos.values())}")
    paquete = comprimir_huffman(datos)
    print(f"comprimido: {len(paquete)} bytes ({8 * len(paquete) / n:.4f} bits/byte, con cabecera de 260 bytes)")
    assert descomprimir_huffman(paquete) == datos
    print("descomprimir(comprimir(x)) == x: correcto")
    open(sys.argv[1] + ".huf", "wb").write(paquete)
    print(f"guardado en {sys.argv[1]}.huf")
    if len(frec) <= 40:
        for s, c in sorted(canonico(largos).items(), key=lambda x: (len(x[1]), x[0])):
            print(f"{chr(s)!r:>6} {frec[s]:>5}  {c}")
```

Y ejecútalo primero con la palabra corta y después con el libro (tarda unos segundos):

```
# Windows
py huffman.py abra.txt
py huffman.py quijote.txt

# macOS y Linux
python3 huffman.py abra.txt
python3 huffman.py quijote.txt
```

**Qué observar:** con `abra.txt` el programa imprime las palabras `A 0`, `B 100`, `C 101`, `D 110` y `R 111`, un largo medio de 2,0909 bits (23 bits en 11 letras) y una entropía de 2,0404; pero el archivo comprimido pesa **263 bytes**, más que los 11 originales: la cabecera de 260 bytes domina. Con `quijote.txt`: entropía 4,5271, largo medio de Huffman 4,5644 (redundancia de 0,037 bits) y un archivo de **1.270.179 bytes**, el 57,1 % de los 2.225.777 originales (4,565 bits por byte contra los 8 originales), con la suma de Kraft igual a 1 y la confirmación de que `descomprimir(comprimir(x)) == x`. La cabecera de 260 bytes es el 0,02 % del archivo, pero con textos cortos manda: por eso los formatos reales comprimen también sus tablas de largos.

### Práctica (en la terminal): Comprime un archivo ya comprimido y mira cuánto se puede ganar

Con la v1 a mano, un experimento sencillo: el programa del paso anterior dejó `quijote.txt.huf`. Es un archivo comprimido; pásalo otra vez por el mismo compresor.

```
# Windows
py huffman.py quijote.txt.huf

# macOS y Linux
python3 huffman.py quijote.txt.huf
```

**Qué observar:** la entropía de orden 0 del archivo comprimido ya no es 4,53, sino **7,87 bits por byte**, casi los 8 posibles: sus bytes se parecen a una moneda justa. La segunda pasada solo ahorra el 1,3 % (de 1.270.179 a 1.253.923 bytes), con la cabecera incluida. Lo comprimido se parece al azar: cuando un compresor ha eliminado la redundancia que su modelo veía, no queda nada para otra pasada del mismo modelo. Por eso comprimir dos veces no sirve y un `.zip` dentro de un `.zip` casi no cambia de tamaño. Lo que sí puede mejorar al archivo es un modelo distinto, con contexto (capítulo 7).

La versión 1 es el primer compresor que de verdad compacta, pero tiene sus techos a la vista. No baja de $H_0 = 4{,}527$ (con 4,565 queda a un 0,8 % por encima), porque Huffman paga un número entero de bits por símbolo, y su modelo es de orden 0: cada byte se mira solo, sin contexto. Compárese con `gzip -9`, que el capítulo 7 llevará a 2,93 bits por byte sobre el mismo libro, o con `bzip2`, que llega a 2,18. Falta que el compresor use algo más que cuántas veces aparece cada letra, y falta que deje de pagar bits enteros. Lo segundo es el siguiente capítulo.

> **En la práctica.** Huffman sigue en casi todos los formatos de uso diario, siempre en su forma canónica y con las tablas comprimidas. **DEFLATE** (gzip, ZIP, PNG y la compresión `gzip` de **HTTP**, *Hypertext Transfer Protocol*, el protocolo de la web) lo aplica a los símbolos que salen de LZ77, con árboles por bloque. **JPEG** lo usa para los coeficientes de la transformada. **zstd** (*Zstandard*), el compresor moderno de Facebook, lo usa para los literales, mientras que el resto lo hace **FSE** (*Finite State Entropy*), una variante de **ANS** (*Asymmetric Numeral Systems*, sistemas numéricos asimétricos, que se explican en el [capítulo 6](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html)); está definido en la [RFC 8878](https://www.rfc-editor.org/rfc/rfc8878). Su ventaja sobre la aritmética no es la compresión sino la velocidad: decodificar una tabla canónica es mirar los primeros bits en una tabla y avanzar, sin multiplicar ni dividir.

## La idea clave

Huffman construye el árbol de abajo hacia arriba, uniendo siempre los dos símbolos menos probables, y esa decisión voraz es óptima: ningún código que asigne una palabra entera a cada símbolo gasta menos. Es único salvo desempates (el canónico lo fija con solo los largos) y su redundancia queda por debajo de $p_{\max} + 0{,}086$, lo que es poco con probabilidades repartidas y casi un bit con un símbolo dominante. **Codicioso y óptimo: unir siempre los dos menos probables da el mejor código prefijo símbolo a símbolo.** El capítulo 6 rompe esa última frase: si ya no se exige una palabra por símbolo, se puede bajar de ahí.

## Pruébate

### Pruébate

- **Aplica Huffman a $(0{,}4;\ 0{,}3;\ 0{,}2;\ 0{,}1)$. ¿Qué largos salen y cuánto vale $L$?**
  Respuesta: Se unen $0{,}1 + 0{,}2 = 0{,}3$; luego $0{,}3 + 0{,}3 = 0{,}6$ (en el empate gana la hoja); luego $0{,}4 + 0{,}6$. Los largos son 1, 2, 3 y 3, con $L = 0{,}4 + 0{,}6 + 0{,}6 + 0{,}3 = 1{,}9$ bits; la entropía es 1,846, así que sobran 0,054.
- **¿Cuál es el código canónico con largos $(2, 2, 2, 3, 3)$ para los símbolos A, B, C, D, E?**
  Respuesta: A = `00`, B = `01`, C = `10`; para D se suma 1 a `10` (da `11`) y se desplaza un lugar: `110`; E = `111`. Kraft: $3/4 + 2/8 = 1$.
- **¿Por qué los pesos de los nodos internos suman el total de bits del mensaje?**
  Respuesta: Cada vez que se unen dos árboles, todas las hojas que quedan debajo ganan un bit, y esas hojas pesan en total lo que pesa el nodo nuevo. Sumando sobre todas las uniones cada hoja recibe tantos bits como su profundidad.
- **¿Qué dicen los dos lemas de la demostración de optimalidad?**
  Respuesta: Que existe un óptimo en que los dos menos probables son hermanos al fondo (se demuestra intercambiando hojas), y que unirlos en un solo símbolo cambia el costo por una cantidad que no depende del resto del árbol, de modo que se reduce a un problema con un símbolo menos.
- **¿Por qué un decodificador adaptativo no necesita que le manden el árbol?**
  Respuesta: Porque empieza con el mismo árbol vacío y aplica la misma regla de actualización a los mismos símbolos que ya decodificó: sus árboles coinciden siempre con los del codificador.
- **Una moneda con $p = 0{,}99$ se codifica con Huffman símbolo a símbolo. ¿Cuántas veces la entropía se gasta? ¿Y con bloques de 8?**
  Respuesta: Se gasta 1 bit contra una entropía de 0,081: unas 12 veces. Con bloques de $n$ símbolos el sobrante se reparte, $L_n/n < H + 1/n$, así que con 8 baja de 1 a menos de 0,21 bits por símbolo (a costa de $2^8$ palabras).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El algoritmo de **Hu-Tucker** construye el mejor código prefijo que además conserva el orden alfabético de los símbolos. ¿Para qué sirve eso, por ejemplo en búsquedas?
   Pista: busca «Hu-Tucker alphabetic optimal binary tree».
2. En DEFLATE las palabras no pueden pasar de 15 bits. ¿Cómo se construye el mejor código con un largo máximo, y qué se pierde?
   Pista: busca «package-merge algorithm length-limited Huffman».
3. Los códigos de **Golomb** y de **Rice** son óptimos para una distribución geométrica y se calculan sin árbol. ¿Dónde se usan (**FLAC**, *Free Lossless Audio Codec*, audio sin pérdida; **JPEG-LS**, *lossless JPEG*, fotografía sin pérdida) y por qué no hace falta una tabla?
   Pista: busca «Golomb-Rice coding geometric distribution Gallager Van Voorhis».
4. zstd divide los literales en 4 flujos de Huffman independientes. ¿Qué guarda en la cabecera para poder separarlos y qué gana un procesador moderno con eso?
   Pista: busca «zstd Huffman 4 streams jump table» y «instruction-level parallelism».
5. Los códigos de **Tunstall** hacen lo contrario de Huffman: parten el texto en trozos de largo variable y les dan palabras de largo fijo. ¿Cuándo convienen más que Huffman y por qué también obedecen el límite de la entropía?
   Pista: busca «Tunstall code variable-to-fixed length».

## Para saber más

### Para saber más

- [Huffman, «A Method for the Construction of Minimum-Redundancy Codes» (1952)](https://web.stanford.edu/class/ee398a/handouts/papers/Huffman%20-%20Min%20Redundancy%20Codes%20-%20IRE52.pdf) · el artículo original, de cuatro páginas, en inglés
- [Gary Stix, «Profile: David A. Huffman», Scientific American (1991)](https://www.huffmancoding.com/my-uncle/scientific-american) · la historia del trabajo de curso, reproducida en el sitio de su sobrino Ken Huffman, en inglés
- [Algoritmos voraces (capítulo 11 de Algoritmos)](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html) · la demostración completa de la optimalidad de Huffman
- [RFC 1951: DEFLATE](https://www.rfc-editor.org/rfc/rfc1951) · la sección 3.2.2 describe el código canónico con el algoritmo de asignación, en inglés
- [MacKay, Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/) · el capítulo 5 (códigos de símbolos), libro gratuito, en inglés
- [Codificación de Huffman (Wikipedia)](https://en.wikipedia.org/wiki/Huffman_coding) · variantes, historia y referencias, en inglés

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

---

# Compresión con pérdida: tasa-distorsión, cuantización y transformadas

*Hasta aquí el compresor no podía equivocarse en un solo bit: lo que entraba salía idéntico, y por eso la entropía era un piso que no se podía cruzar. Una foto, una canción o una llamada no necesitan ese rigor: al ojo y al oído les basta con algo parecido. Este capítulo cambia la pregunta de «¿cuántos bits hacen falta?» a «¿cuántos bits hacen falta para quedar a esta distancia del original?», le pone número a esa distancia, demuestra la curva de Shannon para la gaussiana y construye, pieza a pieza, el JPEG. El compresor del curso no cambia de versión: esta es la rama que se aparta del camino sin pérdida, con su propio script, `jpeg.py`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué se puede perder: distorsión medida y distorsión percibida

> **Imagínalo así.** Fotocopia una fotografía, y fotocopia la fotocopia: cada generación pierde algo. Con la foto original en la mano, puedes preguntar de dos maneras qué tanto se perdió. Una es con una regla: medir, píxel por píxel, cuánto se desvió cada tono. La otra es con los ojos: ¿se nota? Las dos respuestas casi nunca coinciden, y de la diferencia vive toda la compresión con pérdida.

Un compresor **con pérdida** (*lossy*) entrega una reconstrucción $\hat{x}$ que no es igual al original $x$. A cambio, necesita menos bits. Para decir cuánto se pierde hace falta una **medida de distorsión** (*distortion measure*) $d(x, \hat{x})$ y su promedio $D = \mathbb{E}\,d(X, \hat{X})$. Las dos más usadas:

- **Error cuadrático medio** (*mean squared error*, ECM): $d(x,\hat{x}) = (x - \hat{x})^2$. Para imágenes de 8 bits se suele reportar el **PSNR** (*peak signal-to-noise ratio*, relación señal a ruido de pico), en decibelios: $\mathrm{PSNR} = 10 \log_{10}\bigl(255^2/\mathrm{ECM}\bigr)$. Un PSNR de 30 a 40 dB es una imagen buena; sobre 45 dB las diferencias casi no existen.
- **Distorsión de Hamming**: $d(x,\hat{x}) = 0$ si $x = \hat{x}$ y 1 si no. Es lo natural para bits o símbolos: $D$ es la fracción de errores.

Estas medidas son cómodas (se calculan, se derivan, se demuestran cosas con ellas) pero **no son lo que percibe una persona**. Un desplazamiento de un píxel de toda la imagen tiene un ECM enorme y no se nota; un bloque borroso en una cara tiene un ECM pequeño y salta a la vista. Por eso existen medidas de **distorsión percibida** (*perceptual distortion*): el índice **SSIM** (*Structural Similarity Index*, índice de similitud estructural; Wang, Bovik, Sheikh y Simoncelli, 2004) compara estructura local y no solo valores, y los codificadores de audio se guían por **modelos psicoacústicos** (sección 7). Este capítulo demuestra lo que se puede demostrar con el ECM, y usa la percepción como justificación: la teoría dice cuánto cuesta una distancia; qué distancia es aceptable lo dice quien mira.

## La función tasa-distorsión de Shannon y su ejemplo gaussiano

Shannon planteó la pregunta en su artículo de 1948 y la resolvió en «Coding theorems for a discrete source with a fidelity criterion» (1959). Dada una fuente $X$ y una medida de distorsión, la **función tasa-distorsión** (*rate-distortion function*) es

$$
R(D) = \min_{p(\hat{x}\mid x)\,:\ \mathbb{E}\,d(X,\hat{X}) \le D} I(X; \hat{X}).
$$

En palabras: entre todos los «canales» que convierten $X$ en una reconstrucción $\hat{X}$ con distorsión media a lo sumo $D$, se elige el que **deja pasar menos información** (la información mutua del [capítulo 3](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html)). El **teorema de codificación con pérdida** dice que $R(D)$ es el límite exacto: se puede comprimir a cualquier tasa $R > R(D)$ con distorsión a lo sumo $D$, usando bloques suficientemente largos, y por debajo de $R(D)$ es imposible. Es el análogo del primer teorema de Shannon: ahí el piso era $H$ y aquí es $R(D)$, y con $D = 0$ y la distorsión de Hamming las dos coinciden.

La fuente que sí se resuelve a mano es la gaussiana. Sea $X \sim \mathcal{N}(0, \sigma^2)$ y $d(x,\hat{x}) = (x-\hat{x})^2$.

**Teorema 8.1** (la tasa-distorsión de la gaussiana). Para $0 < D \le \sigma^2$,

$$
R(D) = \tfrac{1}{2}\log_2 \frac{\sigma^2}{D}, \qquad \text{es decir,}\qquad D(R) = \sigma^2\, 2^{-2R}.
$$

Para $D \ge \sigma^2$, $R(D) = 0$ (basta enviar siempre $\hat{x} = 0$).

**Demostración · [Teorema 8.1](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#c8-gauss).** **No se puede hacer mejor.** Sea $\hat{X}$ cualquier reconstrucción con $\mathbb{E}(X-\hat{X})^2 \le D$. Con las propiedades del capítulo 3 (y la entropía diferencial $h$, que para una gaussiana de varianza $v$ vale $\tfrac12\log_2(2\pi e v)$):

$$
\begin{aligned}
I(X;\hat{X}) &= h(X) - h(X \mid \hat{X}) = h(X) - h(X - \hat{X} \mid \hat{X}) \\
&\ge h(X) - h(X - \hat{X}) \ \ge\ \tfrac12\log_2(2\pi e\,\sigma^2) - \tfrac12\log_2(2\pi e\,D) = \tfrac12\log_2\frac{\sigma^2}{D}.
\end{aligned}
$$

La segunda igualdad es que restar $\hat{X}$, que ya se conoce, no cambia la entropía; la primera desigualdad es que condicionar no aumenta la entropía; y la última, que entre todas las variables de varianza a lo sumo $D$ la gaussiana tiene la mayor entropía (el mismo argumento del capítulo 2, con la varianza como restricción).

**Y se puede igualar.** Se elige $\hat{X} \sim \mathcal{N}(0, \sigma^2 - D)$ y $X = \hat{X} + Z$ con $Z \sim \mathcal{N}(0, D)$ independiente de $\hat{X}$. Entonces $X \sim \mathcal{N}(0, \sigma^2)$, $\mathbb{E}(X - \hat{X})^2 = D$ y $I(X;\hat{X}) = h(X) - h(Z) = \tfrac12 \log_2(\sigma^2/D)$. Que existan códigos de bloque que alcancen esa tasa es la parte «de los códigos al azar» del teorema general (la misma idea que se usa en el [capítulo 10](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html) para el canal).

∎

La fórmula tiene tres lecturas que se usan todo el tiempo:

- **Cada bit cuesta lo mismo.** Un bit más divide $D$ entre 4: $10\log_{10} 4 = 6{,}02$ dB de mejora de la relación señal-ruido, sin importar $\sigma$ ni cuántos bits ya había.
- **Es una receta de verificación.** Con $R = 1$ bit por muestra, $D = \sigma^2/4$. Cualquier cuantizador de 1 bit que construyas tiene que dar un error de **al menos** $0{,}25\,\sigma^2$. Más abajo, el mejor cuantizador de dos niveles da $0{,}3634\,\sigma^2$: el teorema se cumple y hay una brecha de 1,62 dB.
- **Lo que no pasa de $\sigma^2$ no cuesta nada.** Si aceptas un error igual a la varianza, no hace falta enviar nada: $R = 0$.

*Diagrama: **La curva tasa-distorsión de la gaussiana.** Todo punto sobre la curva o por encima se puede alcanzar con códigos de bloque suficientemente largos; por debajo no hay nada. Los puntos naranjas son los mejores cuantizadores escalares con 1, 2 y 3 bits fijos: están por encima de la curva, y la tabla dice a cuántos decibelios.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-diagrama-1))

Para una fuente binaria con distorsión de Hamming la curva es $R(D) = h(p) - h(D)$ (con $h$ la entropía binaria del capítulo 2), idéntica en espíritu a la capacidad del canal binario simétrico, $1 - h(p)$, del [capítulo 10](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html): comprimir con pérdida y comunicar con ruido son problemas gemelos. Y cuando la fuente tiene varias componentes independientes de varianzas $\sigma_1^2, \dots, \sigma_m^2$, la solución es el **reparto por agua inversa** (*reverse water-filling*): se fija un nivel $\theta$, cada componente se codifica con distorsión $D_i = \min(\theta, \sigma_i^2)$ y cuesta $\tfrac12\log_2(\sigma_i^2/D_i)$ bits. Las componentes con varianza **menor** que $\theta$ no reciben ningún bit. Es la razón teórica de que JPEG ponga a cero la mayoría de las frecuencias altas (sección 6).

## Cuantización escalar y el algoritmo de Lloyd-Max

Un **cuantizador escalar** (*scalar quantizer*) de $N$ niveles parte la recta en $N$ intervalos con **umbrales** (*thresholds*) $t_1 < \dots < t_{N-1}$ y envía solo el número del intervalo; quien recibe reconstruye con el **nivel** (*level*) $y_k$ de ese intervalo. Con índices de largo fijo cuesta $\log_2 N$ bits por muestra. El caso más simple es el **uniforme**: intervalos del mismo ancho $\Delta$ y niveles a su mitad. Si $\Delta$ es chico respecto a cómo varía la densidad, el error dentro de cada intervalo es casi uniforme en $[-\Delta/2, \Delta/2]$ y su varianza es

$$
D \approx \frac{\Delta^2}{12}.
$$

Con $N = 2^b$ niveles repartidos sobre un rango fijo, $\Delta \propto 2^{-b}$ y $D \propto 2^{-2b}$: el mismo $6{,}02$ dB por bit de la curva de Shannon. La curva se **sigue** en pendiente; lo que queda es una brecha de nivel. Si además los índices se codifican con un código de entropía (Huffman o aritmético), la tasa baja de $\log_2 N$ a la entropía $H(\text{índice}) \approx h(X) - \log_2 \Delta$ y la brecha de un cuantizador uniforme con la curva se puede calcular: para la gaussiana, con $h(X) = \tfrac12\log_2 2\pi e\sigma^2$ y $D = \Delta^2/12$,

$$
H(\text{índice}) - R(D) \approx \tfrac12 \log_2(2\pi e\sigma^2) - \log_2\Delta - \tfrac12\log_2\frac{12\sigma^2}{\Delta^2} = \tfrac12\log_2\frac{2\pi e}{12} \approx 0{,}254 \text{ bits}.
$$

Un cuarto de bit, o **1,53 dB**: lo que cuesta cuantizar **una muestra a la vez** respecto de lo que permiten los bloques largos de Shannon (Gish y Pierce demostraron en 1968 que, a tasas altas, el uniforme con código de entropía es el óptimo entre los cuantizadores escalares). En las tasas bajas, donde se vive en la práctica, no vale el truco de uniforme: la densidad de una gaussiana no es plana, y conviene poner los niveles donde hay masa.

Eso es el **algoritmo de Lloyd-Max**, publicado por Stuart Lloyd (1957 en un informe interno de Bell Labs, 1982 en *IEEE Transactions on Information Theory*) y por Joel Max (1960). Para minimizar el error $D = \mathbb{E}(X - y_{k(X)})^2$ con $N$ niveles, hay dos condiciones necesarias, cada una con su demostración de una línea:

1. **Cada muestra va al nivel más cercano.** Si no, mover la muestra al nivel más cercano baja el error: los umbrales son los **puntos medios** entre niveles, $t_k = (y_k + y_{k+1})/2$.
2. **Cada nivel es el centro de masa de su intervalo.** Con los umbrales fijos, el nivel que minimiza $\mathbb{E}[(X - y)^2 \mid X \in I_k]$ es el promedio condicional: se deriva en $y$, se iguala a cero y sale $y_k = \mathbb{E}[X \mid X \in I_k]$.

Se alternan las dos: dados los niveles, se ponen los umbrales; dados los umbrales, se mueven los niveles; el error baja en cada vuelta (o se queda igual) y el proceso se detiene en un óptimo local. Con la densidad gaussiana, se puede comprobar a mano el caso de $N = 2$: por simetría el umbral es $0$ y el nivel positivo es $\mathbb{E}[X \mid X > 0] = \sqrt{2/\pi} \approx 0{,}7979$. El error es

$$
D = \mathbb{E}X^2 - \mathbb{E}\bigl[y_{k(X)}^2\bigr] = 1 - \frac{2}{\pi} \approx 0{,}3634,
$$

la cifra que el capítulo ya adelantó. Con cuatro niveles salen los umbrales $-0{,}9816,\ 0,\ 0{,}9816$ y los niveles $\pm 0{,}4528$ y $\pm 1{,}5104$, con $D = 0{,}1175$; con ocho, $D = 0{,}0345$.

*Diagrama: **Lloyd-Max de cuatro niveles sobre una gaussiana.** Los umbrales (gris punteado) quedan a mitad de camino entre niveles consecutivos; los niveles (naranja) son el centro de masa de su zona. En el centro, donde la densidad es alta, los niveles están más juntos; en las colas, más separados.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-diagrama-2))

> **Laboratorio interactivo: La curva tasa-distorsión de una fuente gaussiana: cuantiza con más o menos niveles y mira qué tan cerca quedas de la curva teórica**
>
> El laboratorio genera 20.000 muestras de una gaussiana (mulberry32, semilla 42), las cuantiza con 2, 4, 8, 16, 32 o 64 niveles, uniformes o de Lloyd-Max, y ubica cada cuantizador sobre la curva de Shannon, en decibelios contra bits por muestra. El punto azul usa $\log_2 N$ bits; el naranja, la entropía de los índices (con un código ideal). Con 2 niveles de Lloyd-Max verás $D$ de unos 0,36 (0,3634 en teoría; con muestras, algo menos; la cota con 1 bit es 0,25); con 2 niveles uniformes, en cambio, sale $D \approx 1{,}27$, peor que no enviar nada, porque el rango fijo de $-3{,}5$ a $3{,}5$ deja los niveles en $\pm 1{,}75$, lejos de las muestras; con niveles uniformes y código de entropía, la brecha con la curva se acerca a 1,53 dB al subir los niveles. Cambia de semilla y compara: la forma no cambia.
>
> Se generan 20.000 muestras de una gaussiana con media 0 y varianza 1 (Box-Muller sobre el generador mulberry32, semilla 42). Los niveles uniformes son 2^b intervalos iguales entre −3,5 y 3,5; Lloyd-Max repite 60 veces «cada muestra va al nivel más cercano» y «cada nivel pasa a ser el promedio de sus muestras». Punto azul: tasa fija de log₂ N bits. Punto naranja: tasa promedio si los índices se codifican con un código ideal (su entropía). La recta es la curva de Shannon R(D) = ½ log₂(σ²/D), que en decibelios es 6,02 dB por bit.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-lab-2

## Cuantización vectorial y la relación con k-medias

La brecha de 1,53 dB no es un defecto del cuantizador escalar: es el precio de cuantizar **una muestra a la vez**. Si en lugar de eso se agrupan $d$ muestras en un **vector** y se cuantiza el vector completo, se puede ganar hasta esos 1,53 dB cuando $d$ crece. Un **cuantizador vectorial** (*vector quantizer*, VQ) tiene un **libro de códigos** (*codebook*) de $N$ vectores, los **centroides**, y reemplaza cada vector de entrada por el índice del centroide más cercano. Cuesta $\log_2 N$ bits **por vector**, es decir, $\tfrac{1}{d}\log_2 N$ por muestra, y sale, de paso, con tasas fraccionarias (por ejemplo, 0,5 bits por muestra: $d = 8$ y $N = 16$).

Las dos condiciones de Lloyd-Max valen sin cambios: cada vector va al centroide más cercano (las zonas son **regiones de Voronoi**, *Voronoi regions*: la zona del espacio más cercana a un centroide que a cualquier otro) y cada centroide es el promedio de los vectores de su zona. El algoritmo resultante lo publicaron Linde, Buzo y Gray en 1980 (el **algoritmo LBG**), y es exactamente el de **k-medias** (*k-means*): el nombre es de James MacQueen (1967), pero Lloyd ya lo había escrito en 1957. Cuantizar con $N$ niveles y agrupar con $k = N$ conglomerados son el mismo problema: minimizar el error cuadrático medio entre los datos y su centroide. Si usas k-medias para resumir un conjunto de datos, estás haciendo compresión con pérdida a $\log_2 k$ bits por dato.

*Diagrama: **Cuantización vectorial en dos dimensiones.** Cada punto de las cuatro nubes se reemplaza por el índice de su centroide (el cuadrado con número): 2 bits por par de valores. Las zonas de color son las regiones de Voronoi. Es la misma figura de k-medias con $k = 4$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-diagrama-3))

La cuantización vectorial se usa en tres lugares que vale la pena reconocer: los códecs de voz (la familia **CELP**, *Code-Excited Linear Prediction*, predicción lineal excitada por código, que lleva un libro de códigos de formas de onda de excitación), la **cuantización por producto** (*product quantization*, Jégou, Douze y Schmid, 2011) con la que se comprimen los vectores de búsqueda de los motores de similitud, y los autocodificadores **VQ-VAE** (*Vector Quantised Variational Autoencoder*, autocodificador variacional con cuantización vectorial; van den Oord y colaboradores, 2017), cuya capa discreta es un libro de códigos aprendido. El algoritmo de k-medias se ve con detalle como método de aprendizaje no supervisado en [Aprendizaje automático, cap. 9](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html).

## Codificación por transformada: la DCT concentra la energía

La cuantización vectorial en dimensión alta es cara: el libro de códigos crece como $2^{dR}$. Hay una vía más barata para ganar lo que da la dimensión: **transformar** el bloque con una matriz ortonormal $A$ (de modo que $AA^\top = I$) y cuantizar **cada coeficiente por separado**. Son tres hechos.

**La distorsión se conserva (Parseval).** Si $y = Ax$ y $\hat{y}$ es $y$ cuantizado, la reconstrucción es $\hat{x} = A^\top \hat{y}$ y

$$
\|x - \hat{x}\|^2 = \|A^\top(y - \hat{y})\|^2 = (y-\hat{y})^\top A A^\top (y - \hat{y}) = \|y - \hat{y}\|^2.
$$

El error que se hace en los coeficientes es **exactamente** el error de los datos. Por eso se puede razonar cada coeficiente por separado.

**Los bits se reparten por varianza.** Si los coeficientes son independientes, se aplica el reparto por agua inversa de la sección 2: los que tienen más varianza reciben más bits, y los que tienen menos que el nivel $\theta$ reciben cero. La transformada no crea información, solo **la reordena** para que unos pocos coeficientes tengan casi toda la energía.

**La transformada óptima depende de los datos.** La de Karhunen-Loève (**KLT**, *Karhunen-Loève transform*) diagonaliza la matriz de covarianza y es la mejor, pero hay que calcularla y enviarla para cada bloque. Ahmed, Natarajan y Rao propusieron en 1974 la **transformada discreta del coseno** (*discrete cosine transform*, DCT), que para señales muy correlacionadas (una imagen, donde los píxeles vecinos son casi iguales) se acerca a la KLT sin depender de los datos. La DCT de $N$ puntos (la variante «II») es

$$
X_k = \alpha_k \sum_{i=0}^{N-1} x_i \cos\!\left[\frac{(2i+1)\,k\,\pi}{2N}\right], \qquad \alpha_0 = \sqrt{\tfrac{1}{N}},\ \ \alpha_k = \sqrt{\tfrac{2}{N}} \ (k \ge 1).
$$

Son las proyecciones sobre $N$ cosenos de frecuencia creciente. El coeficiente $X_0$ es proporcional al promedio y los siguientes miden variaciones cada vez más rápidas. Con una señal suave, solo los primeros son grandes. La figura lo muestra con ocho muestras de brillo que suben de 100 a 137 (después de restarles 128, como hace JPEG con cada bloque): sus coeficientes son $-22{,}3$ y $-37{,}6$ para $k = 0$ y $1$, y todos los demás valen menos de 4: el 99,3 % de la energía queda en dos números, y la energía total no cambia (1.927 antes y después, por Parseval).

*Diagrama: **La DCT de 8 puntos.** Arriba a la izquierda, ocho muestras suaves. A la derecha, sus coeficientes: casi todo está en $k = 0$ y $k = 1$. Abajo, los ocho cosenos de la base. En dos dimensiones se aplica la DCT a las filas y luego a las columnas de un bloque de 8 × 8, y los 64 coeficientes se ordenan de la frecuencia más baja a la más alta.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-diagrama-4))

La DCT gana a la transformada de Fourier en este oficio por dos razones prácticas: es **real** (no hay números complejos) y la extensión par implícita **no crea saltos** en los bordes del bloque, que en la transformada de Fourier meten frecuencias altas falsas.

## JPEG por dentro: bloques, DCT, cuantización y Huffman

El estándar **JPEG** (*Joint Photographic Experts Group*, ITU-T T.81, 1992; también ISO/IEC 10918-1) junta las piezas anteriores:

1. **Espacio de color.** Se pasa de **RGB** (*red, green, blue*, rojo, verde y azul) a **luminancia** (*luma*) $Y$ (el brillo) y dos **crominancias** (*chroma*) $C_b$, $C_r$ (el color), y como el ojo es menos sensible al color se **submuestrean** las crominancias a la mitad de resolución en cada dirección (*4:2:0*): 1,5 muestras por píxel en lugar de 3. Es la primera pérdida y casi no se nota.
2. **Bloques.** Cada plano se parte en bloques de $8 \times 8$ y a cada valor se le resta 128, para centrarlo en cero.
3. **DCT** en dos dimensiones de cada bloque: 64 números, el primero (**DC**, *direct current*, corriente continua: el promedio del bloque) proporcional al promedio y los otros 63 (**AC**, *alternating current*, corriente alterna: las variaciones) de frecuencias crecientes.
4. **Cuantización**: cada coeficiente se divide entre el valor correspondiente de una **tabla de cuantización** $Q$ de $8 \times 8$ y se **redondea al entero más cercano**. Es **el único paso con pérdida importante** y el que fija el punto de la curva tasa-distorsión. La norma propone, en su Anexo K, esta tabla de luminancia (calidad 50):

``` 16 11 10 16 24 40 51 61 12 12 14 19 26 58 60 55 14 13 16 24 40 57 69 56 14 17 22 29 51 87 80 62 18 22 37 56 68 109 103 77 24 35 55 64 81 104 113 92 49 64 78 87 103 121 120 101 72 92 95 98 112 100 103 99 ```

Los divisores crecen hacia abajo y a la derecha: se castigan las frecuencias altas, que el ojo ve menos y que, por el reparto de agua inversa, tienen menos varianza. La «calidad» $q$ (de 1 a 100) que ofrecen los programas solo **escala la tabla**: con la regla de libjpeg, el factor es $5000/q$ si $q<50$ y $200 - 2q$ si $q \ge 50$ (en porcentaje), y la tabla es $\max(1, \lfloor (Q \cdot \text{factor} + 50)/100 \rfloor)$. 5. **Recorrido en zigzag** (*zigzag scan*): los 64 coeficientes se leen de la esquina superior izquierda a la inferior derecha en diagonales, para que los ceros de las frecuencias altas queden juntos al final. 6. **Codificación de entropía**: del DC se codifica la **diferencia** con el bloque anterior; de los AC, cada coeficiente distinto de cero se escribe como un símbolo (**carrera de ceros** que lo preceden, **tamaño** en bits del valor) más los bits del valor, y un símbolo especial de **fin de bloque** (*end of block*, EOB) cierra lo que queda en cero. Esos símbolos pasan por un código de Huffman ([capítulo 5](https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html)), con las tablas de la norma o con otras optimizadas para la imagen.

*Diagrama: **La tubería de JPEG.** Las siete etapas, de izquierda a derecha. La cuantización (naranja) es el único paso donde se tira información de manera significativa; después, todo es sin pérdida. Decodificar es hacer lo mismo al revés, y se multiplica por la tabla en lugar de dividir.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-diagrama-5))

La figura siguiente muestra un bloque real de la imagen de prueba de `jpeg.py` (el de fila 20 y columna 1, que se pide con `python jpeg.py prueba 20 1 85`) ya cuantizado con calidad 85: de los 64 coeficientes, solo 11 son distintos de cero y todos están en la esquina de las frecuencias bajas; el zigzag los recoge antes del primer cero largo y el resto lo reemplaza el fin de bloque.

*Diagrama: **Un bloque de 8 × 8 cuantizado y su zigzag.** Las casillas azules son los coeficientes distintos de cero; la casilla naranja es el DC. A la derecha, lo que se codifica: la diferencia del DC y, para cada AC distinto de cero, el par (carrera, tamaño). Todo lo que queda en ceros al final cuesta un solo símbolo, el fin de bloque.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-diagrama-6))

> **Laboratorio interactivo: Comprime una imagen tuya con JPEG hecho en la página: mueve la calidad y mira los coeficientes DCT que se anulan, el tamaño y el error**
>
> El laboratorio hace JPEG de verdad (bloques de 8 × 8, DCT, tabla de la norma escalada por la calidad, redondeo, DCT inversa) sobre la luminancia de una imagen de prueba o de la tuya (que no sale de tu navegador). Mueve la calidad y mira dos cosas: la imagen reconstruida a la derecha y, abajo, un bloque que eliges con un clic: cuántos de sus 64 coeficientes se anulan. La lectura da el tamaño estimado y el PSNR. En un bloque del borde de un círculo, a calidad baja quedan un par de coeficientes distintos de cero; a calidad alta, decenas. Fíjate en los bordes: a calidad baja, el cuadrado de 8 × 8 se ve en las zonas planas (los «bloques» de JPEG).
>
> El laboratorio hace JPEG de verdad sobre la luminancia (grises): bloques de 8 × 8, DCT, división entre la tabla de cuantización (la del Anexo K de la norma escalada por la calidad, como hace libjpeg), redondeo y, para deshacerlo, multiplicar y aplicar la DCT inversa. El tamaño es una estimación: cuenta los bits que ocuparían los símbolos de la norma (diferencia del DC, pares carrera-tamaño de los AC y fin de bloque) con un código ideal por frecuencia, sin la cabecera ni el color. El error es el PSNR en dB. Si eliges una imagen grande, se reduce a 320 píxeles de lado mayor. Tu imagen no sale de tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html#08-lab-1

### Práctica (en la terminal): Mide calidad contra tamaño y error con Pillow, y mira un bloque por dentro

Vas a guardar una imagen como JPEG con calidades de 5 a 95 y medir, para cada una, los bytes, los bits por píxel y el PSNR contra el original. Desde este capítulo hace falta un entorno virtual con `numpy` y `Pillow`. Trabaja en la carpeta `informacion` (si no existe, créala):

```
# Windows
Set-Location $HOME\informacion
py -m venv .venv
.venv\Scripts\activate
pip install numpy pillow

# macOS y Linux
cd ~/informacion
python3 -m venv .venv
source .venv/bin/activate
pip install numpy pillow
```

Guarda este programa como `jpeg.py` en esa carpeta. Si no le das una imagen, dibuja la suya (256 × 256, en grises, con degradados, círculos, rayas y texto) para que todos obtengamos las mismas cifras:

```
# jpeg.py
"""Capítulo 8: JPEG por dentro, con Pillow y NumPy.

1. Calidad contra tamaño y error: guarda la imagen como JPEG con calidades de 5 a 95, y mide los
   bytes, los bits por píxel y el error (PSNR, en dB) contra el original.
2. Un bloque de 8x8 por dentro: DCT, tabla de cuantización según la calidad y coeficientes que
   quedan en cero.

Uso:  python jpeg.py                     (usa una imagen de prueba que el propio script dibuja)
      python jpeg.py foto.png            (usa tu imagen)
      python jpeg.py prueba 20 1 85      (imagen de prueba; mira el bloque de fila 20, columna 1, calidad 85)
      python jpeg.py foto.png 10 12 50   (tu imagen; bloque de fila 10, columna 12, calidad 50)
"""
import io
import sys

import numpy as np
from PIL import Image, ImageDraw

# Tabla de cuantización de luminancia del Anexo K de la norma (ITU-T T.81), calidad 50.
TABLA_50 = np.array([
    [16, 11, 10, 16, 24, 40, 51, 61],
    [12, 12, 14, 19, 26, 58, 60, 55],
    [14, 13, 16, 24, 40, 57, 69, 56],
    [14, 17, 22, 29, 51, 87, 80, 62],
    [18, 22, 37, 56, 68, 109, 103, 77],
    [24, 35, 55, 64, 81, 104, 113, 92],
    [49, 64, 78, 87, 103, 121, 120, 101],
    [72, 92, 95, 98, 112, 100, 103, 99]])

def imagen_de_prueba(n=256):
    """Degradado, círculos, rayas y texto: bordes duros y zonas suaves, como una foto simple."""
    y, x = np.mgrid[0:n, 0:n]
    base = 60 + 120 * (x / n) + 40 * np.sin(y / 17.0)
    img = Image.fromarray(np.clip(base, 0, 255).astype(np.uint8))
    d = ImageDraw.Draw(img)
    d.ellipse((30, 40, 130, 140), fill=230)
    d.ellipse((150, 120, 230, 200), fill=30)
    for k in range(8):
        d.rectangle((20 + 12 * k, 190, 26 + 12 * k, 240), fill=255 if k % 2 else 0)
    d.text((140, 30), "Shannon 1948", fill=255)
    rng = np.random.default_rng(42)
    ruido = rng.normal(0, 3, (n, n))
    return Image.fromarray(np.clip(np.asarray(img) + ruido, 0, 255).astype(np.uint8))

def psnr(a, b):
    ecm = np.mean((a.astype(float) - b.astype(float)) ** 2)
    return float("inf") if ecm == 0 else 10 * np.log10(255 ** 2 / ecm)

def calidad_contra_tamano(img):
    n = img.size[0] * img.size[1]
    original = np.asarray(img)
    png = io.BytesIO()
    img.save(png, "PNG")
    print(f"imagen {img.size[0]}x{img.size[1]} en grises: {n} bytes sin comprimir, PNG {png.tell()} bytes")
    print(f"{'calidad':>8}{'bytes':>9}{'bits/píxel':>12}{'PSNR dB':>10}")
    for q in (5, 10, 20, 30, 50, 70, 85, 95):
        b = io.BytesIO()
        img.save(b, "JPEG", quality=q)
        b.seek(0)
        rec = np.asarray(Image.open(b))
        print(f"{q:>8}{b.tell():>9}{8 * b.tell() / n:>12.3f}{psnr(original, rec):>10.2f}")

def dct_matriz(n=8):
    """Matriz de la DCT-II ortonormal: la fila k es el coseno de frecuencia k."""
    k, i = np.mgrid[0:n, 0:n]
    c = np.sqrt(2.0 / n) * np.cos((2 * i + 1) * k * np.pi / (2 * n))
    c[0, :] = np.sqrt(1.0 / n)
    return c

def tabla(calidad):
    """Escala de libjpeg: calidad 50 es la tabla de la norma; 100 casi no cuantiza."""
    escala = 5000 // calidad if calidad < 50 else 200 - 2 * calidad
    return np.clip((TABLA_50 * escala + 50) // 100, 1, 255)

def un_bloque(img, calidad=30, fila=5, col=4):
    gris = np.asarray(img, dtype=float)
    bloque = gris[8 * fila:8 * fila + 8, 8 * col:8 * col + 8] - 128
    c = dct_matriz()
    coef = c @ bloque @ c.T
    q = tabla(calidad)
    cuantizado = np.round(coef / q).astype(int)
    print(f"\nbloque ({fila}, {col}), calidad {calidad}: {np.count_nonzero(cuantizado)} de 64 coeficientes distintos de cero")
    print("coeficientes DCT (redondeados):")
    print(np.round(coef).astype(int))
    print("tabla de cuantización:")
    print(q)
    print("coeficientes cuantizados:")
    print(cuantizado)
    # Parseval: la matriz es ortonormal, así que la energía no cambia
    print(f"energía del bloque {np.sum(bloque ** 2):.0f}, energía de los coeficientes {np.sum(coef ** 2):.0f}")

if __name__ == "__main__":
    args = sys.argv[1:]
    img = Image.open(args[0]).convert("L") if args and args[0] != "prueba" else imagen_de_prueba()
    fila, col, calidad = (int(a) for a in args[1:4]) if len(args) >= 4 else (5, 4, 30)
    calidad_contra_tamano(img)
    un_bloque(img, calidad, fila, col)
```

```
python jpeg.py
```

Después prueba con una foto tuya (cualquier PNG o JPG; el script la pasa a grises): `python jpeg.py foto.jpg`. Para mirar otro bloque, agrega su fila, su columna y la calidad: `python jpeg.py prueba 20 1 85` usa la imagen de prueba, y `python jpeg.py foto.jpg 10 12 50`, tu foto.

**Qué observar:** con la imagen de prueba (65.536 bytes sin comprimir, 35.581 en PNG, *Portable Network Graphics*, el formato sin pérdida del capítulo 7), la tabla sale así con Pillow 11 (en tu equipo pueden cambiar unos bytes si usa otra versión de libjpeg):

| calidad | bytes | bits por píxel | PSNR (dB) |
|---|---|---|---|
| 5 | 1.588 | 0,194 | 27,00 |
| 30 | 3.459 | 0,422 | 32,88 |
| 50 | 4.472 | 0,546 | 34,31 |
| 85 | 10.529 | 1,285 | 38,42 |
| 95 | 22.982 | 2,805 | 43,01 |

La curva tasa-distorsión es visible: de calidad 30 a 95, el tamaño se multiplica por 6,6 y el PSNR sube 10 dB (costó unos 2,4 bits por píxel más; la fórmula gaussiana, con sus 6 dB por bit, pediría 1,7: del mismo orden). Y el PNG, que no pierde nada, pesa diez veces más que el JPEG de calidad 30. Debajo de la tabla, el script imprime el bloque (5, 4): con calidad 30 tiene solo 2 de 64 coeficientes distintos de cero (el DC, $-9$, y uno de baja frecuencia; con calidad 95 serían 24), y su energía antes y después de la DCT es la misma (61.752), como dice Parseval.

## Audio y video en una línea: modelos psicoacústicos y predicción de movimiento

Las mismas dos ideas, transformada y cuantización dirigida por la percepción, llevan al sonido y al video.

**Audio.** El oído no oye todo lo que hay en la señal: un sonido fuerte **enmascara** (*masking*) a otro más débil de frecuencia vecina, y por debajo de un umbral que depende de la frecuencia no se oye nada. Un **modelo psicoacústico** calcula, banda por banda, cuánto ruido de cuantización se puede meter sin que se note, y el codificador reparte los bits según eso. **MP3** (MPEG-1 capa III, 1993; **MPEG** es el *Moving Picture Experts Group*, grupo de expertos en imágenes en movimiento) usa la **MDCT** (*modified discrete cosine transform*, transformada de coseno discreta modificada: una DCT con ventanas solapadas) y baja el audio de un CD, 1.411 kbit/s (44.100 muestras por segundo × 16 bits × 2 canales), a unos 128 kbit/s. **AAC** (*Advanced Audio Coding*, codificación de audio avanzada) es su sucesor y **Opus** ([RFC 6716](https://www.rfc-editor.org/rfc/rfc6716), 2012) cubre de 6 a 510 kbit/s y de la voz a la música. En telefonía, la línea de voz tradicional (G.711) manda 8.000 muestras por segundo de 8 bits, 64 kbit/s, y los códecs de la telefonía móvil de la familia **AMR** (*Adaptive Multi-Rate*, multitasa adaptativa) bajan a entre 4,75 y 12,2 kbit/s (AMR de banda angosta) con la misma idea. Las señales y su muestreo, en [Cómo funciona un telco](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html) y en [Sistemas embebidos](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html).

**Video.** Un video es una sucesión de imágenes casi iguales. Sin comprimir, 1080p a 30 cuadros por segundo con 4:2:0 de 8 bits son $1920 \times 1080 \times 1{,}5 \times 8 \times 30 \approx 746$ Mbit/s. Los codificadores (**H.264/AVC**, *Advanced Video Coding*, 2003; **H.265/HEVC**, *High Efficiency Video Coding*, 2013; **AV1**, *AOMedia Video 1*, 2018) usan para los cuadros «sueltos» una codificación **intra** (*intra*, dentro del propio cuadro) análoga a JPEG y, para el resto, la **predicción con compensación de movimiento** (*motion compensation*): cada bloque de un cuadro se busca en el cuadro anterior; se envía el **vector de movimiento** y solo la **diferencia** (el residuo), que casi siempre es pequeña y se transforma y cuantiza con una DCT o similar. Es la misma idea de «primero predice, después codifica» del capítulo siguiente. Los 746 Mbit/s bajan a unos pocos Mbit/s en una transmisión corriente.

## La idea clave

Con pérdida se elige un punto de la curva tasa-distorsión: menos bits a cambio de un error que se mide (ECM, PSNR) o que no se nota. **Para una gaussiana, $R(D) = \tfrac12\log_2(\sigma^2/D)$: cada bit más baja el error 6,02 dB; los cuantizadores reales se quedan a 1,5 dB o más de la curva, y la transformada y la entropía hacen el resto.** El capítulo 9 vuelve al caso sin pérdida con una idea que ya está en JPEG, el video y el PNG: para comprimir bien, hay que predecir bien.

## Pruébate

### Pruébate

- **Con $\sigma^2 = 1$ y 2 bits por muestra, ¿cuál es el menor error cuadrático medio posible y cuánto logra el cuantizador de Lloyd-Max de 4 niveles?**
  Respuesta: La cota es $D = 2^{-4} = 0{,}0625$. Lloyd-Max con 4 niveles logra $0{,}1175$, unos 2,7 dB por encima.
- **¿Por qué cada bit adicional mejora la relación señal-ruido en 6,02 dB?**
  Respuesta: Porque $D = \sigma^2 2^{-2R}$: un bit más divide $D$ entre 4, y $10\log_{10}4 = 6{,}02$.
- **¿Qué condiciones debe cumplir un cuantizador de Lloyd-Max y por qué cada una baja el error?**
  Respuesta: Cada muestra va al nivel más cercano (si no, cambiarla de nivel baja su error) y cada nivel es el promedio de las muestras de su intervalo (el valor que minimiza el error cuadrático dentro del intervalo).
- **¿Qué hace igual y qué hace distinto la cuantización vectorial respecto de k-medias?**
  Respuesta: Igual: el algoritmo (cada vector al centroide más cercano, cada centroide al promedio de su grupo). Distinto: el propósito, que en compresión es enviar solo el índice del centroide, a $\log_2 N$ bits por vector.
- **¿Por qué el error que se hace en los coeficientes de la DCT es el mismo que se hace en los píxeles?**
  Respuesta: Porque la DCT es una transformación ortonormal y conserva la norma (Parseval): $\|x-\hat{x}\|=\|y-\hat{y}\|$.
- **¿En qué paso de JPEG se pierde casi toda la información y qué parámetro lo controla?**
  Respuesta: En la cuantización (dividir por la tabla y redondear); lo controla la calidad, que escala la tabla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué tres comparaciones (de luminancia, de contraste y de estructura) combina la fórmula del SSIM y por qué se calcula en ventanas pequeñas y no sobre toda la imagen?
   Pista: busca «SSIM structural similarity Wang Bovik 2004 formula».
2. ¿Qué cambia de la DCT a la transformada de ondículas (*wavelets*) que usa JPEG 2000, y por qué evita los bloques?
   Pista: busca «JPEG 2000 wavelet transform blocking artifacts».
3. ¿Cómo se cancela, al sumar dos bloques vecinos, el *aliasing* en el tiempo que introduce cada bloque de la MDCT?
   Pista: busca «MDCT time-domain aliasing cancellation TDAC».
4. ¿Cómo funciona la cuantización por producto de Jégou y colaboradores para buscar vecinos cercanos en millones de vectores?
   Pista: busca «product quantization nearest neighbor search».
5. ¿Qué es la cuantización con zona muerta (*dead zone*) y por qué los codificadores de video la prefieren?
   Pista: busca «deadzone quantizer H.264 rate-distortion optimization».

## Para saber más

### Para saber más

- [ITU-T T.81: la norma JPEG](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) · el texto completo, con las tablas del Anexo K, en inglés
- [Especificación PNG](https://www.w3.org/TR/png/) · filtros y DEFLATE, en inglés
- [RFC 6716: Opus](https://www.rfc-editor.org/rfc/rfc6716) · un códec de audio moderno, con su modelo, en inglés
- [David MacKay, Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/) · libro gratuito en inglés
- [Matt Mahoney: Data Compression Explained](http://mattmahoney.net/dc/dce.html) · imágenes, audio y video, libro gratuito en inglés

---

# Comprimir es predecir: información y aprendizaje automático

*En el capítulo 6 apareció la idea que ordena todo lo demás: el codificador aritmético no sabe nada del texto; solo convierte probabilidades en bits. Todo lo que mejora el compresor, entonces, es mejorar el modelo que predice. Este capítulo lo demuestra (un modelo de probabilidad y un código son la misma cosa), le da a esa medida sus dos nombres (bits por carácter y perplejidad), construye la versión 4 del compresor con un modelo que mira el contexto y lleva la idea a dos lugares del aprendizaje automático: elegir el modelo que mejor comprime los datos (MDL) y el cuello de botella de la información.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html.

El material de Computación está en proceso de curado: puede tener errores.

## La equivalencia: un modelo que asigna probabilidades define un código, y viceversa

> **Imagínalo así.** Piensa en el juego de adivinar la siguiente letra de una frase (el del capítulo 2). Quien adivina bien casi no necesita que le digan nada: cada letra que acierta es una letra que no hizo falta transmitir. Quien adivina mal, necesita que se la digan toda. Un compresor es ese juego con el marcador en bits: **cada bit que ahorras es una predicción que acertaste**.

Tomamos una fuente con distribución verdadera $p$ sobre un alfabeto y un **modelo** $q$ (una distribución cualquiera, lo que *cree* el compresor). Dos teoremas dicen que $q$ y un código prefijo son la misma cosa.

**Teorema 9.1** (modelo y código son equivalentes). **(a) De un modelo a un código.** Para cualquier distribución $q$ existe un código prefijo con largos $\ell(x) = \lceil -\log_2 q(x) \rceil$, y su largo medio, si los símbolos salen con la distribución $p$, cumple

$$
H(p) + D(p\,\|\,q) \ \le\ \mathbb{E}_p[\ell] \ <\ H(p) + D(p\,\|\,q) + 1.
$$

**(b) De un código a un modelo.** Todo código prefijo con largos $\ell(x)$ define una distribución $q(x) = 2^{-\ell(x)}/Z$, con $Z = \sum_x 2^{-\ell(x)} \le 1$, y su largo medio es

$$
\mathbb{E}_p[\ell] = H(p) + D(p\,\|\,q) - \log_2 Z \ \ge\ H(p) + D(p\,\|\,q).
$$

**Demostración · [Teorema 9.1](https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#c9-equivalencia).** **(a)** Los largos cumplen la desigualdad de Kraft ([capítulo 4](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html)): $\sum_x 2^{-\ell(x)} \le \sum_x 2^{\log_2 q(x)} = \sum_x q(x) = 1$, así que existe un código prefijo con esos largos. Como $-\log_2 q(x) \le \ell(x) < -\log_2 q(x) + 1$, al promediar con $p$:

$$
\mathbb{E}_p[\ell] \ge -\sum_x p(x)\log_2 q(x) = \sum_x p(x)\log_2\frac{p(x)}{q(x)} - \sum_x p(x)\log_2 p(x) = D(p\,\|\,q) + H(p),
$$

y la cota superior es lo mismo más 1. La cantidad $-\sum p \log_2 q = H(p) + D(p\|q)$ es la **entropía cruzada** (*cross-entropy*) $H(p, q)$ del capítulo 3.

**(b)** Por Kraft, $Z \le 1$, así que $q$ es una distribución. Sustituyendo $\ell(x) = -\log_2 q(x) - \log_2 Z$ en el promedio, $\mathbb{E}_p[\ell] = H(p, q) - \log_2 Z = H(p) + D(p\|q) - \log_2 Z$, y $-\log_2 Z \ge 0$.

∎

Léelo así: **el sobrecosto de usar un modelo equivocado es exactamente la divergencia KL** (la misma que midió el laboratorio del capítulo 3 con un texto codificado con las letras de otro idioma), y el compresor óptimo es el que tiene el mejor $q$. Con el codificador aritmético ([capítulo 6](https://aaramirez.github.io/teoria-de-la-informacion/06-codificacion-aritmetica.html)) ni siquiera se paga el «+1» de (a): un mensaje completo de $n$ símbolos cuesta $-\log_2 q(x_1^n) + 2$ bits.

Falta una pieza para pasar de símbolos sueltos a un texto: un modelo para el texto entero es solo la **regla de la cadena** del capítulo 2 leída al revés,

$$
q(x_1, \dots, x_n) = \prod_{i=1}^{n} q(x_i \mid x_1, \dots, x_{i-1}),
$$

así que **cualquier modelo que prediga el siguiente símbolo dados los anteriores** (un contador de frecuencias, un modelo de Markov, una red neuronal) define una distribución sobre textos completos y, con ella, un compresor. Es lo que dibuja la figura: el modelo y el codificador solo se pasan una tabla de probabilidades; el decodificador tiene el **mismo** modelo y por eso hace las mismas predicciones.

*Diagrama: **Modelo + codificador aritmético.** Arriba, comprimir: el modelo ve lo anterior y entrega una tabla de probabilidades para la siguiente letra; el codificador la usa para convertir la letra real en bits (−log₂ p). Abajo, descomprimir: el decodificador pregunta al mismo modelo, que ve las letras ya recuperadas, y reconstruye el texto. Entre modelo y codificador no viaja nada más que la tabla.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-diagrama-1))

*Diagrama: **Una probabilidad es un código y un código es una probabilidad.** A la izquierda, con probabilidades que son potencias de $1/2$ los largos $-\log_2 p$ son enteros y el código prefijo es exacto. A la derecha, con probabilidades cualesquiera, los largos se redondean hacia arriba y se pierde hasta un bit por símbolo; el codificador aritmético evita ese redondeo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-diagrama-2))

La consecuencia práctica es una prueba de compresión para cualquier modelo: no hace falta escribir el compresor, basta **sumar $-\log_2 q$** de los símbolos reales. Es lo que hace el laboratorio de esta sección. Y la consecuencia histórica, más sorprendente: en 2023, Delétang y colaboradores (*Language Modeling Is Compression*, arXiv 2309.10668) mostraron que Chinchilla 70B, un modelo de lenguaje entrenado solo con texto, conectado a un codificador aritmético comprime parches de imágenes de **ImageNet** (una colección pública de millones de fotos etiquetadas) al 43,4 % de su tamaño (**PNG**, *Portable Network Graphics*, el formato de imágenes sin pérdida del capítulo 7: 58,5 %) y muestras de audio de **LibriSpeech** (una colección pública de libros leídos en voz alta, en inglés) al 16,4 % (**FLAC**, *Free Lossless Audio Codec*, códec de audio sin pérdida: 30,3 %). Un modelo bueno es un compresor bueno, aunque no se haya entrenado para ello. El **Premio Hutter** (*Hutter Prize*) lleva la tesis al extremo: da dinero a quien comprima mejor un fragmento fijo de Wikipedia, con el argumento de que comprimir bien es entender bien.

## Bits por carácter y perplejidad: la misma medida con otro nombre

La medida de calidad de un modelo $q$ sobre un texto $x_1^n$ es la **entropía cruzada por símbolo**,

$$
\widehat{H}(p,q) = -\frac{1}{n}\sum_{i=1}^{n} \log_2 q(x_i \mid x_{<i}),
$$

en **bits por carácter** (*bits per character*, bpc) o, para bytes, bits por byte. En lenguaje natural la gente del aprendizaje automático reporta otra cantidad: la **perplejidad** (*perplexity*),

$$
\mathrm{PP} = 2^{\widehat{H}(p,q)}.
$$

Son **la misma medida con otro nombre**: una es el logaritmo de la otra. La perplejidad tiene una lectura inmejorable: es el número de opciones igual de probables entre las que el modelo está dudando, en promedio. Un modelo que no sabe nada de un alfabeto de 256 bytes duda entre 256 y tiene 8 bits por byte. Si baja a 2,03 bits por byte, es como si en cada paso dudara entre $2^{2{,}03} \approx 4{,}1$ opciones.

*Diagrama: **Bits por byte y perplejidad: los compresores del curso sobre el Quijote completo.** El eje de arriba mide bits por byte y el de abajo, la perplejidad equivalente. Cada versión del compresor y cada compresor externo es un punto: el que predice mejor queda más a la derecha.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-diagrama-3))

Hay tres cuidados al comparar cifras de distintos lugares:

- **Las unidades.** Los modelos de lenguaje predicen **tokens** (trozos de palabras), no caracteres. Una pérdida de $\ell$ nats por token en un texto con $t$ bytes por token en promedio equivale a $\ell/(t \ln 2)$ bits por byte. Con $\ell = 2$ y $t = 4$ salen 0,72 bits por byte (un ejemplo ilustrativo). La perplejidad **por token** y la perplejidad **por carácter** no se comparan.
- **La base del logaritmo.** Con logaritmo natural, $\mathrm{PP} = e^{\ell}$ y la entropía queda en nats; el valor de $\mathrm{PP}$ es el mismo.
- **Lo que se paga por el modelo.** En un compresor completo hay que contar también el tamaño del modelo y del decodificador (esa es la regla del Premio Hutter). Un modelo que memoriza el texto tiene bits por carácter casi cero y no comprime nada.

## Un modelo de lenguaje como compresor: el compresor, versión 4

La versión 4 del compresor deja el codificador de la v2 como está y cambia **solo el modelo**. El modelo de orden 0 de `aritmetico.py` se reemplaza por uno que mira los últimos 1 a 4 bytes. Para cada contexto guarda qué bytes lo siguieron y cuántas veces, y combina los órdenes con la regla de Witten y Bell del [capítulo 7](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html): cada orden reparte su probabilidad entre lo que vio y un escape que pasa al orden siguiente. El resultado es una distribución sobre los 256 bytes que se convierte en una tabla de enteros para el codificador.

El modelo cumple la interfaz que fijó el capítulo 6: una propiedad `total` y tres métodos, `intervalo(s)` (el tramo de la tabla que ocupa el byte $s$), `simbolo(objetivo)` (qué byte ocupa un punto de la tabla, que es lo que necesita el decodificador) y `actualizar(s)` (aprender del byte que acaba de pasar). Por eso `comprimir_aritmetico` y `descomprimir_aritmetico` no se tocan. Una decisión de ingeniería: para no recorrer los 256 bytes en cada paso, solo los bytes que algún contexto ha visto reciben una cuenta propia (1 más la parte entera de $65.280\cdot P$) y el resto vale 1, así que cada consulta recorre unos pocos bytes. Guarda este programa como `predecir.py` en la carpeta `informacion`, junto a `aritmetico.py`:

```
# predecir.py
"""Compresor v4: un modelo que predice el siguiente byte a partir del contexto (capítulo 9).

`aritmetico.py` (la v2) no se toca. Lo único que cambia es el modelo que se le enchufa: en lugar de
contar cuántas veces aparece cada byte (orden 0), mira los últimos 1 a 4 bytes y mezcla lo que
cada contexto sabe. Tiene la misma interfaz que `ModeloAdaptativo`: `total`, `intervalo(s)`,
`simbolo(objetivo)` y `actualizar(s)`.

La mezcla es la de Witten y Bell (la idea de PPM): cada contexto reparte su probabilidad entre los
bytes que ya vio seguir y una parte de «escape» que deja pasar al contexto más corto. Si un contexto
vio n bytes, d de ellos distintos, el byte s recibe  c(s) / (n + d)  y el escape vale  d / (n + d).
Lo que queda al final se reparte parejo entre los 256 bytes.

Uso:  python predecir.py quijote.txt            (mide la v4 y comprueba que se descomprime igual)
      python predecir.py quijote.txt 2          (con contextos de hasta 2 bytes)
"""
import sys
import time
from bisect import bisect_left

from aritmetico import comprimir_aritmetico, descomprimir_aritmetico

class ModeloContexto:
    """Predice el siguiente byte mezclando contextos de orden `orden` hasta 0 (Witten-Bell).

    Para el codificador aritmético la predicción tiene que ser una tabla de enteros: cada byte
    recibe 1 más la parte entera de MASA * probabilidad, y el total nunca pasa de 65.536.
    Solo los bytes que algún contexto ha visto tienen un valor propio; los demás valen 1, así
    que cada consulta recorre unos pocos bytes y no los 256."""

    MASA = 65536 - 256
    UMBRAL = 0.01           # si el escape que queda pesa menos, no se baja más de orden

    def __init__(self, orden=4):
        self.orden = orden
        self.tablas = [{} for _ in range(orden + 1)]   # tablas[k][contexto] = [n, {byte: cuenta}]
        self.mascaras = [(1 << (8 * k)) - 1 for k in range(orden + 1)]
        self.historia = 0
        self._listo = False
        self._total = 0

    def _preparar(self):
        acumulado, resto = {}, 1.0
        for k in range(self.orden, -1, -1):
            ctx = self.tablas[k].get(self.historia & self.mascaras[k])
            if ctx is None:
                continue
            n, vistos = ctx
            d = len(vistos)
            parte = resto / (n + d)
            for s, c in vistos.items():
                acumulado[s] = acumulado.get(s, 0.0) + c * parte
            resto *= d / (n + d)
            if resto < self.UMBRAL:
                break
        self.simbolos = sorted(acumulado)
        self.valores = [int(self.MASA * acumulado[s]) for s in self.simbolos]
        previo, suma = [0], 0
        for v in self.valores:
            suma += v
            previo.append(suma)
        self.previo = previo
        self._total = 256 + suma
        self._listo = True

    @property
    def total(self):
        if not self._listo:
            self._preparar()
        return self._total

    def intervalo(self, s):
        if not self._listo:
            self._preparar()
        i = bisect_left(self.simbolos, s)
        extra = self.valores[i] if i < len(self.simbolos) and self.simbolos[i] == s else 0
        bajo = s + self.previo[i]
        return bajo, bajo + 1 + extra, self._total

    def simbolo(self, objetivo):
        if not self._listo:
            self._preparar()
        for i, t in enumerate(self.simbolos):
            if objetivo < t + self.previo[i]:
                return objetivo - self.previo[i]          # cae en el hueco antes de t
            if objetivo < t + self.previo[i] + 1 + self.valores[i]:
                return t
        return objetivo - self.previo[-1]

    def actualizar(self, s):
        for k in range(self.orden + 1):
            clave = self.historia & self.mascaras[k]
            ctx = self.tablas[k].get(clave)
            if ctx is None:
                ctx = self.tablas[k][clave] = [0, {}]
            ctx[0] += 1
            ctx[1][s] = ctx[1].get(s, 0) + 1
        self.historia = ((self.historia << 8) | s) & self.mascaras[-1]
        self._listo = False

def comprimir(datos: bytes, orden=4) -> bytes:
    """v4: el mismo codificador aritmético de la v2 con el modelo de contexto."""
    return comprimir_aritmetico(datos, ModeloContexto(orden))

def descomprimir(paquete: bytes, orden=4) -> bytes:
    return descomprimir_aritmetico(paquete, ModeloContexto(orden))

if __name__ == "__main__":
    datos = open(sys.argv[1], "rb").read()
    orden = int(sys.argv[2]) if len(sys.argv) > 2 else 4
    t0 = time.time()
    paquete = comprimir(datos, orden)
    print(f"original: {len(datos)} bytes")
    print(f"v4 contexto de orden {orden}: {len(paquete)} bytes ({8 * len(paquete) / len(datos):.4f} bits/byte); {time.time() - t0:.1f} s")
    assert descomprimir(paquete, orden) == datos
    print(f"descomprime igual al original; {time.time() - t0:.1f} s en total")
```

La parte importante es corta: la clase `ModeloContexto` es el **predictor**; `comprimir` y `descomprimir` son una línea cada una. Un modelo de lenguaje con redes neuronales entra por el mismo agujero: una clase con esas cuatro piezas que, en lugar de contar bytes, evalúe una red. Es lo que hicieron Delétang y colaboradores, y lo que muestra el laboratorio con una red de juguete.

> **Laboratorio interactivo: Tres predictores de la siguiente letra (frecuencias, orden 2 y una red pequeña) conectados al mismo codificador aritmético: mira los bits por carácter de cada uno**
>
> El laboratorio pone tres predictores a leer el mismo texto, uno carácter a la vez, y suma los bits que cada uno le costaría al codificador aritmético: $-\log_2 p$ del carácter que salió. Con el párrafo del curso (554 caracteres, 34 distintos) salen 4,360 bits por carácter para las frecuencias, 3,999 para el contexto de orden 2 y 4,087 para la red de 24 neuronas, que aprende mientras lee. Cambia el orden del contexto: con tan poco texto, los órdenes altos casi no ayudan. Pulsa «Más Quijote» y los contextos empiezan a pagar. Después pon 10, 20 o 50 pasadas de entrenamiento: la red aprende la estadística de este texto y baja a cerca de 3 bits por carácter (3,02 con 10 pasadas, 2,95 con 20 y 3,07 con 50), pero sus 2.554 pesos, a 16 bits cada uno, suman unos 40.000 bits, mucho más que lo que ahorran, y el decodificador no los tiene. No es memorización: 24 neuronas no alcanzan para guardar el texto; el costo del modelo pesa igual.
>
> Cada predictor reparte probabilidad entre los caracteres del texto (el alfabeto es el del propio texto) antes de ver el siguiente, y el codificador aritmético gastaría −log₂ p bits en el que sale; el laboratorio suma esos costos (el archivo real mide ese total más unos 2 bits). Frecuencias: conteos que empiezan en 1 y crecen con lo leído. Contexto: los últimos k caracteres, mezclados con los contextos más cortos al estilo PPM (Witten-Bell). Red pequeña: dos caracteres de contexto, 24 neuronas tanh y una salida softmax, entrenada con descenso de gradiente (paso 0,2, pesos iniciales con mulberry32, semilla 42) mientras lee. Con «pasadas» la red repasa el texto antes de medir: ese número no es una compresión, porque el que descomprime no tiene esos pesos. El texto se queda en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-lab-1

### Práctica (en la terminal): Mide la versión 4 sobre el libro completo y sube el orden del contexto

Con `aritmetico.py`, `predecir.py` y `quijote.txt` en la carpeta `informacion`, ejecuta el compresor con el orden por omisión (4) y con otros. Cada corrida comprime y comprueba que al descomprimir sale el mismo archivo; tarda de uno a un par de minutos según el equipo, y consume unos cientos de MB de memoria.

```
# Windows
Set-Location $HOME\informacion
py predecir.py quijote.txt
py predecir.py quijote.txt 2
py predecir.py quijote.txt 5

# macOS y Linux
cd ~/informacion
python3 predecir.py quijote.txt
python3 predecir.py quijote.txt 2
python3 predecir.py quijote.txt 5
```

**Qué observar:** con el orden 4 (el de omisión), el libro pasa de 2.225.777 a **565.665 bytes**, 2,033 bits por byte (perplejidad 4,1); la compresión tarda unos 40 segundos y la comprobación otro tanto. Eso es menos que la v2 (1.259.918 bytes, 4,529 bits), que la v3 (1.011.059, 3,634) y que `bzip2` (605.962, 2,178) y `xz` (634.324, 2,28): un compresor de 60 líneas de Python con un modelo que mira cuatro bytes atrás supera a los programas de la terminal. Con orden 2 son 753.554 bytes (2,709), con orden 3, 631.383 (2,269) y con orden 5, 552.535 (1,986): cada byte de contexto baja el costo, con rendimientos decrecientes y con más memoria. Fíjate en que el orden 3 (2,269) queda por encima de la entropía condicional $H_3 = 2{,}172$ del capítulo 2: aquella cifra se calculó con los conteos del libro entero ya conocidos, y el compresor tiene que **aprender mientras lee**. Y prueba con el texto corto (`parrafo.txt`, 566 bytes, el del capítulo 1): da 334 bytes contra 335 de la v2, casi lo mismo. Con poco texto no hay contexto que aprender.

## Longitud mínima de descripción (MDL): elegir el modelo que más comprime los datos

Si un modelo y un código son lo mismo, **elegir entre modelos es elegir entre códigos**. Es el **principio de longitud mínima de descripción** (*minimum description length*, MDL), de Jorma Rissanen (1978): entre los modelos posibles, el mejor es el que permite escribir **más corto** el modelo *más* los datos vistos a través del modelo. Se trata de un código **en dos partes** (*two-part code*):

$$
L(\text{datos}) = L(M) + L(D \mid M),
$$

donde $L(M)$ son los bits para describir el modelo $M$ y $L(D \mid M) = -\log_2 P(D \mid M)$ son los bits para escribir los datos con ese modelo (la parte de «errores»). Un modelo demasiado simple tiene $L(M)$ pequeño y $L(D\mid M)$ enorme, porque deja mucho sin explicar; uno demasiado complejo tiene $L(D\mid M)$ casi cero, pero $L(M)$ tan grande que no compensa: **memoriza**. El mínimo está en medio. Es la navaja de Occam con unidades.

Por qué no es una regla arbitraria: si los modelos se escriben con un código prefijo, $L(M) = -\log_2 P(M)$ para alguna distribución $P(M)$ sobre modelos (Kraft, otra vez), y minimizar $L(M) + L(D\mid M)$ es minimizar $-\log_2 [P(M)\,P(D \mid M)]$, es decir, **maximizar la probabilidad *a posteriori*** del modelo. MDL y la inferencia bayesiana (la estimación **MAP**, *maximum a posteriori*) coinciden: el *prior* (*a priori*: lo que se supone del modelo antes de ver los datos) $P(M)$ es el costo de describir $M$. Y una aproximación famosa del costo del modelo sale del mismo razonamiento: estimar cada parámetro con la precisión que dan $n$ datos, $1/\sqrt{n}$, cuesta $\tfrac12\log_2 n$ bits, así que un modelo con $k$ parámetros cuesta unos $\tfrac{k}{2}\log_2 n$. Es, salvo constantes, el **criterio de Schwarz o BIC** (*Bayesian Information Criterion*, criterio de información bayesiano; 1978).

*Diagrama: **MDL con polinomios.** Veinte puntos de una cúbica con ruido; el eje horizontal es el grado del polinomio (de 0 a 8, como en el laboratorio). Los bits para escribir los errores (azul) bajan al subir el grado; los bits del modelo (naranja) suben con cada coeficiente; el total (negro) tiene un mínimo, aquí en el grado 3, el verdadero. Datos de ejemplo del curso.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-diagrama-4))

> **Laboratorio interactivo: MDL: ajusta polinomios de grado creciente a unos puntos y mira cuándo el costo del modelo más el de los errores deja de bajar**
>
> El laboratorio genera puntos con ruido de una recta, una parábola, un cúbico o una onda, ajusta polinomios por mínimos cuadrados y calcula los dos costos en bits: ½ log₂ n por coeficiente para el modelo, y la longitud gaussiana de los residuos para los errores, con una precisión de 0,01. Mueve el grado: el error de ajuste siempre baja, pero el total sube después del verdadero y el error en puntos nuevos también. Pulsa «Ir al grado que elige MDL». Con pocos puntos o mucho ruido, MDL puede equivocarse (prueba «Otros puntos»): es una regla asintótica, y con $n$ chico el término $\tfrac12 \log_2 n$ solo es una aproximación. Con 20 puntos y ruido 0,15, acierta el grado 3 en unas 70 de cada 100 muestras (con la de partida, la 42, sí).
>
> Descripción en dos partes: primero se dice el modelo (un polinomio de grado k tiene k + 1 coeficientes, y el costo asintótico de cada uno es ½ log₂ n bits, el término de BIC) y después los errores, que con una gaussiana cuestan ½ log₂(2πe σ̂²) bits por punto más log₂(1/δ) por la precisión δ = 0,01 con que se anotan; σ̂² es el error cuadrático medio del ajuste, con un piso de δ²/12 (lo que no se puede distinguir de todos modos). El mejor modelo es el que hace mínima la suma. «Error en puntos nuevos» usa 400 puntos que el ajuste no vio, de la misma curva verdadera y el mismo ruido. Grados de 0 a 8. Semilla de partida 42 (mulberry32). Ojo: con pocos puntos MDL a veces falla; con 20 puntos de una cúbica y ruido 0,15, acierta el grado 3 en unas 70 de cada 100 semillas, y la regla mejora con más puntos y menos ruido.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-lab-2

El mismo razonamiento está debajo de muchas ideas que se ven en aprendizaje automático: **regularizar** es sumarle a la pérdida un costo por la complejidad del modelo (una penalización L2 equivale a un prior gaussiano sobre los pesos, y una L1, a uno de Laplace), el **sobreajuste** (*overfitting*) es pagar menos por los datos de entrenamiento a cambio de un modelo que cuesta de más, y la **poda** de una red neuronal es una forma de comprimir su descripción. Hinton y van Camp (1993) fueron más allá: propusieron entrenar redes neuronales **minimizando la longitud de descripción de sus pesos**. Para una exposición completa está el libro de Grünwald (*The Minimum Description Length Principle*, 2007) y su tutorial gratuito.

## El cuello de botella de la información

Una última idea con la misma raíz. Se quiere predecir una etiqueta $Y$ (por ejemplo, «gato» o «perro») a partir de una entrada $X$ (una foto), y para eso se calcula una **representación** intermedia $T$, un resumen de $X$. Un buen resumen debe cumplir dos cosas a la vez: **comprimir** a $X$ (que $T$ sea corta, es decir, que $I(X;T)$ sea pequeña) y **conservar lo que sirve** para $Y$ (que $I(T;Y)$ sea grande). Naftali Tishby, Fernando Pereira y William Bialek formularon en 1999 el **cuello de botella de la información** (*information bottleneck*) como el problema

$$
\min_{p(t\mid x)} \ I(X;T) - \beta\, I(T;Y),
$$

donde $\beta \ge 0$ fija cuánto se valora conservar frente a comprimir. Con $\beta$ pequeño, $T$ es un resumen drástico; con $\beta$ grande, casi no se pierde nada. Es un problema de tasa-distorsión del [capítulo 8](https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html) con una distorsión muy particular: el costo de reemplazar $x$ por $t$ es la divergencia KL entre lo que $x$ y lo que $t$ dicen sobre $y$, $D(p(y\mid x)\,\|\,p(y\mid t))$.

*Diagrama: **El cuello de botella de la información.** A la izquierda, la cadena $X \to T \to Y$: la representación $T$ se calcula solo a partir de $X$. A la derecha, el plano de la información: la curva marca lo mejor que se puede conseguir, y cada valor de $\beta$ elige un punto. Ninguna representación supera el techo $I(X;Y)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html#09-diagrama-5))

Hay un límite que no depende de cómo se diseñe $T$, y es la **desigualdad del procesamiento de datos** ([capítulo 3](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html)): como $Y \leftrightarrow X \leftrightarrow T$ es una cadena de Markov, $I(T;Y) \le I(X;Y)$. **Procesar no crea información**: lo más que puede hacer una representación es conservar lo que $X$ dice de $Y$. En 2015-2017, Tishby y Shwartz-Ziv propusieron que las redes profundas aprenden pasando primero por una fase de ajuste y luego por otra de compresión de las capas ocultas ([Shwartz-Ziv y Tishby, 2017](https://arxiv.org/abs/1703.00810)). La afirmación fue muy discutida: los resultados dependen de cómo se estima la información mutua y de la función de activación, y no se sostienen en general (Saxe y colaboradores, 2018). Lo que quedó de sólido es la formulación y una familia de métodos prácticos, el **cuello de botella variacional** (*variational information bottleneck*, [Alemi y colaboradores, 2017](https://arxiv.org/abs/1612.00410)), que usa $I(X;T)$ como regularizador de las redes.

## Lo que es del aprendizaje automático (la entropía cruzada como pérdida, los árboles con ganancia de información) se usa allá y se enlaza aquí

Este curso construye la **medida**; usarla para entrenar es el oficio de otros cursos, y no se repite aquí. La tabla dice qué cantidad del curso aparece dónde:

| Cantidad del curso | Dónde se usa en aprendizaje automático | Dónde está desarrollado |  |
|---|---|---|---|
| Entropía cruzada $H(p,q)$ | La **pérdida** de los clasificadores (regresión logística, redes) y de los modelos de lenguaje: minimizarla es minimizar $D(p\ | q)$, o el largo del código | [Aprendizaje automático, cap. 3](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html) y [Aprendizaje profundo, cap. 2](https://aaramirez.github.io/aprendizaje-profundo/02-perdidas-y-salidas.html) |
| Entropía $H(Y)$ y entropía condicional | **Ganancia de información** de un árbol de decisión: $H(Y) - H(Y\mid X_j)$, la información mutua entre una variable y la etiqueta | [Aprendizaje automático, cap. 7](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html) |  |
| Divergencia KL | Aproximar una distribución con otra (inferencia variacional, destilación) | los dos anteriores |  |
| MDL y BIC | Selección de modelos y regularización | esta sección; [Aprendizaje automático, cap. 6](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html) |  |

La frase que une el curso con ese mundo es la del capítulo: la pérdida con la que se entrena un modelo de lenguaje es, literalmente, **la longitud del código del texto de entrenamiento**, en nats por token. Cada punto que baja esa pérdida es un bit que el compresor ya no gasta.

## La idea clave

Un modelo que asigna probabilidades y un código son la misma cosa: el costo de cada símbolo es $-\log_2$ de la probabilidad que el modelo le dio, y el sobrecosto de equivocarse es la divergencia KL. **Comprimir y predecir son el mismo problema: cada bit que ahorras es una predicción que acertaste.** Y con una lección más: un modelo se juzga por lo que cuesta describirlo y lo que cuesta describir los datos con él (MDL), porque memorizar no es comprimir.

## Pruébate

### Pruébate

- **Un modelo asigna probabilidad 0,25 al símbolo que sale. ¿Cuántos bits le cuesta al codificador aritmético y cuántos cuesta un modelo que le dio 0,5?**
  Respuesta: $-\log_2 0{,}25 = 2$ bits y $-\log_2 0{,}5 = 1$ bit: cada vez que el modelo es más seguro (y acierta), cuesta menos.
- **Si usas el modelo $q$ y los datos salen de $p$, ¿cuántos bits de más por símbolo pagas respecto de la entropía?**
  Respuesta: $D(p\|q)$ bits de más (más, a lo sumo, un bit si usas un código prefijo; con el aritmético, casi nada más).
- **Un modelo de lenguaje tiene 2,03 bits por byte. ¿Cuál es su perplejidad por byte?**
  Respuesta: $2^{2{,}03} \approx 4{,}1$: duda, en promedio, entre unas cuatro opciones igual de probables.
- **¿Por qué un modelo que memoriza el texto de entrenamiento no es un buen compresor?**
  Respuesta: Porque quien descomprime no tiene el modelo: hay que enviarlo también, y sus pesos cuestan más bits que el texto que ahorran. MDL cuenta $L(M)$ y $L(D\mid M)$.
- **¿Por qué el total de MDL tiene un mínimo y no baja siempre al subir el grado?**
  Respuesta: Porque cada coeficiente cuesta unos $\tfrac12\log_2 n$ bits y el error de ajuste baja cada vez menos: después del grado verdadero, agregar coeficientes solo ajusta ruido y el costo del modelo supera lo que se ahorra en errores.
- **¿Qué dice la desigualdad del procesamiento de datos sobre cualquier representación $T$ calculada a partir de $X$?**
  Respuesta: Que $I(T;Y) \le I(X;Y)$: ninguna transformación de $X$ puede decir más de $Y$ que $X$ mismo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «compresión bits-back» y cómo relaciona un autocodificador variacional con un compresor?
   Pista: busca «bits-back coding Hinton van Camp variational autoencoder».
2. ¿Cómo se estima en la práctica la información mutua entre variables continuas, como las activaciones de una red?
   Pista: busca «estimating mutual information MINE nearest neighbors».
3. ¿Qué es la complejidad estocástica de Rissanen y en qué se distingue del BIC?
   Pista: busca «normalized maximum likelihood stochastic complexity MDL».
4. ¿Cómo se cuantizan los pesos de un modelo de lenguaje a 8 o 4 bits para que ocupe menos memoria, y qué se pierde?
   Pista: busca «LLM weight quantization GPTQ AWQ 4-bit».
5. ¿Qué dicen las leyes de escala (*scaling laws*) de Kaplan y de Hoffmann sobre cómo baja la pérdida al crecer los parámetros y los datos de entrenamiento?
   Pista: busca «Kaplan scaling laws neural language models Chinchilla compute-optimal».

## Para saber más

### Para saber más

- [Delétang y colaboradores: Language Modeling Is Compression](https://arxiv.org/abs/2309.10668) · un modelo de lenguaje como compresor de texto, imágenes y audio, en inglés
- [Grünwald: A Tutorial Introduction to the Minimum Description Length Principle](https://arxiv.org/abs/math/0406077) · MDL desde cero, gratuito, en inglés
- [Tishby, Pereira y Bialek: The Information Bottleneck Method](https://arxiv.org/abs/physics/0004057) · el artículo original, en inglés
- [Premio Hutter](http://prize.hutter1.net/) · comprimir Wikipedia como medida de inteligencia, en inglés
- [Matt Mahoney: Data Compression Explained](http://mattmahoney.net/dc/dce.html) · modelado de contexto y mezcla, libro gratuito en inglés
- [David MacKay, Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/) · los capítulos sobre inferencia y compresión, gratis, en inglés

---

# Capacidad de canal y el teorema de Shannon

*El compresor de los capítulos 1 a 9 ya entrega un archivo que se acerca a la entropía: ni un bit de sobra. Ahora ese archivo tiene que cruzar un canal que se equivoca, y la compresión lo vuelve frágil, porque cada bit cuenta. Este capítulo mide cuánto se puede enviar por un canal con ruido y demuestra el segundo límite de Shannon: hay un número, la capacidad, por debajo del cual se puede comunicar con un error tan pequeño como se quiera, y por encima del cual es imposible. Sale de la misma información mutua del capítulo 3.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html.

El material de Computación está en proceso de curado: puede tener errores.

## El canal como probabilidad condicional: el binario simétrico y el de borrado

En el [capítulo 1](https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html) dibujamos el esquema de Shannon: fuente, codificador, canal, decodificador, destino. Hasta el capítulo 9 nos ocupamos del lado izquierdo, el que quita redundancia. Alicia comprime su texto hasta casi $H$ bits por símbolo y se lo manda a Beto. Falta el medio: el cable, la fibra, el aire, el disco. Todo medio real se equivoca, y Shannon lo modeló sin mirar la física, con lo único que importa para la información: dado lo que entra, ¿qué probabilidad hay de cada salida?

> **Imagínalo así.** Piensa en una llamada con mala señal. Alicia dice una palabra, y lo que Beto entiende depende de la palabra, pero también del azar del ruido: a veces oye bien, a veces confunde «seis» con «tres», a veces no oye nada y sabe que no oyó. Un canal es exactamente eso: una tabla de probabilidades de «qué oye Beto, dado qué dijo Alicia». No hace falta saber por qué falla, solo con qué frecuencia y de qué manera.

**Definición 10.1** (canal discreto sin memoria). Un **canal discreto sin memoria** (*discrete memoryless channel*, DMC) son dos alfabetos finitos $\mathcal{X}$ (entradas) y $\mathcal{Y}$ (salidas) y una probabilidad condicional $p(y\mid x)$. «Sin memoria» quiere decir que cada uso del canal es independiente de los demás: al usarlo $n$ veces,

$$
p(y^n \mid x^n) = \prod_{i=1}^{n} p(y_i \mid x_i).
$$

Dos canales binarios bastan para todo el capítulo.

- **Canal binario simétrico** (*binary symmetric channel*, BSC): entra un bit y sale el mismo con probabilidad $1-p$ o volteado con probabilidad $p$. El ruido es un bit $Z \sim \text{Bernoulli}(p)$ independiente de la entrada, y $Y = X \oplus Z$. Es el canal más sencillo que se equivoca, y el que usaremos en las prácticas.
- **Canal de borrado binario** (*binary erasure channel*, BEC): el bit llega intacto con probabilidad $1-\varepsilon$ o se pierde con probabilidad $\varepsilon$, y el receptor **sabe** que se perdió (la salida es un tercer símbolo, «?»). Es el modelo de un paquete de red que no llegó o de un sector ilegible de un disco.

*Diagrama: **Dos canales con un bit de entrada.** A la izquierda el BSC: cada bit cruza con probabilidad $1-p$ o se voltea con probabilidad $p$; el receptor no sabe cuáles se voltearon. A la derecha el BEC: cada bit cruza con probabilidad $1-\varepsilon$ o se convierte en «?» con probabilidad $\varepsilon$; el receptor sabe cuáles se perdieron. Las flechas llevan su probabilidad.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-diagrama-1))

La diferencia entre los dos es una diferencia de información. Con un borrado sabes **dónde** falló; con un volteo, ni eso. Se verá en el número: para la misma probabilidad de fallo, el BEC siempre es mejor.

## La capacidad: el máximo de I(X;Y) sobre las entradas

El [capítulo 3](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html) definió la información mutua $I(X;Y) = H(Y) - H(Y\mid X)$: cuántos bits de la entrada se pueden leer en la salida. Depende de dos cosas, el canal $p(y\mid x)$ (que no controlamos) y la distribución de entrada $p(x)$ (que sí: es cómo Alicia usa el canal). Shannon definió la capacidad como lo mejor que Alicia puede lograr.

**Definición 10.2** (capacidad de un canal)

$$
C = \max_{p(x)} I(X;Y) \quad \text{bits por uso del canal.}
$$

Dos hechos aseguran que la definición es razonable: $I(X;Y)$ es una función **cóncava** de $p(x)$ para un canal fijo, así que el máximo existe y no hay máximos locales engañosos; y $C \ge 0$, con $C = 0$ cuando la salida es independiente de la entrada. Veamos los dos canales.

**Teorema 10.3** (capacidad del canal binario simétrico)

$$
C_{\text{BSC}}(p) = 1 - h(p), \qquad h(p) = -p\log_2 p - (1-p)\log_2(1-p).
$$

Se alcanza con la entrada uniforme.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#c10-bsc).** Como $Y = X \oplus Z$ con $Z$ independiente de $X$, dado $X = x$ la salida es $x\oplus Z$, y su entropía es la de $Z$ sin importar $x$: $H(Y\mid X = x) = h(p)$. Entonces $H(Y\mid X) = h(p)$ y

$$
I(X;Y) = H(Y) - h(p) \le 1 - h(p),
$$

porque $Y$ es un bit y $H(Y) \le 1$ ([capítulo 2](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html): la entropía máxima es la de la uniforme). La igualdad exige que $Y$ sea uniforme. Con $X$ uniforme, $P(Y=1) = \tfrac12(1-p) + \tfrac12 p = \tfrac12$: sí lo es. Así que el máximo es $1 - h(p)$.

∎

Con $p = 0{,}1$, $h(0{,}1) = 0{,}469$ y $C = 0{,}531$ bits por uso: de cada bit que entra, el canal deja pasar poco más de medio bit de información. Con $p = 0{,}11$ la capacidad es 0,500, la mitad exacta. Con $p = 0{,}5$ es cero: la salida es una moneda y no queda nada. Y con $p = 1$ **también** es 1: un canal que siempre voltea es perfecto, basta invertir lo que se recibe. Lo que destruye la información no es el error, es la incertidumbre sobre el error.

**Teorema 10.4** (capacidad del canal de borrado)

$$
C_{\text{BEC}}(\varepsilon) = 1 - \varepsilon.
$$

**Demostración · [Teorema 10.4](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#c10-bec).** Esta vez conviene escribir $I(X;Y) = H(X) - H(X\mid Y)$. Sea $E$ el evento «se borró». Si no se borró ($Y \in \{0,1\}$), $X$ queda determinado por $Y$ y $H(X\mid Y) = 0$. Si se borró ($Y = {?}$), el receptor no aprendió nada y $H(X \mid Y = {?}) = H(X)$, y eso ocurre con probabilidad $\varepsilon$, independiente de $X$. Entonces

$$
H(X\mid Y) = (1-\varepsilon)\cdot 0 + \varepsilon\, H(X) \quad\Rightarrow\quad I(X;Y) = (1-\varepsilon)\,H(X) \le 1-\varepsilon,
$$

con igualdad cuando $H(X) = 1$, es decir, con la entrada uniforme.

∎

Es la capacidad más intuitiva de la teoría: si se pierde la fracción $\varepsilon$ de los bits, la fracción $1-\varepsilon$ que llega sin daño es todo lo que se puede esperar. Con $\varepsilon = 0{,}25$, $C = 0{,}75$. Y compara: con $p = \varepsilon = 0{,}1$ el BEC deja pasar 0,9 bits y el BSC solo 0,531. Saber **dónde** falló vale más de un tercio de bit por uso.

*Diagrama: **La capacidad contra la probabilidad de fallo.** La curva del BEC es la recta $1-\varepsilon$; la del BSC es $1 - h(p)$, que cae mucho más rápido y llega a 0 en $p = 1/2$ (y vuelve a subir hasta 1 en $p=1$, porque un canal que siempre voltea es perfecto). Los puntos marcados son los del texto: $p = 0{,}1$ da 0,531 y $\varepsilon = 0{,}25$ da 0,75.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-diagrama-2))

> **Laboratorio interactivo: Un canal binario simétrico: mueve la probabilidad de error y compara la capacidad con la tasa de un código de repetición**
>
> Mueve $p$ y mira dos cosas. A la izquierda, la capacidad del BSC, $1 - h(p)$, junto a la del canal de borrado con $\varepsilon = p$. A la derecha, el plano que de verdad importa: en el eje horizontal la tasa $R$ (bits de mensaje por bit enviado) y en el vertical el error. Cada punto es un código de repetición ($n$ = 1, 3, 5, …, 15, con tasa $1/n$) y la línea vertical es la capacidad: Shannon dice que existen códigos a la derecha de los puntos de repetición, tan cerca de la línea como se quiera y con error tan chico como se quiera. Con $p = 0{,}1$ la repetición ×3 da 0,028, la ×5 da 0,0086 y la ×7 da 0,0027, pero a tasas de 0,33, 0,20 y 0,14; el Hamming (7,4) da 0,1497 de bloque mal decodificado a tasa 0,571. Pulsa «Enviar el extracto» para ver un trozo del texto del curso cruzar el canal con el código elegido.
>
> Cada letra del texto se manda como sus 8 bits (todas las letras del extracto caben en un byte). El canal voltea cada bit con probabilidad *p*, con la semilla de `mulberry32` (42 por omisión). Con repetición, cada bit se manda *n* veces y el receptor decide por mayoría. En el plano de la derecha, el eje vertical es el error por bit (escala logarítmica); el punto de Hamming (7,4) usa la probabilidad de que un bloque de 7 bits quede con dos o más errores. La línea verde vertical es la capacidad: nada puede quedar a la vez a su derecha y con error cercano a cero.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-lab-1

## Repetir no basta: la tasa se va a cero

La idea más ingenua para protegerse del ruido es repetir. Alicia envía cada bit $n$ veces ($n$ impar) y Beto decide por mayoría. Es un código de **tasa** (*rate*) $R = 1/n$: por cada bit de mensaje se gastan $n$ usos del canal. El error por bit es la probabilidad de que fallen más de la mitad de las copias:

$$
P_e(n) = \sum_{k=(n+1)/2}^{n} \binom{n}{k}\, p^k (1-p)^{n-k}.
$$

Con $p = 0{,}1$ da 0,028 para $n = 3$; 0,0086 para $n = 5$; 0,0027 para $n = 7$ y 0,0003 para $n=11$. Baja, y baja rápido (exponencialmente en $n$, por la ley de los grandes números). Pero el precio es la tasa: para bajar de 0,1 a 0,0003 se gastan 11 usos del canal por bit. Para un error **tan chico como se quiera** hay que tomar $n \to \infty$, y entonces $R = 1/n \to 0$: no se envía nada por unidad de tiempo.

Hasta 1948, los ingenieros creían que esa era la ley de la naturaleza: más confiabilidad, menos velocidad. La tesis del siguiente teorema es que **no lo es**. Con $p = 0{,}1$ la capacidad es 0,531: se puede enviar a una tasa de 0,5, con $n$ más grande, y el error igual se va a cero, si se codifica **bloques** de $nR$ bits a la vez en vez de bit por bit. La repetición es un mal código, no un límite.

*Diagrama: **Repetir no basta.** En el plano tasa contra error (con $p = 0{,}1$), los códigos de repetición ×1, ×3, ×5, ×7 y ×11 forman una escalera que baja el error a costa de acercar la tasa al cero. La línea punteada vertical en $R = C = 0{,}531$ es el teorema de Shannon: a su izquierda hay códigos con error tan pequeño como se quiera; a su derecha, ninguno. El Hamming (7,4), con $R = 4/7$, queda a la derecha de $C$ en este canal: ninguna familia de códigos con esa tasa lleva su error a cero.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-diagrama-3))

Observa un detalle del Hamming (7,4): su tasa $4/7 = 0{,}571$ es **mayor** que la capacidad $0{,}531$ de este canal. Con $p = 0{,}1$ se equivoca en el 15 % de los bloques, y el teorema dice algo más fuerte: ninguna **familia** de códigos con esa tasa, con el decodificador que sea, tiene un error que tienda a cero. Ojo con la palabra «familia»: el teorema habla de códigos cuyo largo $n$ crece. Con un canal más limpio, $p = 0{,}01$, la capacidad es 0,919 y la tasa 0,571 queda por debajo: existen familias de bloques largos con esa tasa y error tan pequeño como se quiera, pero el Hamming (7,4), de largo fijo 7, sigue fallando en unos 2 de cada 1.000 bloques. En el capítulo 11 vuelve.

### Práctica (en la terminal): Manda el libro por un canal binario simétrico con semilla y mide la repetición

Vas a ejecutar `canal.py`, que implementa el BSC con la semilla 42 del curso, y a comparar el error medido con la fórmula. Solo usa la biblioteca estándar de Python. Trabaja en la carpeta `informacion`, con `quijote.txt` descargado en el capítulo 1. Guarda este programa como `canal.py`; lo reutilizan los capítulos 11 y 12.

```
"""canal.py (capítulo 10): un canal binario simétrico con semilla y los números de Shannon.

Solo biblioteca estándar. Importable (`from canal import bsc`) y ejecutable:
    python canal.py            # la capacidad, la repetición y un archivo cruzando el canal
    python canal.py 0.05       # lo mismo con p = 0,05
"""
import math
import random
import sys

def h2(p: float) -> float:
    """Entropía binaria en bits."""
    if p <= 0 or p >= 1:
        return 0.0
    return -p * math.log2(p) - (1 - p) * math.log2(1 - p)

def capacidad_bsc(p: float) -> float:
    """C = 1 - h(p) bits por uso del canal."""
    return 1 - h2(p)

def capacidad_bec(e: float) -> float:
    return 1 - e

def bsc(datos: bytes, p: float, semilla: int = 42) -> bytes:
    """Canal binario simétrico: voltea cada bit de `datos` con probabilidad p.

    No tira una moneda por bit: salta de error en error con la distribución geométrica
    (la espera hasta el próximo error), así un archivo de megabytes con p pequeño es rápido.
    """
    rng = random.Random(semilla)
    salida = bytearray(datos)
    n = 8 * len(datos)
    if p <= 0:
        return bytes(salida)
    if p >= 1:
        return bytes(b ^ 0xFF for b in salida)
    lp = math.log1p(-p)
    pos = -1
    while True:
        pos += 1 + int(math.log(1.0 - rng.random()) / lp)
        if pos >= n:
            return bytes(salida)
        salida[pos >> 3] ^= 0x80 >> (pos & 7)

def bec(bits: list, e: float, semilla: int = 42) -> list:
    """Canal de borrado: cada bit se pierde (None) con probabilidad e."""
    rng = random.Random(semilla)
    return [None if rng.random() < e else b for b in bits]

def distancia(a: bytes, b: bytes) -> int:
    """Bits distintos entre dos cadenas del mismo largo (distancia de Hamming)."""
    return sum(bin(x ^ y).count("1") for x, y in zip(a, b))

def error_repeticion(p: float, n: int) -> float:
    """Probabilidad de que la mayoría de n copias (n impar) salga mal."""
    return sum(math.comb(n, k) * p**k * (1 - p) ** (n - k) for k in range((n + 1) // 2, n + 1))

def repeticion_empirica(p: float, n: int, mensaje_bits: int = 100_000, semilla: int = 42) -> float:
    """Manda `mensaje_bits` bits repetidos n veces por un BSC y decide por mayoría."""
    rng = random.Random(semilla)
    malos = 0
    for _ in range(mensaje_bits):
        if sum(rng.random() < p for _ in range(n)) > n // 2:
            malos += 1
    return malos / mensaje_bits

if __name__ == "__main__":
    p = float(sys.argv[1]) if len(sys.argv) > 1 else 0.1
    print(f"BSC con p = {p}:  h(p) = {h2(p):.4f}  capacidad C = {capacidad_bsc(p):.4f} bits por uso")
    print(f"BEC con e = 0.25: capacidad C = {capacidad_bec(0.25):.2f}")

    datos = open("quijote.txt", "rb").read() if len(sys.argv) < 3 else open(sys.argv[2], "rb").read()
    recibido = bsc(datos, p)
    malos = distancia(datos, recibido)
    print(f"\nEl libro ({len(datos)} bytes = {8 * len(datos)} bits) cruza el canal:")
    print(f"  bits volteados: {malos}  ({malos / (8 * len(datos)):.5f}; se esperaba {p})")
    iguales = sum(x == y for x, y in zip(datos, recibido))
    print(f"  bytes sin ningún error: {iguales / len(datos):.4f}  (teoría: {(1 - p) ** 8:.4f})")

    print("\nRepetir n veces (tasa 1/n) con decisión por mayoría, 100.000 bits:")
    print("  n   tasa    error medido   error teórico")
    for n in (1, 3, 5, 7, 11):
        print(f"  {n:<3} {1 / n:.3f}   {repeticion_empirica(p, n):.5f}        {error_repeticion(p, n):.5f}")
    print(f"\nShannon promete tasa hasta {capacidad_bsc(p):.3f} con error tan pequeño como se quiera;")
    print("la repetición, para bajar el error, tiene que bajar la tasa hacia cero.")
```

Actívalo y córrelo, primero con $p = 0{,}1$ y luego con $p = 0{,}01$:

```
# Windows
cd $HOME\informacion
.venv\Scripts\activate
python canal.py 0.1
python canal.py 0.01

# macOS y Linux
cd ~/informacion
source .venv/bin/activate
python3 canal.py 0.1
python3 canal.py 0.01
```

**Qué observar:** con $p = 0{,}1$ salen 1.780.947 bits volteados de 17.806.216 (0,10002), la capacidad $C = 0{,}5310$ y el 43,02 % de los bytes sin ningún error (la teoría dice $0{,}9^8 = 43{,}05$ %: **solo 4 de cada 10 letras llegan intactas**, y un texto comprimido sería ilegible). La tabla de repetición reproduce la fórmula: 0,02814 medido contra 0,02800 para $n=3$; 0,00267 contra 0,00273 para $n=7$. Con $p = 0{,}01$ la capacidad sube a 0,919 y la repetición ×3 ya da 0,0003, pero a un tercio de la velocidad. Las cifras de error medido pueden diferir en la última cifra si cambias la semilla.

## El teorema de codificación de canal: por debajo de la capacidad, el error puede ser tan pequeño como se quiera

Hay que precisar qué es un código y qué es «error». Un **código** $(2^{nR}, n)$ tiene un conjunto de $M = 2^{nR}$ palabras de código $x^n(1), \ldots, x^n(M)$, de $n$ símbolos cada una, y una regla de decodificación que mapea cada salida $y^n$ a un índice. Su **tasa** es $R = \frac{\log_2 M}{n}$ bits por uso del canal. Alicia elige un mensaje $W$ uniforme en $\{1,\ldots,M\}$, envía $x^n(W)$ y Beto decodifica $\hat W$; el **error** es $P_e = P(\hat W \ne W)$.

**Teorema 10.5** (teorema de codificación de canal (Shannon, 1948)). Sea $C$ la capacidad de un canal discreto sin memoria.

1. **(Directo)** Para toda tasa $R < C$ y todo $\epsilon > 0$ existe, para $n$ suficientemente grande, un código $(2^{nR}, n)$ con probabilidad de error menor que $\epsilon$.
2. **(Inverso)** Todo código con $R > C$ tiene una probabilidad de error acotada lejos de cero que, además, tiende a 1 si $n$ crece.

Léelo despacio, porque dice tres cosas sorprendentes. Primero: el error no se paga con tasa. Hay códigos de tasa 0,5 en el canal con $p = 0{,}1$ cuyo error es menor que una parte en un millón. Segundo: el precio es el **largo del bloque** $n$: hay que codificar muchos bits juntos, y decodificar es cada vez más costoso. Tercero: el teorema es de **existencia**. No dice cómo construir esos códigos ni cómo decodificarlos rápido; la historia de los capítulos 11 y 12 es la búsqueda, durante setenta años, de códigos concretos que cumplan la promesa.

Fue una afirmación que nadie esperaba. Shannon la publicó en 1948 en la segunda parte de «A Mathematical Theory of Communication», sin dar códigos que alcanzaran la capacidad (solo un ejemplo, el de Hamming (7,4), que no la alcanza), y su demostración completa llegó después (Feinstein, 1954; Gallager, 1965). Hoy cada módem, disco y teléfono es una apuesta a su teorema.

## La demostración con códigos al azar y decodificación por secuencias típicas, y el inverso con Fano

### La parte directa

La idea de Shannon es genial por lo poco que pide: no construye el buen código, **demuestra que si se sortea uno al azar, es bueno en promedio**, y entonces tiene que existir uno bueno. Hace falta la equipartición asintótica del [capítulo 4](https://aaramirez.github.io/teoria-de-la-informacion/04-codigos-de-fuente.html), ahora para pares. Sea $(X,Y)$ con distribución conjunta $p(x,y)$. El conjunto **conjuntamente típico** $A_\epsilon^{(n)}$ son los pares $(x^n, y^n)$ de secuencias con

$$
\left|-\tfrac1n\log p(x^n) - H(X)\right| < \epsilon,\quad \left|-\tfrac1n\log p(y^n) - H(Y)\right| < \epsilon,\quad \left|-\tfrac1n\log p(x^n,y^n) - H(X,Y)\right| < \epsilon.
$$

Tres hechos, todos consecuencia de la ley de los grandes números (como en el capítulo 4) y del conteo:

1. $P\bigl((X^n, Y^n) \in A_\epsilon^{(n)}\bigr) \to 1$ cuando $n\to\infty$, si los pares salen i.i.d. de $p(x,y)$.
2. $|A_\epsilon^{(n)}| \le 2^{n(H(X,Y)+\epsilon)}$, porque cada par típico tiene probabilidad al menos $2^{-n(H(X,Y)+\epsilon)}$ y las probabilidades suman a lo sumo 1.
3. Si $\tilde X^n$ y $Y^n$ son **independientes**, cada una con las marginales de $p$, entonces $P\bigl((\tilde X^n, Y^n) \in A_\epsilon^{(n)}\bigr) \le 2^{-n(I(X;Y) - 3\epsilon)}$.

El tercero es el que hace el trabajo y se demuestra en una línea: cada par típico tiene $p(x^n)\,p(y^n) \le 2^{-n(H(X)-\epsilon)}\,2^{-n(H(Y)-\epsilon)}$, hay a lo sumo $2^{n(H(X,Y)+\epsilon)}$ pares, y entonces

$$
P \le 2^{n(H(X,Y)+\epsilon)}\, 2^{-n(H(X)+H(Y)-2\epsilon)} = 2^{-n(H(X)+H(Y)-H(X,Y) - 3\epsilon)} = 2^{-n(I(X;Y)-3\epsilon)}.
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#c10-shannon).** **Parte directa.** Fija $R < C$. Sea $p^*(x)$ la entrada que alcanza el máximo, $I(X;Y) = C$, y elige $\epsilon$ pequeño con $R < C - 3\epsilon$.

*El código al azar.* Genera un libro de códigos $\mathcal{C}$ con $M = 2^{nR}$ palabras escribiendo cada símbolo de cada palabra, de manera independiente, con distribución $p^*$. Un libro es una matriz de $M \times n$ símbolos. Alicia y Beto conocen el libro (pero no el mensaje).

*La regla de decodificación.* Beto, al recibir $y^n$, busca un índice $j$ con $(x^n(j), y^n) \in A_\epsilon^{(n)}$. Si hay **exactamente uno**, responde $\hat W = j$; si no hay ninguno o hay varios, declara un error.

*El error promedio.* Se promedia sobre todos los libros posibles y todos los mensajes. Por simetría (las palabras son intercambiables) basta suponer que Alicia envió $W = 1$. Se equivoca Beto en dos casos:

- $E_1$: el par verdadero $(x^n(1), y^n)$ **no** es típico. Por el hecho 1, $P(E_1) < \epsilon$ para $n$ grande.
- $E_2$: **otra** palabra $j \ne 1$ es típica con $y^n$. La palabra $x^n(j)$ es independiente de $x^n(1)$, y por tanto de $y^n$, que solo depende de $x^n(1)$ y del canal. Por el hecho 3, para cada $j \neq 1$, $P \le 2^{-n(I-3\epsilon)}$. Por la cota de la unión sobre las $M - 1 < 2^{nR}$ palabras equivocadas,

$$
P(E_2) \le 2^{nR}\, 2^{-n(C - 3\epsilon)} = 2^{-n(C - R - 3\epsilon)} < \epsilon
$$

para $n$ grande, porque el exponente es positivo.

Entonces el error promedio sobre libros y mensajes cumple $\bar P_e \le 2\epsilon$. Un promedio no puede ser menor que todos sus términos: **existe al menos un libro** $\mathcal{C}^*$ con error promedio sobre mensajes $\le 2\epsilon$. Para obtener la cota por mensaje, se descarta la mitad peor de las palabras de $\mathcal{C}^*$ (por la desigualdad de Markov, a cada palabra restante le toca un error $\le 4\epsilon$), y la tasa pasa de $R$ a $R - 1/n$, que sigue siendo menor que $C$. $\square$

∎

Mira qué hizo la demostración. Los $2^{nR}$ puntos del libro se esparcen al azar por el espacio de las $2^n$ secuencias. Una palabra enviada, tras el canal, se convierte en una «nube» de unas $2^{nH(Y\mid X)}$ salidas probables. Mientras $2^{nR} \cdot 2^{nH(Y\mid X)} \le 2^{nH(Y)}$, es decir, mientras $R \le H(Y) - H(Y\mid X) = I(X;Y)$, las nubes de las distintas palabras casi no se traslapan y Beto sabe de cuál vino. La capacidad es, literalmente, **cuántas nubes caben en el espacio de salidas**.

*Diagrama: **El argumento de empaquetado.** Cada palabra de código (punto) produce, al cruzar el canal, una nube de salidas típicas de tamaño $2^{nH(Y\mid X)}$. El espacio de salidas típicas tiene tamaño $2^{nH(Y)}$. Caben a lo sumo $2^{n(H(Y)-H(Y\mid X))} = 2^{nI(X;Y)}$ nubes disjuntas. Si el código tiene menos palabras que eso ($R<C$) casi no hay traslape; si tiene más, las nubes se pisan y es imposible distinguirlas.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-diagrama-4))

### El inverso, con la desigualdad de Fano

Falta la mitad que cierra la puerta: por encima de $C$ no hay truco. Se necesita una pieza, que acota cuánta incertidumbre puede quedar sobre $X$ conociendo $Y$ cuando el error es pequeño.

**Teorema 10.6** (desigualdad de Fano). Sea $\hat X = g(Y)$ cualquier estimador de $X \in \mathcal{X}$ y $P_e = P(\hat X \ne X)$. Entonces

$$
H(X\mid Y) \le h(P_e) + P_e \log_2(|\mathcal{X}| - 1) \le 1 + P_e \log_2 |\mathcal{X}|.
$$

**Demostración · [Teorema 10.6](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#c10-fano).** Sea $E = \mathbb{1}[\hat X \ne X]$, una función de $(X,\hat X)$. Por la regla de la cadena ([capítulo 2](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html)) se expande $H(E, X\mid Y)$ de dos maneras:

$$
H(E,X\mid Y) = H(X\mid Y) + H(E\mid X, Y) = H(X \mid Y),
$$

porque dados $X$ e $Y$ se conoce $\hat X = g(Y)$ y por tanto $E$. Y también

$$
H(E, X\mid Y) = H(E\mid Y) + H(X \mid E, Y) \le h(P_e) + P(E=0)\cdot 0 + P(E=1)\log_2(|\mathcal{X}|-1).
$$

Con $E=0$, $X = \hat X$ está determinado por $Y$ (entropía 0); con $E=1$, $X$ es uno de los $|\mathcal{X}|-1$ valores distintos de $\hat X$, con entropía a lo sumo el logaritmo de ese número. Igualando las dos expresiones sale la desigualdad.

∎

**Demostración · [Teorema 10.5](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#c10-shannon).** **Parte inversa.** Sea un código $(2^{nR}, n)$ con mensaje $W$ uniforme (así $H(W) = nR$) y error $P_e = P(\hat W \ne W)$. La cadena $W \to X^n \to Y^n \to \hat W$ es de Markov. Por la desigualdad de Fano aplicada a $W$ con $|\mathcal{W}| = 2^{nR}$,

$$
nR = H(W) = I(W;Y^n) + H(W\mid Y^n) \le I(W;Y^n) + 1 + P_e\, nR.
$$

Por la desigualdad del procesamiento de datos ([capítulo 3](https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html)), $I(W;Y^n) \le I(X^n;Y^n)$. Y en un canal sin memoria, esa información mutua se parte en $n$ pedazos:

$$
I(X^n;Y^n) = H(Y^n) - \sum_{i=1}^n H(Y_i \mid X_i) \le \sum_{i=1}^n \bigl(H(Y_i) - H(Y_i\mid X_i)\bigr) = \sum_i I(X_i;Y_i) \le nC.
$$

(La primera igualdad usa $p(y^n\mid x^n) = \prod p(y_i\mid x_i)$; la desigualdad, que la entropía de un vector es a lo sumo la suma de las entropías.) Juntando todo,

$$
nR \le nC + 1 + P_e\, nR \quad\Longrightarrow\quad P_e \;\ge\; 1 - \frac{C}{R} - \frac{1}{nR}.
$$

Si $R > C$, el lado derecho tiende a $1 - C/R > 0$ cuando $n \to \infty$: el error **no se puede acercar a cero**, por inteligente que sea el código o el decodificador. $\square$ (Con un argumento más fino, que se llama inverso fuerte, se prueba que en realidad $P_e \to 1$.)

∎

Un resumen de la historia: el directo usa que la información **cabe** (empaquetado de nubes) y el inverso, que la información **no se crea** al cruzar el canal (procesamiento de datos). Las dos mitades se encuentran en el mismo número, $C = \max I(X;Y)$.

Una observación que reúne los dos límites del curso. Si la fuente del capítulo 4 produce $H$ bits por símbolo y el canal tiene capacidad $C$ bits por uso, y se usa el canal una vez por símbolo, se puede comunicar con error tan pequeño como se quiera **si y solo si** $H < C$. Y la construcción es en dos etapas independientes: comprimir hasta $H$ y luego proteger a tasa menor que $C$. A esto se le llama el **teorema de la separación fuente-canal**: no hace falta diseñar el compresor pensando en el canal ni al revés. Lo que cierra el capítulo 12.

## El canal gaussiano y la fórmula de Shannon-Hartley: C = B log₂(1 + S/N)

Los canales físicos no tienen entradas 0 y 1: tienen voltajes y ondas. El modelo más importante es el **canal gaussiano** (*additive white Gaussian noise*, AWGN, ruido gaussiano blanco aditivo): $Y_i = X_i + Z_i$, con $Z_i \sim \mathcal{N}(0, N)$ independiente en cada uso, y con una restricción de potencia $E[X_i^2] \le S$ (sin ella, se podría enviar un voltaje enorme y distinguir infinitos niveles). Aquí las variables son continuas y la entropía se reemplaza por la **entropía diferencial** (*differential entropy*) $h(X) = -\int f(x)\log_2 f(x)\,dx$. Dos hechos que se usan sin demostrar a fondo: la gaussiana $\mathcal{N}(0,\sigma^2)$ tiene $h = \tfrac12\log_2(2\pi e\,\sigma^2)$, y entre todas las densidades con varianza $\sigma^2$ es la de mayor entropía diferencial (la misma idea que «la uniforme maximiza la entropía discreta», demostrada con KL ≥ 0).

**Teorema 10.7** (capacidad del canal gaussiano)

$$
C = \tfrac12 \log_2\!\left(1 + \frac{S}{N}\right) \text{ bits por uso del canal.}
$$

**Demostración · [Teorema 10.7](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#c10-gauss).** Se mantiene $I(X;Y) = h(Y) - h(Y\mid X)$ (el capítulo 3 con entropía diferencial). Como $Y = X + Z$ con $Z$ independiente de $X$, $h(Y\mid X) = h(Z) = \tfrac12\log_2(2\pi e N)$. La varianza de $Y$ es a lo sumo $S + N$, así que por la propiedad de máxima entropía $h(Y) \le \tfrac12\log_2\bigl(2\pi e(S+N)\bigr)$. Restando,

$$
I(X;Y) \le \tfrac12\log_2\frac{2\pi e(S+N)}{2\pi e N} = \tfrac12\log_2\left(1+\frac{S}{N}\right).
$$

La igualdad se alcanza con $X \sim \mathcal{N}(0,S)$, porque entonces $Y = X+Z$ también es gaussiana con varianza $S+N$.

∎

Para pasar a un medio con ancho de banda $B$ (en Hz) falta una cuenta de Nyquist (1928): una señal limitada a una banda de $B$ Hz se describe por completo con $2B$ muestras por segundo, y entonces el canal se usa $2B$ veces por segundo. Con ruido de densidad $N_0$ (vatios por Hz), la potencia de ruido en la banda es $N = N_0 B$. Multiplicando $\tfrac12\log_2(1+S/N)$ por $2B$ usos por segundo:

$$
\boxed{\,C = B \log_2\!\left(1 + \frac{S}{N}\right)\ \text{bit/s}\,}
$$

Es la **fórmula de Shannon-Hartley**. Hartley había notado en 1928 que la tasa depende del ancho de banda y del número de niveles distinguibles; Shannon (1948, su Teorema 17) le puso el ruido y la demostración. Esta ecuación es el contrato entre la matemática y el cable: dice cuánto vale cada hercio y cada decibelio. La **SNR** (*signal-to-noise ratio*, relación señal-ruido), $S/N$ en la fórmula, es una razón lineal; en decibelios, $\text{SNR}_{\text{dB}} = 10\log_{10}(S/N)$, y 30 dB son 1.000 veces. Unos casos:

| Canal | $B$ | SNR | $C$ |
|---|---|---|---|
| Línea telefónica | 3.100 Hz | 30 dB | 30,9 kbit/s |
| Canal Wi-Fi de 20 MHz | 20 MHz | 30 dB | 199,3 Mbit/s |
| Mismo canal, más ruido | 20 MHz | 10 dB | 69,2 Mbit/s |

La primera fila explica por qué los módems de voz se detuvieron en 33,6 kbit/s (norma V.34) cuando la línea es analógica de punta a punta: el techo de Shannon para esa línea está en unos 30 a 35 kbit/s, y ninguna ingeniería lo pasa. Los 56 kbit/s de los módems V.90 solo fueron posibles en un sentido, porque el proveedor se conectaba con la central por un enlace digital y la línea analógica quedaba reducida a un tramo, con menos ruido.

La fórmula tiene tres lecciones. **Más ancho de banda ayuda linealmente**; **más potencia, solo de forma logarítmica**: cada vez que se duplica $S/N$ se gana apenas 1 bit/s por hercio (3 dB). Y existe un **límite del ruido** a ancho infinito: si $B \to \infty$ con $S/N_0$ fijo, $C \to \frac{S}{N_0}\log_2 e = 1{,}44\,\frac{S}{N_0}$. Escrito con la energía por bit, $E_b = S/R$ y con $R = C$, el mínimo posible es

$$
\frac{E_b}{N_0} \ge \frac{2^{R/B}-1}{R/B} \;\xrightarrow{R/B\to 0}\; \ln 2 = 0{,}693 = -1{,}59\ \text{dB}.
$$

Por debajo de $-1{,}59$ dB de $E_b/N_0$ no se puede comunicar sin errores, con ningún código y a ninguna velocidad. Este número vuelve en el capítulo 12, como la meta de los códigos modernos.

*Diagrama: **Shannon-Hartley.** La capacidad en bits por segundo por hercio, $\log_2(1+S/N)$, contra la SNR en decibelios. Arriba de 10 dB sube casi en línea recta con la escala logarítmica: cada 3 dB (el doble de potencia) se ganan 1 bit/s/Hz, cada 6 dB, 2 bits. Los puntos de las modulaciones sin código (**QPSK**, *quadrature phase-shift keying*, modulación por cambio de fase en cuadratura, y **QAM**, *quadrature amplitude modulation*, modulación de amplitud en cuadratura, con 16, 64 y 256 puntos) quedan unos 9 dB a la derecha de la curva (con un error por símbolo de $10^{-6}$): esa distancia es lo que los códigos del capítulo 12 recuperan. La región sombreada, debajo de la curva, es la única donde se puede comunicar.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-diagrama-5))

> **Laboratorio interactivo: Shannon-Hartley: cambia el ancho de banda y la relación señal-ruido y mira la capacidad, con la frontera que ningún sistema cruza**
>
> Elige el ancho de banda $B$ (de 1 kHz a 160 MHz, escala logarítmica) y la SNR (de −10 a 50 dB). La lectura da la capacidad en bit/s. La curva es $C$ contra la SNR para ese ancho de banda; escribe la velocidad que quieres lograr y se dibuja como línea horizontal. Si la línea queda sobre la curva, ningún código del mundo lo logra con ese $B$ y esa SNR; si queda debajo, el laboratorio calcula la SNR mínima, $2^{R/B}-1$. Prueba los tres casos del capítulo (3.100 Hz y 30 dB: 30,9 kbit/s; 20 MHz y 30 dB: 199,3 Mbit/s; 20 MHz y 10 dB: 69,2 Mbit/s) y comprueba el castigo del logaritmo: sube la SNR de 10 a 30 dB (cien veces más potencia) y la capacidad de un mismo canal solo se multiplica por 2,9, mientras que duplicar $B$ la duplica.
>
> La curva verde es *C* = *B* log₂(1 + *S*/*N*) para el ancho de banda elegido; la curva naranja punteada es la de un ancho de banda doble. La línea horizontal es la velocidad que quieres lograr: todo lo que queda por debajo de la curva verde es alcanzable en teoría (con códigos de bloque muy largos); lo que queda por encima, no lo logra ningún sistema. Cada 3 dB que sube la señal-ruido añaden 1 bit/s por hercio, pero duplicar *B* duplica *C*.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html#10-lab-2

> **En la práctica.** Cuando un enlace dice «hasta 1 Gbit/s» y entrega 400, la fórmula explica la diferencia: la velocidad que ofrece la modulación depende de la relación señal-ruido que el equipo mide en ese momento, y el equipo cambia de modulación (y de tasa de código) en tiempo real para quedarse justo debajo de $C$. Los módems DSL, el Wi-Fi y el 5G hacen esa adaptación cientos de veces por segundo. Para el mundo físico (potencias, decibelios, antenas y cableado) ver [Cómo funciona un telco, capítulo 2](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html).

## La idea clave

Un canal con ruido no es una barrera sino un número: su capacidad $C = \max I(X;Y)$. El directo se demuestra sorteando códigos al azar y decodificando por secuencias típicas (existe una palabra única típica con la salida mientras $R < C$); el inverso, con Fano y el procesamiento de datos (cuando $R > C$ el error no baja de $1 - C/R$). **Todo canal con ruido tiene una capacidad: por debajo de ella se puede comunicar casi sin errores, por encima es imposible.** El teorema promete códigos y no los da. El capítulo 11 empieza a construirlos, con matemática que cabe en una matriz.

## Pruébate

### Pruébate

- **¿Por qué la capacidad del BSC es cero con $p = 1/2$ pero 1 con $p = 1$?**
  Respuesta: Con $p=1/2$ la salida es una moneda independiente de la entrada, $H(Y\mid X) = H(Y) = 1$ y $I = 0$. Con $p = 1$ la salida es la entrada invertida: se conoce $X$ exacto, $h(1) = 0$ y $I = 1$. Lo que cuenta es la incertidumbre del ruido, $h(p)$, no su frecuencia.
- **Un BEC pierde el 30 % de los bits. ¿Cuál es su capacidad y por qué es la intuitiva?**
  Respuesta: $C = 1 - 0{,}3 = 0{,}7$ bits por uso. Llega intacta la fracción 0,7 y el receptor sabe cuáles perdió: no se puede esperar más que esa fracción.
- **¿Por qué repetir cada bit $n$ veces no demuestra el teorema de Shannon?**
  Respuesta: Porque el error baja a costa de que la tasa $1/n$ tienda a cero. El teorema afirma que se puede tener error tan pequeño como se quiera **con tasa fija** menor que $C$, y eso exige codificar bloques de muchos bits juntos.
- **En la demostración con códigos al azar, ¿qué papel juega la cota de la unión?**
  Respuesta: Acota la probabilidad de que alguna de las $2^{nR}-1$ palabras equivocadas sea típica con la salida por la suma de las probabilidades, cada una $\le 2^{-n(I-3\epsilon)}$. La suma es chica mientras $R < I - 3\epsilon$.
- **¿Qué dice la cota $P_e \ge 1 - C/R - 1/(nR)$ para $R = 2C$?**
  Respuesta: Que $P_e \ge 1/2 - 1/(nR)$: el error no baja de aproximadamente el 50 %, con cualquier código y por largo que sea el bloque.
- **Un canal de 10 MHz tiene SNR de 20 dB. ¿Cuál es su capacidad y qué SNR haría falta para 100 Mbit/s?**
  Respuesta: $20$ dB son 100 veces: $C = 10^7\log_2 101 = 66{,}6$ Mbit/s. Para 100 Mbit/s: $2^{10}-1 = 1.023$, unos 30,1 dB.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la capacidad de un canal con retroalimentación (*feedback*) y por qué, en un canal discreto sin memoria, no aumenta aunque Alicia sepa lo que Beto recibió?
   Pista: busca «feedback does not increase capacity discrete memoryless channel».
2. ¿Qué es el canal de Z (*Z-channel*) y por qué su entrada óptima no es uniforme?
   Pista: busca «Z-channel capacity optimal input distribution».
3. ¿Qué es el algoritmo de Blahut-Arimoto y para qué sirve?
   Pista: busca «Blahut Arimoto capacity algorithm».
4. ¿Qué dice el teorema de codificación fuente-canal con canales que no son ergódicos o con muchos usuarios?
   Pista: busca «source-channel separation theorem fails multiuser».
5. ¿Qué es el llenado de agua (*water-filling*) y cómo reparte la potencia un canal con ruido de distinta intensidad por frecuencia?
   Pista: busca «water-filling capacity parallel Gaussian channels».

## Para saber más

### Para saber más

- [Shannon (1948): A Mathematical Theory of Communication](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) · el artículo original, con el teorema de canal y el de Shannon-Hartley, en inglés
- [MacKay: Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/book.html) · los capítulos 9 y 10 tratan el canal ruidoso y su demostración, libro gratuito en inglés
- [Cover y Thomas: Elements of Information Theory](https://www.wiley.com/en-us/Elements+of+Information+Theory%2C+2nd+Edition-p-9780471748823) · los capítulos 7 y 9 tienen las demostraciones de este capítulo, en inglés
- [Cómo funciona un telco: señales, bits y medios](https://aaramirez.github.io/telco/02-senales-bits-y-medios.html) · el mundo físico detrás de B y de la SNR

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

---

# Códigos modernos: LDPC, turbo y polares, a un paso de la capacidad

*Los códigos del capítulo 11 corrigen pocos errores y desperdician paridad: el compresor v5 llegó bien a un canal limpio, pero a un costo de bits que Shannon dice que sobra. Durante cuarenta y cinco años nadie logró un código práctico cerca de la capacidad, hasta que en 1993 un grupo de ingenieros bretones lo consiguió con una idea imprevista: decodificar iterando, pasándose probabilidades. Este capítulo sigue esa historia, de Viterbi a los turbo, de Gallager a los **LDPC** (*low-density parity-check*, de verificación de paridad de baja densidad) y de Arıkan a los polares, y cierra el curso con el compresor y el código funcionando juntos: los dos límites de Shannon en un mismo sistema.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Códigos convolucionales y el algoritmo de Viterbi

Los códigos de bloque del capítulo 11 parten el mensaje en trozos y codifican cada uno por separado. Los **convolucionales** (*convolutional codes*, Peter Elias, 1955) trabajan como un flujo: el codificador es un registro de desplazamiento con memoria, y cada bit que sale depende del bit que entra y de los últimos que entraron. Es el mismo tipo de circuito que el CRC (*cyclic redundancy check*, del capítulo 11), pero que emite varios bits por cada bit de entrada.

El ejemplo clásico tiene **tasa** $1/2$ y una memoria de dos bits. Al entrar el bit $u$, con los dos anteriores $a$ y $b$ en el registro, salen dos bits: $u\oplus a\oplus b$ y $u\oplus b$. Se resume con los **generadores** $111$ y $101$, que en octal son $7$ y $5$. El **estado** del codificador es el par $(a,b)$: cuatro estados posibles. Para que el decodificador sepa dónde termina, se mandan al final dos ceros de cierre que devuelven el registro al estado $00$.

*Diagrama: **Un codificador convolucional.** El bit $u$ entra a un registro de dos celdas ($a$ y $b$). Dos compuertas XOR (suma módulo 2) forman las dos salidas, $u\oplus a\oplus b$ y $u\oplus b$: por cada bit de entrada salen dos, y la tasa es 1/2. Lo que sigue depende solo del estado $(a,b)$ y del bit que entra.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-diagrama-1))

Un mensaje es un camino por los estados. La figura siguiente despliega el tiempo hacia la derecha: es el **trellis** (*trellis*, enrejado). En cada columna hay los cuatro estados; de cada uno salen dos ramas, una por cada valor de $u$, rotuladas con el par de bits que emiten. Con el mensaje `1011` y los dos ceros de cierre, la palabra de código es `11 10 00 01 01 11`.

Decodificar es encontrar, entre todos los caminos que empiezan y terminan en $00$, el que emite la palabra más parecida a la recibida. Son $2^k$ caminos, demasiados para probar uno por uno. Andrew Viterbi (1967) vio que no hace falta, porque el problema tiene **subestructura óptima**: si el mejor camino que llega al estado $s$ en el instante $t$ pasa antes por $s'$, entonces su tramo hasta $s'$ tiene que ser el mejor camino que llega a $s'$ (si hubiera uno mejor, se cambiaría el tramo y se mejoraría el total). Entonces en cada nodo basta recordar **un solo camino**, el **sobreviviente** (*survivor*).

**Teorema 12.1** (el algoritmo de Viterbi es el decodificador de máxima verosimilitud). Sea un código convolucional con $2^{m}$ estados y un mensaje de $T$ pasos. El algoritmo de Viterbi, que en cada nodo conserva la rama de menor costo acumulado, encuentra el camino de menor distancia de Hamming a lo recibido (el de máxima verosimilitud en un canal binario simétrico con $p<1/2$) con $O(T\cdot 2^{m})$ operaciones.

**Demostración · [Teorema 12.1](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#c12-viterbi).** En un BSC con $p<1/2$, la probabilidad de recibir $y$ habiendo enviado $x$ es $p^{d}(1-p)^{n-d}$ con $d = d(x,y)$, y decrece con $d$: el camino más verosímil es el de menor distancia. Sea $M_t(s)$ el costo mínimo, sobre todos los caminos que llegan al estado $s$ en el instante $t$, de la suma de las distancias ramas-a-recibido. Un camino a $(t,s)$ es un camino a $(t-1,s')$ más la rama $s'\to s$, y el costo de la rama no depende del pasado, así que

$$
M_t(s) = \min_{s' \to s}\bigl(M_{t-1}(s') + c_t(s'\to s)\bigr),
$$

donde $c_t$ es la distancia entre el par que emite la rama y el par recibido en el paso $t$. Esta recurrencia calcula $M_T(00)$, y anotando de dónde vino el mínimo en cada nodo se recupera el camino. Cada nodo mira sus 2 ramas de entrada y hay $2^m$ nodos por columna: $O(2^m)$ por paso.

∎

El trabajo pasa de crecer como $2^{T}$ a crecer como $T$. El precio es la memoria del código: con $m$ bits de memoria los estados son $2^m$. El estándar NASA/**CCSDS** (*Consultative Committee for Space Data Systems*) tiene $m=6$ (64 estados) y generadores $171$ y $133$ en octal.

*Diagrama: **El trellis con el mensaje del texto.** Se envió `11 10 00 01 01 11` (el camino verde, el mensaje `1011` y dos ceros) y llegó `11 00 00 00 01 11`, con dos bits volteados. Cada nodo muestra el costo del mejor camino que llega a él. El camino correcto termina en 00 con costo 2, los dos bits dañados, y ningún otro camino que termine en 00 cuesta tan poco: Viterbi recupera el mensaje.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-diagrama-2))

¿Cuántos errores corrige? La **distancia libre** $d_{\text{free}}$ es la menor distancia entre dos caminos que divergen y vuelven a unirse, y hace el papel de la distancia mínima: para el código $(7,5)$ es 5, así que **corrige cualquier pareja de errores**, pero no siempre una ráfaga de tres. Si el demodulador entrega, en vez de 0 y 1, un número que dice cuán seguro está (una **decisión blanda**, *soft decision*), el costo de cada rama deja de ser la distancia de Hamming y pasa a ser la distancia euclidiana, y la ganancia es de unos 2 dB sobre la decisión dura: mucho, a costo casi nulo. Esa idea, mantener números y no decisiones, es la semilla de todo lo que sigue.

> **Laboratorio interactivo: Viterbi en un trellis: envía una secuencia con errores y mira el camino de menor costo que elige el decodificador**
>
> Escribe un mensaje de hasta 8 bits (el codificador agrega dos ceros de cierre). La fila de arriba es lo enviado; la de abajo, lo recibido: pulsa cualquier bit recibido para voltearlo. Con «Paso» el decodificador avanza una columna: en cada nodo calcula el costo de las dos ramas que llegan y conserva la menor (en trazo grueso; la descartada, punteada). Al terminar, el camino verde es el que traza hacia atrás desde el estado 00. Prueba: sin errores el costo es 0; con dos errores se corrigen siempre; con «Tres errores seguidos» a veces se equivoca, porque la distancia libre del código es 5 y una ráfaga de tres puede parecerse más a otro mensaje que al enviado.
>
> El código es el convolucional de tasa 1/2 y tres bits de memoria efectiva (generadores 7 y 5 en octal): al entrar el bit *u*, con los dos bits anteriores *a* y *b*, emite (*u*⊕*a*⊕*b*, *u*⊕*b*). El estado es (*a*, *b*). El costo de una rama es la distancia de Hamming entre lo que emitiría y lo que se recibió; el costo de un nodo es el menor costo entre las ramas que llegan. El camino elegido empieza y termina en el estado 00. Su distancia libre es 5: corrige cualquier pareja de errores, pero no cualquier ráfaga de tres.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-lab-1

Viterbi es una de las ideas más reutilizadas de la computación. Los módems, los teléfonos móviles de segunda generación, las sondas espaciales y las redes locales inalámbricas lo usaron durante décadas. Y la misma recurrencia, con otra función de costo, reconoce palabras en un audio (modelos ocultos de Markov), etiqueta las partes de una oración o alinea secuencias de ADN.

## Los códigos turbo (1993): la sorpresa de quedar a 0,5 dB del límite

En 1993, en el congreso de comunicaciones **ICC** (*International Conference on Communications*, conferencia internacional de comunicaciones) de Ginebra, Claude Berrou, Alain Glavieux y Punya Thitimajshima (Escuela Nacional Superior de Telecomunicaciones de Bretaña) presentaron «*Near Shannon limit error-correcting coding and decoding: turbo-codes*». Anunciaron una tasa $1/2$ con un error de $10^{-5}$ por bit a una $E_b/N_0$ de unos 0,7 dB (la **relación energía por bit a densidad de ruido**, *energy per bit to noise power spectral density*: cuánta energía se gasta por cada bit de mensaje frente al ruido del canal): a **medio decibelio** del límite de Shannon para esa tasa (0,19 dB), un resultado que nadie creía posible con una complejidad así. El resultado fue recibido con escepticismo hasta que otros grupos lo reprodujeron. Hasta entonces, los mejores códigos prácticos (un convolucional con Reed-Solomon) quedaban a unos 2 o 3 dB.

La idea es mezclar tres ingredientes simples. **Dos codificadores convolucionales pequeños** (recursivos y sistemáticos) y un **intercalador** (*interleaver*) $\pi$ entre ellos: el mensaje $u$ se manda tal cual, el primer codificador produce la paridad 1 a partir de $u$, y el segundo produce la paridad 2 a partir de $u$ **barajado** por $\pi$. Salen tres bits por cada bit de mensaje (tasa 1/3, o 1/2 si se omiten algunos).

*Diagrama: **Un código turbo.** Arriba, el codificador: dos codificadores convolucionales y el intercalador $\pi$ que baraja el mensaje antes del segundo. Abajo, el decodificador: dos decodificadores de entrada y salida blandas, cada uno con su paridad, que se pasan uno al otro lo que aprendieron (información extrínseca) a través de $\pi$ y de su inverso. Repetir el intercambio varias veces es la razón del nombre: como el motor turbo, la salida alimenta la entrada.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-diagrama-3))

La **decodificación iterativa** es lo realmente nuevo. Cada decodificador, una variante de Viterbi que entrega **probabilidades** por bit y no un camino (el algoritmo BCJR, de Bahl, Cocke, Jelinek y Raviv, 1974), mira solo su paridad. Pero se pasan lo que cada uno aprendió **sin contar lo que ya sabía el otro** (la información **extrínseca**): un bit dudoso para el decodificador 1 puede ser claro para el 2, porque en su orden barajado los bits vecinos son otros. Tras 6 a 10 vueltas el sistema converge. La intuición del intercalador: una palabra de código de peso bajo (la que hace fallar a un código) es poco probable en los dos codificadores a la vez, porque lo que se ve cercano en un orden queda lejano en el otro.

Los turbo se estandarizaron en la telefonía móvil de tercera y cuarta generación (**UMTS**, *Universal Mobile Telecommunications System*, y **LTE**, *Long Term Evolution*), en comunicaciones por satélite y en la NASA para el espacio profundo. Y su impacto más profundo fue conceptual: **un código sencillo, decodificado con probabilidades que se intercambian, llega cerca de la capacidad**. Pronto alguien recordó que esa idea ya estaba escrita desde 1962.

## Códigos LDPC (Gallager, 1962): matrices de control dispersas y grafos de Tanner

Robert Gallager, en su tesis del MIT (publicada en 1962 en *IRE Transactions on Information Theory* y como libro en 1963), propuso códigos lineales con una matriz de control $H$ **dispersa** (la «baja densidad» del nombre): casi todos sus elementos son cero. En el código **regular** $(d_v, d_c)$, cada columna (cada bit) tiene $d_v$ unos y cada fila (cada ecuación de paridad) tiene $d_c$. Para $d_v = 3$ y $d_c = 6$ se obtiene tasa $1 - d_v/d_c = 1/2$ (o algo más, si las filas no son independientes). Gallager demostró que, con $H$ escogida al azar, la distancia mínima crece linealmente con $n$, y propuso un decodificador iterativo simple. Pero los computadores de 1962 no podían correrlo con bloques largos, y el trabajo quedó olvidado durante más de treinta años, hasta que David MacKay y Radford Neal lo redescubrieron (1995-1996) con los turbo recién publicados.

Una matriz dispersa se ve mejor como un **grafo bipartito**, el **grafo de Tanner** (*Tanner graph*, de Michael Tanner, 1981). A la izquierda, un **nodo de variable** por cada columna (cada bit); a la derecha, un **nodo de control** por cada fila (cada ecuación). Se une el bit $j$ con la ecuación $i$ si $H_{ij} = 1$. Una palabra es válida si, en cada nodo de control, los bits vecinos suman cero módulo 2.

*Diagrama: **Un grafo de Tanner pequeño.** Doce bits (círculos) y nueve ecuaciones (cuadros); cada bit participa en tres ecuaciones y cada ecuación vigila cuatro bits. A la derecha, la misma estructura como matriz $H$ de $9\times12$. Se resaltan el bit $v_1$ y la ecuación $c_1$: los vecinos de uno son las ecuaciones del otro. Son pocas aristas, y esa dispersión es lo que permite decodificar con mensajes locales.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-diagrama-4))

¿Qué tiene de bueno que sea dispersa? Tres cosas. La **distancia** es grande con matrices al azar (lo demostró Gallager). La **decodificación** es barata: cada iteración cuesta proporcional al número de aristas, que crece como $n$ (con una densa sería $n^2$). Y se pueden **diseñar** distribuciones de grados de los nodos para acercarse a la capacidad: en 2001, Chung, Forney, Richardson y Urbanke mostraron LDPC **irregulares** (con bits de grados distintos) cuyo umbral queda a 0,0045 dB del límite de Shannon del canal gaussiano, con bloques que tienden a infinito.

El caso más simple de decodificar es el canal de borrado del capítulo 10. Si en una ecuación solo falta **un** bit (todos los demás llegaron), su valor es la suma de los demás: se recupera y se **borra** de las demás ecuaciones, lo que a su vez deja a otras con un solo bit desconocido. Es el **algoritmo de pelado** (*peeling*) y corrige borrados con la complejidad de recorrer las aristas una vez. Para el canal con ruido hace falta algo más fino.

## Decodificación por propagación de creencias: mensajes entre nodos de variable y de control

La **propagación de creencias** (*belief propagation*, BP; en su forma sobre este grafo, **suma-producto**) es el decodificador de los LDPC. Cada nodo recibe mensajes de sus vecinos, calcula con ellos un mensaje nuevo y lo manda. Los mensajes son **logaritmos de verosimilitud** (*log-likelihood ratios*, LLR): para un bit $x$,

$$
L(x) = \ln\frac{P(x=0)}{P(x=1)},
$$

positivo si «parece un 0», negativo si «parece un 1», y de tamaño igual a la seguridad. Un bit que llega del canal con probabilidad de error $p$ trae $L = \pm\ln\frac{1-p}{p}$.

Hay dos reglas, una para cada tipo de nodo.

**Nodo de variable $v$ → nodo de control $c$.** El bit le dice a la ecuación lo que cree, con todo lo que sabe **menos lo que le dijo esa misma ecuación**: la suma de lo que trae del canal y de lo que le dicen sus otras ecuaciones (pruebas independientes, y en logaritmos las evidencias independientes se suman):

$$
m_{v\to c} = L_{\text{canal}}(v) + \sum_{c' \ne c} m_{c'\to v}.
$$

**Nodo de control $c$ → nodo de variable $v$.** La ecuación dice: «los demás bits de la ecuación suman $s$; entonces $v$ debe valer lo que haga falta para que la suma total sea cero». Hay que calcular la probabilidad de que la suma (XOR) de varios bits independientes sea 0.

**Teorema 12.2** (la regla de la tangente hiperbólica). Sean $x_1,\ldots,x_k$ bits independientes con logaritmos de verosimilitud $L_1,\ldots,L_k$. El logaritmo de verosimilitud de $s = x_1\oplus\cdots\oplus x_k$ es

$$
L(s) = 2\,\operatorname{atanh}\!\Bigl(\prod_{i=1}^{k}\tanh\frac{L_i}{2}\Bigr).
$$

**Demostración · [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#c12-tanh).** Para un bit con $L = \ln(P_0/P_1)$ y $P_0 + P_1 = 1$, el valor esperado de $(-1)^x$ es $P_0 - P_1 = \dfrac{e^{L}-1}{e^{L}+1} = \tanh\dfrac{L}{2}$. Como $(-1)^{s} = \prod_i (-1)^{x_i}$ y los bits son independientes, el valor esperado de un producto es el producto de los valores esperados: $E[(-1)^s] = \prod_i \tanh(L_i/2) =: \mu$. Entonces $P(s=0) - P(s=1) = \mu$, de donde $P(s=0) = (1+\mu)/2$ y $P(s=1) = (1-\mu)/2$, y

$$
L(s) = \ln\frac{1+\mu}{1-\mu} = 2\operatorname{atanh}\mu. \qquad\square
$$

∎

Con el resultado, el mensaje de la ecuación a un bit es el LLR de la suma de **los otros** bits: $m_{c\to v} = 2\operatorname{atanh}\prod_{v'\ne v}\tanh\frac{m_{v'\to c}}{2}$. Si $L(s)$ dice «la suma de los otros es 0», el bit $v$ debería ser 0 para que cuadre; si dice «1», debería ser 1. En cada iteración todos los nodos de variable mandan y luego todos los de control mandan. Después de cada vuelta, la **creencia** total de un bit es $L_{\text{canal}} + \sum_{c} m_{c\to v}$; se decide $0$ si es positiva, y se detiene el algoritmo cuando todas las ecuaciones se cumplen.

Un detalle decisivo: el mensaje que sale por una arista **excluye** lo que entró por ella. Sin esa regla, la información daría vueltas y se contaría varias veces. Con ella, en un grafo **sin ciclos** (un árbol) el resultado es exacto: la creencia es la verdadera probabilidad posterior del bit. Los grafos reales tienen ciclos, así que el resultado es aproximado, y lo sorprendente es que funciona. Cuanto más largos los ciclos (más «anchura de cintura», *girth*), mejor, y cuanto más larga la palabra, menos ciclos cortos hay.

> **Laboratorio interactivo: Propagación de creencias en un grafo de Tanner: avanza iteración por iteración y mira cómo los bits dudosos se corrigen**
>
> El grafo es el de la figura: 12 bits y 9 ecuaciones, enviada la palabra de ceros. Pulsa los bits de la fila de arriba para dañarlos (volteado o borrado «?»), o usa los botones de casos, y pulsa «Una iteración». Sobre cada bit verás su creencia (positiva: «0»; negativa: «1») y cada ecuación se pinta de verde si su paridad se cumple y de naranja si no. Las aristas muestran el mensaje de la ecuación al bit: verde dice «0», naranja dice «1», y el grosor es la seguridad. Con uno o dos errores el decodificador converge en una o dos vueltas (prueba los 66 pares posibles); con tres borrados y un error suele converger. Con tres errores este código de distancia mínima 6 no garantiza una respuesta única, y a veces la propagación no converge o termina en otra palabra. Baja la «confianza del canal» a $p=0{,}4$ y mira cómo la corrección tarda más iteraciones.
>
> Es un código (3,4)-regular (cada bit en 3 ecuaciones, cada ecuación con 4 bits) de 12 bits (en realidad un código (12, 3, 6): tres bits de mensaje y distancia mínima 6), construido con los 9 puntos y las 12 rectas del plano afín sobre el campo de 3 elementos; su grafo no tiene ciclos de largo 4. Se envía la palabra de ceros (basta por simetría). La creencia de un bit es su logaritmo de verosimilitud: positiva dice «0», negativa «1», y su tamaño es la seguridad. En cada iteración, cada ecuación le dice a cada uno de sus bits qué valor debería tener según los *otros* tres (arista verde: «yo digo 0»; naranja: «yo digo 1»; el grosor es la seguridad), y cada bit suma lo que le dicen sus tres ecuaciones a lo que ya trae del canal. Con la palabra de ceros, un bit decidido «1» es un error.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-lab-2

### Práctica (en la terminal): Construye un LDPC de Gallager con NumPy y decodifica con cambio de bits y con propagación de creencias

Vas a ejecutar `ldpc.py`, que crea una matriz $H$ de Gallager $(3,6)$ de 504 columnas con semilla 42, codifica bits al azar con eliminación gaussiana sobre $\mathbb{F}_2$ y los decodifica de dos maneras: el **cambio de bits** de Gallager (decisiones duras: voltea los bits en más ecuaciones fallidas que satisfechas) y la **suma-producto** de esta sección. Necesita NumPy, que ya está en el entorno virtual `informacion` desde el capítulo 8. Guárdalo como `ldpc.py`:

```
"""ldpc.py (capítulo 12, opcional): un código LDPC de Gallager y su decodificación con NumPy.

Construye una matriz de control dispersa H (cada columna con dv unos, cada fila con dc), codifica
bits al azar, los manda por un canal con ruido gaussiano (modulación BPSK: cada bit es +1 o −1) y los decodifica de dos
maneras: cambio de bits (decisiones duras) y propagación de creencias (suma-producto, con probabilidades).

Uso:
    python ldpc.py                 # n = 504, (3,6), curva de error contra Eb/N0
    python ldpc.py 1008 40         # n = 1008 y 40 tramas por punto
Necesita numpy (pip install numpy).
"""
import sys
import numpy as np

def gallager(n: int, dv: int = 3, dc: int = 6, semilla: int = 42) -> np.ndarray:
    """Matriz de control H de Gallager (1962): dv bloques de n/dc filas; el primero tiene unos
    consecutivos y los demás son permutaciones de columnas de ese."""
    rng = np.random.default_rng(semilla)
    filas = n // dc
    bloque = np.zeros((filas, n), dtype=np.uint8)
    for i in range(filas):
        bloque[i, i * dc:(i + 1) * dc] = 1
    partes = [bloque] + [bloque[:, rng.permutation(n)] for _ in range(dv - 1)]
    return np.vstack(partes)

def forma_reducida(H: np.ndarray):
    """Eliminación gaussiana sobre GF(2) (forma escalonada reducida). Devuelve (R, pivotes):
    R son las filas independientes y pivotes[i] es la columna de la fila i; cada bit pivote
    queda como suma de los bits no pivote, que es justo lo que necesita el codificador."""
    R = H.copy() % 2
    m, n = R.shape
    pivotes, fila = [], 0
    for c in range(n):
        if fila == m:
            break
        sel = np.nonzero(R[fila:, c])[0]
        if sel.size == 0:
            continue
        R[[fila, fila + sel[0]]] = R[[fila + sel[0], fila]]
        for f in np.nonzero(R[:, c])[0]:
            if f != fila:
                R[f] ^= R[fila]
        pivotes.append(c)
        fila += 1
    return R[:fila], pivotes

class CodigoLDPC:
    def __init__(self, n: int = 504, dv: int = 3, dc: int = 6, semilla: int = 42):
        self.H = gallager(n, dv, dc, semilla)
        self.n = n
        self.R, self.pivotes = forma_reducida(self.H)
        self.rango = len(self.pivotes)
        self.libres = [c for c in range(n) if c not in set(self.pivotes)]
        self.k = n - self.rango
        self.tasa = self.k / n

    def codificar(self, info: np.ndarray) -> np.ndarray:
        """info: k bits. Los bits libres llevan la información; los pivotes, la paridad."""
        palabra = np.zeros(self.n, dtype=np.uint8)
        palabra[self.libres] = info
        palabra[self.pivotes] = (self.R[:, self.libres].astype(int) @ info.astype(int)) % 2
        return palabra

    def sindrome(self, bits: np.ndarray) -> np.ndarray:
        return (self.H.astype(int) @ bits.astype(int)) % 2

    # --- decodificación dura: cambio de bits (Gallager, algoritmo A de decisión por mayoría) ---
    def cambio_de_bits(self, bits: np.ndarray, iteraciones: int = 50) -> np.ndarray:
        bits = bits.copy()
        H = self.H.astype(int)
        for _ in range(iteraciones):
            s = (H @ bits) % 2
            if not s.any():
                break
            malas = H.T @ s  # a cuántas de sus ecuaciones está insatisfecho cada bit
            cambiar = 2 * malas > H.sum(axis=0)  # la mayoría de sus ecuaciones dicen que está mal
            if not cambiar.any():
                break
            bits[cambiar] ^= 1
        return bits

    # --- decodificación blanda: propagación de creencias (suma-producto) ---
    def suma_producto(self, llr: np.ndarray, iteraciones: int = 50) -> np.ndarray:
        """llr[v] = log P(bit=0)/P(bit=1) que da el canal. Devuelve los bits decididos."""
        H = self.H.astype(bool)
        m, n = H.shape
        r = np.zeros((m, n))  # mensajes de los nodos de control a los de variable
        for _ in range(iteraciones):
            total = llr + r.sum(axis=0)
            if not ((H @ (total < 0).astype(int)) % 2).any():
                break
            q = np.where(H, total[None, :] - r, 0.0)  # mensaje de variable a control (sin eco)
            t = np.where(H, np.tanh(np.clip(q, -30, 30) / 2), 1.0)
            prod = t.prod(axis=1, keepdims=True)
            with np.errstate(divide="ignore", invalid="ignore"):
                otros = np.where(H, prod / np.where(t == 0, 1e-12, t), 0.0)
            r = np.where(H, 2 * np.arctanh(np.clip(otros, -0.999999, 0.999999)), 0.0)
        return ((llr + r.sum(axis=0)) < 0).astype(np.uint8)

def ber_curva(codigo, ebn0_db_lista, tramas: int = 20, semilla: int = 42):
    rng = np.random.default_rng(semilla)
    filas = []
    for ebn0_db in ebn0_db_lista:
        ebn0 = 10 ** (ebn0_db / 10)
        sigma = np.sqrt(1 / (2 * codigo.tasa * ebn0))  # BPSK de energía 1 por bit transmitido
        sin, blando = 0, 0
        for _ in range(tramas):
            info = rng.integers(0, 2, codigo.k, dtype=np.uint8)
            palabra = codigo.codificar(info)
            x = 1 - 2.0 * palabra  # 0 -> +1, 1 -> -1
            y = x + sigma * rng.standard_normal(codigo.n)
            duras = (y < 0).astype(np.uint8)
            sin += int((duras != palabra).sum())
            blando += int((codigo.suma_producto(2 * y / sigma**2) != palabra).sum())
        bits = tramas * codigo.n
        filas.append((ebn0_db, sin / bits, blando / bits))
    return filas

def demo_bsc(codigo, probabilidades, tramas: int = 20, semilla: int = 42):
    """Canal binario simétrico: el cambio de bits (decisiones duras) contra las creencias (con LLR)."""
    rng = np.random.default_rng(semilla)
    print("\n  p       errores del canal   tras cambio de bits   tras propagación de creencias")
    for p in probabilidades:
        a = b = c = 0
        for _ in range(tramas):
            palabra = codigo.codificar(rng.integers(0, 2, codigo.k, dtype=np.uint8))
            y = palabra ^ (rng.random(codigo.n) < p).astype(np.uint8)
            llr = (1 - 2.0 * y) * np.log((1 - p) / p)
            a += int((y != palabra).sum())
            b += int((codigo.cambio_de_bits(y) != palabra).sum())
            c += int((codigo.suma_producto(llr) != palabra).sum())
        bits = tramas * codigo.n
        print(f"  {p:<6}  {a / bits:.5f}             {b / bits:.5f}               {c / bits:.5f}")

if __name__ == "__main__":
    n = int(sys.argv[1]) if len(sys.argv) > 1 else 504
    tramas = int(sys.argv[2]) if len(sys.argv) > 2 else 20
    c = CodigoLDPC(n)
    print(f"LDPC (3,6) con n = {n}: rango de H = {c.rango}, k = {c.k}, tasa = {c.tasa:.3f}")
    prueba = np.random.default_rng(1).integers(0, 2, c.k, dtype=np.uint8)
    assert not c.sindrome(c.codificar(prueba)).any(), "la palabra codificada debe cumplir H·c = 0"
    print(f"capacidad del BSC con p = 0,05: {1 - (-0.05 * np.log2(0.05) - 0.95 * np.log2(0.95)):.3f} (la tasa del código es {c.tasa:.3f})")
    demo_bsc(c, [0.01, 0.02, 0.05, 0.08], tramas)
    print("\n  Eb/N0 (dB)   error en el canal   tras propagación de creencias")
    for ebn0, a, d in ber_curva(c, [1.0, 1.5, 2.0, 2.5, 3.0], tramas):
        print(f"    {ebn0:4.1f}         {a:.5f}             {d:.5f}")
```

Actívalo y ejecútalo (tarda unos 20 segundos):

```
# Windows
cd $HOME\informacion
.venv\Scripts\activate
python ldpc.py

# macOS y Linux
cd ~/informacion
source .venv/bin/activate
python3 ldpc.py
```

**Qué observar:** el código tiene $k = 254$ bits de mensaje en $n = 504$: tasa 0,504. En un canal binario simétrico, el cambio de bits corrige con $p = 0{,}01$ (el error baja de 0,0102 a 0,0021) y falla con $p = 0{,}02$ (baja a 0,135, y con 0,05 se vuelve basura, 0,498: cambia demasiados bits a la vez). La propagación de creencias, en cambio, corrige **todo** con $p = 0{,}01$, $0{,}02$ y $0{,}05$ (error 0): con $p=0{,}05$ la capacidad es 0,714, mucho mayor que la tasa 0,504 del código. Con $p = 0{,}08$ empieza a fallar (error 0,032): el umbral teórico de BP para los códigos (3,6) en un canal binario simétrico es 0,084, mientras que el límite de Shannon a tasa 1/2 es $p = 0{,}11$ (el $h(0{,}11) = 0{,}5$ del capítulo 2). En el canal gaussiano, el error por bit a $E_b/N_0 = 2$ dB es 0,0044 y a 2,5 dB y más, 0 en las 20 tramas simuladas. Las cifras pueden variar un poco con otras semillas y tramas.

## Códigos polares (Arıkan, 2009): la polarización del canal y la primera construcción que alcanza la capacidad

Turbo y LDPC se acercan a la capacidad pero se diseñan y se miden con simulaciones. En 2009, Erdal Arıkan, en la Universidad de Bilkent (Turquía), publicó la primera construcción de códigos con **demostración** de que alcanza la capacidad de cualquier canal binario simétrico (*Channel polarization*, IEEE Transactions on Information Theory, 55(7)). La idea es **polarizar**: transformar $N$ copias de un canal mediocre en $N$ canales sintéticos de los cuales casi todos son **perfectos** o **inútiles**. Entonces se manda un bit de mensaje por cada canal perfecto y un cero conocido (un bit **congelado**, *frozen*) por cada inútil.

La transformación básica combina dos usos del canal $W$ con una compuerta XOR: se envían $u_1\oplus u_2$ y $u_2$. De ahí salen dos canales sintéticos: $W^{-}$, que estima $u_1$ sin conocer $u_2$ (peor que $W$) y $W^{+}$, que estima $u_2$ **conociendo** $u_1$ (mejor que $W$). Para un canal de borrado con probabilidad $\varepsilon$ las cuentas son exactas:

- $W^{-}$ es un canal de borrado con probabilidad $2\varepsilon - \varepsilon^{2}$: se pierde $u_1$ si falla cualquiera de las dos entradas.
- $W^{+}$ es un canal de borrado con probabilidad $\varepsilon^{2}$: se pierde $u_2$ solo si fallan las dos.

Y la capacidad se **conserva**: $(1-(2\varepsilon-\varepsilon^2)) + (1-\varepsilon^2) = 2(1-\varepsilon)$. Se gana de un lado lo que se pierde del otro. Repetir la operación sobre cada canal $n$ veces da $N = 2^n$ canales, cuyas capacidades se reparten hacia los extremos. Es la **transformada de Arıkan** $x = u\,F^{\otimes n}$, con $F = \begin{pmatrix}1&0\\1&1\end{pmatrix}$, una mariposa de $n$ etapas de XOR (la misma estructura que la transformada rápida de Fourier).

*Diagrama: **Polarización con $N = 8$.** A la izquierda, la mariposa de tres etapas que calcula $x = uF^{\otimes 3}$. A la derecha, la capacidad de cada uno de los ocho canales sintéticos cuando el canal original es un borrado con $\varepsilon = 1/2$ (capacidad 0,5): van de 0,004 a 0,996, y su suma es exactamente $8\cdot 0{,}5 = 4$. Los cuatro mejores (verdes: posiciones 4, 6, 7 y 8) llevan el mensaje; los otros cuatro se congelan en 0.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-diagrama-5))

**Teorema 12.3** (polarización (Arıkan, 2009)). Para todo canal binario simétrico $W$ de capacidad $C$ y todo $\delta>0$, la fracción de los $N = 2^n$ canales sintéticos con capacidad mayor que $1-\delta$ tiende a $C$ cuando $n\to\infty$, y la de los de capacidad menor que $\delta$ tiende a $1-C$.

La demostración completa es larga, pero su espina cabe en un párrafo. Si se elige uno de los $N$ canales al azar (lanzando una moneda en cada etapa para decidir $W^{-}$ o $W^{+}$), su capacidad $I_n$ es una **martingala** acotada entre 0 y 1: en promedio no cambia, porque $\tfrac12\bigl(I(W^-) + I(W^+)\bigr) = I(W)$. Toda martingala acotada **converge**, y como $I(W^{-}) < I(W) < I(W^{+})$ salvo que $I(W)$ valga 0 o 1, solo puede quedar quieta en esos dos valores. Entonces $I_n \to I_\infty\in\{0,1\}$, y como el promedio se conserva, $P(I_\infty = 1) = C$.

La **decodificación por cancelación sucesiva** (*successive cancellation*) decide $u_1$, luego $u_2$ usando lo decidido, y así hasta $u_N$, con un costo de $O(N\log N)$: los bits congelados se conocen y no se decide nada. Con bloques cortos o moderados hace falta algo más: la **decodificación por lista asistida por CRC** de Tal y Vardy (2011-2015), que sigue varias hipótesis a la vez y elige la que cumple un CRC del capítulo 11.

### Práctica (en la terminal): Mira la polarización de un canal de borrado con Python

Vas a calcular, con la recurrencia exacta $\varepsilon \mapsto (2\varepsilon-\varepsilon^2,\ \varepsilon^2)$, las capacidades de los canales polarizados, elegir el conjunto de información y contar cuántos canales quedan «a medias». Solo biblioteca estándar. Guárdalo como `polar.py`:

```
"""polar.py (capítulo 12): la polarización de un canal de borrado.

Para un canal de borrado con probabilidad e, los dos canales que crea la transformada de Arıkan
son, exactamente, otro canal de borrado con probabilidad 2e - e^2 (el peor) y otro con e^2 (el mejor).
Repetirlo n veces da N = 2^n canales: casi todos o perfectos o inútiles.
Solo biblioteca estándar:  python polar.py
"""

def polarizar(e: float, n: int) -> list:
    """z[i] = probabilidad de borrado del canal polarizado i (0 = perfecto, 1 = inútil)."""
    z = [e]
    for _ in range(n):
        z = [w for x in z for w in (2 * x - x * x, x * x)]
    return z

def conjunto_de_informacion(z: list, k: int) -> list:
    """Los k canales más confiables llevan bits de mensaje; el resto se congela en 0."""
    return sorted(sorted(range(len(z)), key=lambda i: z[i])[:k])

def transformar(u: list) -> list:
    """x = u · F^(⊗n) con F = [[1,0],[1,1]]: n etapas de mariposas con XOR (largo potencia de 2)."""
    x, paso = list(u), 1
    while paso < len(x):
        for i in range(len(x)):
            if (i // paso) % 2 == 0:
                x[i] ^= x[i + paso]
        paso *= 2
    return x

if __name__ == "__main__":
    e = 0.5
    z = polarizar(e, 3)
    print("N = 8, canal de borrado con e = 0.5")
    for i, v in enumerate(z, 1):
        print(f"  canal {i}: borrado {v:.4f}, capacidad {1 - v:.4f}")
    print("  suma de capacidades:", round(sum(1 - v for v in z), 4), "= 8 x 0.5")
    print("  conjunto de información (k = 4):", [i + 1 for i in conjunto_de_informacion(z, 4)])
    print("  u = 0 0 0 1 0 1 1 1 ->  x =", transformar([0, 0, 0, 1, 0, 1, 1, 1]))

    print("\nQué fracción de los canales queda a medias (borrado entre 0.001 y 0.999):")
    for n in (4, 6, 8, 10, 12, 14):
        z = polarizar(e, n)
        buenos = sum(v < 1e-3 for v in z)
        malos = sum(v > 1 - 1e-3 for v in z)
        print(f"  N = {2 ** n:6d}: buenos {buenos / len(z):.3f}  inútiles {malos / len(z):.3f}  a medias {1 - (buenos + malos) / len(z):.3f}")

    print("\nTasa 0.4 sobre el mismo canal (capacidad 0.5): cota de la prob. de error de bloque")
    for n in (8, 10, 12, 14, 16):
        z = polarizar(e, n)
        k = int(0.4 * len(z))
        cota = sum(z[i] for i in conjunto_de_informacion(z, k))
        print(f"  N = {2 ** n:6d}: error de bloque <= {cota:.2e}")
```

```
# Windows
cd $HOME\informacion
.venv\Scripts\activate
python polar.py

# macOS y Linux
cd ~/informacion
source .venv/bin/activate
python3 polar.py
```

**Qué observar:** con $N=8$ salen las capacidades de la figura (0,0039 a 0,9961), su suma es 4,0 (se conserva) y el conjunto de información para $k=4$ es $\{4,6,7,8\}$. La fracción de canales **a medias** (borrado entre 0,001 y 0,999) baja con $N$ pero despacio: 0,875 con $N = 16$, 0,328 con $N = 1.024$ y 0,158 con $N=16.384$. Por eso los polares necesitan bloques largos, y por eso el último bloque muestra la cota de error de bloque de una tasa 0,4 sobre un canal de capacidad 0,5: 0,93 con $N=256$, 0,17 con $N = 4.096$, 0,0054 con $N=16.384$ y $4\cdot10^{-6}$ con $N = 65.536$. La teoría dice que el error cae como $2^{-N^{\beta}}$ para cualquier $\beta<1/2$ si la tasa es menor que la capacidad: es la primera demostración de capacidad con complejidad $O(N\log N)$.

## Dónde están: Wi-Fi, 5G, discos y comunicaciones espaciales (las redes móviles están en Cómo funciona un telco)

Cada familia encontró su nicho, y casi todos los equipos modernos llevan varias.

- **Móviles.** Los turbo fueron el código de datos de 3G (UMTS) y 4G (LTE). En **5G NR** (*New Radio*) el **3GPP** (*3rd Generation Partnership Project*, proyecto de asociación de tercera generación, el consorcio que escribe los estándares móviles) escogió en noviembre de 2016 **LDPC para los canales de datos** y **polares para los de control** (el estándar se completó en 2018, con la versión 15): los LDPC escalan mejor en velocidades altísimas y los polares funcionan muy bien con mensajes cortos. Detalle de las redes móviles en [Cómo funciona un telco](https://aaramirez.github.io/telco/).
- **Wi-Fi y cable.** El estándar de Wi-Fi incluyó LDPC como opción desde 802.11n (2009) y lo conservó en las versiones siguientes, y el Ethernet de cobre de 10 Gbit/s (10GBASE-T) lo usa.
- **Televisión por satélite.** **DVB-S2** (*Digital Video Broadcasting - Satellite, Second Generation*, difusión de video digital por satélite, segunda generación; 2005) combina LDPC con un código **BCH** (de Bose, Ray-Chaudhuri y Hocquenghem) externo, a menos de 1 dB de la capacidad.
- **Discos y memorias.** Los discos duros usan Reed-Solomon y LDPC; los discos de estado sólido (**SSD**, *solid-state drive*) corrigen con LDPC y recurren a decisiones blandas cuando una lectura falla, porque las celdas de memoria se desgastan y aumentan los errores.
- **Espacio.** Las sondas usan la receta clásica, un convolucional con Viterbi más Reed-Solomon, y los estándares de la CCSDS incluyen también turbo y LDPC.

En todos hay un mismo esquema: bloques largos, probabilidades en vez de decisiones, y decodificadores iterativos que se detienen cuando las paridades se cumplen.

> **Laboratorio interactivo: Curvas de tasa de error: compara Hamming, un código de repetición, LDPC y el límite de Shannon al subir el ruido**
>
> Son las curvas con las que se juzga cualquier código: el error por bit contra $E_b/N_0$, la medida de energía por bit de mensaje frente al ruido que se explicó en la sección de los turbo, en el canal gaussiano. Sin código, el error baja despacio. La repetición ×3 y el Hamming (7,4) bajan algo más, pero desperdician tasa. El LDPC de 252 bits (tasa 1/2, con propagación de creencias) tiene un «precipicio»: con 150 tramas, el error se desploma entre 3 y 4 dB. Las dos líneas verticales son el límite de Shannon para la tasa 1/2 con entrada binaria (0,19 dB) y el límite absoluto, $-1{,}59$ dB, de la sección 6 del capítulo 10. Cambia las tramas por punto (más tramas, curva más fina y más lenta) y las iteraciones máximas (con 1 o 2 la curva casi no baja, con 20 y más ya no mejora). Un LDPC de bloque corto como este queda a unos 3,5 dB del límite; los de 64.800 bits de DVB-S2 o los del 5G quedan a menos de 1 dB.
>
> Todos los códigos usan el mismo canal gaussiano con ruido y la misma energía por bit de mensaje (por eso el eje horizontal es E_b/N_0 y la comparación es justa aunque las tasas difieran). Repetición y Hamming deciden cada bit con umbral (decisión dura); el LDPC usa propagación de creencias con las probabilidades (decisión blanda). Se envía siempre la palabra de ceros, lo que es válido porque el canal y el decodificador son simétricos. Un punto hueco en la base de la gráfica significa «ningún error en las tramas simuladas»: el error real es menor que 1 entre los bits simulados. La línea verde es el límite de Shannon para la tasa 1/2 con entrada binaria (0,19 dB); la naranja, el límite absoluto de −1,59 dB.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-lab-3

## Cierre: el compresor y el código, los dos límites de Shannon en un mismo sistema

El curso empezó con una pregunta: ¿cuánto se puede comprimir un archivo? Y terminó con otra: ¿cuánto se puede enviar por un canal con ruido? Alicia quiere mandarle a Beto el Quijote por un canal binario simétrico con $p = 0{,}01$. Los dos límites de Shannon dicen exactamente lo que cuesta.

*Diagrama: **El sistema completo.** Alicia comprime con un modelo (capítulos 1 a 9: el límite es la entropía $H$), protege el resultado con un código corrector (capítulos 10 a 12: el límite es la capacidad $C$), el canal corrompe bits, y Beto corrige y descomprime. Los dos recuadros de abajo son los dos teoremas de Shannon con las cifras del curso.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html#12-diagrama-6))

- **Primer límite, la compresión.** El libro tiene 8 bits por byte sin comprimir. Con la entropía de orden 0, $H_0 = 4{,}527$; el compresor v2 llega a 4,526 bits por byte en el prefijo de 100.000 bytes (y a 4,529 en el libro entero), con contexto bajan `gzip` a 2,93, `zstd -19` a 2,30, `xz` a 2,28 y `bzip2` a 2,18, y los capítulos 7 a 9 llevaron el modelo más lejos todavía.
- **Segundo límite, el canal.** Con $p=0{,}01$, la capacidad es $C = 1 - h(0{,}01) = 0{,}919$ bits por uso. Para mandar un archivo de $4{,}526$ bits por byte hace falta, **como mínimo**, $4{,}526/0{,}919 = 4{,}92$ bits por byte de canal; con la compresión de `bzip2`, $2{,}18/0{,}919 = 2{,}37$. Ningún código lo baja.
- **Lo que se logra.** Sin proteger, 4,526 bits por byte no sobreviven (v5, capítulo 11: un solo bit malo rompe el archivo). El Hamming (7,4) gasta 7,92 bits por byte y, con $p=0{,}01$, falla en el 0,2 % de los bloques, suficiente para destruir el archivo. Un LDPC o polar largo de tasa 0,9 (cerca de $C=0{,}919$) lo manda con $4{,}526/0{,}9 \approx 5{,}03$ bits por byte, a un 2 % del mínimo teórico y sin errores. Los códigos de este capítulo son lo que separa el 7,92 del 5,03.

Los dos límites se juntan en el teorema de separación del capítulo 10: **se puede diseñar el compresor sin mirar el canal y el código sin mirar la fuente**, y el resultado es óptimo. Si la fuente tiene entropía $H$ bits por símbolo y el canal capacidad $C$ bits por uso, hay comunicación sin errores si y solo si $H < C$. Todo lo que construimos, capítulo a capítulo, es un intento concreto de acercarse a uno de esos dos números: Huffman, aritmético, Lempel-Ziv y el modelo que predice, al primero; Hamming, Reed-Solomon, turbo, LDPC y polares, al segundo. Y como en el comienzo, el límite no es una barrera de la técnica sino una propiedad de la información. En 1948 Shannon no dio códigos que alcanzaran la capacidad y, en tres cuartos de siglo, cada celular, cada disco y cada enlace al espacio terminó apostando a que él tenía razón.

> **Un caso real.** Un operador de telecomunicaciones de la región diseña un enlace de radio de 20 MHz. La fórmula de Shannon-Hartley le da el techo según la señal-ruido medida en campo, y los equipos escogen en cada instante la modulación y la tasa del código LDPC más altas que aguantan la señal que hay en ese momento, quedando cerca pero siempre debajo de $C$. Cuando llueve y baja la señal-ruido, el equipo no «pierde calidad»: baja de modulación y sube la redundancia, y la velocidad cae a lo que el canal permite. Los dos límites de Shannon, la capacidad y la tasa del código, se renegocian cientos de veces por segundo, sin que el usuario lo note.

## La idea clave

Los códigos que llegaron a la capacidad comparten un secreto: no deciden bit por bit, **intercambian probabilidades** entre piezas sencillas. El trellis de Viterbi da el decodificador exacto de los convolucionales, los turbo pasan información extrínseca por un intercalador, los LDPC mandan mensajes en un grafo disperso y los polares transforman el canal hasta que sus partes son perfectas o inútiles. **Decodificar iterando sobre un grafo disperso, con probabilidades y no con decisiones duras, es lo que llevó los códigos hasta la capacidad.** Con eso se cierra el curso: la entropía dice cuánto hay que enviar, la capacidad dice cuánto se puede enviar, y entre los dos números caben todos los compresores y todos los códigos que alguien construyó o construirá.

## Pruébate

### Pruébate

- **¿Por qué Viterbi no necesita probar los $2^k$ caminos?**
  Respuesta: Porque el mejor camino a un nodo contiene el mejor camino a cualquier nodo previo por el que pase (subestructura óptima): en cada nodo basta conservar el sobreviviente de costo mínimo, con lo que el trabajo es $O(T\cdot 2^m)$.
- **Un código convolucional tiene distancia libre 5. ¿Cuántos errores corrige y por qué una ráfaga de tres puede engañarlo?**
  Respuesta: Corrige 2, porque $\lfloor (5-1)/2\rfloor = 2$. Con tres errores seguidos, lo recibido queda a distancia 3 del camino enviado pero puede quedar a solo 2 de otro camino que está a distancia 5 del enviado (basta que los tres errores caigan donde difieren), y el decodificador elige ese otro.
- **¿Qué hace el intercalador en un código turbo?**
  Respuesta: Baraja el mensaje antes del segundo codificador, de modo que las palabras de bajo peso (las que hacen fallar a un código) rara vez lo son para los dos codificadores a la vez; además hace que los vecinos de un bit en un decodificador sean distintos en el otro, y por eso la información extrínseca es nueva.
- **¿Por qué el mensaje de un nodo a otro excluye lo que el destinatario acaba de decir?**
  Respuesta: Para no contar dos veces la misma información: en un árbol, así el resultado es exactamente la probabilidad posterior; con ciclos, es una aproximación que funciona bien si los ciclos son largos.
- **En la regla de la tangente hiperbólica, si una ecuación tiene un bit casi seguro ($L_1=10$) y otro casi aleatorio ($L_2 = 0$), ¿qué dice la suma de los dos?**
  Respuesta: $\tanh(5)\cdot\tanh(0) = 0$, así que $L(s) = 0$: la suma es tan incierta como el bit más dudoso. Una ecuación solo informa con fuerza si **todos** sus otros bits son confiables.
- **Para un canal de borrado con $\varepsilon=0{,}5$, ¿cuál es la capacidad de $W^{-}$ y de $W^{+}$?**
  Respuesta: $W^{-}$ es un borrado con $2(0{,}5)-0{,}25 = 0{,}75$: capacidad 0,25. $W^{+}$ es un borrado con $0{,}25$: capacidad 0,75. La suma es 1, el doble de 0,5.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una cota de unión (*union bound*) sobre la distribución de pesos de un código y por qué en el canal gaussiano da la forma de la curva de error a $E_b/N_0$ alto?
   Pista: busca «union bound weight enumerator AWGN error floor».
2. ¿Qué es el «piso de error» (*error floor*) de los LDPC y los turbo, y por qué aparece?
   Pista: busca «LDPC error floor trapping sets».
3. ¿Qué es la evolución de densidades (*density evolution*) y cómo calcula el umbral de un LDPC sin simular?
   Pista: busca «density evolution Richardson Urbanke threshold».
4. ¿Qué son los códigos espacialmente acoplados (*spatially coupled LDPC*) y por qué alcanzan la capacidad con propagación de creencias?
   Pista: busca «spatially coupled LDPC threshold saturation».
5. ¿Qué son los códigos de fuente rápida (*fountain codes*, como LT y Raptor) y para qué sirven en la difusión de datos?
   Pista: busca «Luby LT codes Raptor codes erasure».
6. ¿Cómo logran los códigos de las comunicaciones por fibra óptica a 400 Gbit/s la corrección con decisiones blandas?
   Pista: busca «soft-decision FEC optical coherent LDPC».

## Para saber más

### Para saber más

- [Turbo code (Wikipedia)](https://en.wikipedia.org/wiki/Turbo_code) · los códigos de Berrou, Glavieux y Thitimajshima (1993), en inglés
- [Gallager (1962): Low-density parity-check codes](https://www.rle.mit.edu/rgallager/documents/ldpc.pdf) · la tesis original de los LDPC (1963), en inglés
- [Arıkan (2009): Channel polarization](https://arxiv.org/abs/0807.3917) · el artículo de los códigos polares, en inglés
- [LDPC (Wikipedia)](https://en.wikipedia.org/wiki/Low-density_parity-check_code) · resumen de LDPC y propagación de creencias, en inglés
- [MacKay: Information Theory, Inference, and Learning Algorithms](https://www.inference.org.uk/mackay/itila/book.html) · los capítulos 47 a 50 cubren LDPC y turbo, libro gratuito en inglés
- [Cómo funciona un telco](https://aaramirez.github.io/telco/) · cómo se usan estos códigos en las redes móviles
