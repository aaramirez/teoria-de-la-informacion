---
titulo: "Capacidad de canal y el teorema de Shannon"
curso: "Teoría de la información"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/10-capacidad-de-canal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
