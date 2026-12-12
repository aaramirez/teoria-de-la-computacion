---
titulo: "Qué es computar: problemas como lenguajes"
curso: "Teoría de la computación"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es computar: problemas como lenguajes

*Un procesador suma, un navegador dibuja, un compilador traduce, y todos hacen, en el fondo, lo mismo: leer una cadena de símbolos y producir otra. Este capítulo pregunta qué significa exactamente «computar», cuenta la historia de 1936, cuando tres personas respondieron lo mismo por tres caminos, y reduce todo problema de sí o no a una sola idea: un conjunto de cadenas. Esa idea, y un argumento de contar infinitos, mostrará que hay más problemas que programas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html.

El material de Computación está en proceso de curado: puede tener errores.

## Hilbert y el *Entscheidungsproblem*: ¿hay un método para todo?

Imagina un juez que nunca se equivoca y que nunca se cansa. Le entregas cualquier enunciado matemático escrito con cuidado, y al cabo de un rato te devuelve una de dos palabras: «verdadero» o «falso». No pide inspiración ni ingenio: sigue una receta que cualquiera podría ejecutar con lápiz y paciencia. Si ese juez existiera, las matemáticas serían un trabajo de oficina.

David Hilbert, el matemático más influyente de su época, quería creer que existía. En 1900 publicó una lista de 23 problemas para el siglo que empezaba, de los que presentó 10 en el congreso de París. En 1928, con su estudiante Wilhelm Ackermann, planteó una pregunta de una precisión nueva: el ***Entscheidungsproblem*** (alemán para «problema de decisión»). Dada una fórmula de la lógica de primer orden (*first-order logic*), ¿existe un procedimiento mecánico, que termine siempre, y que diga si la fórmula es **válida** (*valid*), es decir, verdadera en todo mundo posible? La lógica de primer orden y sus cuantificadores están en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html); aquí basta saber que es el lenguaje en que se escribe casi toda la matemática.

Había motivos para el optimismo. Para la lógica proposicional, el método ya existía: la tabla de verdad. Se habían encontrado métodos también para fragmentos de la lógica de predicados, y en 1929 Mojżesz Presburger mostró uno para la aritmética con solo suma. Hilbert resumió su confianza en 1930, en Königsberg, con una frase que quedó grabada en su lápida: *Wir müssen wissen, wir werden wissen* («debemos saber, sabremos»).

Pero en 1931 Kurt Gödel demostró que, en todo sistema formal razonable que contenga la aritmética, hay enunciados verdaderos que el sistema no puede demostrar: los teoremas de **incompletitud** (*incompleteness theorems*). Eso no respondía al *Entscheidungsproblem*, que preguntaba por decidir y no por demostrar, pero ya sugería que el sueño tenía grietas.

Y había una dificultad más profunda, que es el hilo de este capítulo. Para demostrar que **sí** existe un método, basta mostrarlo. Para demostrar que **no** existe ninguno, hay que hablar de todos los métodos posibles, y para eso hace falta saber, con una definición matemática exacta, qué es un «método»: qué es un algoritmo. En 1930 nadie la tenía. «Procedimiento mecánico» era una intuición, no un objeto sobre el que se pudiera demostrar nada.

*Diagrama: **De Hilbert a 1936.** Una línea de tiempo con seis hitos, alternando arriba y abajo. 1900: Hilbert publica 23 problemas y presenta 10 en el congreso de París. 1928: Hilbert y Ackermann plantean el *Entscheidungsproblem*. 1931: Gödel demuestra la incompletitud. En 1936 aparecen tres respuestas: Church, con el cálculo lambda, en azul; Turing, con sus máquinas, en morado; y Kleene, con las funciones recursivas, en verde, que además muestra que coinciden con las de Church. Turing agrega en 1937 que sus máquinas calculan lo mismo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-diagrama-1))

## Turing, Church y Kleene en 1936: tres respuestas que coinciden

El año 1936 trajo tres definiciones de «lo que se puede calcular», que parecían no tener nada en común.

**Alonzo Church**, en Princeton, había creado con su estudiante Stephen Kleene el **cálculo lambda** (*lambda calculus*), un sistema de reglas de reescritura de expresiones donde todo es una función. En abril de 1936 mostró que no existe ningún procedimiento, expresable en su sistema, que decida si dos expresiones lambda son equivalentes, y de ahí concluyó que el *Entscheidungsproblem* no tiene solución. Kleene, por su parte, estudiaba las **funciones recursivas** (*recursive functions*), la clase de funciones sobre los números naturales que se obtiene a partir de las más simples componiéndolas y definiéndolas por recursión, y mostró que son exactamente las funciones que se pueden expresar en el cálculo lambda.

**Alan Turing**, de 23 años y en Cambridge, llegó a lo mismo por un camino que cualquiera puede visualizar. Pensó en una persona que calcula con lápiz y papel, con un cuaderno en el que escribe un símbolo por casilla y una mente que en cada instante puede recordar solo una cantidad finita de cosas, y la redujo a su esqueleto: una **cinta** (*tape*) infinita, un **cabezal** (*head*) que lee y escribe una casilla a la vez, y una tabla finita de reglas. Es la **máquina de Turing** (*Turing machine*), que construiremos en el capítulo 8. Su artículo, *On computable numbers, with an application to the Entscheidungsproblem*, fue recibido en mayo de 1936 y leído en noviembre. Turing mostró que también su máquina choca con un problema que ninguna máquina puede resolver: decidir si una máquina cae en un ciclo sin fin, que es una pregunta equivalente a decidir si otra máquina llegará a detenerse. Esa formulación, que Martin Davis popularizó en los años cincuenta, es el **problema de la parada** (*halting problem*) del capítulo 9, y de ahí se obtiene la respuesta negativa a Hilbert por un segundo camino.

