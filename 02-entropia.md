---
titulo: "Entropía: la sorpresa promedio"
curso: "Teoría de la información"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
