---
titulo: "Información mutua, divergencia KL y entropía cruzada"
curso: "Teoría de la información"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/03-informacion-mutua-y-divergencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