Lo notable no es que los tres hayan contestado «no»; es que los tres formalismos, tan distintos en su aspecto, **calculan exactamente lo mismo**. En 1937, Turing demostró que las funciones que calcula su máquina son las del cálculo lambda de Church, y por lo tanto las funciones recursivas de Kleene. Todos los intentos posteriores de formalizar «algoritmo» (los sistemas de reescritura de Post, las máquinas con registros, los lenguajes de programación) han dado la misma clase de funciones calculables. La convicción de que esa clase es la de **todo lo que un procedimiento efectivo puede calcular** se llama la **tesis de Church-Turing** (*Church-Turing thesis*). Es una tesis y no un teorema, porque «procedimiento efectivo» sigue siendo una noción intuitiva; el capítulo 8 dice con cuidado lo que afirma y lo que no.

> **Imagínalo así.** Piensa en la longitud. Durante siglos hubo reglas de madera, cuerdas, varas y pasos, todas distintas, y nadie sabía si «longitud» era una sola cosa. Cuando se descubrió que todos los métodos de medir, por distintos que fueran, daban el mismo resultado, se tuvo confianza en que la longitud existía de verdad, más allá de cualquier regla. En 1936 pasó lo mismo con «calcular»: tres reglas hechas de materiales distintos midieron lo mismo. Desde entonces, un matemático puede demostrar que algo **no** se puede calcular sin hablar de ninguna máquina concreta.

> **Un caso real.** Turing y Church no se conocían cuando escribieron sus artículos. Turing supo del resultado de Church cuando el suyo estaba casi terminado, y un año después publicó la demostración de que sus máquinas calculan lo mismo que el cálculo lambda. En septiembre de 1936 se fue a Princeton a estudiar con Church, y en 1938 se doctoró allí. Church dirigió, además de a Turing y a Kleene, a Barkley Rosser, a Michael Rabin y a Dana Scott: los dos últimos firman en 1959 la construcción de subconjuntos que veremos en el capítulo 3. El problema que Hilbert planteó en 1928 quedó así cerrado, con respuesta negativa, en ocho años.

## Alfabetos, cadenas y operaciones sobre cadenas

Para hablar de «todos los métodos» hay que decidir primero con qué se calcula. La respuesta de la computación es siempre la misma: con **cadenas** de símbolos. Un número es una cadena de dígitos; un programa, un texto; una foto, una secuencia de bytes; un genoma, una cadena sobre cuatro letras. Necesitamos un vocabulario preciso.

**Definición 1.1** (alfabeto y cadena). Un **alfabeto** (*alphabet*) es un conjunto finito y no vacío $\Sigma$ de **símbolos**. Una **cadena** (*string*) sobre $\Sigma$ es una sucesión finita de símbolos de $\Sigma$. Su **largo** (*length*) $|w|$ es el número de símbolos. La **cadena vacía** (*empty string*) $\varepsilon$ es la de largo 0. El conjunto de todas las cadenas sobre $\Sigma$ es $\Sigma^*$, y $\Sigma^n$ es el de las de largo $n$, de modo que $\Sigma^* = \Sigma^0 \cup \Sigma^1 \cup \Sigma^2 \cup \cdots$.

Los alfabetos del curso son pequeños: $\{0, 1\}$ para los números en binario, $\{(, )\}$ para los paréntesis y $\{a, b, c\}$ para $a^n b^n c^n$. Los de la vida real son más grandes, pero igual de finitos. Un archivo es una cadena sobre el alfabeto de los 256 valores posibles de un byte, y el texto de este capítulo es una cadena sobre Unicode, que define 1.114.112 puntos de código. Si una cadena tiene 8 símbolos sobre $\{0,1\}$, tiene $2^8 = 256$ compañeras de su largo: en general, $|\Sigma^n| = |\Sigma|^n$.

Tres operaciones bastan para casi todo. La **concatenación** (*concatenation*) $xy$ pega dos cadenas, una detrás de otra. El **reverso** (*reverse*) $w^R$ las escribe al revés. Y la **potencia** $a^n$ repite $n$ veces un símbolo (o una cadena); $a^0 = \varepsilon$. Una cadena $u$ es **prefijo** (*prefix*) de $w$ si $w = uv$ para alguna $v$; **sufijo** (*suffix*) si $w = vu$; y **subcadena** (*substring*) si $w = vuz$. La cadena vacía es neutra: $x\varepsilon = \varepsilon x = x$. La concatenación es asociativa pero **no conmutativa**: con $x = 10$ y $y = 011$ se tiene $xy = 10011$ y $yx = 01110$.

*Diagrama: **Las cadenas de un alfabeto.** A la izquierda, $\Sigma^*$ para $\Sigma = \{0, 1\}$ como un árbol: la cadena vacía arriba, luego 0 y 1, luego las cuatro de largo 2 y las ocho de largo 3; cada nivel duplica el anterior. Leído nivel por nivel y de izquierda a derecha, el árbol da el **orden canónico** de $\Sigma^*$. A la derecha, las operaciones de esta sección aplicadas a $x = 10$ y $y = 011$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-diagrama-2))

El reverso se define por recursión, que es la forma natural de hablar de cadenas: $\varepsilon^R = \varepsilon$ y $(wa)^R = a\,w^R$ para cada símbolo $a$. La inducción (a fondo en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html)) sirve entonces para demostrar sus propiedades.

