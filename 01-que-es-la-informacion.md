---
titulo: "Qué es la información: la medida de Shannon"
curso: "Teoría de la información"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/01-que-es-la-informacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
