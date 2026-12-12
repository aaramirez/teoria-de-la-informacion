---
titulo: "Tabla de contenido"
curso: "Teoría de la información"
url: https://aaramirez.github.io/teoria-de-la-informacion/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