**Proposición 1.2** (el reverso de una concatenación). Para todas las cadenas $x$ e $y$: $|xy| = |x| + |y|$ y $(xy)^R = y^R x^R$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-reverso).** Por inducción en $|y|$. Si $y = \varepsilon$, entonces $|xy| = |x| + 0$ y $(x\varepsilon)^R = x^R = \varepsilon\, x^R = y^R x^R$. Supongamos que vale para toda $y$ de largo $k$, y sea $y' = ya$ con $|y| = k$ y $a$ un símbolo. El largo crece en uno: $|xya| = |xy| + 1 = |x| + |y| + 1$. Para el reverso, por la definición, $(xya)^R = a\,(xy)^R$, que por la hipótesis inductiva es $a\,y^R x^R$; y como $(ya)^R = a\,y^R$, queda $(xya)^R = (ya)^R\, x^R$. $\blacksquare$

∎

Con $x = 10$ y $y = 011$: $(xy)^R = 10011^R = 11001$, y $y^R x^R = 110 \cdot 01 = 11001$. Coinciden, como dice la proposición.

Hay un hecho sobre $\Sigma^*$ que usaremos al final del capítulo. Aunque es infinito, se puede **numerar**. Ordenemos las cadenas primero por largo y, dentro del mismo largo, alfabéticamente (según un orden fijo de los símbolos). Es el **orden canónico** (*shortlex order*): para $\{0,1\}$ es $\varepsilon, 0, 1, 00, 01, 10, 11, 000, \dots$

**Teorema 1.3** ($\Sigma^*$ es numerable). Para todo alfabeto $\Sigma$, el conjunto $\Sigma^*$ es infinito **numerable** (*countably infinite*): sus cadenas se pueden poner en una lista $w_1, w_2, w_3, \dots$ en la que cada una aparece en un lugar finito.

**Demostración · [Teorema 1.3](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-sigma-numerable).** Sea $k = |\Sigma|$. Hay $k^n$ cadenas de largo $n$, un número finito. Antes de una cadena $w$ de largo $n$, en el orden canónico, solo pueden estar cadenas de largo a lo sumo $n$, que son $1 + k + \cdots + k^n$ en total: un número finito. Entonces $w$ ocupa un lugar finito, y la lista que recorre los largos $0, 1, 2, \dots$ la alcanza. Como $\Sigma$ no es vacío, hay cadenas de todo largo, y la lista es infinita. $\blacksquare$

∎

## Lenguajes y problemas de decisión: responder sí o no

**Definición 1.4** (lenguaje). Un **lenguaje** (*language*) sobre $\Sigma$ es un conjunto de cadenas: un subconjunto $L \subseteq \Sigma^*$.

Un lenguaje no necesita ser bonito ni finito. Ahí están el **vacío** $\emptyset$ (sin ninguna cadena), el $\{\varepsilon\}$ (con una sola, la vacía: no es lo mismo que $\emptyset$) y $\Sigma^*$ entero. Y están los tres que recorren el curso:

- $\text{DIV3}$: las cadenas binarias, con el bit más significativo primero, cuyo valor es múltiplo de 3. Se admiten ceros a la izquierda, y $\varepsilon$ vale 0, así que se acepta. $1001$ vale 9 y está; $1101$ vale 13 y no.
- $\text{PAREN}$: los paréntesis balanceados sobre $\{(, )\}$, con $\varepsilon$. $(())()$ está; $(()$ no.
- $\text{ABC} = \{a^n b^n c^n : n \ge 0\}$. $aabbcc$ está; $aabcc$ no.

Como los lenguajes son conjuntos, se pueden combinar con las operaciones de conjuntos: unión $A \cup B$, intersección $A \cap B$ y **complemento** $\overline{A} = \Sigma^* \setminus A$. Y tienen operaciones propias. La **concatenación** de lenguajes es $AB = \{xy : x \in A,\ y \in B\}$. Con $A = \{a, ab\}$ y $B = \{b, \varepsilon\}$ resulta $AB = \{a, ab, abb\}$, y no cuatro cadenas sino tres, porque $a \cdot b$ y $ab \cdot \varepsilon$ dan la misma. La **estrella de Kleene** (*Kleene star*) $A^* = \{\varepsilon\} \cup A \cup AA \cup AAA \cup \cdots$ junta todas las concatenaciones de cero o más cadenas de $A$. Estas operaciones son la materia prima de los capítulos 2 al 4.

¿Y por qué lenguajes? Porque son la forma en que la computación mira los **problemas de decisión** (*decision problems*): aquellos cuya respuesta es sí o no. «¿Es primo este número?», «¿tiene este grafo un camino de A a B?», «¿se puede cumplir esta fórmula?», «¿se detiene este programa?». Cada pregunta tiene muchos casos, y cada caso se **codifica** como una cadena. Escribimos $\langle x \rangle$ para la cadena que representa al objeto $x$: un número en binario, un grafo como lista de aristas, un programa como su texto. El problema queda entonces definido por el conjunto de las cadenas cuya respuesta es «sí».

> **Imagínalo así.** Un portero de discoteca tiene una lista y una regla: «entra quien tenga entrada válida y sea mayor de edad». Cada persona que llega es una cadena (su documento y su entrada, escritos en algún formato). El portero no «calcula» nada más que una respuesta: entra o no entra. El **lenguaje** del portero es el conjunto de las personas que entrarían. Todo lo que hay que saber de la discoteca, para efectos de la puerta, está en ese conjunto. Y que el portero sepa responder bien es exactamente el problema de **reconocer** (*recognize*) el lenguaje; **decidirlo** (*decide*) es, además, que responda siempre, sin quedarse pensando para siempre.

**Definición 1.5** (problema de decisión y lenguaje que lo codifica). Un problema de decisión sobre una familia de objetos tiene, para cada objeto $x$, una respuesta «sí» o «no». Con una codificación fija $\langle \cdot \rangle$ de los objetos como cadenas sobre $\Sigma$, el problema corresponde al lenguaje $L = \{\langle x \rangle : \text{la respuesta para } x \text{ es «sí»}\}$. **Resolver** el problema es construir una máquina que, dada una cadena $w$, responda si $w \in L$.

El cambio de lente no es un adorno: unifica todo. Una pregunta sobre números, otra sobre grafos y otra sobre programas pasan a ser el mismo tipo de objeto, un conjunto de cadenas, y se les puede aplicar la misma pregunta: ¿cuál es la máquina más simple que lo reconoce? Quedan fuera los problemas cuya respuesta no es sí o no, como «calcula el producto de estos números». Eso no es una limitación seria: una función se reduce a una familia de preguntas de decisión («¿el bit $i$ del resultado es 1?»), y la teoría de este curso se aplica igual.

La codificación importa menos de lo que parece, con una salvedad. Pasar de binario a decimal cambia el largo de las cadenas en un factor constante, y para todo lo que veremos en los capítulos 2 al 10 eso es irrelevante. Para la complejidad (capítulos 11 al 13) sí hay que tener cuidado: un número escrito en unario, con $n$ unos, es exponencialmente más largo que en binario, y un algoritmo que parece rápido sobre una entrada tan larga puede ser lento sobre la otra. Por eso, desde ahora, los números van en binario.

*Diagrama: **Un problema de decisión es un conjunto de cadenas.** Siete filas, de izquierda a derecha: la pregunta en castellano, el alfabeto, la cadena que codifica el caso y la respuesta. En verde, las cadenas que pertenecen a $\text{DIV3}$, $\text{PAREN}$ y $\text{ABC}$; en rosa, las que no; y en ámbar la última fila, la pregunta de si un programa M se detiene con la entrada w, codificada como una pareja de cadenas, para la que ninguna máquina da siempre la respuesta (capítulo 9).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-diagrama-3))

