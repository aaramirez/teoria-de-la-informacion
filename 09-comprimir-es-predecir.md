---
titulo: "Comprimir es predecir: información y aprendizaje automático"
curso: "Teoría de la información"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/09-comprimir-es-predecir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
