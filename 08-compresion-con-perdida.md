---
titulo: "Compresión con pérdida: tasa-distorsión, cuantización y transformadas"
curso: "Teoría de la información"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/teoria-de-la-informacion/08-compresion-con-perdida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