> **Laboratorio interactivo: Problemas como lenguajes: escribe cadenas y mira cuáles pertenecen a cada lenguaje del curso**
>
> Elige un lenguaje (DIV3, PAREN, ABC o los binarios primos) y escribe una cadena, o toca una de la lista de abajo. El sello responde «w ∈ L: sí» o «w ∉ L: no» y la lectura dice por qué. La lista tiene todas las cadenas del alfabeto hasta el largo que elijas con el deslizador, en orden canónico, con las que pertenecen en verde. Con DIV3 y largo 4, cuenta cuántas de las 31 cadenas son verdes. Escribe un símbolo que no es del alfabeto y mira por qué ni siquiera es una cadena.
>
> Escribe una cadena o toca una de la lista de abajo. El sello dice si pertenece al lenguaje. La lista tiene todas las cadenas del alfabeto hasta el largo que elijas, en orden por largo: las verdes son los miembros. Con DIV3 y largo 4, la lista tiene 31 cadenas: cuenta cuántas son verdes y compáralo con el resto de la lectura. Después cambia a ABC y mira qué tan pocas cadenas pertenecen.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-lab-1

## Contables y no contables: hay más lenguajes que programas

Con las herramientas de arriba se puede probar, sin construir ninguna máquina, que **hay problemas que ninguna máquina resuelve**. El argumento cuenta.

Un programa, sea de Python, de C o de una máquina de Turing, es un texto finito: una cadena sobre algún alfabeto. Como $\Sigma^*$ es numerable (teorema [Teorema 1.3](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-sigma-numerable)), los programas posibles forman un conjunto numerable: se pueden numerar, y a cada programa le toca un número finito. En cambio, los lenguajes sobre $\{0,1\}$ son todos los subconjuntos de $\Sigma^*$, el **conjunto potencia** (*power set*) $\mathcal{P}(\Sigma^*)$. ¿Se pueden numerar también? Georg Cantor mostró en 1891 que no, con un argumento que cabe en una tabla.

**Teorema 1.6** (los lenguajes no se pueden numerar). Para todo alfabeto $\Sigma$, no existe ninguna lista $L_1, L_2, L_3, \dots$ de lenguajes sobre $\Sigma$ que contenga a todos los lenguajes. El conjunto $\mathcal{P}(\Sigma^*)$ es **no numerable** (*uncountable*).

**Demostración · [Teorema 1.6](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-cantor).** Sea $L_1, L_2, L_3, \dots$ una lista cualquiera de lenguajes y sea $w_1, w_2, w_3, \dots$ la lista canónica de $\Sigma^*$ (teorema [Teorema 1.3](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-sigma-numerable)). Imagina una tabla infinita con una fila por lenguaje y una columna por cadena, con un 1 en la fila $i$ y la columna $j$ si $w_j \in L_i$, y un 0 en caso contrario. Definimos un lenguaje mirando la **diagonal** de la tabla:

$$
D = \{\, w_i : w_i \notin L_i \,\}.\tag{1.1}
$$

$D$ es un lenguaje sobre $\Sigma$, porque es un subconjunto de $\Sigma^*$. Pero no está en la lista: si $D = L_k$ para algún $k$, preguntemos si $w_k \in D$. Por la definición [(1.1)](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#eq:c1-diagonal), $w_k \in D$ si y solo si $w_k \notin L_k$; y como $D = L_k$, también $w_k \in D$ si y solo si $w_k \in L_k$. Las dos cosas juntas dicen que $w_k \in L_k$ si y solo si $w_k \notin L_k$, una contradicción. Así que ninguna lista contiene a todos los lenguajes. $\blacksquare$

∎

Dicho con la tabla: $D$ es la diagonal con cada bit invertido. Difiere de $L_1$ en $w_1$, de $L_2$ en $w_2$, y de cada $L_i$ en $w_i$: no puede ser ninguna fila.

*Diagrama: **La diagonal de Cantor sobre ocho lenguajes.** Cada fila es un lenguaje sobre $\{0,1\}$ (DIV3, los que terminan en 0, los de largo par, los de número impar de unos, y así hasta $\Sigma^*$) y cada columna una de las ocho primeras cadenas: $\varepsilon$, 0, 1, 00, 01, 10, 11 y 000. Las celdas rosas son la diagonal. La última fila, en morado, es $D$ = 00111110: la diagonal al revés. Por construcción difiere de la fila $i$ en la columna $i$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-diagrama-4))

