---
titulo: "El código de Huffman"
curso: "Teoría de la información"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/05-huffman.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
