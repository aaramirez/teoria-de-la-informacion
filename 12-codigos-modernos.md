---
titulo: "Códigos modernos: LDPC, turbo y polares, a un paso de la capacidad"
curso: "Teoría de la información"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/12-codigos-modernos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