> **Laboratorio interactivo: La diagonal de Cantor: intenta listar todos los lenguajes y mira cómo la diagonal construye uno que falta**
>
> La tabla tiene un lenguaje por fila y una cadena por columna. Toca cualquier celda para cambiarla, o carga los lenguajes del curso, una lista al azar o una de ceros: debajo, la fila D, la diagonal al revés, siempre difiere de todas las filas, y la lectura te dice en cuál columna. Con «Agregar D a la lista», D pasa a ser una fila nueva y aparece un D nuevo: la lista nunca se completa. Con el deslizador cambia el tamaño de la tabla.
>
> Cada fila es un lenguaje sobre {0, 1}; cada columna, una cadena de Σ* en orden por largo. Un 1 en la fila i y la columna j dice que la cadena wⱼ pertenece al lenguaje Lᵢ. Toca cualquier celda para cambiar la lista: D, la diagonal al revés, siempre la deja atrás. «Agregar D a la lista» la añade como fila nueva (con una columna nueva, cuyos valores inventamos para las filas viejas): aparece un D nuevo, y así sin fin.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-lab-2

Ahora juntamos las dos mitades. Los programas son numerables y los lenguajes no. A cada programa le corresponde, como mucho, un lenguaje (el que decide o reconoce), de modo que los lenguajes que alguna máquina reconoce forman un conjunto numerable. Pero $\mathcal{P}(\Sigma^*)$ no lo es.

**Teorema 1.7** (hay lenguajes que ninguna máquina reconoce). Para todo alfabeto $\Sigma$ y todo modelo de máquina cuyas máquinas se describen con cadenas finitas, hay lenguajes sobre $\Sigma$ que ninguna máquina del modelo reconoce.

**Demostración · [Teorema 1.7](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-hay-mas).** Las descripciones de las máquinas son cadenas sobre un alfabeto finito $\Gamma$, y por el teorema [Teorema 1.3](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-sigma-numerable) se pueden poner en una lista $M_1, M_2, \dots$ (las cadenas que no describen ninguna máquina simplemente se saltan). Sea $L_i$ el lenguaje que reconoce $M_i$. Entonces $L_1, L_2, \dots$ es una lista de lenguajes, y por el teorema [Teorema 1.6](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-cantor) no contiene a todos. Cualquier lenguaje fuera de la lista es uno que ninguna máquina reconoce. $\blacksquare$

∎

La demostración es **no constructiva**: asegura que existen lenguajes imposibles, pero no muestra ninguno. Y es más fuerte de lo que parece, porque casi todos los lenguajes son así. Si quisieras dar un lenguaje «al azar», con probabilidad uno elegirías uno que ninguna máquina reconoce. Nos hemos acostumbrado a los pocos que sí tienen máquina, y los vemos como «los problemas». El capítulo 9 exhibe un lenguaje concreto e imposible, el de la parada, con una demostración que es la misma diagonal, en la que la fila $i$ es el programa $i$. La [cardinalidad y la diagonal de Cantor](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html) están en *Elementos de la matemática*, y ese capítulo anuncia justamente esto.

### Práctica (en la terminal): Cadenas, lenguajes y la diagonal en Python

Vas a crear la carpeta `teoria`, con un entorno virtual de Python, que usan las prácticas de todo el curso. Esta práctica no necesita bibliotecas externas. Necesitas Python 3.10 o más reciente.

```
# Windows (PowerShell)
mkdir $HOME\teoria
cd $HOME\teoria
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS
mkdir -p ~/teoria
cd ~/teoria
python3 -m venv .venv
source .venv/bin/activate

# Linux
mkdir -p ~/teoria
cd ~/teoria
python3 -m venv .venv
source .venv/bin/activate
```

1. Guarda este programa como `c01_cadenas.py` dentro de `teoria`:

```
"""Cadenas, lenguajes y la diagonal de Cantor, con los lenguajes del curso.

Uso: python c01_cadenas.py
"""
import sys
from itertools import islice, product

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

def cadenas(sigma):
    """Σ* en orden canónico (por largo y luego alfabético); un generador infinito."""
    n = 0
    while True:
        for t in product(sigma, repeat=n):
            yield "".join(t)
        n += 1

def div3(w):
    """DIV3: binarios (bit más significativo primero) múltiplos de 3; ε vale 0."""
    return int(w or "0", 2) % 3 == 0

def paren(w):
    """PAREN: paréntesis balanceados; el contador no baja de 0 y termina en 0."""
    n = 0
    for c in w:
        n += 1 if c == "(" else -1
        if n < 0:
            return False
    return n == 0

def abc(w):
    """ABC: a^n b^n c^n."""
    n = len(w) // 3
    return w == "a" * n + "b" * n + "c" * n

print("Las primeras 12 cadenas de {0,1}*:", [w or "ε" for w in islice(cadenas("01"), 12)])

hasta4 = [w for w in islice(cadenas("01"), 2**5 - 1)]       # largo <= 4: 31 cadenas
print(f"Cadenas binarias de largo <= 4: {len(hasta4)}")
print("Las de DIV3:", [w or "ε" for w in hasta4 if div3(w)], "->", sum(map(div3, hasta4)))
print("PAREN de largo <= 6:", [w or "ε" for w in islice(cadenas("()"), 127) if paren(w)])
print("ABC de largo <= 6:", [w or "ε" for w in islice(cadenas("abc"), 1093) if abc(w)])

# La diagonal: ocho «lenguajes» (como funciones) contra las ocho primeras cadenas
lenguajes = [
    div3,
    lambda w: w == "" or w.endswith("0"),
    lambda w: len(w) % 2 == 0,
    lambda w: w.count("1") % 2 == 1,
    lambda w: w.startswith("1"),
    lambda w: "11" in w,
    lambda w: "1" not in w,
    lambda w: True,
]
w8 = list(islice(cadenas("01"), 8))
D = "".join("0" if L(w8[i]) else "1" for i, L in enumerate(lenguajes))
print("Cadenas:", [w or "ε" for w in w8])
for i, L in enumerate(lenguajes):
    print(f"  L{i + 1}:", "".join("1" if L(w) else "0" for w in w8))
print("  D :", D)
```

2. Corre `python c01_cadenas.py`.
3. Cambia la lista `lenguajes`: reemplaza el último por `lambda w: len(w) <= 2` y vuelve a correr. Después agrega, al final de la lista, un noveno lenguaje tuyo (y cambia el 8 de `islice(cadenas("01"), 8)` por un 9, para que haya una cadena por lenguaje) y mira cómo la diagonal sigue contradiciendo a todos.

**Qué observar:** de las 31 cadenas binarias de largo hasta 4, 13 son de DIV3 (contando la cadena vacía): ε, 0, 00, 11, 000, 011, 110, 0000, 0011, 0110, 1001, 1100 y 1111. PAREN de largo hasta 6 tiene 9 cadenas (1 de largo 0, 1 de largo 2, 2 de largo 4 y 5 de largo 6) y ABC de largo hasta 6 solo 3: ε, abc y aabbcc. De las 1.093 cadenas de largo hasta 6 sobre $\{a,b,c\}$ casi ninguna pertenece: un lenguaje puede ser infinito y, aun así, ralo. En la tabla de la diagonal, `D` queda `00111110`, y difiere de cada fila `Li` justo en la posición `i`, por muy distintas que sean las filas. Con el último lenguaje cambiado, `D` cambia en la última posición, y con uno nuevo gana una posición más, pero nunca coincide con ninguna fila.

## La escalera del curso: autómatas finitos, de pila y máquinas de Turing

Con $\Sigma^*$ numerable y los lenguajes imposibles a la vista, la pregunta del curso queda precisa: **para cada lenguaje, ¿cuál es la máquina más simple que lo reconoce, y qué le cuesta?** Las máquinas se ordenan por la memoria que tienen, y cada peldaño reconoce más que el anterior.

- Un **autómata finito** (*finite automaton*) solo recuerda en qué estado está; su memoria es un número fijo de estados. Lo estudiamos en los capítulos 2 al 5. Reconoce los **lenguajes regulares** (*regular languages*), como $\text{DIV3}$, y es el modelo de los *torniquetes*, de los **analizadores léxicos** (*lexers*: la parte del compilador que parte el texto en palabras) y de las expresiones regulares.
- Un **autómata de pila** (*pushdown automaton*) agrega una pila, y con ella puede contar anidamientos. Capítulos 6 y 7. Reconoce los **lenguajes libres de contexto** (*context-free languages*), como $\text{PAREN}$, que describen la sintaxis de los lenguajes de programación.
- Una **máquina de Turing** agrega una cinta infinita que puede leer y reescribir. Capítulos 8 al 10. Decide $\text{ABC}$, y también reconoce, sin garantía de terminar, lenguajes como el de la parada. Es el modelo de todo lo que se puede programar.

Esa gradación se llama **jerarquía de Chomsky** (*Chomsky hierarchy*) porque Noam Chomsky la propuso en 1956 para las gramáticas, y entre las máquinas de pila y las de Turing queda un escalón más, el de los **lenguajes sensibles al contexto** (*context-sensitive languages*), que veremos en el capítulo 7. Cada inclusión es estricta, y lo demostraremos con un lenguaje que está en un peldaño y no en el de abajo: $\text{PAREN}$ no es regular, $\text{ABC}$ no es libre de contexto, y la parada no es decidible. Al final del temario, los capítulos 11 al 13 miran dentro de los lenguajes decidibles y preguntan cuánto tiempo y cuánta memoria cuesta decidirlos.

| Lenguaje | La máquina más simple | Memoria | Capítulos |
|---|---|---|---|
| $\text{DIV3}$ | autómata finito | el estado (3 estados) | 2 a 5 |
| $\text{PAREN}$ | autómata de pila | una pila | 6 y 7 |
| $\text{ABC}$ | máquina de Turing | una cinta | 8 |
| $\text{PARADA}_{\text{MT}}$ | máquina de Turing, sin garantía de parar | una cinta | 9 y 10 |
| el complemento de $\text{PARADA}_{\text{MT}}$ | ninguna | no existe | 9 |

*Diagrama: **La escalera del curso.** Cuatro peldaños que suben de izquierda a derecha. Autómata finito (azul): memoria solo el estado, reconoce los regulares, ejemplo $\text{DIV3}$, capítulos 2 a 5. Autómata de pila (morado): memoria una pila, reconoce los libres de contexto, ejemplo $\text{PAREN}$, capítulos 6 y 7. Máquina de Turing (verde): cinta sin fin, decide $\text{ABC}$ y reconoce $\text{PARADA}_{\text{MT}}$, capítulos 8 a 10. Ninguna máquina (rosa): los lenguajes que ningún programa reconoce, que son casi todos. Debajo, una línea dice que la complejidad de los capítulos 11 al 13 pregunta cuánto cuesta decidir los decidibles.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#01-diagrama-5))

Estas máquinas no son un museo. Un analizador léxico es un autómata finito, y los motores de expresiones regulares como RE2 (la biblioteca de Google) se construyen sobre ellos; los analizadores sintácticos de los compiladores son, en esencia, autómatas de pila (a fondo en [Compiladores](https://aaramirez.github.io/compiladores/temario.html)); y la máquina de Turing es, con una cinta de memoria acotada por la del equipo, el modelo de cualquier computador, como se ve en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html). Que lo que pasa con una máquina simple pase también con las demás es lo que hace útil la teoría: si un lenguaje es regular, ninguna máquina más compleja hace falta.

> **En la práctica.** **Un validador es un decisor de lenguaje.** Cuando un formulario dice «correo no válido», cuando un servidor rechaza un JSON (*JavaScript Object Notation*, notación de objetos de JavaScript) mal formado o cuando `grep` imprime solo las líneas que casan con un patrón, hay un programa que recibe una cadena y responde sí o no: decide un lenguaje. El de los números de teléfono de un país es regular; el de los JSON balanceados no lo es, porque anidan, y exige al menos una pila; el de «este programa termina» no tiene decisor posible. Saber en qué peldaño está un lenguaje dice con qué herramienta se resuelve (una expresión regular, un analizador sintáctico, una verificación a medias) y cuándo ninguna basta.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Sea $\Sigma = \{a, b, c\}$. ¿Cuántas cadenas de largo exactamente 4 hay? ¿Y de largo a lo sumo 4? Da una fórmula para largo a lo sumo $n$.

**Pista.** Cada posición se elige entre tres símbolos. Para «a lo sumo», suma los largos 0 al 4.

**Solución.** Hay $3^4 = 81$ de largo 4. De largo a lo sumo 4, $1 + 3 + 9 + 27 + 81 = 121$. En general, $\sum_{i=0}^{n} 3^i = \frac{3^{n+1} - 1}{2}$; con $n = 4$, $\frac{243 - 1}{2} = 121$.

**Ejercicio 1.2** ★☆☆. Con $x = 01$ y $y = 110$, calcula $xy$, $yx$, $|xy|$, $(xy)^R$ y $y^R x^R$, y verifica la proposición [Proposición 1.2](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-reverso).

**Pista.** Escribe las cadenas pegadas y luego al revés, símbolo por símbolo.

**Solución.** $xy = 01110$, $yx = 11001$, $|xy| = 5 = 2 + 3$. $(xy)^R = 01110$ (es un palíndromo). $y^R = 011$ y $x^R = 10$, así que $y^R x^R = 01110$. Coinciden.

**Ejercicio 1.3** ★☆☆. Di, para cada cadena, a qué lenguajes del curso pertenece: $0110$, $111$, $(()))($, $aabbbcc$, $\varepsilon$.

**Pista.** Para DIV3 calcula el valor; para PAREN lleva un contador; para ABC cuenta cada letra y mira el orden.

**Solución.** $0110$ vale 6, así que está en DIV3. $111$ vale 7, no. $(()))($ no está en PAREN: el contador baja de 0 en el quinto símbolo. $aabbbcc$ no está en ABC: hay 2, 3 y 2 letras. $\varepsilon$ está en DIV3 (vale 0), en PAREN y en ABC ($n = 0$): pertenece a los tres, aunque cada uno trabaje sobre un alfabeto distinto.

**Ejercicio 1.4** ★★☆. Demuestra que $\emptyset \ne \{\varepsilon\}$ y calcula, para cualquier $A$, los lenguajes $A\emptyset$ y $A\{\varepsilon\}$. ¿Qué es $\emptyset^*$?

**Pista.** $AB$ está formado por todas las cadenas $xy$ con $x \in A$ y $y \in B$: si $B$ no tiene ninguna, no hay con qué formar.

**Solución.** $\{\varepsilon\}$ tiene un elemento y $\emptyset$ ninguno, así que son distintos. $A\emptyset = \emptyset$, porque no existe $y \in \emptyset$ con que formar $xy$. $A\{\varepsilon\} = \{x\varepsilon : x \in A\} = A$. Por la definición de estrella, $\emptyset^* = \{\varepsilon\} \cup \emptyset \cup \emptyset\emptyset \cup \cdots = \{\varepsilon\}$: concatenar cero cadenas de $\emptyset$ da $\varepsilon$, y concatenar una o más no se puede.

**Ejercicio 1.5** ★★☆. Demuestra que el conjunto de los lenguajes **finitos** sobre $\{0,1\}$ es numerable.

**Pista.** Escribe un lenguaje finito como una sola cadena, poniendo un símbolo nuevo $\#$ después de cada palabra. Después usa que un subconjunto infinito de un conjunto numerable es numerable.

**Solución.** Si $L = \{w_1, \dots, w_k\}$ con las $w_i$ en orden canónico, asignamos a $L$ la cadena $w_1 \# w_2 \# \cdots \# w_k \#$ sobre $\{0, 1, \#\}$, con un $\#$ después de **cada** palabra. Así $\emptyset$ recibe la cadena vacía y $\{\varepsilon\}$ recibe $\#$: no se confunden. Cada cadena determina el lenguaje (se parte por los $\#$ y cada trozo es una palabra), así que la asignación es inyectiva. Los lenguajes finitos corresponden entonces a un subconjunto de $\{0,1,\#\}^*$, que es numerable por el teorema [Teorema 1.3](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-sigma-numerable). Un subconjunto de un conjunto numerable es finito o numerable, y los lenguajes finitos son infinitos (por ejemplo, $\{0^n\}$ para cada $n$), así que son numerables.

**Ejercicio 1.6** ★★★. Un lenguaje es **cofinito** si su complemento es finito. Demuestra que hay una cantidad no numerable de lenguajes sobre $\{0,1\}$ que no son ni finitos ni cofinitos.

**Pista.** Usa el ejercicio anterior para los finitos, relaciona los cofinitos con los finitos mediante el complemento, y compara con el teorema de Cantor.

**Solución.** Sea $F$ el conjunto de los lenguajes finitos, numerable por el ejercicio 5. El complemento $L \mapsto \overline{L}$ es una biyección entre $F$ y el conjunto $C$ de los cofinitos, así que $C$ también es numerable, y $F \cup C$, unión de dos numerables, también lo es. Si el conjunto de los lenguajes que no son finitos ni cofinitos fuera numerable, $\mathcal{P}(\Sigma^*)$, que es la unión de este con $F \cup C$, sería numerable, en contra del teorema [Teorema 1.6](https://aaramirez.github.io/teoria-de-la-computacion/01-que-es-computar.html#c1-cantor). Entonces no es numerable.

## La idea clave

Un procedimiento «mecánico» no tuvo definición hasta 1936, cuando Church con el cálculo lambda, Kleene con las funciones recursivas y Turing con sus máquinas dieron tres definiciones que calculan exactamente lo mismo, y con ellas se pudo probar que el *Entscheidungsproblem* de Hilbert no tiene solución. Las máquinas leen cadenas de un alfabeto, que forman un conjunto infinito pero numerable, $\Sigma^*$. Un problema de sí o no se codifica como el conjunto de las cadenas con respuesta «sí»: un lenguaje. Como los programas son textos finitos, hay a lo sumo tantos como cadenas; como los lenguajes son todos los subconjuntos de $\Sigma^*$, la diagonal de Cantor muestra que hay más lenguajes que programas, y casi todos los problemas no tienen programa. El curso ordena las máquinas por su memoria, el estado, la pila y la cinta, y para cada lenguaje busca la más simple que lo reconoce. Todo problema de decisión es un conjunto de cadenas: decidirlo es reconocer ese lenguaje.

## Pruébate

### Pruébate

- **¿Qué pedía el *Entscheidungsproblem*?**
  Respuesta: Un procedimiento mecánico que, dada una fórmula de la lógica de primer orden, termine siempre y diga si es válida. Church y Turing demostraron en 1936 que no existe.
- **¿Por qué hizo falta una definición de «algoritmo» para demostrar que no existía un método?**
  Respuesta: Porque para probar que ningún método funciona hay que hablar de todos los métodos posibles, y eso exige saber con exactitud qué es un método.
- **¿Qué es la cadena vacía, y por qué $\emptyset \ne \{\varepsilon\}$?**
  Respuesta: La cadena vacía $\varepsilon$ es la de largo 0. $\{\varepsilon\}$ es un lenguaje con una cadena (la vacía); $\emptyset$ es el lenguaje sin ninguna cadena.
- **¿Cómo se codifica «¿es 9 múltiplo de 3?» como un problema sobre lenguajes?**
  Respuesta: Se escribe 9 en binario, $1001$, y se pregunta si esa cadena pertenece a $\text{DIV3}$. Responder el problema es decidir la pertenencia.
- **¿Por qué $\Sigma^*$ es numerable aunque sea infinito?**
  Respuesta: Porque las cadenas se pueden ordenar por largo y luego alfabéticamente: antes de cualquier cadena hay solo un número finito, así que cada una ocupa un lugar finito de la lista.
- **¿Cómo se concluye que hay lenguajes que ninguna máquina reconoce?**
  Respuesta: Las máquinas se describen con cadenas finitas, así que son numerables; los lenguajes, por la diagonal de Cantor, no. Entonces sobran lenguajes sin máquina.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dicen exactamente los dos teoremas de incompletitud de Gödel, y en qué se parece su demostración a la diagonal de este capítulo?
   Pista: busca «teoremas de incompletitud de Gödel autorreferencia».
2. ¿Qué es el cálculo lambda, y cómo se escribe en él el número 2 o la suma?
   Pista: busca «numerales de Church lambda cálculo».
3. ¿Cómo reparte UTF-8 (*Unicode Transformation Format, 8-bit*) los puntos de código en 1 a 4 bytes, y por qué un texto solo ASCII ya es UTF-8 válido?
   Pista: busca «UTF-8 variable length encoding bytes».
4. ¿Qué se sabe del trabajo de Presburger de 1929 y por qué la aritmética con solo suma sí es decidible?
   Pista: busca «aritmética de Presburger decidible».
5. ¿Qué dice la hipótesis del continuo y por qué no se puede demostrar ni refutar con los axiomas usuales de la teoría de conjuntos?
   Pista: busca «hipótesis del continuo independencia Gödel Cohen».

## Para saber más

### Para saber más

- [La tesis de Church-Turing](https://plato.stanford.edu/entries/church-turing/) · la Stanford Encyclopedia of Philosophy sobre qué se sabe y qué se discute, en inglés
- [Computabilidad y recursividad](https://plato.stanford.edu/entries/computability/) · otra entrada de la misma enciclopedia, con la historia de 1936, en inglés
- [On computable numbers](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf) · el artículo original de Turing de 1936, en inglés
- [Entscheidungsproblem](https://es.wikipedia.org/wiki/Entscheidungsproblem) · el artículo en castellano, con el contexto de Hilbert, Church y Turing
- [Diagonalización de Cantor](https://es.wikipedia.org/wiki/Diagonalizaci%C3%B3n_de_Cantor) · el argumento original sobre los números reales, en castellano
