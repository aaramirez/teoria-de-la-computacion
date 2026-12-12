# Teoría de la computación

> Qué puede calcular una máquina y a qué costo: autómatas finitos y expresiones regulares, gramáticas y autómatas de pila, máquinas de Turing, indecidibilidad, P, NP, el teorema de Cook-Levin y la complejidad en espacio.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/teoria-de-la-computacion/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Lenguajes regulares

La máquina más simple, sin memoria más allá de su estado: qué reconoce, cómo se describe y dónde se acaba.

### 01. Qué es computar: problemas como lenguajes

Alfabetos, cadenas y lenguajes; por qué cada problema de decisión es un lenguaje, y la escalera de máquinas del curso.

- Hilbert y el *Entscheidungsproblem*: ¿hay un método para todo?
- Turing, Church y Kleene en 1936: tres respuestas que coinciden
- Alfabetos, cadenas y operaciones sobre cadenas
- Lenguajes y problemas de decisión: responder sí o no
- Contables y no contables: hay más lenguajes que programas
- La escalera del curso: autómatas finitos, de pila y máquinas de Turing

**Laboratorios**

- Problemas como lenguajes: escribe cadenas y mira cuáles pertenecen a cada lenguaje del curso
- La diagonal de Cantor: intenta listar todos los lenguajes y mira cómo la diagonal construye uno que falta

**La idea clave:** Todo problema de decisión es un conjunto de cadenas: decidirlo es reconocer ese lenguaje.

### 02. Autómatas finitos deterministas

La máquina de estados: definición formal, diseño de autómatas y las operaciones que conservan la regularidad.

- Torniquetes, ascensores y máquinas expendedoras
- La definición formal: (Q, Σ, δ, q₀, F)
- Diseñar un AFD: los binarios divisibles entre tres
- Lenguajes regulares
- La construcción producto: unión e intersección
- El complemento y las propiedades de cierre

**Laboratorios**

- El editor de autómatas: dibuja estados y transiciones, escribe una cadena y mira el recorrido paso a paso
- Retos de diseño: construye el AFD de un lenguaje y el laboratorio te muestra la cadena que lo contradice

**La idea clave:** Un autómata finito solo recuerda en qué estado está: su memoria es el número de estados.

### 03. No determinismo y la construcción de subconjuntos

Autómatas que adivinan, por qué no ganan poder y cuánto cuesta quitarles la adivinanza.

- El AFN: varios caminos a la vez
- Transiciones ε
- La construcción de subconjuntos (Rabin y Scott, 1959), demostrada
- El precio: 2ⁿ estados en el peor caso
- Cierre bajo concatenación y estrella de Kleene
- El no determinismo como idea: reaparece en NP

**Laboratorios**

- El AFN que se clona: mira todos los estados activos a la vez mientras lee la cadena
- De AFN a AFD: aplica la construcción de subconjuntos y mira crecer el autómata para «el n-ésimo símbolo desde el final es 1»

**La idea clave:** Adivinar no da más poder a un autómata finito, pero puede ahorrar exponencialmente estados.

### 04. Expresiones regulares y el teorema de Kleene

Las expresiones regulares describen exactamente lo mismo que los autómatas finitos, y se pasa de una forma a la otra.

- Unión, concatenación y estrella
- El teorema de Kleene: expresiones y autómatas son equivalentes
- La construcción de Thompson: de la expresión al AFN
- Eliminación de estados: del autómata a la expresión
- Las *regex* de los lenguajes de programación: lo que agregan y lo que ya no es regular
- Retroceso catastrófico y ReDoS (la seguridad está en Seguridad informática)
- Los analizadores léxicos se construyen en Compiladores

**Laboratorios**

- Thompson animado: escribe una expresión regular y mira armarse el AFN pieza por pieza
- Retroceso contra autómata: la misma expresión con un motor de retroceso y con uno de autómata, y el tiempo de cada uno

**La idea clave:** Tres descripciones, un solo concepto: AFD, AFN y expresión regular definen los mismos lenguajes.

### 05. Los límites de lo regular: bombeo y Myhill-Nerode

Demostrar que un lenguaje no es regular y encontrar el autómata mínimo que reconoce uno que sí lo es.

- Los paréntesis balanceados: lo que un autómata no puede contar
- El lema de bombeo, demostrado y usado como juego contra un adversario
- El teorema de Myhill-Nerode: clases de equivalencia y estados
- Minimización de autómatas: el algoritmo de Hopcroft
- Propiedades decidibles: vacuidad, finitud y equivalencia

**Laboratorios**

- El juego del bombeo: el adversario elige p, tú eliges la cadena, él la parte y tú la bombeas fuera del lenguaje
- Minimización: marca los pares de estados distinguibles y mira fusionarse los equivalentes

**La idea clave:** Un lenguaje es regular si y solo si tiene un número finito de clases de Myhill-Nerode.

## Parte 2 · Lenguajes libres de contexto

Una pila de memoria basta para la estructura anidada de los lenguajes de programación.

### 06. Gramáticas libres de contexto

Reglas que generan lenguajes: derivaciones, árboles sintácticos, ambigüedad, la forma normal de Chomsky y CYK.

- Chomsky (1956) y la gramática de las lenguas
- Reglas, derivaciones y árboles sintácticos
- Ambigüedad: el *else* colgante y la precedencia de operadores
- La forma normal de Chomsky
- El algoritmo CYK: decidir si una cadena pertenece en O(n³)
- BNF y la gramática de un lenguaje real; los analizadores LL y LR están en Compiladores

**Laboratorios**

- El generador de derivaciones: escribe una gramática y mira el árbol de cada cadena, o los dos árboles si es ambigua
- La tabla de CYK que se llena diagonal por diagonal

**La idea clave:** Una gramática libre de contexto describe estructura anidada, y su árbol sintáctico es lo que lee un compilador.

### 07. Autómatas de pila y la jerarquía de Chomsky

Un autómata con una pila reconoce justo los lenguajes libres de contexto; más allá están los sensibles al contexto.

- Un autómata con una pila
- La equivalencia entre autómatas de pila y gramáticas
- Deterministas y no deterministas: aquí sí hay diferencia
- El lema de bombeo para lenguajes libres de contexto: aⁿbⁿcⁿ
- Propiedades de cierre y lo que no se puede decidir
- La jerarquía de Chomsky completa: autómatas linealmente acotados y lenguajes sensibles al contexto

**Laboratorios**

- El autómata de pila animado: mira la pila crecer y vaciarse con los paréntesis balanceados
- La jerarquía de Chomsky interactiva: ubica cada lenguaje del curso en su escalón y mira el contraejemplo del escalón de abajo

**La idea clave:** Agregar una pila permite contar anidamientos; dos pilas ya son una máquina de Turing.

## Parte 3 · Computabilidad

La máquina más poderosa que se conoce, lo que puede calcular y lo que no podrá calcular nunca.

### 08. Máquinas de Turing y la tesis de Church-Turing

Una cinta, un cabezal y una tabla de reglas bastan para cualquier cómputo; la máquina universal es la idea del programa almacenado.

- El modelo de Turing (1936): una persona que calcula con lápiz y papel
- Definición formal y configuraciones
- Programar una máquina de Turing: aⁿbⁿcⁿ
- Variantes equivalentes: varias cintas, no determinismo, cinta infinita a ambos lados
- La máquina universal y el programa almacenado
- Otros modelos equivalentes: el cálculo lambda, las funciones recursivas y los sistemas de reescritura (el cálculo lambda a fondo está en Lenguajes de programación)
- La tesis de Church-Turing y lo que afirma de verdad

**Laboratorios**

- La máquina de Turing animada: escribe la tabla de reglas, carga la cinta y mira el cabezal trabajar
- El castor afanoso: prueba máquinas de 2 y 3 estados y busca la que más unos escribe antes de detenerse
- La máquina universal: carga la descripción de otra máquina en la cinta y mira cómo la simula

**La idea clave:** Una sola máquina, la universal, puede ejecutar a cualquier otra: el programa también es un dato.

### 09. Indecidibilidad y el problema de la parada

Decidible, reconocible y lo que está fuera de ambos: la demostración por diagonalización de que la parada es indecidible.

- Decidir y reconocer: la máquina que siempre responde y la que puede quedarse pensando
- Lenguajes decidibles sobre autómatas y gramáticas
- El problema de la parada es indecidible, demostrado por diagonalización
- Reconocible y co-reconocible: decidible es ambas cosas
- Un lenguaje que no es ni siquiera reconocible
- Lo que esto significa para un programador: no existe el depurador perfecto

**Laboratorios**

- El programa paradójico: construye el programa que contradice a cualquier supuesto detector de parada y mira dónde falla
- ¿Se detiene? Ejecuta la sucesión de Collatz desde números distintos y mira por qué no hay respuesta general a la vista

**La idea clave:** Si un programa pudiera predecir a todos los programas, podría predecirse a sí mismo y contradecirse.

### 10. Reducciones y el teorema de Rice

Transformar un problema en otro para heredar su indecidibilidad, y por qué casi toda pregunta sobre lo que hace un programa es indecidible.

- Reducir: si pudiera resolver B, resolvería A
- Reducciones por mapeo
- El teorema de Rice, demostrado
- El problema de correspondencia de Post: dominós indecidibles
- La validez en lógica de primer orden es indecidible (la lógica está en Lógica simbólica)
- Ecuaciones diofánticas: el décimo problema de Hilbert y el teorema de Matiyasevich
- La complejidad de Kolmogorov y su incomputabilidad (la información está en Teoría de la información)

**Laboratorios**

- El tablero de reducciones: arrastra flechas entre problemas y mira cómo se propaga la indecidibilidad
- Los dominós de Post: busca una secuencia que haga coincidir arriba y abajo en casos que tienen solución y en uno que no

**La idea clave:** Para mostrar que un problema es difícil, se reduce a él uno que ya se sabe difícil.

## Parte 4 · Complejidad

No basta con que se pueda calcular: importa con cuánto tiempo y cuánto espacio.

### 11. Tiempo, P y NP

Las clases de complejidad en tiempo, la diferencia entre encontrar y verificar, y la pregunta del millón de dólares.

- Medir el tiempo de una máquina de Turing (la notación O está en Algoritmos)
- La clase P: lo que se resuelve en tiempo polinomial
- La clase NP con verificadores: un certificado que se comprueba rápido
- NP con máquinas no deterministas: la misma clase
- Ejemplos: ruta hamiltoniana, clique, suma de subconjuntos y el acertijo de la cebra
- P frente a NP: por qué importa y qué pasaría si fueran iguales
- coNP y la asimetría entre probar sí y probar no

**Laboratorios**

- Encontrar frente a verificar: resuelve un sudoku grande y luego comprueba una solución dada, con el tiempo de cada uno
- Crecimiento polinomial y exponencial: mueve n y mira cuándo 2ⁿ deja atrás a n³

**La idea clave:** NP es lo que se verifica rápido; P es lo que se resuelve rápido; nadie sabe si son lo mismo.

### 12. NP-completitud y el teorema de Cook-Levin

Reducciones polinomiales, la demostración completa de que SAT es NP-completo y la cadena de problemas que la siguen.

- Reducciones en tiempo polinomial
- NP-difícil y NP-completo
- El teorema de Cook-Levin, demostrado: una computación entera escrita como fórmula
- De SAT a 3-SAT
- La cadena de Karp (1972): clique, cobertura de vértices, ciclo hamiltoniano y suma de subconjuntos
- NP-completo en la práctica: horarios, rutas, empaquetado y videojuegos
- Qué hacer frente a un NP-difícil: solucionadores SAT (en Lógica simbólica), aproximación (en Algoritmos avanzados) y heurísticas

**Laboratorios**

- El tablero de Cook-Levin: una máquina de Turing pequeña, su tabla de configuraciones y las cláusulas que la describen
- Reducción en vivo: dibuja un grafo, conviértelo en una instancia de 3-SAT o de clique y resuelve una para obtener la otra

**La idea clave:** Si un solo problema NP-completo se resuelve en tiempo polinomial, se resuelven todos.

### 13. Complejidad en espacio y el mapa de las clases

PSPACE, el teorema de Savitch, L y NL, los teoremas de jerarquía y las clases del azar y lo cuántico.

- Medir el espacio: la memoria que se reutiliza
- PSPACE y el teorema de Savitch: el no determinismo cuesta poco en espacio
- TQBF y los juegos: PSPACE-completo
- L y NL: la alcanzabilidad en un grafo
- Los teoremas de jerarquía: más tiempo permite resolver más
- Azar y cuántica: BPP y BQP (los algoritmos cuánticos están en Computación cuántica)
- Funciones de un solo sentido: la complejidad como base de la criptografía (en Criptografía)

**Laboratorios**

- El juego de fórmulas cuantificadas: tú y la máquina se turnan para fijar variables y mira por qué es un juego PSPACE
- El mapa de las clases: explora L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE ⊆ EXPTIME con un problema de ejemplo en cada una y lo que se sabe de cada inclusión

**La idea clave:** El espacio se reutiliza y el tiempo no: por eso las clases de espacio se comportan distinto.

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

---

# Autómatas finitos deterministas

*Un torniquete no recuerda cuántas personas pasaron: solo sabe si está bloqueado o libre. Esa memoria mínima, un número fijo de estados y nada más, es el modelo de máquina más simple que existe, y alcanza para más de lo que parece: validar un texto, dividir un número binario entre tres, o decidir cuándo una máquina entrega el pasaje. Este capítulo la define con precisión, diseña autómatas, demuestra que funcionan y muestra con qué operaciones se pueden combinar sin salir de la familia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Torniquetes, ascensores y máquinas expendedoras

Un torniquete de metro tiene dos situaciones posibles: **bloqueado** o **libre**. Si le metes una moneda estando bloqueado, se libera; si lo empujas estando libre, deja pasar y se bloquea de nuevo. Si lo empujas bloqueado o le metes otra moneda libre, no pasa nada. Eso es todo lo que sabe, y todo lo que necesita saber: no cuenta cuánta gente pasó ni cuánto pagó cada una. Su **estado** resume el pasado en lo único que importa para el futuro.

Un ascensor de tres pisos es otro ejemplo: su estado es el piso en que está, y los botones «subir» y «bajar» lo cambian (en el último piso, «subir» no hace nada). Un semáforo, un candado de combinación, el modo del reloj despertador, la pantalla actual de un cajero automático: son **máquinas de estados** (*state machines*). Observa un rasgo común: en cada situación, cada evento tiene **una sola** consecuencia. Eso es lo que significa ser **determinista**.

Pasemos a un ejemplo con números, que recorrerá varios capítulos: la máquina de pasajes de la estación Mirador, en Ciudad Ejemplo. Acepta monedas de 1, 2 y 5, y el pasaje cuesta 10. Su estado es el **crédito acumulado**, de 0 a 10. Cada moneda sube el crédito, y cuando llega a 10 la máquina entrega el pasaje. Elegimos esta regla para el exceso: lo que pasa de 10 se devuelve como vuelto, y el crédito se queda en 10. Así, con 8 de crédito, una moneda de 5 lleva al estado 10, y los 3 sobrantes salen en la bandeja.

La máquina tiene 11 estados, pero lo que importa es lo que **no** recuerda. Hay 10 maneras de juntar exactamente 10 con monedas de 1, 2 y 5 sin importar el orden, y 128 si el orden cuenta. Y hay 363 sucesiones de monedas que llegan a 10 o más por primera vez con su última moneda, las que hacen entregar el pasaje; la máquina no distingue entre ellas: solo sabe cuánto crédito hay. Olvidar es lo que hace pequeña a una máquina de estados, y es también su límite, como veremos en el capítulo 5.

*Diagrama: **Dos máquinas de estados.** A la izquierda, un torniquete con dos estados, bloqueado (el inicial) y libre; las flechas llevan el nombre del evento, moneda o empujar. A la derecha, la tabla de la máquina de pasajes: para cada crédito de 0 a 10, a qué crédito se pasa con una moneda de 1, de 2 o de 5. La fila del 10, en verde, es el estado en que se entrega el pasaje; allí cualquier moneda se devuelve y el crédito se queda en 10.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-diagrama-1))

Una máquina así se llama **autómata finito** (*finite automaton*), porque tiene un número finito de estados. Cuando la regla es de una sola consecuencia por evento, es un **autómata finito determinista** (*deterministic finite automaton*, **AFD**, *DFA* en inglés). En el capítulo 3 veremos qué pasa si se permite más de una: es el **no determinismo** (*nondeterminism*).

Hay una forma útil de ver la máquina de pasajes: como un **reconocedor de lenguaje** (*language recognizer*: una máquina que, dada una cadena, dice si pertenece al lenguaje). Las cadenas son sucesiones de monedas, sobre el alfabeto $\{1, 2, 5\}$, y el lenguaje es el de las sucesiones cuya suma llega a 10 o más. La máquina lee la sucesión una moneda a la vez, y al final su estado dice si el lenguaje la contiene: el crédito es 10 si y solo si la sucesión pertenece. Es el mismo cambio de lente del capítulo 1: **un problema de decisión como un conjunto de cadenas**.

> **En la práctica.** **Máquinas de estados en todas partes.** El protocolo TCP (*Transmission Control Protocol*, protocolo de control de transmisión), que mueve casi todo lo que viaja por Internet, se describe con un diagrama de estados (cerrado, escuchando, establecido, esperando cierre…) del que cada conexión sigue un recorrido. Las interfaces de usuario modernas se modelan con máquinas de estados, y bibliotecas como [XState](https://xstate.js.org/docs/) permiten escribirlas y simularlas, mientras el estándar [SCXML](https://www.w3.org/TR/scxml/) (*State Chart XML*) las describe en XML (*Extensible Markup Language*, lenguaje de marcado extensible). Un validador de UTF-8 (*Unicode Transformation Format, 8-bit*, la codificación que escribe cada carácter con 1 a 4 bytes y que usa casi todo el texto de la web) es un autómata finito: lee un byte a la vez y solo necesita saber cuántos bytes de continuación faltan. Y dentro de un procesador, los circuitos de control son máquinas de estados implementadas con registros y compuertas, tema de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html).

## La definición formal: (Q, Σ, δ, q₀, F)

La definición deja de lado el dibujo y lo reduce a cinco ingredientes.

**Definición 2.1** (autómata finito determinista). Un **AFD** es una **quíntupla** (*5-tuple*: cinco ingredientes en orden) $M = (Q, \Sigma, \delta, q_0, F)$ donde:

1. $Q$ es un conjunto finito de **estados**;
2. $\Sigma$ es un alfabeto;
3. $\delta : Q \times \Sigma \to Q$ es la **función de transición** (*transition function*): $\delta(q, a)$ es el estado al que se pasa desde $q$ al leer $a$;
4. $q_0 \in Q$ es el **estado inicial** (*start state*);
5. $F \subseteq Q$ es el conjunto de **estados finales** o de aceptación (*accepting states*).

Fíjate en que $\delta$ es una **función total** (*total function*: definida para toda pareja posible): para cada estado y cada símbolo hay exactamente un estado siguiente. Si en un dibujo falta una flecha, se supone un **estado trampa** (*dead state* o *sink*), del que no se sale y que no es final. Es costumbre no dibujarlo, pero en las demostraciones existe siempre.

La máquina empieza en $q_0$, lee la cadena símbolo por símbolo y se mueve. Para decirlo con precisión, extendemos $\delta$ de símbolos a cadenas:

$$
\hat{\delta}(q, \varepsilon) = q, \qquad \hat{\delta}(q, wa) = \delta(\hat{\delta}(q, w), a).\tag{2.1}
$$

En palabras: $\hat\delta(q, w)$ es el estado en que termina la máquina si empieza en $q$ y lee $w$. El **recorrido** (*run*) de $w = a_1 a_2 \cdots a_n$ es la sucesión de estados $r_0 = q_0$, $r_i = \delta(r_{i-1}, a_i)$, y su último estado es $\hat\delta(q_0, w)$.

**Definición 2.2** (lenguaje de un AFD). $M$ **acepta** (*accepts*) la cadena $w$ si $\hat\delta(q_0, w) \in F$, y la **rechaza** (*rejects*) en caso contrario. El **lenguaje de $M$** es el conjunto de las cadenas que acepta: $L(M) = \{\, w \in \Sigma^* : \hat\delta(q_0, w) \in F \,\}$.

Una propiedad que usaremos todo el capítulo es que se puede cortar la lectura en cualquier parte.

**Lema 2.3** (lectura por partes). Para todo estado $q$ y todas las cadenas $x$ e $y$: $\hat\delta(q, xy) = \hat\delta(\hat\delta(q, x), y)$.

**Demostración · [Lema 2.3](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-delta-concat).** Por inducción en $|y|$. Si $y = \varepsilon$, ambos lados valen $\hat\delta(q, x)$, por la primera igualdad de [(2.1)](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#eq:c2-delta-hat). Si vale para $y$ y tomamos $ya$ con $a$ un símbolo, por la segunda igualdad $\hat\delta(q, xya) = \delta(\hat\delta(q, xy), a)$, que por la hipótesis inductiva es $\delta(\hat\delta(\hat\delta(q,x), y), a)$, y eso es $\hat\delta(\hat\delta(q,x), ya)$ por la misma igualdad. $\blacksquare$

∎

El torniquete, escrito como quíntupla, es $Q = \{\text{bloqueado}, \text{libre}\}$, $\Sigma = \{\text{moneda}, \text{empujar}\}$, $q_0 = \text{bloqueado}$, $F = \{\text{libre}\}$, y $\delta$ la tabla de sus cuatro transiciones. La máquina de pasajes tiene $Q = \{0, 1, \dots, 10\}$, $\Sigma = \{1, 2, 5\}$, $\delta(q, c) = \min(10, q + c)$, $q_0 = 0$ y $F = \{10\}$. En cada caso, **la definición no pide nada más**: ni una cinta, ni una memoria auxiliar. Los estados son toda la memoria.

## Diseñar un AFD: los binarios divisibles entre tres

Vamos a diseñar una máquina con un problema que no parece de estados finitos: dada una cadena binaria, escrita con el bit más significativo primero, ¿es el número que representa un múltiplo de 3? La cadena puede tener un millón de bits, y la máquina solo puede recordar un número fijo de cosas.

> **Imagínalo así.** Piensa en una persona que recibe, uno a uno, los dígitos de un número larguísimo y tiene que decir al final si es múltiplo de 3, sin papel. No puede acordarse del número entero. Pero hay un truco: al llegar un dígito nuevo, el número leído hasta ahora pasa de $v$ a $2v + b$ (en binario) y basta recordar el **resto** de $v$ entre 3, que solo puede ser 0, 1 o 2. De todo el pasado, solo hay tres cosas que valga la pena recordar.

La receta general para diseñar un AFD tiene tres pasos: (1) decidir **qué hay que recordar** del pasado, lo mínimo que alcance para responder; (2) hacer **un estado por cada cosa que se recuerda**; (3) escribir lo que pasa al leer cada símbolo. Para DIV3, lo que se recuerda es el resto $r = v \bmod 3$. Hace falta ver que alcanza: si el número leído vale $v$, al leer el bit $b$ pasa a valer $2v + b$, y

$$
(2v + b) \bmod 3 = \bigl(2\,(v \bmod 3) + b\bigr) \bmod 3,\tag{2.2}
$$

de modo que el nuevo resto depende solo del resto anterior y del bit. Los estados son $q_0, q_1, q_2$ (el subíndice es el resto), el inicial es $q_0$ (la cadena vacía vale 0) y el único final también es $q_0$:

|  | leyendo 0 | leyendo 1 |
|---|---|---|
| $q_0$ | $q_0$ | $q_1$ |
| $q_1$ | $q_2$ | $q_0$ |
| $q_2$ | $q_1$ | $q_2$ |

Es decir, $\delta(q_r, b) = q_{(2r + b) \bmod 3}$. Con $1001$ (que vale 9) el recorrido es $q_0, q_1, q_2, q_1, q_0$ y la máquina acepta. Con $1101$ (13), es $q_0, q_1, q_0, q_0, q_1$: termina en $q_1$ y rechaza. Mira que los estados del recorrido son los restos de los prefijos: $1, 2, 4, 9$ dejan restos $1, 2, 1, 0$.

*Diagrama: **El AFD de DIV3.** A la izquierda, el autómata: tres estados que son los restos 0, 1 y 2; $q_0$ (doble círculo, en verde) es inicial y final. Con 0 se va de $q_1$ a $q_2$ y de $q_2$ a $q_1$; con 1, de $q_0$ a $q_1$ y de $q_1$ a $q_0$; los lazos son $q_0$ con 0 y $q_2$ con 1. A la derecha, dos recorridos: $1001$, de valor 9, termina en $q_0$ y se acepta; $1101$, de valor 13, termina en $q_1$ y se rechaza. Bajo cada flecha, el resto del prefijo leído.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-diagrama-2))

Falta lo más importante: demostrar que la máquina hace lo que decimos. Un dibujo convence, pero no prueba nada.

**Teorema 2.4** (el AFD de DIV3 es correcto). Sea $M$ el AFD de la tabla anterior. Para toda cadena binaria $w$ se cumple $\hat\delta(q_0, w) = q_{v(w) \bmod 3}$, donde $v(w)$ es el valor de $w$ en binario ($v(\varepsilon) = 0$). En consecuencia, $L(M) = \text{DIV3}$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-div3).** Por inducción en $|w|$. Si $w = \varepsilon$: $\hat\delta(q_0, \varepsilon) = q_0 = q_{0 \bmod 3}$. Supongamos que vale para $w$ y sea $b$ un bit. Como $v(wb) = 2\,v(w) + b$, por [(2.2)](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#eq:c2-resto) su resto es $(2\,r + b) \bmod 3$ con $r = v(w) \bmod 3$. Por la definición de $\hat\delta$ y la hipótesis inductiva, $\hat\delta(q_0, wb) = \delta(\hat\delta(q_0, w), b) = \delta(q_r, b) = q_{(2r + b) \bmod 3}$, que es $q_{v(wb) \bmod 3}$. Para el lenguaje: $M$ acepta $w$ si y solo si $\hat\delta(q_0, w) = q_0$, es decir, si y solo si $v(w) \bmod 3 = 0$. $\blacksquare$

∎

La demostración tiene la forma que usaremos siempre: se enuncia un **invariante** (*invariant*: una propiedad que sigue cierta después de cada paso) sobre lo que significa cada estado («estar en $q_r$ quiere decir que lo leído vale $r$ módulo 3») y se demuestra por inducción. Es la parte seria del diseño; el dibujo es lo fácil.

Otro diseño, esta vez del lenguaje de las cadenas que **terminan en 01**. ¿Qué hay que recordar? Cuánto de «01» se lleva escrito al final: nada, un 0, o un 01 completo. Son tres estados: $q_0$ («aún nada útil»), $q_1$ («acabo de leer un 0») y $q_2$ («terminé en 01», el final). Desde $q_0$, un 0 lleva a $q_1$ y un 1 se queda en $q_0$; desde $q_1$, un 0 se queda en $q_1$ (el último 0 sigue siendo candidato) y un 1 lleva a $q_2$; desde $q_2$, un 0 lleva a $q_1$ y un 1 a $q_0$. El invariante es «el estado dice el trozo más largo de 01 que es sufijo de lo leído». Esa misma idea, recordar el sufijo útil, es la del algoritmo de búsqueda de cadenas de Knuth, Morris y Pratt, que es un autómata finito disfrazado: lo explica [Algoritmos](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html).

> **Laboratorio interactivo: El editor de autómatas: dibuja estados y transiciones, escribe una cadena y mira el recorrido paso a paso**
>
> Carga el autómata de DIV3, escribe 1001 y pulsa «Paso» hasta el final: el estado actual va en ámbar y la última flecha usada en azul. Después prueba 1101. Cambia el autómata: agrega un estado, ponle transiciones con la lista «De… leyendo… va a…», hazlo final o inicial y mira qué cadenas se aceptan. Borra una transición y mira cómo la máquina se atasca: sin una flecha por cada estado y símbolo, no es un AFD completo. Elige el ejemplo «Empezar de cero: un solo estado» y construye el de las cadenas que terminan en 01.
>
> Toca un estado del dibujo para elegirlo (borde punteado). Con los botones lo haces inicial, final o lo quitas; para una transición elige de qué estado sale, con qué símbolo y adónde va: «Poner transición» reemplaza la que hubiera, porque un AFD tiene exactamente una por cada estado y símbolo. En ámbar, el estado actual; la flecha azul es la última transición usada; el estado se pone verde si la cadena se acepta y rojo si se rechaza. Prueba el ejemplo de DIV3 con 1001 y con 1101, y luego borra una transición y mira cómo se atasca.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-lab-1

### Práctica (en la terminal): Un AFD en Python: la clase `AFD` y el autómata de DIV3

Vas a escribir el módulo `afd.py`, que usarás en los capítulos siguientes del curso. Usa la carpeta `teoria` y el entorno virtual del capítulo 1.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS
cd ~/teoria
source .venv/bin/activate

# Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `afd.py` dentro de `teoria`. Los estados pueden ser cualquier valor (números, textos, tuplas) y la tabla `delta` es un diccionario `{(estado, símbolo): estado}`. Los métodos `complemento`, `producto`, `alcanzables`, `minimo` y `aceptadas` los usarás más adelante, en este capítulo y en el 5.

```
"""Autómatas finitos deterministas (AFD), como en el capítulo 2 de «Teoría de la computación».

Un AFD se da con una tabla de transición `delta` (un diccionario {(estado, símbolo): estado}),
un estado inicial y un conjunto de estados finales. Los estados pueden ser cualquier valor
que se pueda usar como llave: números, cadenas, tuplas.
"""
from itertools import product as _producto

class AFD:
    def __init__(self, delta, inicial, finales):
        self.delta = dict(delta)
        self.inicial = inicial
        self.finales = set(finales)
        self.alfabeto = sorted({a for (_, a) in self.delta})
        estados = {q for (q, _) in self.delta} | set(self.delta.values()) | {inicial} | self.finales
        self.estados = sorted(estados, key=str)

    def recorrido(self, w):
        """Lista de estados que visita el autómata al leer w, empezando por el inicial."""
        q = self.inicial
        camino = [q]
        for a in w:
            if (q, a) not in self.delta:
                raise KeyError(f"falta la transición de {q!r} con {a!r}")
            q = self.delta[q, a]
            camino.append(q)
        return camino

    def acepta(self, w):
        """True si el autómata termina en un estado final."""
        return self.recorrido(w)[-1] in self.finales

    # Las operaciones de la sección «La construcción producto» y «El complemento».
    def complemento(self):
        """El mismo autómata con los finales intercambiados (la tabla debe ser total)."""
        return AFD(self.delta, self.inicial, set(self.estados) - self.finales)

    def producto(self, otro, modo="y"):
        """Autómata del producto: modo «y» es la intersección y «o» la unión.
        Solo se construyen los pares que se alcanzan desde el par inicial."""
        sigma = self.alfabeto
        ini = (self.inicial, otro.inicial)
        delta, pendientes, vistos = {}, [ini], {ini}
        while pendientes:
            p, q = pendientes.pop()
            for a in sigma:
                sig = (self.delta[p, a], otro.delta[q, a])
                delta[(p, q), a] = sig
                if sig not in vistos:
                    vistos.add(sig)
                    pendientes.append(sig)
        op = (lambda x, y: x and y) if modo == "y" else (lambda x, y: x or y)
        finales = {(p, q) for (p, q) in vistos if op(p in self.finales, q in otro.finales)}
        return AFD(delta, ini, finales)

    def alcanzables(self):
        """Los estados a los que se llega desde el inicial."""
        vistos, pendientes = {self.inicial}, [self.inicial]
        while pendientes:
            q = pendientes.pop()
            for a in self.alfabeto:
                s = self.delta[q, a]
                if s not in vistos:
                    vistos.add(s)
                    pendientes.append(s)
        return vistos

    def minimo(self):
        """Número de estados del AFD mínimo equivalente (refinamiento de particiones; se explica en el capítulo 5)."""
        alc = sorted(self.alcanzables(), key=str)
        clase = {q: (q in self.finales) for q in alc}
        while True:
            firma = {q: (clase[q], tuple(clase[self.delta[q, a]] for a in self.alfabeto)) for q in alc}
            numeros = {f: i for i, f in enumerate(sorted(set(firma.values()), key=str))}
            nueva = {q: numeros[firma[q]] for q in alc}
            if len(set(nueva.values())) == len(set(clase.values())):
                return len(set(nueva.values()))
            clase = nueva

    def aceptadas(self, largo_max):
        """Todas las cadenas aceptadas de largo <= largo_max, en orden por largo y luego alfabético."""
        salida = []
        for n in range(largo_max + 1):
            for t in _producto(self.alfabeto, repeat=n):
                w = "".join(t)
                if self.acepta(w):
                    salida.append(w)
        return salida

# DIV3: los números binarios (el bit más significativo primero) divisibles entre 3.
# El estado q_r recuerda el resto de lo leído; al leer el bit b, el valor pasa de v a 2v + b.
DIV3 = AFD(
    delta={(f"q{r}", b): f"q{(2 * r + int(b)) % 3}" for r in range(3) for b in "01"},
    inicial="q0",
    finales={"q0"},
)

if __name__ == "__main__":
    for w in ["", "110", "1001", "1101", "10010"]:
        print(repr(w), DIV3.recorrido(w), "acepta" if DIV3.acepta(w) else "rechaza")
```

2. Corre `python afd.py`.
3. En una terminal de Python (`python`), escribe `from afd import DIV3` y prueba `DIV3.acepta("111111")`, `DIV3.recorrido("1100")` y `DIV3.aceptadas(5)`.

**Qué observar:** el programa imprime los recorridos del texto: `1001` pasa por `q0 q1 q2 q1 q0` y acepta; `1101`, por `q0 q1 q0 q0 q1` y rechaza; la cadena vacía se acepta, porque el estado inicial es final (vale 0). `DIV3.aceptadas(4)` devuelve 13 cadenas, contando la vacía, las mismas que contó la práctica del capítulo 1 con `int(w, 2) % 3`: el autómata, que solo recuerda un resto, coincide con la cuenta que usa el número entero. Si `DIV3.acepta("12")` falla con un `KeyError`, es porque `2` no está en el alfabeto: la tabla no tiene esa transición.

## Lenguajes regulares

**Definición 2.5** (lenguaje regular). Un lenguaje $L \subseteq \Sigma^*$ es **regular** (*regular*) si existe un AFD $M$ con $L(M) = L$.

Hasta aquí, tres lenguajes regulares: DIV3, las cadenas que terminan en 01 y los de pasajes. Hay muchos más, y no todos con el mismo aspecto. Los múltiplos de cualquier número $k$ en binario, o en decimal, son regulares con $k$ estados: el invariante es el resto módulo $k$. «El número de unos es par» lo es con dos estados. «Contiene la subcadena 11» lo es con tres.

**Proposición 2.6** (los lenguajes finitos son regulares). Todo lenguaje finito $L$ es regular.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-finito).** Sea $P$ el conjunto de los prefijos de las cadenas de $L$ (incluida $\varepsilon$), que es finito. Definimos el AFD con estados $P \cup \{\bot\}$, inicial $\varepsilon$, finales $L$, y transiciones $\delta(u, a) = ua$ si $ua \in P$ y $\delta(u, a) = \bot$ en otro caso, con $\delta(\bot, a) = \bot$. Por inducción en $|w|$ se tiene $\hat\delta(\varepsilon, w) = w$ si $w \in P$ y $\bot$ si no. Así que la máquina termina en un final exactamente cuando $w \in L$. $\blacksquare$

∎

Esa construcción es un **árbol de prefijos** (*trie*) con un estado trampa. Y señala la limitación esencial: un AFD **solo puede recordar un número fijo de cosas**, independiente del largo de la entrada. Con $n$ estados, la máquina tiene $\log_2 n$ bits de memoria. Para un lenguaje infinito eso obliga a que muchas cadenas «se confundan», es decir, que la máquina las trate igual a partir de ahí.

¿Qué lenguajes no son regulares? Los que obligan a recordar algo que crece con la entrada. $\text{PAREN}$ es el ejemplo clásico: para saber si los paréntesis están balanceados hay que llevar la cuenta de cuántos están abiertos, y esa cuenta no está acotada. La idea, que el capítulo 5 convierte en el **lema de bombeo** (*pumping lemma*) y en el **teorema de Myhill-Nerode** (*Myhill-Nerode theorem*, que caracteriza los regulares contando las cadenas distinguibles), cabe en tres líneas. Si una máquina con $n$ estados leyera las $n + 1$ cadenas $\texttt{(}^0, \texttt{(}^1, \dots, \texttt{(}^n$, dos de ellas, $\texttt{(}^i$ y $\texttt{(}^j$ con $i < j$, terminarían en el mismo estado, y a partir de ahí la máquina trataría igual a todo lo que venga después. Pero $\texttt{(}^i\texttt{)}^i$ está balanceada y $\texttt{(}^j\texttt{)}^i$ no. Ni $\text{PAREN}$ ni $\text{ABC}$ ni ningún lenguaje que cuente sin tope es regular.

> **Laboratorio interactivo: Retos de diseño: construye el AFD de un lenguaje y el laboratorio te muestra la cadena que lo contradice**
>
> Elige un reto y llena la tabla de transiciones. Cada cambio prueba tu autómata contra el lenguaje en las 511 cadenas de largo hasta 8, y te muestra la cadena más corta que lo contradice, con su recorrido en el dibujo. Empieza por «Número par de 1» (dos estados), sigue con «Terminan en 01» y con «No contienen 00» (un estado trampa), y termina con «El segundo símbolo desde el final es 1»: necesita 4 estados, y es la antesala del capítulo 3, donde la misma pregunta con el $n$-ésimo símbolo exigirá $2^n$.
>
> Alfabeto {0, 1}. Elige un reto y llena la tabla: para cada estado y símbolo, a qué estado se pasa («—» es que falta). Marca cuál es el inicial y cuáles son finales. Cada cambio prueba tu autómata contra el lenguaje en las 511 cadenas de largo hasta 8 y te muestra la cadena más corta que lo contradice, con su recorrido en el dibujo. Que pase todas las pruebas no es una demostración, pero un autómata equivocado casi siempre cae en una cadena corta. Intenta usar el menor número de estados posible.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-lab-2

## La construcción producto: unión e intersección

Tenemos DIV3. Queremos ahora los números binarios que son **múltiplos de 3 y pares**, es decir, múltiplos de 6. ¿Hay que diseñar todo de nuevo? No: hay una construcción general que combina dos autómatas. La idea es de sentido común: dos personas leen **la misma cadena** a la vez, cada una con su propia máquina, y se juntan sus estados en un par. La máquina combinada recuerda en qué estado está cada una.

**Definición 2.7** (el autómata producto). Sean $M_1 = (Q_1, \Sigma, \delta_1, p_0, F_1)$ y $M_2 = (Q_2, \Sigma, \delta_2, r_0, F_2)$ dos AFD sobre el mismo alfabeto. Su **producto** (*product construction*) es $M = (Q_1 \times Q_2, \Sigma, \delta, (p_0, r_0), F)$ con

$$
\delta\bigl((p, r), a\bigr) = \bigl(\delta_1(p, a),\ \delta_2(r, a)\bigr),
$$

y los finales $F_\cap = F_1 \times F_2$ para la intersección, o $F_\cup = (F_1 \times Q_2) \cup (Q_1 \times F_2)$ para la unión.

**Teorema 2.8** (corrección de la construcción producto). Con $F = F_\cap$, $L(M) = L(M_1) \cap L(M_2)$; con $F = F_\cup$, $L(M) = L(M_1) \cup L(M_2)$.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-producto).** Primero, por inducción en $|w|$, se tiene $\hat\delta\bigl((p, r), w\bigr) = \bigl(\hat\delta_1(p, w),\ \hat\delta_2(r, w)\bigr)$: para $w = \varepsilon$ ambos lados son $(p, r)$; y si vale para $w$, entonces para $wa$ el lado izquierdo es $\delta\bigl(\hat\delta((p,r), w), a\bigr) = \bigl(\delta_1(\hat\delta_1(p, w), a),\ \delta_2(\hat\delta_2(r, w), a)\bigr)$, que es el lado derecho. Ahora, $w \in L(M)$ si y solo si $\bigl(\hat\delta_1(p_0, w), \hat\delta_2(r_0, w)\bigr) \in F$. Con $F_\cap$ eso dice que $\hat\delta_1(p_0, w) \in F_1$ **y** $\hat\delta_2(r_0, w) \in F_2$, o sea $w \in L(M_1) \cap L(M_2)$. Con $F_\cup$ dice que alguna de las dos cosas ocurre, o sea $w \in L(M_1) \cup L(M_2)$. $\blacksquare$

∎

Apliquemos la construcción. Sea PAR el AFD de dos estados que acepta las cadenas vacías o que terminan en 0 (valor par): «par» es inicial y final, y «impar» se alcanza al leer un 1. El producto de DIV3 y PAR tiene $3 \times 2 = 6$ estados, y **todos se alcanzan** desde $(q_0, \text{par})$. La intersección, con el único final $(q_0, \text{par})$, es el conjunto de los múltiplos de 6; la unión, con cuatro finales, los números que son múltiplos de 3 o pares. Recorrido de $1001$: $(q_0, \text{par})$, $(q_1, \text{impar})$, $(q_2, \text{par})$, $(q_1, \text{par})$ y $(q_0, \text{impar})$. Termina en $(q_0, \text{impar})$: es múltiplo de 3, pero impar (9), y la intersección lo rechaza.

*Diagrama: **DIV3 × «valor par».** Los seis estados del producto en dos filas, par arriba e impar abajo, y tres columnas, $q_0$, $q_1$ y $q_2$. Leer un 0 lleva siempre a la fila de arriba y cambia la columna como en DIV3; leer un 1 lleva a la de abajo. El estado inicial es $(q_0, \text{par})$, que además es el único final de la intersección (doble círculo): los múltiplos de 6. En verde también están los finales solo de la unión: $(q_0, \text{impar})$, $(q_1, \text{par})$ y $(q_2, \text{par})$. En azul, los estados que no son finales de ninguna.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-diagrama-3))

El producto tiene a lo más $n \cdot m$ estados, pero **no siempre es mínimo**. Aquí, el de la intersección se puede achicar a 4 estados: el valor «par» solo importa cuando el resto es 0, porque con resto 1 o 2 hace falta leer al menos un bit más, y ese bit decide la paridad. Quedan cuatro clases: $(q_0, \text{par})$, $(q_0, \text{impar})$, $\{(q_1, \text{par}), (q_1, \text{impar})\}$ y $\{(q_2, \text{par}), (q_2, \text{impar})\}$: con resto 1 o 2 se fusionan el «par» y el «impar». El de la unión se reduce a 5: cuando el resto es 0, la unión se cumple sin importar la paridad, y esos dos estados se fusionan. El capítulo 5 enseña el algoritmo que encuentra el mínimo; el método `minimo` de la clase de la práctica ya lo aplica.

## El complemento y las propiedades de cierre

El complemento es todavía más simple: para aceptar lo que la máquina rechazaba, basta con **intercambiar** los finales y los no finales.

**Teorema 2.9** (el complemento de un lenguaje regular es regular). Si $M = (Q, \Sigma, \delta, q_0, F)$ es un AFD, entonces $M' = (Q, \Sigma, \delta, q_0, Q \setminus F)$ cumple $L(M') = \Sigma^* \setminus L(M)$.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-complemento).** $M$ y $M'$ tienen la misma $\delta$, así que $\hat\delta(q_0, w)$ es el mismo estado en las dos. Como $\delta$ es una función total, ese estado existe y es único para toda $w$. Entonces $w \in L(M')$ si y solo si $\hat\delta(q_0, w) \in Q \setminus F$, es decir, si y solo si $\hat\delta(q_0, w) \notin F$, es decir, si y solo si $w \notin L(M)$. $\blacksquare$

∎

La demostración usa, sin decirlo, que $\delta$ es **total**. Con una flecha que falta, la cadena se atasca y no llega a ningún estado: tanto $M$ como $M'$ la rechazarían, y $M'$ no sería el complemento. Es el motivo de la definición formal: hay que completar el autómata con un estado trampa **antes** de complementarlo (ejercicio 5). El complemento de DIV3 usa los mismos tres estados, con finales $q_1$ y $q_2$: los números con resto 1 o 2.

*Diagrama: **Complementar un AFD.** Dos copias del autómata de DIV3 con los mismos estados y flechas. A la izquierda, $M$, con final $\{q_0\}$: acepta los múltiplos de 3. A la derecha, el complemento, con finales $\{q_1, q_2\}$: acepta los números cuyo resto es 1 o 2. Lo único que cambia es qué estados tienen doble círculo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-diagrama-4))

Con el producto y el complemento tenemos las operaciones de conjuntos. Como $A \setminus B = A \cap \overline{B}$, la **diferencia** también. Un conjunto de lenguajes cerrado bajo ciertas operaciones, es decir, tal que aplicarlas a sus miembros da otro miembro, tiene la **propiedad de cierre** (*closure property*).

**Corolario 2.10** (cierre booleano). La clase de los lenguajes regulares es cerrada bajo unión, intersección, complemento y diferencia.

La unión y la intersección vienen del teorema [Teorema 2.8](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-producto); el complemento, del [Teorema 2.9](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-complemento); la diferencia, de componer los dos. De paso se obtienen leyes de De Morgan: $A \cap B = \overline{\overline{A} \cup \overline{B}}$.

*Diagrama: **Cierre de los lenguajes regulares.** Una tabla con la operación, cómo se construye el autómata y su tamaño. Unión, intersección y diferencia: el producto con $n \cdot m$ estados. Complemento: los mismos $n$ estados con los finales intercambiados. Concatenación, estrella y reverso: también cierran, pero se ven en el capítulo 3. Abajo, la advertencia de que el producto no siempre es mínimo: DIV3 × «valor par» tiene 6 estados y su mínimo es 4; la unión, 6 y 5.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#02-diagrama-5))

Estas propiedades sirven de dos maneras. Para **construir**: si ya tenemos autómatas para dos propiedades, tenemos para su combinación, sin diseñar nada. Para **demostrar que algo no es regular**: si $L$ fuera regular y $R$ lo es, entonces $L \cap R$ lo sería; para $L = \text{PAREN}$ y $R$ el lenguaje regular de «primero todos los $($ y después todos los $)$», la intersección es $\{(^n)^n : n \ge 0\}$, que ya vimos que exige contar sin tope. La concatenación, la estrella de Kleene y el reverso también conservan la regularidad, pero la demostración natural pasa por el no determinismo del capítulo 3.

### Práctica (en la terminal): El producto y el complemento con la clase `AFD`

Vas a construir los autómatas de múltiplos de 6, la unión y el complemento con los métodos de `afd.py`, y comprobarlos contra la cuenta con enteros. Usa la carpeta `teoria`, con el entorno virtual activado y `afd.py` de la práctica anterior.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS
cd ~/teoria
source .venv/bin/activate

# Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c02_producto.py` dentro de `teoria`:

```
"""Producto y complemento de autómatas finitos: múltiplos de 6 y la unión con «valor par».

Uso: python c02_producto.py   (necesita afd.py en la misma carpeta)
"""
import sys
from itertools import product

from afd import AFD, DIV3

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# PAR: la cadena es vacía o termina en 0 (el valor es par). Dos estados: «último bit 0» y «último bit 1».
PAR = AFD(
    delta={("p", "0"): "p", ("p", "1"): "i", ("i", "0"): "p", ("i", "1"): "i"},
    inicial="p",
    finales={"p"},
)

inter = DIV3.producto(PAR, "y")
union = DIV3.producto(PAR, "o")
comp = DIV3.complemento()

for nombre, m in [("DIV3", DIV3), ("PAR", PAR), ("DIV3 ∩ PAR", inter), ("DIV3 ∪ PAR", union), ("complemento de DIV3", comp)]:
    print(f"{nombre:22} {len(m.alcanzables())} estados alcanzables, mínimo {m.minimo()}")

print("Aceptadas por DIV3 ∩ PAR de largo <= 5:", [w or "ε" for w in inter.aceptadas(5)])

# Comprobación exhaustiva hasta largo 10: el autómata producto hace lo que dice la definición
malas = 0
for n in range(11):
    for t in product("01", repeat=n):
        w = "".join(t)
        v = int(w or "0", 2)
        malas += inter.acepta(w) != (v % 6 == 0)                       # múltiplos de 6
        malas += union.acepta(w) != (v % 3 == 0 or v % 2 == 0)         # múltiplo de 3 o par
        malas += comp.acepta(w) != (v % 3 != 0)                        # el resto no es 0
print("Cadenas de largo <= 10 donde un autómata se equivoca:", malas)

print("Recorrido de 1001 en el producto:", inter.recorrido("1001"))
```

2. Corre `python c02_producto.py`.
3. Cambia `PAR` para que acepte las cadenas que terminan en 1 (`finales={"i"}`) y mira qué lenguajes representa ahora la intersección.

**Qué observar:** DIV3 tiene 3 estados y PAR tiene 2. La intersección tiene 6 estados alcanzables y su mínimo es 4; la unión, 6 y 5; el complemento de DIV3 tiene los mismos 3 estados. La lista de las aceptadas por la intersección tiene 14 cadenas de largo hasta 5 (entre ellas `110`, de valor 6, y `10010`, de valor 18), todas múltiplos de 6. La comprobación exhaustiva de las 2.047 cadenas de largo hasta 10 da 0 errores: los tres autómatas hacen exactamente lo que dice la aritmética. Con tu cambio, la intersección son los múltiplos de 3 que terminan en 1, y las comprobaciones dejan de dar 0: ahora `PAR` ya no es «valor par», y el programa te lo hace notar.

> **Un caso real.** Los autómatas finitos nacieron de dos lados que no se conocían. En 1943, el neurofisiólogo Warren McCulloch y el lógico Walter Pitts propusieron un modelo de neurona que dispara o no según sus entradas: una red de ellas es una máquina con un número finito de estados. En 1951, Stephen Kleene (el de 1936) mostró en un informe de la corporación RAND que los eventos que reconoce una red así son exactamente los que describen las expresiones que hoy llamamos regulares, el tema del capítulo 4. Por el lado de los circuitos, George Mealy (1955) y Edward Moore (1956) describieron cómo diseñar circuitos secuenciales como máquinas de estados: de ellos vienen los dos tipos de autómata con salida que todavía se enseñan en electrónica digital, las máquinas de **Mealy** y de **Moore** (*Mealy and Moore machines*: en la primera la salida depende del estado y de la entrada; en la segunda, solo del estado). Michael Rabin y Dana Scott publicaron en 1959 el artículo que fijó la teoría moderna, con el no determinismo del capítulo 3, y que les valió el premio Turing en 1976.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Diseña el AFD de las cadenas binarias con un número **par** de unos (la cadena vacía cuenta). Da la tabla y el recorrido de $1011$.

**Pista.** ¿Qué hay que recordar de lo leído? Solo si el número de unos hasta ahora es par o impar.

**Solución.** Dos estados: $q_0$ (par, inicial y final) y $q_1$ (impar). Con 0, el estado no cambia; con 1, se alterna: $\delta(q_0, 0) = q_0$, $\delta(q_0, 1) = q_1$, $\delta(q_1, 0) = q_1$, $\delta(q_1, 1) = q_0$. El recorrido de $1011$ es $q_0, q_1, q_1, q_0, q_1$: termina en $q_1$ y rechaza, porque tiene tres unos.

**Ejercicio 2.2** ★☆☆. Una máquina de pasajes más pequeña acepta monedas de 1 y 2, y el pasaje cuesta 4. Escribe su quíntupla (con el mismo criterio de saturar el crédito) y el recorrido de la sucesión $2, 1, 2$. ¿Cuántas de las 8 sucesiones de tres monedas la hacen entregar el pasaje?

**Pista.** Los estados son 0, 1, 2, 3 y 4; $\delta(q, c) = \min(4, q + c)$. Una sucesión de tres monedas entrega el pasaje si su suma es al menos 4.

**Solución.** $Q = \{0, 1, 2, 3, 4\}$, $\Sigma = \{1, 2\}$, $\delta(q, c) = \min(4, q + c)$, $q_0 = 0$, $F = \{4\}$. El recorrido de $2, 1, 2$ es $0, 2, 3, 4$: entrega. De las 8 sucesiones de tres monedas, solo $1, 1, 1$ suma 3 y no llega; las otras 7 suman 4 o más y entregan.

**Ejercicio 2.3** ★★☆. Diseña un AFD para las cadenas binarias que **no contienen 00** (la vacía cuenta). Usa el método de la receta: qué recordar, estados, transiciones. Da el invariante.

**Pista.** Basta recordar si el último símbolo fue un 0 (que sería peligroso) o no, y si ya apareció 00 (entonces todo está perdido).

**Solución.** Tres estados: $a$ («el último símbolo no fue 0, o no hay», inicial), $b$ («el último fue 0») y $t$ (trampa: ya apareció 00). Finales: $a$ y $b$. Transiciones: $\delta(a, 0) = b$, $\delta(a, 1) = a$, $\delta(b, 0) = t$, $\delta(b, 1) = a$, $\delta(t, 0) = \delta(t, 1) = t$. Invariante: $\hat\delta(a, w) = t$ si $w$ contiene 00; si no, $b$ cuando $w$ termina en 0 y $a$ en cualquier otro caso. Se demuestra por inducción en $|w|$ mirando las cuatro transiciones que salen de $a$ y $b$.

**Ejercicio 2.4** ★★☆. Diseña el AFD de los binarios que son múltiplos de 5, demuéstralo y calcula el recorrido de $1111$ (15) y de $1100$ (12).

**Pista.** Igual que DIV3, pero con restos módulo 5: $\delta(q_r, b) = q_{(2r + b) \bmod 5}$.

**Solución.** Cinco estados $q_0, \dots, q_4$, inicial y final $q_0$. El invariante es $\hat\delta(q_0, w) = q_{v(w) \bmod 5}$, y se demuestra por inducción igual que el teorema [Teorema 2.4](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html#c2-div3), usando $(2v + b) \bmod 5 = (2\,(v \bmod 5) + b) \bmod 5$. Recorrido de $1111$: $q_0, q_1, q_3, q_2, q_0$: acepta. De $1100$: $q_0, q_1, q_3, q_1, q_2$: rechaza (12 deja resto 2).

**Ejercicio 2.5** ★★☆. Sea $M$ el autómata de dos estados con $Q = \{q_0, q_1\}$, $\Sigma = \{a, b\}$, inicial $q_0$, final $q_1$ y la única transición $\delta(q_0, a) = q_1$. ¿Qué lenguaje acepta? Si se intercambian finales y no finales sin tocar nada más, ¿se obtiene el complemento? Corrígelo.

**Pista.** Mira qué pasa con la cadena $b$ en el autómata original y en el intercambiado.

**Solución.** $M$ acepta solo $\{a\}$. Al intercambiar, el único final es $q_0$: acepta $\varepsilon$ y nada más, porque cualquier cadena no vacía se atasca o termina en $q_1$. El complemento verdadero, $\Sigma^* \setminus \{a\}$, incluye $b$, $aa$, etc., que se atascan. Hay que **completar** primero con un estado trampa $t$: $\delta(q_0, b) = t$, $\delta(q_1, a) = \delta(q_1, b) = t$, $\delta(t, a) = \delta(t, b) = t$. Ahora sí, con finales $\{q_0, t\}$, el autómata acepta todas las cadenas menos $a$.

**Ejercicio 2.6** ★★★. Sea $M$ un AFD con $n$ estados cuyo lenguaje no es vacío. Demuestra que $L(M)$ contiene una cadena de largo menor que $n$.

**Pista.** Toma una cadena aceptada de largo mínimo y mira su recorrido: ¿puede repetir un estado?

**Solución.** Sea $w = a_1 \cdots a_k$ una cadena aceptada de largo mínimo, con recorrido $r_0, r_1, \dots, r_k$. Si el recorrido repitiera un estado, $r_i = r_j$ con $i < j$, se podría quitar el tramo $a_{i+1} \cdots a_j$ y el autómata llegaría al mismo estado final con una cadena más corta y aceptada, contra la minimalidad. Así que $r_0, \dots, r_k$ son $k + 1$ estados distintos, y como hay $n$ en total, $k + 1 \le n$, es decir, $k < n$. (Esto es la base de la prueba de vacuidad del capítulo 5: basta mirar las cadenas de largo menor que $n$.)

**Ejercicio 2.7** ★★★. Construye el producto de DIV3 consigo mismo para la intersección. ¿Cuántos de sus 9 estados se alcanzan? ¿Qué lenguaje acepta?

**Pista.** Empieza en $(q_0, q_0)$ y mira a qué pares llevan 0 y 1. Los dos componentes leen la misma cadena con la misma tabla.

**Solución.** Desde $(q_0, q_0)$, como los dos componentes empiezan y avanzan igual, siempre están en el mismo estado: por inducción, $\hat\delta((q_0, q_0), w) = (q_r, q_r)$ con $r = v(w) \bmod 3$. Solo se alcanzan los tres pares $(q_r, q_r)$, y el lenguaje es $\text{DIV3} \cap \text{DIV3} = \text{DIV3}$. Por eso el producto sirve de cota ($n \cdot m$) y no de medida: aquí es 3, no 9.

## La idea clave

Un autómata finito determinista es una quíntupla $(Q, \Sigma, \delta, q_0, F)$: una máquina que lee una cadena símbolo por símbolo, cambia de estado según una tabla total y acepta si termina en un estado final. Para diseñarlo, se decide qué hay que recordar del pasado, se hace un estado por cada cosa recordada y se demuestra por inducción un invariante sobre lo que significa cada estado, como el resto módulo 3 de DIV3. Los lenguajes que algún AFD reconoce son los regulares: incluyen los finitos, los múltiplos de cualquier número y los que buscan un patrón, y no incluyen los que cuentan sin tope, como los paréntesis balanceados. Con el producto se obtienen la unión y la intersección en $n \cdot m$ estados, y con el intercambio de finales, el complemento: los regulares forman un álgebra booleana, aunque el producto no siempre sea mínimo. Un autómata finito solo recuerda en qué estado está: su memoria es el número de estados.

## Pruébate

### Pruébate

- **¿Qué cinco cosas definen un AFD?**
  Respuesta: Un conjunto finito de estados $Q$, un alfabeto $\Sigma$, una función de transición total $\delta : Q \times \Sigma \to Q$, un estado inicial $q_0$ y un conjunto $F$ de estados finales.
- **¿Por qué es suficiente recordar el resto módulo 3 para decidir DIV3?**
  Respuesta: Porque al leer un bit $b$ el valor pasa de $v$ a $2v + b$, y $(2v + b) \bmod 3$ depende solo de $v \bmod 3$ y de $b$: el resto resume todo lo que importa del pasado.
- **¿Qué recorrido tiene $1101$ en el AFD de DIV3 y qué decide?**
  Respuesta: $q_0, q_1, q_0, q_0, q_1$. Termina en $q_1$, que no es final, así que rechaza: 13 no es múltiplo de 3.
- **¿Cómo se construye un AFD para la intersección de dos lenguajes regulares?**
  Respuesta: Con el producto: los estados son pares, cada componente avanza con su propia tabla y los finales son los pares con los dos componentes finales. Se alcanzan a lo más $n \cdot m$ estados.
- **¿Por qué hay que completar el autómata antes de complementarlo?**
  Respuesta: Porque si falta una transición, esa cadena se atasca y no termina en ningún estado: intercambiar finales no la acepta. Con el estado trampa, toda cadena termina en algún estado y el intercambio sí invierte la respuesta.
- **¿Por qué el producto no siempre es mínimo?**
  Respuesta: Porque algunos pares de estados se comportan igual ante todo lo que puede venir después. En DIV3 × «valor par», cuando el resto no es 0 el último bit no importa, y esos pares se pueden fusionar: 6 estados se reducen a 4.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se convierte una máquina de Mealy en una de Moore, y cuántos estados puede costar?
   Pista: busca «Mealy to Moore conversion number of states».
2. ¿Qué secuencias de bytes son UTF-8 inválido aunque parezcan bien formadas (codificaciones sobrelargas, sustitutos) y cómo las rechaza un validador de estados?
   Pista: busca «UTF-8 overlong encoding invalid sequences DFA».
3. ¿Para qué sirve el estado TIME_WAIT de TCP y en qué se distingue un cierre ordenado de un reinicio con RST?
   Pista: busca «TCP TIME_WAIT purpose RST vs FIN».
4. ¿Qué es un autómata celular y cómo se parece y se diferencia de un AFD?
   Pista: busca «cellular automaton Rule 110 Game of Life».
5. ¿Qué es un autómata con salida que traduce cadenas (un transductor finito) y para qué sirve en el procesamiento de texto?
   Pista: busca «finite-state transducer morphology».

## Para saber más

### Para saber más

- [Autómata finito determinista](https://es.wikipedia.org/wiki/Aut%C3%B3mata_finito_determinista) · el artículo en castellano, con la definición formal y ejemplos
- [Deterministic finite automaton](https://en.wikipedia.org/wiki/Deterministic_finite_automaton) · el artículo en inglés, con la construcción producto y las propiedades de cierre
- [XState](https://xstate.js.org/docs/) · la documentación de una biblioteca de máquinas de estados para interfaces, en inglés
- [Máquina de estados finitos](https://es.wikipedia.org/wiki/M%C3%A1quina_de_estados_finitos) · el artículo en castellano sobre el concepto general, con las máquinas de Mealy y de Moore

---

# No determinismo y la construcción de subconjuntos

*Un autómata determinista tiene una sola jugada posible en cada situación. ¿Qué pasa si le dejamos elegir entre varias, o si le permitimos adivinar? Parece que debería poder reconocer más lenguajes, y no es así: este capítulo demuestra que adivinar no da más poder a un autómata finito. Lo que sí hace es ahorrar estados, a veces exponencialmente, y esa asimetría reaparecerá en el corazón de la complejidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html.

El material de Computación está en proceso de curado: puede tener errores.

## El AFN: varios caminos a la vez

En el [capítulo 2](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html) cada estado tenía exactamente una flecha por símbolo: el autómata nunca dudaba. Probemos con un lenguaje incómodo. Sea $L_3$ el conjunto de cadenas binarias cuyo **tercer símbolo desde el final** es 1: `0100` está, porque desde el final se lee 0, 0, 1; `1011` no está, porque su tercer símbolo desde el final es 0. Un autómata determinista tiene que recordar los últimos tres símbolos, porque no sabe cuál será el último, y eso son $2^3 = 8$ combinaciones, es decir, 8 estados. ¿Y si pudiera apostar?

> **Imagínalo así.** Imagina un detective en un laberinto de pasillos con bifurcaciones. Un detective determinista elige un pasillo por cruce y, si se equivoca, no hay remedio. Este detective tiene un truco: en cada bifurcación se **clona**, y cada clon toma un pasillo distinto. Los clones que chocan con una pared desaparecen; los demás siguen. Si alguno de los clones llega a la salida, el detective gana, y no importa cuántos se perdieron por el camino. Un **autómata finito no determinista** (*nondeterministic finite automaton*, NFA; en español, **AFN**) es esa idea: en cada situación puede tener varias jugadas, o ninguna, y la cadena se acepta si **alguna** línea de clones llega a un estado final.

Para $L_3$ la apuesta es natural: «aquí leí un 1; adivino que es el tercero desde el final; si me equivoco, este clon morirá». El AFN de la figura tiene 4 estados en vez de 8.

**Definición 3.1** (autómata finito no determinista). Un **AFN** es una quíntupla $N = (Q, \Sigma, \delta, q_0, F)$ donde $Q$, $\Sigma$, $q_0 \in Q$ y $F \subseteq Q$ son como en un AFD (*DFA*, autómata finito determinista), y la función de transición es

$$
\delta : Q \times \Sigma_\varepsilon \to \mathcal{P}(Q), \qquad \Sigma_\varepsilon = \Sigma \cup \{\varepsilon\},
$$

donde $\mathcal{P}(Q)$ es el conjunto de **partes** de $Q$: cada pareja (estado, símbolo o $\varepsilon$) lleva a un **conjunto** de estados, que puede ser vacío. $N$ **acepta** una cadena $w$ si se puede escribir $w = y_1 y_2 \cdots y_m$ con cada $y_i \in \Sigma_\varepsilon$ y existen estados $r_0, r_1, \dots, r_m$ con $r_0 = q_0$, $r_{i} \in \delta(r_{i-1}, y_i)$ para $i = 1, \dots, m$ y $r_m \in F$. El lenguaje de $N$ es $L(N) = \{ w : N \text{ acepta } w \}$.

Fíjate en dos detalles. Primero, el AFN **no** tiene dos respuestas posibles: tiene una definición de aceptación con un «existe». No hay azar: la cadena pertenece o no pertenece, y la pregunta es si existe al menos un camino. Segundo, un AFD es un caso particular de AFN, el que tiene siempre un conjunto de un solo elemento y ninguna transición con $\varepsilon$. Entonces todo lenguaje regular lo reconoce algún AFN. La pregunta interesante es la inversa, y esperaremos a la tercera sección.

El AFN de $L_3$ tiene los estados $q_0, q_1, q_2, q_3$. El inicial $q_0$ se queda en sí mismo con 0 o 1, y con un 1 **además** puede pasar a $q_1$; de $q_1$ y de $q_2$ se avanza con cualquier símbolo, y $q_3$ es el único final. Si $q_3$ está activo cuando se acaba la cadena, es porque tres símbolos antes hubo un 1 en $q_0$ que se animó a avanzar.

*Diagrama: **El AFN de $L_3$ y sus clones.** Arriba, el autómata de cuatro estados: $q_0$ tiene un lazo con 0 y 1 y pasa a $q_1$ con 1; $q_1$ y $q_2$ avanzan con cualquier símbolo; $q_3$, de doble círculo, es el final. Abajo, para cada cadena una matriz con una columna por paso y una fila por estado; un punto marca los estados activos. Con `0100` aparecen $q_0$; $q_0$; $q_0$ y $q_1$; $q_0$ y $q_2$; $q_0$ y $q_3$, y se acepta. Con `1011` el $q_3$ aparece a la mitad pero se apaga antes del final, y se rechaza.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-diagrama-1))

> **Laboratorio interactivo: El AFN que se clona: mira todos los estados activos a la vez mientras lee la cadena**
>
> Elige un autómata, escribe una cadena y pulsa «Leer un símbolo». Los círculos coloreados son los clones vivos; abajo queda el historial de conjuntos. Prueba `0100` y `1011` con el primer autómata: con `1011`, tras el tercer símbolo, llegan a estar activos tres estados a la vez; busca otra cadena en la que pase lo mismo. Después cambia al último autómata, el de Thompson con transiciones ε, y mira cómo las flechas punteadas suman estados al conjunto sin leer nada.
>
> Cada círculo coloreado es un clon del autómata que sigue vivo. Un 1 en q0 abre un clon nuevo en q1; los clones que no pueden leer el símbolo desaparecen. La cadena se acepta si algún clon termina en un estado final (doble círculo). Con el último autómata, mira cómo las flechas punteadas (ε) suman estados al conjunto sin leer nada.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-lab-1

La simulación a mano es siempre la misma: se lleva el **conjunto de estados activos**. Al inicio es $\{q_0\}$. Por cada símbolo leído se reemplaza cada estado activo por todos los destinos de su transición, y se juntan. Si el conjunto queda vacío, todas las ramas murieron: se rechaza. Al terminar, se acepta si el conjunto contiene algún final. Lo notable es que ese conjunto nunca pasa de $|Q|$ elementos, por muchos que sean los caminos: dos clones que coinciden en un estado se funden en uno solo, porque el futuro de un clon depende solo de dónde está.

## Transiciones ε

Hay un segundo tipo de no determinismo, más sutil: moverse **sin leer nada**. Una **transición $\varepsilon$** (*ε-transition*, «transición épsilon» o «espontánea») es una flecha que el autómata puede tomar sin consumir ningún símbolo. Es el pasadizo secreto del laberinto: el clon puede cruzar a otra sala sin que nadie lo vea pasar.

Sirven para componer autómatas, como veremos en la quinta sección y en el [capítulo 4](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html): para pegar dos máquinas basta con una flecha $\varepsilon$ de una a la otra. Con ellas, el AFN de la expresión $(a \cup b)^*abb$ que construiremos allá tiene 11 estados, numerados de 0 a 10. Sus transiciones $\varepsilon$ son $0 \to 1$, $0 \to 7$, $1 \to 2$, $1 \to 4$, $3 \to 6$, $5 \to 6$, $6 \to 1$ y $6 \to 7$; con símbolo, $2 \xrightarrow{a} 3$, $4 \xrightarrow{b} 5$, $7 \xrightarrow{a} 8$, $8 \xrightarrow{b} 9$ y $9 \xrightarrow{b} 10$. El estado inicial es el 0 y el final, el 10. Lo usaremos como ejemplo en todo el capítulo.

Con transiciones $\varepsilon$ ya no basta mirar un símbolo: tras leerlo, el autómata puede encadenar varios saltos libres. Para no perderse hace falta una herramienta.

**Definición 3.2** (clausura ε). Dado un conjunto de estados $R \subseteq Q$, su **clausura $\varepsilon$** (*ε-closure*) $E(R)$ es el menor conjunto que contiene a $R$ y que, si contiene a un estado $q$, contiene también a todos los de $\delta(q, \varepsilon)$. Es decir, son los estados a los que se llega desde $R$ usando solo transiciones $\varepsilon$ (cero o más).

Por ejemplo, en el AFN de 11 estados, $E(\{0\}) = \{0, 1, 2, 4, 7\}$: desde 0 se salta libremente a 1 y a 7; desde 1, a 2 y a 4; y ahí se acaban los saltos. Se calcula con una pila, como un recorrido de grafo: es un alcance sobre las flechas $\varepsilon$.

Los **estados activos** después de leer $w = w_1 \cdots w_m$ se definen paso a paso:

$$
S_0 = E(\{q_0\}), \qquad S_i = E\Big(\bigcup_{r \in S_{i-1}} \delta(r, w_i)\Big) \quad (i = 1, \dots, m). \quad \text{(activos)}\tag{3.1}
$$

Primero se cierra el inicial; luego, por cada símbolo, se mueve cada estado activo y se cierra el resultado. El siguiente lema dice que esa simulación hace exactamente lo que dice la definición de aceptación.

**Lema 3.3** (los estados activos). Para toda cadena $w = w_1 \cdots w_m$ con $w_i \in \Sigma$, el conjunto $S_i$ de [(3.1)](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#eq:c3-activos) es el conjunto de los estados $r$ tales que $N$ puede llegar a $r$ desde $q_0$ leyendo exactamente $w_1 \cdots w_i$ (con las transiciones $\varepsilon$ que se quiera). En particular, $N$ acepta $w$ si y solo si $S_m \cap F \neq \emptyset$.

**Demostración · [Lema 3.3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#c3-lema-activos).** Por inducción en $i$. Para $i = 0$, desde $q_0$ sin leer nada solo se llega con transiciones $\varepsilon$, y eso es por definición $E(\{q_0\}) = S_0$. Supongamos cierto el enunciado para $i - 1$. Un camino que lee $w_1 \cdots w_i$ se parte en tres tramos: un camino que lee $w_1 \cdots w_{i-1}$ y llega a algún $r \in S_{i-1}$ (hipótesis de inducción); un paso con el símbolo $w_i$, a algún $r' \in \delta(r, w_i)$; y cero o más transiciones $\varepsilon$ desde $r'$. Los estados alcanzables así son justo $E(\bigcup_{r \in S_{i-1}} \delta(r, w_i)) = S_i$. La última afirmación se sigue: aceptar es poder terminar en un final, o sea, $S_m \cap F \neq \emptyset$. $\blacksquare$

∎

## La construcción de subconjuntos (Rabin y Scott, 1959), demostrada

Ahora la pregunta pendiente: ¿existen lenguajes que un AFN reconoce y ningún AFD? La respuesta, de **Michael Rabin y Dana Scott** en su artículo *Finite Automata and Their Decision Problems* (1959), es que no, y por ese trabajo recibieron el Premio Turing en 1976. La demostración es una receta, la **construcción de subconjuntos** (*subset construction* o *powerset construction*), y la idea cabe en una frase: si el AFN puede estar en varios estados a la vez, hagamos que el AFD recuerde **cuáles**. Un estado del AFD es un conjunto de estados del AFN.

**Teorema 3.4** (de Rabin y Scott: todo AFN tiene un AFD equivalente). Para todo AFN $N = (Q, \Sigma, \delta, q_0, F)$ existe un AFD $D$ con $L(D) = L(N)$.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#c3-teo-subconj).** Definimos $D = (Q', \Sigma, \delta', q_0', F')$ con

- $Q' = \mathcal{P}(Q)$, los subconjuntos de $Q$;
- $\delta'(R, a) = E\big(\bigcup_{r \in R} \delta(r, a)\big)$ para $R \in Q'$ y $a \in \Sigma$;
- $q_0' = E(\{q_0\})$;
- $F' = \{ R \in Q' : R \cap F \neq \emptyset \}$.

$D$ es un AFD: $\delta'$ está definida para todo subconjunto y todo símbolo y da un solo subconjunto (el vacío $\emptyset$ es el **estado trampa**, *trap state* o *dead state*, del que no se sale). Veamos que $D$ lee $w = w_1 \cdots w_m$ pasando por los estados $S_0, S_1, \dots, S_m$ de [(3.1)](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#eq:c3-activos). Por inducción: $D$ empieza en $q_0' = E(\{q_0\}) = S_0$; y si tras $i - 1$ símbolos está en $S_{i-1}$, al leer $w_i$ pasa a $\delta'(S_{i-1}, w_i) = E(\bigcup_{r \in S_{i-1}} \delta(r, w_i)) = S_i$. Entonces $D$ acepta $w$ si y solo si $S_m \in F'$, es decir, $S_m \cap F \neq \emptyset$, y por el lema [Lema 3.3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#c3-lema-activos) eso ocurre si y solo si $N$ acepta $w$. $\blacksquare$

∎

Fíjate en la propiedad fina de la prueba: el AFD es literalmente **la simulación de conjuntos** del AFN, congelada en una tabla. No se inventó ninguna idea nueva; solo se escribió de antemano lo que la simulación calcula al vuelo. Como corolario, los lenguajes que reconocen los AFN son exactamente los regulares del capítulo 2.

En la práctica no se crean los $2^{|Q|}$ subconjuntos, sino solo los **alcanzables** desde $q_0'$: se empieza con $E(\{q_0\})$, se calcula su fila de transiciones, y cada subconjunto nuevo que aparezca entra a una cola por procesar. Aplicado al AFN de 11 estados de $(a \cup b)^*abb$ aparecen solo cinco, de los $2^{11} = 2.048$ posibles:

| Estado | Subconjunto | con $a$ | con $b$ |
|---|---|---|---|
| $A$ (inicial) | $\{0,1,2,4,7\}$ | $B$ | $C$ |
| $B$ | $\{1,2,3,4,6,7,8\}$ | $B$ | $D$ |
| $C$ | $\{1,2,4,5,6,7\}$ | $B$ | $C$ |
| $D$ | $\{1,2,4,5,6,7,9\}$ | $B$ | $E$ |
| $E$ (final) | $\{1,2,4,5,6,7,10\}$ | $B$ | $C$ |

Solo $E$ es final, porque es el único subconjunto que contiene al estado 10. Los estados $A$ y $C$ se comportan igual (mismas transiciones a los mismos destinos, y ninguno es final), y se pueden fusionar: el AFD **mínimo** de este lenguaje tiene 4 estados, no 5. Cómo se reconoce eso en general es el tema del [capítulo 5](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html).

*Diagrama: **La construcción de subconjuntos sobre el AFN de $(a \cup b)^*abb$.** Cinco estados, $A$ a $E$, cada uno un subconjunto de los 11 estados del AFN (la lista está abajo). $A$ es el inicial; $E$, el único final. Las flechas son las de la tabla del texto: de $A$ con $a$ a $B$ y con $b$ a $C$; de $B$ con $a$ a sí mismo y con $b$ a $D$; de $C$ con $a$ a $B$ y con $b$ a sí mismo; de $D$ con $a$ a $B$ y con $b$ a $E$; de $E$ con $a$ a $B$ y con $b$ a $C$. $A$ y $C$, en violeta, son equivalentes.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-diagrama-2))

## El precio: 2ⁿ estados en el peor caso

La construcción dice que el AFD existe, no que sea chico. Con $L_3$ hay una pista: el AFN tiene 4 estados y el AFD, 8. Veamos que no es un descuido de la construcción, sino un límite de las máquinas deterministas. Sea $L_n$ el lenguaje de las cadenas binarias de largo al menos $n$ cuyo $n$-ésimo símbolo desde el final es 1.

**Teorema 3.5** (la explosión de los subconjuntos). (a) $L_n$ tiene un AFN de $n + 1$ estados. (b) Todo AFD que reconozca $L_n$ tiene al menos $2^n$ estados.

**Demostración · [Teorema 3.5](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#c3-teo-explosion).** (a) Los estados son $q_0, \dots, q_n$, con inicial $q_0$ y final $q_n$. Desde $q_0$, con 0 o con 1, se vuelve a $q_0$; además, con 1 se puede ir a $q_1$. Para $1 \le i < n$, con 0 o con 1 se pasa de $q_i$ a $q_{i+1}$. Si $w \in L_n$, el 1 que está $n$ símbolos antes del final se lee en $q_0$, se elige pasar a $q_1$, y los $n - 1$ símbolos siguientes llevan a $q_n$: la cadena termina ahí. Recíprocamente, para terminar en $q_n$ hay que haber salido de $q_0$ con un 1 exactamente $n$ símbolos antes del final, así que el $n$-ésimo símbolo desde el final de $w$ es un 1.

(b) Sea $D$ un AFD para $L_n$. Tomemos dos cadenas distintas $x, y \in \{0,1\}^n$. Difieren en alguna posición $i$ ($1 \le i \le n$); digamos que $x_i = 1$ y $y_i = 0$. Sea $z = 0^{i-1}$. La cadena $xz$ tiene largo $n + i - 1$, así que su $n$-ésimo símbolo desde el final está en la posición $i$, que es $x_i = 1$: $xz \in L_n$. Igual, $yz$ tiene en esa posición $y_i = 0$: $yz \notin L_n$. Si $D$ terminara en el mismo estado después de leer $x$ que después de leer $y$, terminaría en el mismo estado después de $xz$ que de $yz$, y los aceptaría o rechazaría a la vez: contradicción. Entonces las $2^n$ cadenas de largo $n$ dejan a $D$ en $2^n$ estados distintos. $\blacksquare$

∎

Es lo que se ve en el laboratorio. La construcción de subconjuntos aplicada a $L_n$ produce exactamente $2^n$ subconjuntos alcanzables y ese AFD ya no se puede reducir: con $n = 3$ pasa de 4 a 8 estados; con $n = 4$, de 5 a 16; con $n = 8$, de 9 a 256. La intuición es la del vigilante: el AFD tiene que **anotar** los últimos $n$ símbolos, porque no sabe cuál será el último; el AFN, en cambio, apuesta por un 1 y solo cuenta hasta $n$.

*Diagrama: **El AFN contra el AFD mínimo de $L_n$.** Barras para $n$ de 1 a 8. En azul, el AFN: $n + 1$ estados, es decir, 2, 3, 4, 5, 6, 7, 8 y 9. En rosa, el AFD mínimo, $2^n$ estados: 2, 4, 8, 16, 32, 64, 128 y 256. Las barras azules apenas se ven al lado de las rosas: con $n = 8$, 9 estados contra 256.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-diagrama-3))

> **Laboratorio interactivo: De AFN a AFD: aplica la construcción de subconjuntos y mira crecer el autómata para «el n-ésimo símbolo desde el final es 1»**
>
> Elige el autómata del n-ésimo símbolo desde el final y mueve n, o elige la expresión `(a|b)*abb` con sus transiciones ε. Pulsa «Siguiente subconjunto» para calcular las transiciones de un estado a la vez, o «Hasta el final». Las barras comparan los estados del AFN, los subconjuntos que aparecieron y los 2^|Q| posibles. Con $n = 3$ aparecen 8, y con $n = 8$, 256. Con la otra opción, aparecen 5 de 2.048, y el laboratorio detecta que A y C se fusionan.
>
> Cada fila es un estado del AFD: un conjunto de estados del AFN en los que podría estar la máquina. «Siguiente subconjunto» calcula sus transiciones: mover con el símbolo y cerrar con ε. Si el resultado es un conjunto nuevo (en morado), entra a la lista. Mueve n y mira cuántos subconjuntos aparecen: son 2ⁿ, aunque el AFN solo tenga n + 1 estados.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-lab-2

El exponente no se puede evitar en general, pero tampoco hay que exagerarlo. En el ejemplo de Thompson, de 2.048 posibles aparecieron 5. Y muchas veces ni siquiera hace falta construir el AFD: se puede **simular al vuelo**. En vez de la tabla completa, el programa lleva solo el conjunto activo $S_i$ y lo actualiza símbolo a símbolo: cada paso cuesta a lo sumo del orden de $|Q|^2$ operaciones, y toda la cadena, $O(|w| \cdot |Q|^2)$ tiempo y $O(|Q|)$ memoria. Así que **decidir** si una cadena pertenece a $L(N)$ es barato; lo caro es obtener, de antemano, una máquina determinista completa. Es una buena regla práctica: construye el AFD si vas a leer muchísimo texto; simula el AFN si el autómata es grande o la entrada, corta.

### Práctica (en la terminal): El AFN, los subconjuntos y su explosión con Python

Vas a escribir el módulo `afn.py`, que implementa el AFN con transiciones $\varepsilon$ y la construcción de subconjuntos, y un programa que cuenta los estados del AFD para $L_n$ y reproduce los cinco subconjuntos de $(a \cup b)^*abb$. Usa la carpeta `teoria` y el entorno virtual de los capítulos anteriores (el módulo `afd.py` del capítulo 2 ya debe estar ahí). No hace falta instalar nada.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este módulo como `afn.py`:

```
"""Autómatas finitos no deterministas (AFN) con transiciones ε, como en el capítulo 3 de «Teoría de la computación».

Un AFN se da con una tabla `delta` {(estado, símbolo): conjunto de estados}, donde el símbolo '' es la
transición ε, un estado inicial y un conjunto de estados finales. Los estados pueden ser números o cadenas.
"""
from afd import AFD

class AFN:
    def __init__(self, delta, inicial, finales):
        self.delta = {llave: set(destinos) for llave, destinos in delta.items()}
        self.inicial = inicial
        self.finales = set(finales)

    def alfabeto(self):
        """Los símbolos que se usan, sin contar ε, en orden."""
        return sorted({a for (_, a) in self.delta if a != ""})

    def clausura(self, estados):
        """E(R): los estados que se alcanzan desde R usando solo transiciones ε."""
        pila, vistos = list(estados), set(estados)
        while pila:
            q = pila.pop()
            for r in self.delta.get((q, ""), ()):
                if r not in vistos:
                    vistos.add(r)
                    pila.append(r)
        return frozenset(vistos)

    def paso(self, estados, a):
        """Los estados activos después de leer el símbolo a (con la clausura ε incluida)."""
        destinos = set()
        for q in estados:
            destinos |= self.delta.get((q, a), set())
        return self.clausura(destinos)

    def activos(self, w):
        """La lista de conjuntos de estados activos: antes de leer nada y después de cada símbolo."""
        actuales = self.clausura({self.inicial})
        historia = [actuales]
        for a in w:
            actuales = self.paso(actuales, a)
            historia.append(actuales)
        return historia

    def acepta(self, w):
        """True si alguna rama termina en un estado final."""
        return bool(self.activos(w)[-1] & self.finales)

    def subconjuntos(self):
        """La construcción de subconjuntos. Devuelve (delta, inicial, finales) de un AFD cuyos
        estados son frozenset de estados del AFN; solo se crean los que se alcanzan."""
        sigma = self.alfabeto()
        inicial = self.clausura({self.inicial})
        delta, pendientes, vistos = {}, [inicial], {inicial}
        while pendientes:
            R = pendientes.pop(0)
            for a in sigma:
                S = self.paso(R, a)
                delta[R, a] = S
                if S not in vistos:
                    vistos.add(S)
                    pendientes.append(S)
        finales = {R for R in vistos if R & self.finales}
        return delta, inicial, finales

    def a_afd(self):
        """El AFD equivalente, por subconjuntos."""
        return AFD(*self.subconjuntos())

def estados_minimos(delta, inicial, finales):
    """Cuántos estados tiene el AFD mínimo equivalente (refina una partición hasta que no cambia)."""
    sigma = sorted({a for (_, a) in delta})
    estados = {inicial} | {q for (q, _) in delta} | set(delta.values())
    clase = {q: q in finales for q in estados}
    while True:
        firma = {q: (clase[q], tuple(clase[delta[q, a]] for a in sigma)) for q in estados}
        numeros = {f: i for i, f in enumerate(sorted(set(firma.values()), key=str))}
        nueva = {q: numeros[firma[q]] for q in estados}
        if len(set(nueva.values())) == len(set(clase.values())):
            return len(set(nueva.values()))
        clase = nueva

def n_desde_el_final(n):
    """El AFN de n + 1 estados para «el n-ésimo símbolo desde el final es 1»."""
    delta = {(0, "0"): {0}, (0, "1"): {0, 1}}
    for i in range(1, n):
        delta[i, "0"] = {i + 1}
        delta[i, "1"] = {i + 1}
    return AFN(delta, 0, {n})

if __name__ == "__main__":
    for n in (3, 4, 8):
        N = n_desde_el_final(n)
        delta, ini, fin = N.subconjuntos()
        D = {R for (R, _) in delta}
        print(f"n = {n}: AFN {n + 1} estados, AFD {len(D)} estados, mínimo {estados_minimos(delta, ini, fin)}")
```

2. Guarda este programa como `c03_subconjuntos.py`:

```
"""El AFN, la construcción de subconjuntos y su explosión (capítulo 3).

Uso: python c03_subconjuntos.py
"""
import sys

from afn import AFN, estados_minimos, n_desde_el_final

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# 1. «El 3.er símbolo desde el final es 1»: los estados activos, símbolo por símbolo
N = n_desde_el_final(3)
for w in ["0100", "1011"]:
    historia = [sorted(S) for S in N.activos(w)]
    print(f"{w}: {historia} -> {'acepta' if N.acepta(w) else 'rechaza'}")

# 2. Cuántos estados tiene el AFD por subconjuntos, y cuántos tiene el mínimo
print("\n n   AFN   AFD   mínimo   2^n")
for n in range(1, 11):
    delta, ini, fin = n_desde_el_final(n).subconjuntos()
    afd = len({R for (R, _) in delta})
    print(f"{n:2d} {n + 1:5d} {afd:5d} {estados_minimos(delta, ini, fin):8d} {2 ** n:5d}")

# 3. El AFN con transiciones ε de (a|b)*abb (construcción de Thompson, capítulo 4)
eps = [(0, 1), (0, 7), (1, 2), (1, 4), (3, 6), (5, 6), (6, 1), (6, 7)]
simbolo = [(2, "a", 3), (4, "b", 5), (7, "a", 8), (8, "b", 9), (9, "b", 10)]
delta = {}
for p, q in eps:
    delta.setdefault((p, ""), set()).add(q)
for p, a, q in simbolo:
    delta.setdefault((p, a), set()).add(q)
T = AFN(delta, 0, {10})
d, ini, fin = T.subconjuntos()
nombre = {}
for R, _ in d:
    nombre.setdefault(R, "ABCDEFGH"[len(nombre)])
print("\nSubconjuntos de (a|b)*abb:")
for (R, a), S in d.items():
    print(f"  {nombre[R]} = {sorted(R)} --{a}--> {nombre[S]}")
print("inicial", nombre[ini], "| finales", sorted(nombre[R] for R in fin), "| mínimo:", estados_minimos(d, ini, fin), "estados")
for w in ["abb", "babb", "ab"]:
    print(f"{w!r}: AFN {T.acepta(w)}, AFD {T.a_afd().acepta(w)}")
```

3. Corre `python c03_subconjuntos.py`.
4. En el bucle de la parte 2 cambia `range(1, 11)` por `range(1, 15)` y vuelve a correrlo.

**Qué observar:** para `0100` los conjuntos activos son `[0]`, `[0]`, `[0, 1]`, `[0, 2]`, `[0, 3]` y se acepta; para `1011` el 3 aparece a la mitad y se apaga, y se rechaza. La tabla muestra que el AFN tiene $n + 1$ estados y el AFD por subconjuntos, $2^n$: 8 para $n = 3$, 256 para $n = 8$ y 1.024 para $n = 10$, y la columna del mínimo es idéntica a la del AFD: no hay fusión posible. Con $n$ hasta 14, el AFD ya tiene 16.384 estados, aunque el AFN solo tenga 15. La última parte reproduce los subconjuntos $A$ a $E$ de la tabla del texto, con $E$ como único final y un mínimo de 4 estados, y confirma que el AFN y el AFD aceptan lo mismo.

## Cierre bajo concatenación y estrella de Kleene

En el capítulo 2 vimos que los lenguajes regulares se cierran bajo unión, intersección y complemento, con la construcción producto y el cambio de finales; con AFD, pegar dos autómatas es incómodo, porque no se sabe dónde termina la primera cadena y empieza la segunda. Con AFN y transiciones $\varepsilon$ es directo: basta adivinar el punto de corte.

Recordemos las operaciones sobre lenguajes. La **concatenación** (*concatenation*) es $A \circ B = \{ xy : x \in A,\ y \in B \}$ y la **estrella de Kleene** (*Kleene star*) es $A^* = \{ x_1 x_2 \cdots x_k : k \ge 0,\ \text{cada } x_i \in A \}$, que incluye siempre a $\varepsilon$ (el caso $k = 0$).

**Teorema 3.6** (cierre de los regulares). Si $A$ y $B$ son lenguajes regulares, también lo son $A \cup B$, $A \circ B$ y $A^*$.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#c3-teo-cierre).** Sean $N_1 = (Q_1, \Sigma, \delta_1, q_1, F_1)$ y $N_2 = (Q_2, \Sigma, \delta_2, q_2, F_2)$ AFN con $L(N_1) = A$ y $L(N_2) = B$ (todo AFD es un AFN), con $Q_1 \cap Q_2 = \emptyset$ (renombrando estados si hace falta).

**Unión.** Se agrega un estado inicial nuevo $s$ con $\delta(s, \varepsilon) = \{q_1, q_2\}$, sin cambiar lo demás, y se toma $F = F_1 \cup F_2$. Un camino aceptado empieza con un salto $\varepsilon$ a $q_1$ o a $q_2$ (de $s$ no sale nada más ni entra nada) y sigue por un camino aceptado de $N_1$ o de $N_2$.

**Concatenación.** El autómata es $N = (Q_1 \cup Q_2, \Sigma, \delta, q_1, F_2)$ con $\delta = \delta_1$ y $\delta = \delta_2$ en sus estados, salvo que para cada $f \in F_1$ se agrega $q_2$ a $\delta(f, \varepsilon)$. Si $w = xy$ con $x \in A$ y $y \in B$: $N$ lee $x$ por un camino aceptado de $N_1$ hasta un $f \in F_1$, salta con $\varepsilon$ a $q_2$ y lee $y$ por un camino aceptado de $N_2$; termina en $F_2$. Recíprocamente, un camino aceptado de $N$ empieza en $Q_1$ y termina en $F_2 \subseteq Q_2$; la única manera de pasar de $Q_1$ a $Q_2$ es la flecha $\varepsilon$ que se agregó, de algún $f \in F_1$ a $q_2$. Cortando el camino ahí, el tramo anterior es un camino aceptado de $N_1$ que lee una cadena $x \in A$, y el posterior es un camino aceptado de $N_2$ que lee $y \in B$; como $\varepsilon$ no consume nada, $w = xy$.

**Estrella.** Se agrega un estado nuevo $s$, que es el inicial y es final, con $\delta(s, \varepsilon) = \{q_1\}$; los finales son $F_1 \cup \{s\}$; y para cada $f \in F_1$ se agrega $q_1$ a $\delta(f, \varepsilon)$. Si $w = x_1 \cdots x_k$ con cada $x_i \in A$: para $k = 0$, $w = \varepsilon$ y $N$ acepta en $s$; para $k \ge 1$, el camino es $s \xrightarrow{\varepsilon} q_1$, luego $x_1$ hasta un $f_1 \in F_1$, luego $\varepsilon$ de vuelta a $q_1$, luego $x_2$, y así hasta $x_k$, que termina en $F_1 \subseteq F$. Recíprocamente, sea $w$ aceptada. Como a $s$ no entra ninguna flecha, si el camino termina en $s$ es que no se movió y $w = \varepsilon \in A^*$. Si no, termina en $F_1$; lo cortamos en cada paso $\varepsilon$ que va de un final $f \in F_1$ a $q_1$. Cada tramo, que empieza en $q_1$ (el primero, después del salto inicial desde $s$) y termina en un final de $N_1$, es un camino aceptado de $N_1$, y lee una cadena de $A$. La concatenación de todos ellos es $w$, así que $w \in A^*$. $\blacksquare$

∎

*Diagrama: **Unión, concatenación y estrella con transiciones ε.** Abajo, la unión: un estado inicial nuevo $s$ con una flecha $\varepsilon$ al inicial de $N_1$ y otra al de $N_2$; los finales son los de ambos. Arriba, a la izquierda, $N_1$ y $N_2$ en fila: de cada final de $N_1$ sale una flecha $\varepsilon$ al inicial de $N_2$, los finales de $N_1$ dejan de serlo y los finales del autómata resultante son los de $N_2$. A la derecha, la estrella: un estado inicial nuevo $s$, que también es final, con una flecha $\varepsilon$ al inicial de $N$; de cada final de $N$, una flecha $\varepsilon$ de vuelta al inicial de $N$; y los finales son los de $N$ más $s$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-diagrama-4))

¿Para qué el estado nuevo $s$ en la estrella? ¿No bastaba con volver el inicial $q_1$ final y agregar las flechas de vuelta? No: si algún estado de $N_1$ tuviera una flecha hacia $q_1$, hacer a $q_1$ final aceptaría cadenas de más. El ejercicio 6 lo muestra con un autómata de dos estados. Es una trampa clásica.

Y no se pueden hacer las mismas cosas con la complementación. En un AFD basta intercambiar finales; en un AFN no, porque el AFN acepta si **alguna** rama llega a un final, y el complemento exige que **ninguna** lo haga; cambiar los finales produce «alguna rama termina fuera de los finales», que es otra cosa. Hay que determinizar primero (con su costo de $2^n$) y luego intercambiar. El ejercicio 4 da el contraejemplo más pequeño.

## El no determinismo como idea: reaparece en NP

El AFN adivina, pero adivina poco: su memoria es finita, así que no puede guardar lo que adivinó ni compararlo después. Por eso el truco no da más poder. Más arriba en la escalera del curso el no determinismo se comporta distinto (la clase **NP**, *nondeterministic polynomial time*, «tiempo polinomial no determinista», llega más abajo):

- En los **autómatas de pila** ([capítulo 7](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html)) sí da más poder: el no determinista reconoce lenguajes que ningún determinista reconoce.
- En las **máquinas de Turing** ([capítulo 8](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html)) vuelve a no dar poder (todo lo que una máquina no determinista decide, lo decide una determinista, simulando todas las ramas), pero la simulación cuesta tiempo exponencial, y nadie sabe si es inevitable.

Esa última pregunta es la más famosa de la computación. NP ([capítulo 11](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html)) se define con máquinas de Turing no deterministas que aceptan en tiempo polinomial: una rama adivina una solución (un **certificado**, *certificate*) y un **verificador** (*verifier*) determinista la comprueba rápido. Para un AFN la comparación con el exponencial de arriba es instructiva. Lo que hace tratable al AFN es que, por muchas ramas que haya, **hay a lo sumo $|Q|$ situaciones distintas** (los estados), y la simulación de conjuntos las lleva todas juntas. En una máquina de Turing, cada rama tiene su propia cinta, y el número de situaciones distintas crece exponencialmente: no hay un conjunto chico que las resuma. El AFN vive justo en la frontera donde adivinar se puede simular sin explosión, y por eso cuesta lo que cuesta la tabla: $2^n$ y no más.

*Diagrama: **Adivinar y verificar.** A la izquierda, el árbol de un cómputo no determinista que adivina tres decisiones de dos opciones: ocho ramas, y solo una, en verde, llega a aceptación; basta con que exista. A la derecha, la misma idea como certificado: lo adivinado se entrega a un verificador determinista que lo comprueba y responde sí o no. Es la definición de NP del capítulo 11.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#03-diagrama-5))

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región quiere buscar, en el flujo de registros de sus equipos, cientos de patrones a la vez: códigos de error, nombres de interfaz, direcciones. Compilar todos los patrones juntos a un AFD completo es arriesgado, porque el número de estados puede explotar como $2^n$. Lo que se hace en la práctica es lo que describe este capítulo: simular el AFN, o construir el AFD **perezosamente**, creando cada estado solo cuando el texto lo alcanza y guardando los más usados en una memoria limitada. Así el costo por byte queda casi constante en el caso común y acotado en el peor.

> **En la práctica.** **Dónde vive esto.** El motor de expresiones regulares RE2 (*Regular Expression 2*), de Google, y el de la biblioteca `regex` de Rust construyen el AFD **perezosamente**: calculan una transición de subconjuntos solo cuando el texto la necesita, la guardan en una caché de tamaño acotado y, si se llena, vuelven a simular el AFN. El paquete `regexp` de Go simula el AFN directamente, llevando el conjunto de estados activos, y garantiza un tiempo lineal en el largo del texto. Ninguno de los tres construye la tabla completa de antemano, porque el peor caso sería $2^n$.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Aplica la construcción de subconjuntos al AFN con $\Sigma = \{a, b\}$, estados $0, 1, 2$, inicial 0, final 2 y transiciones $\delta(0, a) = \{0, 1\}$, $\delta(0, b) = \{0\}$ y $\delta(1, b) = \{2\}$. ¿Qué lenguaje reconoce, y cuántos estados tiene el AFD resultante?

**Pista.** Empieza con $\{0\}$. Por cada subconjunto nuevo, calcula las dos transiciones. Los estados que no tengan transición con un símbolo se omiten al unir.

**Solución.** Los subconjuntos alcanzables son $\{0\}$, $\{0, 1\}$ y $\{0, 2\}$: de $\{0\}$, con $a$ a $\{0,1\}$ y con $b$ a $\{0\}$; de $\{0,1\}$, con $a$ a $\{0,1\}$ y con $b$ a $\{0,2\}$; de $\{0,2\}$, con $a$ a $\{0,1\}$ y con $b$ a $\{0\}$. El único final es $\{0, 2\}$. Reconoce las cadenas que terminan en $ab$ y el AFD tiene 3 estados.

**Ejercicio 3.2** ★☆☆. En el AFN de 11 estados de $(a \cup b)^*abb$, calcula las clausuras $E(\{5\})$ y $E(\{3, 8\})$ e identifica a qué subconjuntos de la tabla del texto corresponden.

**Pista.** Desde 5, la única flecha es $\varepsilon$ a 6. Desde 6, hay dos flechas $\varepsilon$.

**Solución.** $E(\{5\}) = \{5, 6, 7, 1, 2, 4\} = \{1, 2, 4, 5, 6, 7\}$, que es el subconjunto $C$. Para $E(\{3, 8\})$, desde 3 se llega a 6, y de ahí a 7 y a 1, y de 1 a 2 y a 4; el 8 no tiene flechas $\varepsilon$. Queda $\{1, 2, 3, 4, 6, 7, 8\}$, el subconjunto $B$.

**Ejercicio 3.3** ★★☆. Sea $M_n$ el lenguaje de las cadenas binarias de largo al menos $n$ cuyo $n$-ésimo símbolo desde el **principio** es 1. Da un AFD de $n + 2$ estados. ¿Qué te dice esto sobre la asimetría entre «desde el final» y «desde el principio»?

**Pista.** Cuenta los primeros $n - 1$ símbolos con una cadena de estados. En el $n$-ésimo hay que decidir.

**Solución.** Estados $p_0, \dots, p_{n-1}$, $A$ y $T$, con inicial $p_0$ y final $A$. De $p_i$, con cualquier símbolo, se pasa a $p_{i+1}$ para $i < n - 1$. En $p_{n-1}$, un 1 lleva a $A$ y un 0 a $T$. $A$ y $T$ tienen lazos con ambos símbolos (acepta o rechaza para siempre). Son $n + 2$ estados. Al leer de izquierda a derecha, «el $n$-ésimo desde el principio» se decide al leerlo y no hay que recordar nada; «desde el final» exige recordar los últimos $n$ porque el final es una sorpresa. El AFN, que puede adivinar dónde empieza el final, evita el costo.

**Ejercicio 3.4** ★★☆. Demuestra con un ejemplo de dos estados que intercambiar finales y no finales en un AFN **no** da un autómata del complemento.

**Pista.** Prueba con $\Sigma = \{a\}$ y un AFN donde $\delta(0, a) = \{0, 1\}$.

**Solución.** Sea $N$ con $\Sigma = \{a\}$, estados $0$ (inicial) y $1$ (final), $\delta(0, a) = \{0, 1\}$ y $\delta(1, a) = \emptyset$. Acepta $a, aa, aaa, \dots$ porque en cada paso el estado 1 se activa, pero no $\varepsilon$: $L(N) = a^+$, y el complemento es $\{\varepsilon\}$. Si el final es solo el 0, $N'$ acepta toda cadena (el estado 0 siempre está activo): $L(N') = a^* \ne \{\varepsilon\}$. El problema es que «alguna rama termina en final» y «alguna rama termina fuera del final» pueden ser verdaderas a la vez.

**Ejercicio 3.5** ★★☆. Demuestra que si $L$ es regular, su reverso $L^R = \{ w^R : w \in L \}$ también lo es.

**Pista.** Da vuelta todas las flechas de un autómata que reconozca $L$. ¿Cuál será el inicial y cuáles los finales? Ojo: puede haber varios finales.

**Solución.** Sea $N$ un AFN para $L$ con un solo estado inicial. Construye $N^R$ invirtiendo cada flecha ($p \xrightarrow{a} q$ pasa a $q \xrightarrow{a} p$), con el único final $q_0$ de $N$ y, como inicial, un estado nuevo $s$ con flechas $\varepsilon$ hacia cada estado de $F$. Un camino aceptado de $N$ para $w$, de $q_0$ a un $f \in F$, se recorre al revés en $N^R$, de $s$ (por $\varepsilon$ a $f$) hasta $q_0$, leyendo $w_m, \dots, w_1$, o sea $w^R$. Y recíprocamente. Entonces $L(N^R) = L^R$.

**Ejercicio 3.6** ★★★. Sea $N$ el AFN con $\Sigma = \{a, b\}$, estados $q_1$ (inicial) y $q_2$ (final), $\delta(q_1, a) = \{q_2\}$ y $\delta(q_2, b) = \{q_1\}$. Construye $N'$ haciendo final también a $q_1$ y agregando $\varepsilon$ de $q_2$ a $q_1$ (sin estado nuevo). Muestra una cadena que $N'$ acepta y no está en $L(N)^*$, y verifica que la construcción con el estado nuevo $s$ de la demostración sí funciona.

**Pista.** Primero, ¿qué lenguaje reconoce $N$? Todas sus cadenas terminan en $a$.

**Solución.** $L(N) = \{ a, aba, ababa, \dots \}$, las cadenas $a(ba)^*$, todas terminadas en $a$. Entonces toda cadena de $L(N)^*$ es $\varepsilon$ o termina en $a$. Pero $N'$ acepta $ab$: lee $a$ hasta $q_2$, lee $b$ hasta $q_1$, y $q_1$ es final. Y $ab$ no pertenece a $L(N)^*$. Con el estado nuevo $s$ que es final y no recibe flechas, el $q_1$ deja de ser final y $ab$ termina en $q_1$, que no acepta; $s$ solo acepta $\varepsilon$.

**Ejercicio 3.7** ★★☆. Demuestra que el AFD mínimo de $L_n$ tiene exactamente $2^n$ estados.

**Pista.** El teorema da una cota inferior. Falta una superior: cuenta cuántos subconjuntos pueden aparecer en la construcción de subconjuntos del AFN de $n + 1$ estados.

**Solución.** El teorema [Teorema 3.5](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html#c3-teo-explosion) da $\ge 2^n$. Para la cota superior, en el AFN de $L_n$ el estado $q_0$ está activo en todo momento, porque se queda en sí mismo con cualquier símbolo. Entonces todo subconjunto alcanzable contiene a $q_0$ y queda determinado por su intersección con $\{q_1, \dots, q_n\}$: hay a lo sumo $2^n$. La construcción da un AFD con a lo sumo $2^n$ estados, y por la cota inferior, exactamente $2^n$, y es mínimo.

## La idea clave

Un AFN puede tener varias jugadas por situación, o ninguna, y acepta si alguna rama llega a un estado final; las transiciones $\varepsilon$ son saltos libres que sirven para pegar autómatas. Adivinar no da más poder: el teorema de Rabin y Scott construye un AFD cuyos estados son conjuntos de estados del AFN, y su demostración es, literalmente, la simulación de conjuntos escrita en una tabla. Lo que adivinar sí da es economía: para «el $n$-ésimo símbolo desde el final es 1», el AFN usa $n + 1$ estados y todo AFD necesita $2^n$, porque tiene que anotar los últimos $n$ símbolos. Con transiciones $\varepsilon$ los lenguajes regulares se cierran, de manera sencilla, bajo concatenación y estrella. Y la idea de «adivinar y verificar» reaparecerá en el capítulo 11 como la definición de NP. Adivinar no da más poder a un autómata finito, pero puede ahorrar exponencialmente estados.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un AFN y un AFD?**
  Respuesta: En un AFD cada pareja (estado, símbolo) lleva a un solo estado. En un AFN lleva a un conjunto, que puede estar vacío, y además puede haber transiciones con $\varepsilon$. El AFN acepta si existe al menos un camino que termine en un final.
- **¿Qué es la clausura $\varepsilon$ de un conjunto de estados?**
  Respuesta: El menor conjunto que lo contiene y que incluye todos los estados alcanzables desde él usando solo transiciones $\varepsilon$, cero o más. Se calcula con un recorrido de grafo sobre las flechas $\varepsilon$.
- **¿Cuáles son los estados del AFD en la construcción de subconjuntos?**
  Respuesta: Subconjuntos del conjunto de estados del AFN. El inicial es la clausura del inicial del AFN, y un subconjunto es final si contiene algún final del AFN. En la práctica se construyen solo los alcanzables.
- **¿Por qué el AFN de $L_n$ tiene $n + 1$ estados y el AFD, $2^n$?**
  Respuesta: El AFN apuesta por un 1 y cuenta $n$ símbolos hasta el final. El AFD no puede apostar: debe recordar los últimos $n$ símbolos, y las cadenas de largo $n$ son $2^n$ y todas son distinguibles entre sí.
- **¿Por qué la estrella de Kleene usa un estado inicial nuevo y final?**
  Respuesta: Para aceptar $\varepsilon$ sin que el inicial viejo, que puede tener flechas de entrada, deje de ser un estado normal. Si no, se aceptarían cadenas de más.
- **¿Por qué decidir si $w \in L(N)$ no necesita $2^{|Q|}$ estados?**
  Respuesta: Porque se puede simular el AFN llevando solo el conjunto de estados activos, que tiene a lo sumo $|Q|$ elementos, en tiempo $O(|w| \cdot |Q|^2)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la simulación de Pike (*Pike VM*, máquina virtual de Pike)?
   Pista: busca «Pike VM regexp Russ Cox».
2. ¿Qué es un autómata alternante y cómo puede ser exponencialmente más chico que un AFN?
   Pista: busca «alternating finite automata Chandra Kozen Stockmeyer».
3. ¿Qué es la simulación con paralelismo de bits (Shift-And) y cuándo es más rápida que la tabla del AFD?
   Pista: busca «Shift-And Baeza-Yates Gonnet bit-parallel».
4. ¿Qué es un autómata de dos vías, que puede releer la entrada yendo y viniendo, y por qué tampoco reconoce más que los regulares?
   Pista: busca «two-way finite automata Rabin Scott Shepherdson».
5. ¿Qué es un AFN no ambiguo, con a lo sumo un camino aceptado por cadena, y cuánto cuesta convertir un AFN cualquiera en uno?
   Pista: busca «unambiguous finite automata state complexity».

## Para saber más

### Para saber más

- [Construcción de subconjuntos en Wikipedia](https://en.wikipedia.org/wiki/Powerset_construction) · la construcción con ejemplos y la cota 2^n, en inglés
- [Autómata finito no determinista en Wikipedia](https://es.wikipedia.org/wiki/Aut%C3%B3mata_finito_no_determinista) · el artículo en castellano, con definición formal y ejemplos
- [Regular Expression Matching Can Be Simple And Fast, de Russ Cox](https://swtch.com/~rsc/regexp/regexp1.html) · cómo simular un AFN y cuándo construir el AFD, con gráficas de tiempos, en inglés
- [El repositorio de RE2](https://github.com/google/re2) · un motor industrial que construye el AFD perezosamente, en inglés
- [El paquete regexp de Go](https://pkg.go.dev/regexp) · documentación de un motor que garantiza tiempo lineal en el largo de la cadena, en inglés

---

# Expresiones regulares y el teorema de Kleene

*Cualquiera que haya buscado «colour o color» en un editor, o escrito un filtro en una línea de comandos, ha usado una expresión regular. Detrás hay una teoría limpia: las expresiones regulares y los autómatas finitos describen exactamente los mismos lenguajes, y se pasa de una forma a la otra con dos algoritmos que se pueden dibujar y ejecutar. Este capítulo demuestra esa equivalencia, mira qué agregaron los lenguajes de programación y explica por qué una expresión inocente puede dejar un servidor sin responder.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html.

El material de Computación está en proceso de curado: puede tener errores.

## Unión, concatenación y estrella

Para buscar en un texto «color» o «colour», no escribes dos búsquedas: escribes un **patrón** que describe las dos, `colou?r`. Un patrón así es una receta para fabricar cadenas con tres movimientos: elegir entre alternativas, pegar trozos uno tras otro y repetir. En 1968, **Ken Thompson** llevó la idea al editor QED (*Quick Editor*) y, en los años setenta, a `ed`, donde el comando `g/re/p` (*global / regular expression / print*, o «imprime todas las líneas que encajen») terminó convertido en el programa `grep`. Hoy están en casi todo lenguaje, editor y base de datos.

> **Imagínalo así.** Una **expresión regular** (*regular expression*, a veces *regex*) es una receta de tres verbos para fabricar cadenas: **elige** una de varias, **pega** una después de otra y **repite** tantas veces como quieras, incluso cero. «Un teléfono es uno de varios códigos de área seguido de siete dígitos» es una expresión regular escrita en castellano; el programador escribe esa receta con símbolos: `|` para elegir, yuxtaposición para pegar y `*` para repetir.

**Definición 4.1** (expresión regular). Sea $\Sigma$ un alfabeto. Las **expresiones regulares** sobre $\Sigma$ y los lenguajes que describen se definen por recursión:

- $\emptyset$ es una expresión regular, y $L(\emptyset) = \emptyset$;
- $\varepsilon$ es una expresión regular, y $L(\varepsilon) = \{\varepsilon\}$;
- cada $a \in \Sigma$ es una expresión regular, y $L(a) = \{a\}$;
- si $R_1$ y $R_2$ lo son, también $(R_1 \cup R_2)$, con $L(R_1 \cup R_2) = L(R_1) \cup L(R_2)$ (**unión**, *union*);
- también $(R_1 R_2)$, con $L(R_1 R_2) = L(R_1) \circ L(R_2)$ (**concatenación**, *concatenation*);
- también $(R_1^*)$, con $L(R_1^*) = L(R_1)^*$ (**estrella de Kleene**, *Kleene star*).

Para no llenar de paréntesis, la estrella manda sobre la concatenación y esta sobre la unión: $a \cup bc^*$ es $a \cup (b(c^*))$. En la teoría se escribe $\cup$ y en el código la barra `|`: $(a \cup b)^*abb$ y `(a|b)*abb` son la misma expresión. Dos abreviaturas aparecen en todas partes: $R^+ = RR^*$ (una o más veces) y $R? = R \cup \varepsilon$ (opcional).

Algunos ejemplos sobre $\{a, b\}$ y $\{0, 1\}$:

| Expresión | Lenguaje |
|---|---|
| $(a \cup b)^*abb$ | las cadenas que terminan en $abb$ (la expresión que seguiremos en todo el capítulo) |
| $\varepsilon \cup (0 \cup 1)^*0$ | los binarios de valor par (terminan en 0, o son vacíos) |
| $(0 \cup 1)^*1(0 \cup 1)(0 \cup 1)$ | las cadenas cuyo tercer símbolo desde el final es 1: el lenguaje $L_3$ del [capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html) |
| $b^*(ab^*ab^*)^*$ | las cadenas con un número par de $a$ |

Dos expresiones distintas pueden describir el mismo lenguaje, y se simplifican con leyes como $R \cup \emptyset = R$, $R\varepsilon = R$, $R\emptyset = \emptyset$, $(R^*)^* = R^*$ y $(R \cup S)^* = (R^*S^*)^*$ (el ejercicio 4). Decidir si dos expresiones son equivalentes se hace pasando a autómatas, en el [capítulo 5](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html).

## El teorema de Kleene: expresiones y autómatas son equivalentes

El nombre «regular» no es casual. **Stephen Kleene** introdujo en 1951, en un informe de la corporación RAND (*Research ANd Development*, un centro de investigación de Estados Unidos) publicado en 1956, los «eventos regulares» para describir qué podía reconocer una red de neuronas simplificadas, las de McCulloch y Pitts, y probó que eran justo los que reconoce un autómata finito. Dicho con nuestro vocabulario:

**Teorema 4.2** (de Kleene). Para un lenguaje $L$ sobre $\Sigma$ son equivalentes:

1. $L$ lo reconoce un AFD (autómata finito determinista, *DFA*).
2. $L$ lo reconoce un AFN (autómata finito no determinista, *NFA*, con transiciones $\varepsilon$).
3. $L = L(R)$ para alguna expresión regular $R$.

La prueba es un ciclo de tres flechas, y ya tenemos una: (1) implica (2) porque un AFD es un AFN, y (2) implica (1) por la construcción de subconjuntos de Rabin y Scott ([capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html)). Faltan las otras dos. De la expresión al autómata (3 implica 2), la **construcción de Thompson**; del autómata a la expresión (1 implica 3), la **eliminación de estados**. Las dos están en las secciones siguientes y la demostración se cierra al final de la cuarta.

*Diagrama: **El triángulo de Kleene.** Tres descripciones del mismo lenguaje: la expresión regular de arriba, con $(a|b)^*abb$ de ejemplo; el AFN de abajo a la izquierda, que para ese ejemplo tiene 11 estados; y el AFD de abajo a la derecha, que tiene 5 (y su mínimo, 4). La flecha de la expresión al AFN es la construcción de Thompson; la del AFN al AFD, la de subconjuntos; y la del AFD a la expresión, la eliminación de estados. Una flecha más chica dice que todo AFD ya es un AFN.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-diagrama-1))

Una consecuencia práctica: los regulares se cierran bajo unión, concatenación y estrella ([capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html)) y bajo intersección y complemento ([capítulo 2](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html)), así que **cualquier combinación de esas operaciones sigue siendo regular**, y se ejecuta con una tabla finita.

## La construcción de Thompson: de la expresión al AFN

La construcción de **Ken Thompson** (1968, *Regular expression search algorithm*, en *Communications of the ACM*) es una receta de piezas de armar: una pieza para cada tipo de expresión, que se ensamblan siguiendo la estructura de la expresión. Cada pieza tiene un solo estado inicial y un solo estado final, y entre ellas se unen con transiciones $\varepsilon$.

**Definición 4.3** (la construcción de Thompson). Para una expresión $R$, el AFN $N(R)$ se arma por recursión en $R$, con un solo inicial $i$ y un solo final $f$:

- **símbolo $a$**: una flecha $i \xrightarrow{a} f$; **cadena vacía $\varepsilon$**: una flecha $i \xrightarrow{\varepsilon} f$; **$\emptyset$**: dos estados sin flechas;
- **unión $R \cup S$**: un inicial nuevo con flechas $\varepsilon$ al inicial de $N(R)$ y al de $N(S)$, y un final nuevo al que llegan por $\varepsilon$ los finales de ambos;
- **concatenación $RS$**: el final de $N(R)$ y el inicial de $N(S)$ se identifican: son un solo estado;
- **estrella $R^*$**: un inicial y un final nuevos, con flecha $\varepsilon$ del inicial nuevo al de $N(R)$ y del final de $N(R)$ al final nuevo, una flecha $\varepsilon$ de vuelta del final de $N(R)$ al inicial de $N(R)$ (repetir) y una flecha $\varepsilon$ directa del inicial nuevo al final nuevo (cero veces).

*Diagrama: **Las cinco piezas de Thompson.** Símbolo $a$: dos estados unidos por una flecha con $a$. Cadena vacía: lo mismo con una flecha $\varepsilon$. Unión $R \mid S$: un inicial nuevo que se bifurca por $\varepsilon$ hacia $R$ y hacia $S$, y un final nuevo adonde confluyen. Concatenación $RS$: $R$ y $S$ comparten el estado de unión $m$, sin flechas nuevas. Estrella $R^*$: inicial y final nuevos, la flecha $\varepsilon$ de vuelta de $R$ a sí misma, y el atajo de cero repeticiones.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-diagrama-2))

**Lema 4.4** (la construcción de Thompson es correcta). Para toda expresión $R$, $N(R)$ cumple: (a) $L(N(R)) = L(R)$; (b) no entra ninguna flecha a su estado inicial ni sale ninguna de su estado final, en el propio $N(R)$; (c) tiene a lo sumo $2|R|$ estados, donde $|R|$ es el número de símbolos, de $\varepsilon$ y de operadores de $R$, y de cada estado salen a lo sumo dos flechas.

**Demostración · [Lema 4.4](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-lema-thompson).** Por inducción estructural. Las piezas del símbolo, de $\varepsilon$ y de $\emptyset$ cumplen (a), (b) y (c) a la vista (dos estados, $|R| = 1$). Supongamos el lema para $N(R)$ y $N(S)$.

**Unión.** Un camino aceptado empieza en el inicial nuevo, que solo tiene salidas; elige $N(R)$ o $N(S)$ y, por (b), una vez dentro no puede salir salvo por el final de esa pieza, de donde salta al final nuevo. Lee entonces una cadena de $L(R)$ o de $L(S)$; y cada cadena de esos lenguajes da un camino. **Concatenación.** El estado común $m$ es el final de $N(R)$, que por (b) no tiene salidas dentro de $N(R)$, y el inicial de $N(S)$, que por (b) no tiene entradas dentro de $N(S)$. Entonces todo camino de $N(RS)$ pasa por $m$ de un solo modo: primero un camino de $N(R)$ hasta $m$, luego uno de $N(S)$ desde $m$, y lee $xy$ con $x \in L(R)$ y $y \in L(S)$. **Estrella.** Un camino aceptado, o salta directo al final nuevo (y lee $\varepsilon$), o entra a $N(R)$, lo recorre hasta su final (leyendo una cadena $x_1 \in L(R)$) y ahí elige entre salir o volver al inicial de $N(R)$ para otra vuelta, que lee $x_2$, y así. Lee $x_1 \cdots x_k$ con cada $x_j \in L(R)$, y $k \ge 0$; y cada cadena de $L(R)^*$ da un camino. Así vale (a). La propiedad (b) se ve en cada construcción: los estados nuevos tienen entradas solo desde fuera o salidas solo hacia fuera, y los demás no cambian.

Para (c), sea $n(R)$ el número de estados. Símbolo, $\varepsilon$ y $\emptyset$ tienen 2, con $|R| = 1$. La unión tiene $n(R) + n(S) + 2 \le 2|R| + 2|S| + 2 = 2(|R| + |S| + 1)$. La concatenación, $n(R) + n(S) - 1 \le 2(|R| + |S| + 1)$. La estrella, $n(R) + 2 \le 2(|R| + 1)$. Las salidas: un estado nuevo de la unión o de la estrella tiene a lo sumo dos, y los demás conservan las que tenían, salvo el final de $N(R)$ dentro de una estrella, que no tenía ninguna y recibe exactamente dos: la vuelta y la salida. $\blacksquare$

∎

Así, el AFN de una expresión de tamaño $|R|$ se construye en tiempo lineal. Para $(a \cup b)^*abb$ la construcción da **11 estados**, numerados de 0 a 10 en el orden en que se crean. Se arma así: $a$ y $b$ (2 estados cada uno); su unión (6); la estrella (8); luego $a$, $b$, $b$ pegadas por concatenación, que suman un estado cada una (9, 10, 11). Las transiciones son las que listamos en el [capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html): las $\varepsilon$ de 0 a 1 y 7, de 1 a 2 y 4, de 3 y 5 a 6, y de 6 a 1 y 7; y con símbolo, $2 \xrightarrow{a} 3$, $4 \xrightarrow{b} 5$, $7 \xrightarrow{a} 8$, $8 \xrightarrow{b} 9$ y $9 \xrightarrow{b} 10$.

*Diagrama: **El AFN de $(a \cup b)^*abb$.** Once estados, numerados de 0 a 10; el 0 es el inicial y el 10, de doble círculo, el final. Las flechas punteadas son transiciones $\varepsilon$. Los estados 1 a 6 son la unión de $a$ (rama de arriba, 2 a 3) y $b$ (rama de abajo, 4 a 5); el arco de 6 a 1 repite la unión y el arco de 0 a 7 permite cero repeticiones: juntos forman la estrella de $(a \cup b)$, del 0 al 7. Los estados 7, 8, 9 y 10 son las letras $a$, $b$, $b$, y el 7 pertenece a la vez a la estrella y a la primera $a$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-diagrama-3))

> **Laboratorio interactivo: Thompson animado: escribe una expresión regular y mira armarse el AFN pieza por pieza**
>
> Escribe una expresión (con `|`, `*`, `+`, `?` y paréntesis; `ε` es la cadena vacía) y pulsa «Paso siguiente», «Reproducir» o mueve el deslizador: cada paso agrega las flechas de una pieza, en azul, en el orden en que se construye. Al final, el laboratorio prueba una cadena y muestra los conjuntos de estados activos. Verifica que `(a|b)*abb` da 11 estados y 13 flechas.
>
> La construcción recorre la expresión de las partes chicas a las grandes: cada símbolo es una flecha, la unión abre dos ramas, la estrella agrega las dos flechas de repetición y la de «cero veces», y la concatenación solo pega un final con un inicio. Haz clic en un paso de la lista para saltar a él. Al final, el AFN recorre tu cadena con todos sus clones.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-lab-1

Con el AFN de Thompson se puede, como en el [capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html), simular los conjuntos activos y decidir si $w$ pertenece en tiempo $O(|R| \cdot |w|)$ (cada estado tiene a lo sumo dos salidas, así que un paso cuesta $O(|R|)$), o determinizar. Para $(a \cup b)^*abb$, la construcción de subconjuntos da los cinco estados $A$ a $E$ de la figura 03-2, con $A = \{0, 1, 2, 4, 7\}$ y $E = \{1, 2, 4, 5, 6, 7, 10\}$ como único final; su mínimo tiene 4. Esto cierra la flecha (3 implica 2) del teorema de Kleene.

### Práctica (en la terminal): De una expresión regular a un AFN y a un AFD

Vas a escribir un analizador de expresiones regulares y la construcción de Thompson, y a comprobar que para $(a \cup b)^*abb$ salen 11 estados, 5 subconjuntos y un mínimo de 4, y que el AFN coincide con el módulo `re` de Python en todas las cadenas cortas. Usa la carpeta `teoria`, el entorno virtual de los capítulos anteriores y los módulos `afd.py` y `afn.py`.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este módulo como `c04_regex.py` (también lo usarán las otras prácticas del capítulo):

```
"""Expresiones regulares mínimas del capítulo 4: análisis, construcción de Thompson y un motor de retroceso.

Sintaxis: símbolos sueltos, | (unión), * + ? (estrella, una o más, opcional), paréntesis y ε para la cadena vacía.
El árbol es una tupla: ("sym", c), ("eps",), ("cat", A, B), ("alt", A, B), ("star", A).
"""
import sys

from afn import AFN

sys.setrecursionlimit(100000)

def analizar(texto):
    """Convierte la expresión en un árbol."""
    texto = texto.replace("∪", "|")
    pos = [0]

    def ver():
        return texto[pos[0]] if pos[0] < len(texto) else None

    def union():
        izq = concatenacion()
        while ver() == "|":
            pos[0] += 1
            izq = ("alt", izq, concatenacion())
        return izq

    def concatenacion():
        res = None
        while ver() not in (None, "|", ")"):
            pieza = sufijos()
            res = pieza if res is None else ("cat", res, pieza)
        return res if res is not None else ("eps",)

    def sufijos():
        a = atomo()
        while ver() in ("*", "+", "?"):
            op = ver()
            pos[0] += 1
            a = ("star", a) if op == "*" else ("cat", a, ("star", a)) if op == "+" else ("alt", a, ("eps",))
        return a

    def atomo():
        c = ver()
        pos[0] += 1
        if c == "(":
            r = union()
            if ver() != ")":
                raise ValueError("falta )")
            pos[0] += 1
            return r
        if c == "ε":
            return ("eps",)
        if c in ("*", "+", "?"):
            raise ValueError("operador sin nada a la izquierda")
        return ("sym", c)

    r = union()
    if pos[0] != len(texto):
        raise ValueError("sobra )")
    return r

def thompson(arbol):
    """La construcción de Thompson, con los estados numerados en el orden en que se crean.
    Devuelve (AFN, lista de aristas en el orden de creación)."""
    aristas, contador = [], [0]

    def nuevo():
        contador[0] += 1
        return contador[0] - 1

    def arista(p, a, q):
        aristas.append((p, a, q))

    def construir(n, s):
        """Construye n a partir del estado s y devuelve su estado final."""
        if n[0] == "sym":
            e = nuevo()
            arista(s, n[1], e)
            return e
        if n[0] == "eps":
            e = nuevo()
            arista(s, "", e)
            return e
        if n[0] == "cat":
            return construir(n[2], construir(n[1], s))
        if n[0] == "alt":
            s1 = nuevo()
            arista(s, "", s1)
            e1 = construir(n[1], s1)
            s2 = nuevo()
            arista(s, "", s2)
            e2 = construir(n[2], s2)
            e = nuevo()
            arista(e1, "", e)
            arista(e2, "", e)
            return e
        # estrella: s1 es el inicio del cuerpo, e1 su final
        s1 = nuevo()
        arista(s, "", s1)
        e1 = construir(n[1], s1)
        e = nuevo()
        arista(e1, "", e)
        arista(e1, "", s1)
        arista(s, "", e)
        return e

    inicio = nuevo()
    fin = construir(arbol, inicio)
    delta = {}
    for p, a, q in aristas:
        delta.setdefault((p, a), set()).add(q)
    return AFN(delta, inicio, {fin}), aristas

def retroceso(arbol, texto):
    """Motor de retroceso: prueba un camino y, si falla, vuelve atrás y prueba el siguiente.
    Devuelve (¿la cadena entera pertenece?, pasos). Un paso es una llamada a coincide()."""
    pasos = [0]

    def coincide(n, i, k):
        pasos[0] += 1
        t = n[0]
        if t == "sym":
            return i < len(texto) and texto[i] == n[1] and k(i + 1)
        if t == "eps":
            return k(i)
        if t == "cat":
            return coincide(n[1], i, lambda j: coincide(n[2], j, k))
        if t == "alt":
            return coincide(n[1], i, k) or coincide(n[2], i, k)
        return coincide(n[1], i, lambda j: j > i and coincide(n, j, k)) or k(i)

    ok = coincide(arbol, 0, lambda j: j == len(texto))
    return ok, pasos[0]

def simulacion(afn, texto):
    """Motor de autómata: lleva el conjunto de estados activos. Un paso es mirar una transición de
    un estado activo (con la clausura ε incluida). Devuelve (¿pertenece?, pasos)."""
    pasos = 0
    activos = {afn.inicial}
    pila = list(activos)
    while pila:
        q = pila.pop()
        for r in afn.delta.get((q, ""), ()):
            pasos += 1
            if r not in activos:
                activos.add(r)
                pila.append(r)
    for c in texto:
        nuevos = set()
        for q in activos:
            pasos += 1
            nuevos |= afn.delta.get((q, c), set())
        pila = list(nuevos)
        while pila:
            q = pila.pop()
            for r in afn.delta.get((q, ""), ()):
                pasos += 1
                if r not in nuevos:
                    nuevos.add(r)
                    pila.append(r)
        activos = nuevos
    return bool(activos & afn.finales), pasos
```

2. Guarda este programa como `c04_probar.py`:

```
"""De una expresión regular a un AFN (Thompson), a un AFD (subconjuntos) y de vuelta (capítulo 4).

Uso: python c04_probar.py "(a|b)*abb"
"""
import re
import sys
from itertools import product

from afn import estados_minimos
from c04_regex import analizar, thompson

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

texto = sys.argv[1] if len(sys.argv) > 1 else "(a|b)*abb"
afn, aristas = thompson(analizar(texto))
estados = {p for p, _, q in aristas} | {q for _, _, q in aristas}
print(f"{texto}: el AFN de Thompson tiene {len(estados)} estados ({min(estados)} a {max(estados)}) y {len(aristas)} transiciones")
for p, a, q in aristas:
    print(f"  {p} --{a or 'ε'}--> {q}")

delta, inicial, finales = afn.subconjuntos()
print(f"Por subconjuntos: {len({R for (R, _) in delta})} estados; el AFD mínimo tiene {estados_minimos(delta, inicial, finales)}")

# Se compara con el módulo re de Python en todas las cadenas de largo <= 10
sigma = sorted({c for c in texto if c.isalnum()})
patron = re.compile(texto)
malas = 0
for n in range(11):
    for t in product(sigma, repeat=n):
        w = "".join(t)
        if afn.acepta(w) != bool(patron.fullmatch(w)):
            malas += 1
print(f"Cadenas en que el AFN y re no coinciden (largo <= 10): {malas}")
```

3. Corre `python c04_probar.py`.
4. Prueba otra expresión, por ejemplo `python c04_probar.py "(0|1)*1(0|1)(0|1)"`, que es $L_3$ del capítulo 3.

**Qué observar:** para `(a|b)*abb` el AFN tiene 11 estados (de 0 a 10) y 13 transiciones, las mismas del texto; por subconjuntos salen 5 estados y el mínimo tiene 4; y la última línea dice 0 cadenas en que el AFN y `re` no coinciden. Para $L_3$, el AFN de Thompson tiene 19 estados (frente a los 4 del AFN a mano del capítulo 3) y su AFD mínimo tiene 8, justo $2^3$. El AFN de Thompson no es el más chico, pero se construye sin pensar.

## Eliminación de estados: del autómata a la expresión

Falta la otra mitad: dado un autómata, escribir su expresión. La idea de la **eliminación de estados** (*state elimination*; se remonta a McNaughton y Yamada, 1960, y a Brzozowski y McCluskey, 1963) es dejar que las flechas lleven expresiones en vez de símbolos, y quitar los estados de uno en uno, sin cambiar el lenguaje, hasta que solo queden el inicial y el final con una flecha entre ellos: esa flecha es la expresión.

**Definición 4.5** (autómata generalizado). Un **AFN generalizado** (*generalized NFA*, GNFA) es un autómata cuyas flechas llevan expresiones regulares, con un solo estado inicial, sin flechas de entrada, y un solo estado final distinto, sin flechas de salida; y de cada estado a cada otro (salvo hacia el inicial y desde el final) hay exactamente una flecha, con la expresión $\emptyset$ si «no hay». Acepta $w$ si $w = x_1 \cdots x_k$ y existe un camino del inicial al final con etiquetas $R_1, \dots, R_k$ tales que $x_j \in L(R_j)$.

Dado un AFD, se agrega un inicial $I$ con una flecha $\varepsilon$ al inicial viejo, un final $F$ con una flecha $\varepsilon$ desde cada final viejo, y se juntan las flechas paralelas con $\cup$. El paso que se repite es quitar un estado $q$:

**Lema 4.6** (quitar un estado). Sea $G$ un GNFA con más de dos estados y $q$ un estado que no es el inicial ni el final. Sea $G'$ el GNFA sin $q$ y con las flechas nuevas

$$
R'_{ij} = R_{iq}\, (R_{qq})^*\, R_{qj} \;\cup\; R_{ij}\tag{4.1}
$$

entre cada $i$ y cada $j$ que queden. Entonces $G$ y $G'$ aceptan el mismo lenguaje.

**Demostración · [Lema 4.6](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-lema-elim).** Un camino aceptado de $G$ puede o no pasar por $q$. Si no pasa, usa flechas de $G'$ con las mismas etiquetas $R_{ij}$, que son parte de $R'_{ij}$. Si pasa, parte el camino en las visitas a $q$: cada tramo máximo que entra a $q$ desde un $i$, da cero o más vueltas en $q$ y sale hacia un $j$ lee una cadena de $L(R_{iq}) \circ L(R_{qq})^* \circ L(R_{qj})$, que es parte de $L(R'_{ij})$; y los tramos entre una visita y la siguiente son flechas de $G'$. Así todo lo que acepta $G$ lo acepta $G'$. Al revés, una cadena de $L(R'_{ij})$ viene de la primera parte, que es una flecha de $G$, o de la segunda, que se reconstruye en $G$ pasando por $q$. Entonces los lenguajes coinciden. $\blacksquare$

∎

Se repite hasta que quedan dos estados, $I$ y $F$, y la etiqueta de la flecha entre ellos es la expresión. Hagámoslo con un autómata conocido: el AFD de $\text{DIV3}$ del [capítulo 2](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html), los binarios múltiplos de 3 (por *divisible entre 3*). Se agregan $I$ y $F$ y se elimina primero $q_2$: el camino $q_1 \to q_2 \to q_1$ es $0\,1^*\,0$, que se vuelve un lazo en $q_1$. Después se elimina $q_1$: el camino $q_0 \to q_1 \to q_0$ es $1\,(01^*0)^*\,1$, que se une con el lazo $0$ que $q_0$ ya tenía. Al final, se elimina $q_0$ y queda una sola flecha:

$$
\text{DIV3} = L\big( (0 \cup 1(01^*0)^*1)^* \big). \quad \text{(ER de DIV3)}\tag{4.2}
$$

Esa expresión no se adivina a ojo, y funciona: `1001` (9) y `110` (6) encajan; `1101` (13), no.

*Diagrama: **Eliminación de estados en el AFD de DIV3.** Cuadro 1: el AFD con un inicial $I$ y un final $F$ nuevos. Cuadro 2: sin $q_2$, $q_1$ tiene un lazo $01^*0$. Cuadro 3: sin $q_1$, $q_0$ tiene un lazo $0 \mid 1(01^*0)^*1$. Cuadro 4: sin $q_0$, una sola flecha de $I$ a $F$ con la expresión $(0 \mid 1(01^*0)^*1)^*$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-diagrama-4))

El orden importa. Si se elimina $q_1$ primero y $q_2$ después, sale $(0 \cup 11 \cup 10(1 \cup 00)^*01)^*$; si se empieza por $q_0$, sale una expresión de 53 símbolos, frente a los 14 de la anterior, y las tres describen el mismo lenguaje. En el peor caso, el tamaño de la expresión crece de manera exponencial con el número de estados: Ehrenfeucht y Zeiger (1976) lo probaron con alfabetos que crecen con el autómata, y Gruber y Holzer (2008), incluso con un alfabeto de solo dos símbolos. La equivalencia es exacta, pero no siempre es compacta. Con esto, el ciclo del teorema está completo.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-teo-kleene).** (1) implica (2): todo AFD es un AFN. (2) implica (1): el teorema de Rabin y Scott ([capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html)), por subconjuntos. (3) implica (2): el lema [Lema 4.4](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-lema-thompson), porque $N(R)$ es un AFN con $L(N(R)) = L(R)$. (1) implica (3): dado un AFD $M$, se arma el GNFA con $I$ y $F$, que acepta $L(M)$; se aplica el lema [Lema 4.6](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-lema-elim) una vez por cada estado de $M$, y cada paso conserva el lenguaje; cuando solo quedan $I$ y $F$, la etiqueta $R$ de la única flecha cumple $L(R) = L(M)$. $\blacksquare$

∎

### Práctica (en la terminal): Del AFD de DIV3 a su expresión regular

Vas a implementar la eliminación de estados y a convertir el AFD de $\text{DIV3}$ en expresiones regulares, con tres órdenes de eliminación, y a comprobar con el módulo `re` que las tres aceptan exactamente los múltiplos de 3. Usa los mismos módulos y la misma carpeta de la práctica anterior.

1. Guarda este programa como `c04_kleene.py`:

```
"""Eliminación de estados: de un AFD a una expresión regular (capítulo 4).

Cada expresión se guarda como (texto, nivel): nivel 0 es una unión, 1 una concatenación y 2 un átomo o
una estrella. None es ∅ y ("", 2) es ε.
"""
import re
import sys
from itertools import product

from afd import DIV3   # el AFD de DIV3 del capítulo 2: el estado q_r recuerda el resto módulo 3

sys.stdout.reconfigure(encoding="utf-8")
EPS = ("", 2)

def par(r, nivel):
    return r[0] if r[1] >= nivel else "(" + r[0] + ")"

def union(r, s):
    if r is None:
        return s
    if s is None:
        return r
    if r == s:
        return r
    return (par(r, 0) + "|" + par(s, 0), 0)

def cat(r, s):
    if r is None or s is None:
        return None
    if r == EPS:
        return s
    if s == EPS:
        return r
    return (par(r, 1) + par(s, 1), 1)

def estrella(r):
    if r is None or r == EPS:
        return EPS
    return (par(r, 2) + "*", 2)

def a_expresion(delta, inicial, finales, orden, verbose=False):
    """Agrega un estado inicial nuevo y un final nuevo y elimina los estados de `orden` uno por uno."""
    ini, fin = "<inicio>", "<fin>"
    estados = [ini, *orden, fin]
    R = {}
    for (q, a), p in delta.items():
        R[q, p] = union(R.get((q, p)), (a, 2))
    R[ini, inicial] = EPS
    for f in finales:
        R[f, fin] = union(R.get((f, fin)), EPS)
    vivos = list(estados)
    for x in orden:
        vivos.remove(x)
        lazo = estrella(R.get((x, x)))
        for p in vivos:
            if p == fin or R.get((p, x)) is None:
                continue
            for q in vivos:
                if q == ini or R.get((x, q)) is None:
                    continue
                nuevo = cat(cat(R[p, x], lazo), R[x, q])
                R[p, q] = union(R.get((p, q)), nuevo)
        R = {k: v for k, v in R.items() if x not in k}
        if verbose:
            print(f"Sin {x}:", {f"{p}->{q}": r[0] or "ε" for (p, q), r in R.items() if r is not None})
    r = R.get((ini, fin))
    return r[0] if r else "∅"

if __name__ == "__main__":
    for orden in (["q2", "q1", "q0"], ["q1", "q2", "q0"], ["q0", "q1", "q2"]):
        e = a_expresion(DIV3.delta, DIV3.inicial, DIV3.finales, orden, verbose=orden[0] == "q2")
        python_re = re.compile(e.replace("ε", "") if e else "")
        malas = 0
        for n in range(13):
            for t in product("01", repeat=n):
                w = "".join(t)
                if bool(python_re.fullmatch(w)) != DIV3.acepta(w):
                    malas += 1
        print(f"orden {orden}: {e}   (largo {len(e)}, cadenas mal clasificadas hasta largo 12: {malas})")
```

2. Corre `python c04_kleene.py`.
3. Define un autómata nuevo, el de las cadenas sobre $\{a, b\}$ con un número par de $a$ (estados `E` inicial y final y `O`, con `E --a--> O`, `O --a--> E` y lazos con `b`), y conviértelo con `a_expresion`.

**Qué observar:** los tres órdenes producen expresiones distintas, `(0|1(01*0)*1)*` de 14 símbolos con el orden $q_2, q_1, q_0$ (la de la ecuación del texto), `(0|11|10(1|00)*01)*` de 19 y una de 53, y las tres tienen 0 cadenas mal clasificadas hasta el largo 12. Si el autómata del punto 3 elimina primero `O`, obtienes `(b|ab*a)*`.

## Las *regex* de los lenguajes de programación: lo que agregan y lo que ya no es regular

Las expresiones de `grep`, Python, JavaScript, Java o PCRE (*Perl Compatible Regular Expressions*) se llaman **regex**, y se parecen a las del teorema, pero no son lo mismo. Casi todo lo que agregaron es **azúcar sintáctica** (*syntactic sugar*): comodidad que no cambia el poder. Las **clases de caracteres** (*character classes*) `[a-z]` y `[^0-9]` son una unión grande de símbolos; el **comodín** (*wildcard*) `.`, una unión de todo el alfabeto; los **cuantificadores** (*quantifiers*) `x?`, `x+` y `x{2,5}`, abreviaturas de lo que acabamos de ver; las **anclas** (*anchors*) `^` y `$`, que fijan dónde empieza o termina la coincidencia; los **grupos** (*groups*) `(…)`, que agrupan y además guardan lo que encajó; y los **cuantificadores perezosos** `x*?`, que cambian cuál coincidencia se elige pero no qué cadenas pertenecen. Ninguno de esos nos saca de los lenguajes regulares. La **anticipación** (*lookahead*), `(?=…)`, que mira el texto que sigue sin consumirlo, tampoco: se puede traducir a autómatas finitos (Berglund, van der Merwe y van Litsenborgh, 2021), aunque la expresión equivalente pueda ser mucho más larga.

Un ejemplo de redes: una dirección MAC (*Media Access Control*) como `00:1A:2B:3C:4D:5E` encaja con `([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}`, que es regular. En cambio `(\d{1,3}\.){3}\d{1,3}` también es regular pero describe mal una dirección IPv4 (*Internet Protocol version 4*), porque acepta `999.999.999.999`: que un lenguaje sea regular no lo vuelve una validación correcta.

Lo que **sí** sale de lo regular es la **referencia hacia atrás** (*backreference*): `\1` significa «lo mismo que encajó el primer grupo». La expresión `(.+)\1` reconoce las cadenas de la forma $ww$, una cadena seguida de su copia. Veamos que ese lenguaje no es regular, con un argumento de «cadenas que ningún estado puede confundir» como el del capítulo 3.

**Teorema 4.7** (las cadenas ww no son regulares). El lenguaje $W = \{ ww : w \in \{0,1\}^+ \}$ no es regular.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-teo-ww).** Supongamos un AFD con $k$ estados que reconoce $W$. Tomemos las $k + 1$ cadenas $0^i 1$ con $0 \le i \le k$. Dos de ellas, $0^i1$ y $0^j1$ con $i < j$, dejan al AFD en el mismo estado: es el **principio del palomar** (*pigeonhole principle*; si repartes $k + 1$ palomas en $k$ nidos, algún nido recibe dos), que el [capítulo 5](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html) convierte en el lema de bombeo. Sea $z = 0^i 1$. Entonces $0^i 1 z = (0^i 1)(0^i 1) \in W$, y el AFD, que acaba en el mismo estado con $0^j1$ que con $0^i1$, también acepta $0^j 1 z = 0^j 1 0^i 1$. Veamos que no está en $W$. Esa cadena tiene largo $i + j + 2$ y exactamente dos 1, en las posiciones $j + 1$ y $i + j + 2$. Si el largo fuera impar, no podría ser $uu$. Si es par y fuera $uu$, con $|u| = (i + j + 2)/2$, los 1 de la cadena se reparten por igual entre las dos copias, así que hay uno en cada mitad, y como la segunda copia repite a la primera desplazada $|u|$ posiciones, los dos 1 estarían a distancia $|u|$. Pero su distancia es $(i + j + 2) - (j + 1) = i + 1$, y $i + 1 = (i + j + 2)/2$ da $i = j$: contradicción. $\blacksquare$

∎

Con la referencia hacia atrás, una expresión describe entonces algo que ningún AFN reconoce. El precio es alto: decidir si un texto encaja con una regex con referencias es un problema **NP-completo** (*NP-complete*: de los más difíciles de la clase NP, que veremos en el [capítulo 11](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html); Aho, 1990), así que no se conoce un algoritmo eficiente; esos motores tienen que probar caminos. Algo parecido ocurre con la **recursión** de PCRE, `(?R)`, que reconoce paréntesis balanceados, un lenguaje **libre de contexto** (*context-free*) que veremos en el [capítulo 7](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html).

*Diagrama: **Lo que agregan las regex.** A la izquierda, lo que sigue siendo regular: clases de caracteres, el comodín, los cuantificadores, las anclas, los grupos, los cuantificadores perezosos y la anticipación. A la derecha, lo que deja de serlo: la referencia hacia atrás, como en `(.+)\1` (cadenas $ww$) y `(a*)b\1` (las cadenas $a^nba^n$), y la recursión de PCRE, `(?R)`, que reconoce paréntesis balanceados.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-diagrama-6))

Hay otras dos diferencias. El teorema pregunta si **toda** la cadena pertenece; las bibliotecas **buscan** una coincidencia dentro del texto (mirar si pertenece a $\Sigma^* R\, \Sigma^*$) y, si hay varias, Perl toma la primera alternativa que funcione y POSIX (*Portable Operating System Interface*), la más larga. Y un autómata solo responde sí o no, mientras una regex devuelve además **qué** encajó en cada grupo, lo que exige llevar más información en la simulación.

## Retroceso catastrófico y ReDoS (la seguridad está en Seguridad informática)

Hay dos maneras de ejecutar una regex. La primera es la de Thompson: simular el AFN, llevando todos los estados activos a la vez, como en el capítulo 3. La segunda, la de Perl y de la mayoría de los lenguajes (Python, Java, JavaScript, Ruby, PCRE), es el **retroceso** (*backtracking*): un solo camino a la vez, que se prueba hasta el final y, si falla, se deshace el último paso y se prueba la otra opción. Es fácil de programar y permite todas las extensiones (referencias, anticipación), y tiene un precio: si el camino que se prueba primero es siempre el equivocado, el motor revisa **todos** los caminos antes de rendirse.

> **Imagínalo así.** Es la diferencia entre el detective que se clona (el AFN) y el que recorre el laberinto solo, volviendo a la última bifurcación cuando choca con una pared. El solitario es rápido cuando acierta, y desastroso cuando hay millones de caminos que parecen buenos y terminan en pared.

El caso de manual es `^(a+)+$` contra `aaaa…a!`. La expresión describe las cadenas de a (al menos una) y la cadena de prueba termina en un `!` que no encaja. El motor de retroceso intenta partir las $n$ letras $a$ en grupos de todas las maneras posibles, y cada una falla en el `!` justo al final. Hay una manera de partir por cada subconjunto de los $n - 1$ huecos entre letras, o sea $2^{n-1}$:

**Teorema 4.8** (el retroceso se duplica). Nuestro motor de retroceso, el de la práctica de esta sección, revisa al menos $2^{n-1}$ caminos para `^(a+)+$` sobre el texto $a^n!$ antes de responder que no hay coincidencia. Un motor de autómata, en cambio, resuelve el mismo problema en $O(n)$ pasos.

**Demostración · [Teorema 4.8](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#c4-teo-retroceso).** El motor es voraz: para `(a+)+` elige primero un grupo lo más largo posible y, si el resto falla, prueba uno más corto. Cada partición de $a^n$ en grupos consecutivos no vacíos corresponde a un camino distinto del motor, y como el texto termina en `!`, todos fallan al final, sin que el motor pueda saberlo antes. Una partición se elige decidiendo, en cada uno de los $n - 1$ huecos entre dos letras, si el grupo continúa o se corta: son $2^{n-1}$ particiones. Del lado del autómata, la simulación lleva a lo sumo $|R|$ estados activos y lee cada letra una vez: $O(|R| \cdot n)$ pasos, con $|R|$ constante. $\blacksquare$

∎

Con nuestro contador de pasos, que mide la práctica, el motor de retroceso da exactamente $5 \cdot 2^n - 2$ pasos para la expresión: 8 con $n = 1$, 5.118 con $n = 10$, 5.242.878 con $n = 20$; el de autómata, $19n - 12$ para $n \ge 2$: 368 con $n = 20$. Cada letra extra **duplica** el trabajo del primero y le suma 19 pasos al segundo. A ese ritmo, 40 letras serían unos $5 \times 10^{12}$ pasos. Este fallo se llama **retroceso catastrófico** (*catastrophic backtracking*) y, cuando un atacante puede elegir el texto, **ReDoS** (*regular expression denial of service*, denegación de servicio con expresiones regulares): un servicio se ahoga procesando una cadena que el atacante fabricó. La defensa y el ataque en detalle son tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html); aquí interesa lo que dice la teoría: el culpable es el motor, no el lenguaje, porque el lenguaje $a^+$ es trivial.

> **Laboratorio interactivo: Retroceso contra autómata: la misma expresión con un motor de retroceso y con uno de autómata, y el tiempo de cada uno**
>
> Elige una expresión, mueve n (la cantidad de letras a) y mira cuántos pasos da cada motor, en una gráfica logarítmica. Con `(a+)+` y el sufijo `!`, el retroceso se duplica con cada a y el autómata crece en línea recta. Prueba `a*`, que es sana, y el sufijo vacío: cuando la cadena sí pertenece, el retroceso la encuentra a la primera y es más rápido que el autómata. Prueba `(a|aa)+` y `(a|a)*` y mira cuál crece más. Los números son recuentos de pasos del simulador, no segundos.
>
> La cadena de prueba es n letras a seguidas del sufijo. Con «!» nunca pertenece al lenguaje, y el motor de retroceso tiene que probar todas las maneras de repartir las a antes de rendirse. Un «paso» del retroceso es un intento de encajar una parte de la expresión en una posición del texto; un «paso» del autómata es mirar una transición de un estado activo. Los números no son segundos: son recuentos del propio simulador, y no dependen de tu máquina. Prueba el sufijo vacío: cuando la cadena sí pertenece, el retroceso acierta a la primera.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-lab-2

*Diagrama: **El retroceso se duplica; el autómata, no.** A la izquierda, las cuatro maneras de partir `aaa` en grupos de `a` que el motor prueba una por una antes de rendirse en el `!`. A la derecha, una gráfica logarítmica de los pasos de cada motor para $n$ de 1 a 20: el retroceso pasa de 8 pasos a 5.242.878, mientras el autómata pasa de 10 a 368.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html#04-diagrama-5))

> **Un caso real.** El 2 de julio de 2019, **Cloudflare**, una red de entrega de contenido, publicó una regla nueva en su cortafuegos de aplicaciones web (*WAF*, *web application firewall*), y en cuestión de minutos los procesadores de sus servidores en todo el mundo llegaron al 100 % de uso. La causa, según su informe posterior, fue una expresión regular de la regla que **retrocedía enormemente** con ciertas entradas. El servicio estuvo caído unos 27 minutos y la empresa anunció que cambiaría a un motor con garantías de tiempo, **RE2** (*Regular Expression 2*, de Google) o el de Rust. El 20 de julio de 2016, una expresión que recortaba espacios en blanco al principio y al final de las líneas había dejado caído a Stack Overflow durante unos 34 minutos; en ese caso el retroceso era cuadrático, no exponencial, pero con 20.000 espacios seguidos bastó.

> **En la práctica.** **Motores con y sin retroceso.** Los motores basados en autómata, que garantizan tiempo lineal en el largo del texto, son RE2, el paquete `regexp` de Go, la biblioteca `regex` de Rust y `grep` de GNU (mientras no use referencias hacia atrás). Los de retroceso son los de Perl, PCRE, Python (`re`), Java, JavaScript y Ruby; varios agregan defensas: **.NET** ofrece la opción `RegexOptions.NonBacktracking` desde su versión 7, **V8** (el motor de JavaScript de Chrome y de Node) tiene un motor experimental sin retroceso, y **Ruby 3.2** guarda en memoria resultados parciales para acotar el peor caso. La regla práctica: si el patrón o el texto vienen de fuera, usa un motor sin retroceso o ponle un tiempo máximo.

### Práctica (en la terminal): Contar los pasos del retroceso y medir su tiempo

Vas a contar los pasos del motor de retroceso y del de autómata sobre `^(a+)+$` contra `aaa…a!`, y a medir el tiempo del módulo `re` de Python y de `grep`. Usa la carpeta `teoria` y el módulo `c04_regex.py` de la primera práctica.

1. Guarda este programa como `c04_redos.py`:

```
"""Retroceso contra autómata: cuántos pasos da cada motor con ^(a+)+$ sobre aaa...a! (capítulo 4).

Uso: python c04_redos.py
"""
import re
import sys
import time

from c04_regex import analizar, retroceso, simulacion, thompson

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

arbol = analizar("(a+)+")        # ^ y $ se omiten: se compara la cadena entera
afn, _ = thompson(arbol)
print("  n   retroceso   autómata   re de Python (ms)")
for n in range(1, 21):
    texto = "a" * n + "!"
    _, p1 = retroceso(arbol, texto)
    _, p2 = simulacion(afn, texto)
    ms = ""
    if n >= 14 and n % 2 == 0:
        t = time.perf_counter()
        re.fullmatch("(a+)+", texto)
        ms = f"{(time.perf_counter() - t) * 1000:.0f}"
    print(f"{n:3d} {p1:11,d} {p2:10,d}   {ms}".replace(",", "."))
```

2. Corre `python c04_redos.py`.
3. Mide el tiempo de un motor real. Cada línea es un comando; no pases de 24 letras, porque el tiempo se duplica con cada una:

```
# Windows
foreach ($n in 18, 20, 22) { $t = ('a' * $n) + '!'; $ms = (Measure-Command { $t -match '^(a+)+$' }).TotalMilliseconds; "$n letras: $([math]::Round($ms)) ms" }

# macOS y Linux
python3 -c "print('a' * 40 + '!')" | (time grep -E '^(a+)+$')
time python3 -c "import re; print(re.fullmatch('(a+)+', 'a' * 24 + '!'))"
```

**Qué observar:** la columna del retroceso se duplica en cada fila (8, 18, 38, 78… hasta 5.242.878 con $n = 20$: siempre $5 \cdot 2^n - 2$) y la del autómata crece de 19 en 19 (368 con $n = 20$). Los milisegundos de `re`, a partir de $n = 14$, también se disparan; en tu máquina serán otros, pero con el mismo ritmo. En Windows, `-match` de PowerShell es un motor de retroceso, y su tiempo crece con cada letra. En macOS y Linux, `grep -E` responde enseguida con 40 letras, porque no retrocede, y `re` de Python, con 24, tarda segundos. Con `^a+$` el problema desaparece, y el lenguaje es el mismo.

## Los analizadores léxicos se construyen en Compiladores

La primera etapa de un compilador es el **analizador léxico** (*lexer*, *scanner*), que lee el texto del programa y lo parte en **fichas** (*tokens*): palabras reservadas, identificadores, números, operadores. Cada tipo de ficha es un lenguaje regular: un número entero es `[0-9]+`, un identificador, `[A-Za-z_][A-Za-z0-9_]*`. El generador **lex** (Lesk y Schmidt, Bell Labs, 1975) y su sucesor **flex** reciben una lista de expresiones regulares, una por ficha, las unen con $\cup$, construyen el AFN y lo pasan a un AFD, justo lo que vimos, y generan el código de una tabla. Para elegir entre varias fichas posibles, toman siempre **la coincidencia más larga**, y en un empate, la regla escrita primero: así `<=` es un operador y no dos. Todo eso se construye en [Compiladores](https://aaramirez.github.io/compiladores/temario.html); la teoría de este capítulo es el motor de esa etapa.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Escribe expresiones regulares para (a) los binarios de valor par (que terminan en 0, o la cadena vacía, como en el capítulo 2) y (b) las cadenas sobre $\{a, b\}$ que contienen la subcadena $ab$.

**Pista.** (a) Una cadena que termina en 0 es «cualquier cosa» seguida de 0. (b) Algo antes, $ab$, algo después.

**Solución.** (a) $\varepsilon \cup (0 \cup 1)^*0$. (b) $(a \cup b)^*ab(a \cup b)^*$.

**Ejercicio 4.2** ★☆☆. ¿Cuántos estados tiene el AFN de Thompson de $(ab \cup c)^*$? Cuéntalos con las reglas de piezas, sin dibujar todo.

**Pista.** Símbolo: 2 estados. Concatenación: suma menos 1. Unión: suma más 2. Estrella: más 2.

**Solución.** $a$ y $b$: 2 cada una; $ab$: $2 + 2 - 1 = 3$. $c$: 2. La unión $ab \cup c$: $3 + 2 + 2 = 7$. La estrella: $7 + 2 = 9$. Son 9 estados, y $|R| = 3 + 1 + 1 + 1 = 6$ (tres símbolos, una concatenación, una unión, una estrella), así que $9 \le 2|R| = 12$.

**Ejercicio 4.3** ★★☆. Aplica la eliminación de estados al AFD de las cadenas sobre $\{a, b\}$ con un número par de $a$: estados $E$ (inicial y final) y $O$, con $E \xrightarrow{a} O$, $O \xrightarrow{a} E$ y lazos con $b$ en ambos. Elimina primero $O$.

**Pista.** Con $I$ y $F$ agregados, la única flecha que pasa por $O$ es $E \to O \to E$. ¿Cuál es el lazo de $O$?

**Solución.** El lazo de $O$ es $b$. El camino $E \to O \to E$ es $a\,b^*\,a$, que se une con el lazo $b$ de $E$: el lazo de $E$ queda $b \cup ab^*a$. Se elimina $E$: $I \to E \to F$ es $\varepsilon\,(b \cup ab^*a)^*\,\varepsilon$, y la expresión es $(b \cup ab^*a)^*$.

**Ejercicio 4.4** ★★☆. Demuestra que $(R \cup S)^* = (R^*S^*)^*$ para cualesquiera expresiones $R$ y $S$.

**Pista.** Demuestra las dos inclusiones. Usa que $X \subseteq Y$ implica $X^* \subseteq Y^*$ y que $(X^*)^* = X^*$.

**Solución.** Para $\subseteq$: $L(R) \subseteq L(R^*S^*)$ (cadenas de $R$ seguidas de $\varepsilon$) y lo mismo con $S$, así que $L(R) \cup L(S) \subseteq L(R^*S^*)$, y tomando estrellas, $(L(R) \cup L(S))^* \subseteq L(R^*S^*)^*$. Para $\supseteq$: toda cadena de $L(R^*S^*)$ es una concatenación de cadenas de $L(R)$ y luego de $L(S)$, o sea de $(L(R) \cup L(S))^*$. Entonces $L(R^*S^*) \subseteq (L(R) \cup L(S))^*$, y tomando estrellas, $L(R^*S^*)^* \subseteq ((L(R) \cup L(S))^*)^* = (L(R) \cup L(S))^*$.

**Ejercicio 4.5** ★★☆. Demuestra que el lenguaje que reconoce `(a*)b\1`, o sea $\{a^n b a^n : n \ge 0\}$, no es regular.

**Pista.** Imita la demostración de las cadenas $ww$: busca $k + 1$ cadenas que, después de un sufijo adecuado, solo una de ellas se acepte.

**Solución.** Supongamos un AFD con $k$ estados. Entre las $a^i$ con $0 \le i \le k$, dos, $a^i$ y $a^j$ con $i < j$, terminan en el mismo estado. Con el sufijo $z = ba^i$: $a^i z = a^i b a^i$ pertenece al lenguaje, y entonces el AFD también acepta $a^j z = a^j b a^i$, que no pertenece, porque $i \ne j$. Contradicción.

**Ejercicio 4.6** ★★☆. La expresión `^(a|a)*$` no tiene estrellas anidadas, y sin embargo contra $a^n!$ da 8.388.604 pasos con $n = 20$ en nuestro motor. Explica por qué. ¿Y `^(a|aa)+$`?

**Pista.** Cuenta de cuántas maneras se puede cubrir cada letra con las alternativas.

**Solución.** Cada $a$ se puede cubrir con la primera o con la segunda alternativa, que son iguales: hay $2^n$ caminos, y todos fallan en el `!`. Basta una alternativa **ambigua**, dos maneras de leer lo mismo. Para `(a|aa)+`, las maneras de partir $a^n$ en trozos de 1 y de 2 son el número de Fibonacci $F_{n+1}$, que crece como $\varphi^n$ con $\varphi \approx 1{,}618$: menos que $2^n$, pero igualmente exponencial.

## La idea clave

Una expresión regular describe un lenguaje con tres operaciones, unión, concatenación y estrella, y el teorema de Kleene dice que esas expresiones y los autómatas finitos, deterministas o no, describen exactamente los mismos lenguajes. La demostración es un ciclo de algoritmos que se pueden dibujar: Thompson convierte una expresión en un AFN de a lo sumo $2|R|$ estados; los subconjuntos lo convierten en AFD; y la eliminación de estados devuelve una expresión, aunque a veces mucho más grande. Las regex de los lenguajes de programación agregan comodidades que no cambian el poder y algunas cosas, como la referencia hacia atrás, que lo cambian y vuelven el problema difícil; y los motores que las ejecutan por retroceso pueden tardar un tiempo exponencial en entradas que un autómata resuelve en tiempo lineal. Tres descripciones, un solo concepto: AFD, AFN y expresión regular definen los mismos lenguajes.

## Pruébate

### Pruébate

- **¿Qué dice el teorema de Kleene?**
  Respuesta: Que expresiones regulares, AFN y AFD describen exactamente los mismos lenguajes, los regulares.
- **¿Cómo se pasa de una expresión regular a un autómata?**
  Respuesta: Con la construcción de Thompson: una pieza de AFN por símbolo, unión, concatenación y estrella, unidas con transiciones $\varepsilon$. El AFN tiene a lo sumo $2|R|$ estados.
- **¿Y de un autómata a una expresión?**
  Respuesta: Con la eliminación de estados: se agregan un inicial y un final nuevos y se quitan los demás de uno en uno, reemplazando cada camino por una flecha con $R_{iq} R_{qq}^* R_{qj}$ unida a la que ya había.
- **¿Por qué `(.+)\1` no es regular?**
  Respuesta: Porque reconoce las cadenas $ww$, y ningún autómata finito recuerda una cadena arbitrariamente larga para compararla con la segunda mitad.
- **¿Qué causa el retroceso catastrófico?**
  Respuesta: Que el motor prueba un camino por vez, y cuando hay exponencialmente muchas maneras de leer el texto y todas fallan, las revisa todas. El motor de autómata lleva todos los caminos a la vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la derivada de Brzozowski de una expresión regular y cómo permite construir un AFD directamente, sin pasar por un AFN?
   Pista: busca «Brzozowski derivatives regular expressions Owens Reppy Turon».
2. ¿Qué son los cuantificadores posesivos (`a++`) y los grupos atómicos (`(?>…)`), y cómo evitan el retroceso catastrófico sin cambiar de motor?
   Pista: busca «possessive quantifiers atomic groups catastrophic backtracking».
3. ¿Cómo hacen RE2 y la biblioteca `regex` de Rust para devolver también los grupos capturados sin retroceso?
   Pista: busca «Pike VM captures submatch extraction automata».

## Para saber más

### Para saber más

- [Regular Expression Matching Can Be Simple And Fast, de Russ Cox](https://swtch.com/~rsc/regexp/regexp1.html) · el artículo clásico sobre Thompson, el retroceso y el tiempo exponencial, con gráficas de Perl contra un autómata, en inglés
- [Construcción de Thompson en Wikipedia](https://en.wikipedia.org/wiki/Thompson%27s_construction) · las cinco piezas con sus diagramas, en inglés
- [Teorema de Kleene en Wikipedia](https://en.wikipedia.org/wiki/Kleene%27s_theorem) · el enunciado y su historia, en inglés
- [Expresión regular en Wikipedia](https://es.wikipedia.org/wiki/Expresi%C3%B3n_regular) · el artículo en castellano, con la sintaxis POSIX y las extensiones
- [regex101](https://regex101.com/) · un probador de expresiones regulares en el navegador, sin registro, con explicación de cada parte y el número de pasos del motor
- [Detalles de la caída de Cloudflare del 2 de julio de 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) · el informe técnico sobre el retroceso catastrófico, en inglés
- [Regular Expressions with Lookahead](https://doi.org/10.3897/jucs.66330) · el artículo que traduce las expresiones con anticipación a autómatas, en inglés

---

# Los límites de lo regular: bombeo y Myhill-Nerode

*Un autómata finito solo recuerda en qué estado está. ¿Cuánto es «solo»? Este capítulo lo mide. Primero muestra algo que ningún autómata puede hacer, comprobar que los paréntesis están balanceados. Después da dos herramientas para demostrar que un lenguaje no es regular: el lema de bombeo, que se juega contra un adversario, y el teorema de Myhill-Nerode, que además dice cuál es el autómata más pequeño posible. Con esa idea se minimiza un autómata y se ve qué preguntas se pueden contestar siempre sobre un lenguaje regular.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html.

El material de Computación está en proceso de curado: puede tener errores.

## Los paréntesis balanceados: lo que un autómata no puede contar

En los capítulos 2 a 4 construimos máquinas sin memoria más allá de su estado: autómatas finitos deterministas (AFD, *DFA*), no deterministas (AFN, *NFA*) y expresiones regulares. Los tres describen la misma familia de lenguajes, los **lenguajes regulares** (*regular languages*). Es una familia útil, pero tiene un techo, y este capítulo trata de él.

> **Imagínalo así.** Imagina a un portero que no puede apuntar nada: solo recuerda en cuál de unas pocas posturas está. Le pides que vigile que cada paraguas que entra al edificio salga después. Con dos o tres paraguas se las arregla, con una postura por cantidad. Pero llega una tarde en que entran más paraguas que posturas tiene, dos cantidades distintas le quedan en la misma postura y se equivoca. Un autómata finito es ese portero: sus posturas son los estados.

El ejemplo clásico de lo que no se puede contar son los paréntesis. Recordemos el lenguaje del curso:

**Definición 5.1** (los paréntesis balanceados). $\text{PAREN}$ es el conjunto de cadenas sobre el alfabeto $\{(, )\}$ en las que, leyendo de izquierda a derecha, nunca se han cerrado más paréntesis de los que se abrieron, y al final se abrieron y se cerraron tantos como los otros. Incluye la cadena vacía $\varepsilon$.

Así, `(())()` y `()()()` están en $\text{PAREN}$; `(()` y `())(` no. Un compilador lo necesita en cada línea de código, y ningún autómata finito puede.

**Teorema 5.2** (PAREN no es regular). No existe un autómata finito determinista que reconozca $\text{PAREN}$.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#c5-paren).** Supongamos que un AFD $M$ con $p$ estados reconoce $\text{PAREN}$. Consideremos las $p + 1$ cadenas $\varepsilon, (, ((, \dots, (^p$ (cero, una, dos, … $p$ aperturas). Cada una lleva a $M$, desde su estado inicial $q_0$, a algún estado, y hay solo $p$ estados. Por el **principio del palomar** (*pigeonhole principle*, que se estudia en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html)), dos de esas cadenas, $(^i$ y $(^j$ con $i < j$, llevan a $M$ al mismo estado $q$.

La cadena $(^i )^i$ está en $\text{PAREN}$, así que $M$ la acepta: partiendo de $q$, leer $)^i$ lleva a un estado final. Pero $(^j$ también deja a $M$ en $q$, así que leer $(^j )^i$ lleva a $M$ exactamente al mismo estado final, y $M$ la acepta. Esa cadena tiene $j$ aperturas y solo $i < j$ cierres: no está en $\text{PAREN}$. Contradicción. $\blacksquare$

∎

*Diagrama: **El palomar con paréntesis.** A la izquierda, un autómata hipotético de tres estados que, al leer aperturas, pasa de $q_0$ a $q_1$, a $q_2$ y de vuelta a $q_0$. A la derecha, las cuatro cadenas $\varepsilon$, `(`, `((` y `(((` y el estado en que caen: $q_0$, $q_1$, $q_2$, $q_0$. La primera y la última, en rosa, caen en el mismo estado. Seguidas de lo mismo, el autómata responde igual: acepta $\varepsilon$ y por eso acepta también `(((`, que no está balanceada.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-1))

La demostración no usa nada del autómata salvo que tiene finitos estados. Eso dice qué falla: un autómata puede **contar con tope** y no puede contar sin tope. $\text{DIV3}$ cuenta, pero módulo 3, y el resto solo toma tres valores. Los paréntesis con profundidad de anidamiento de a lo sumo 3 sí son un lenguaje regular: bastan cinco estados, uno por profundidad de 0 a 3 y uno de error. Pero $\text{PAREN}$ no pone tope a la profundidad, y toda profundidad necesita su propia memoria.

**Ejemplo 5.3** (no todo lo que parece contar, cuenta). Sea $L$ el lenguaje de las cadenas sobre $\{0, 1\}$ con tantas apariciones de `01` como de `10`. Parece pedir que se cuente, pero es regular: los cambios de símbolo se alternan, así que las dos cuentas coinciden exactamente cuando la cadena empieza y termina con el mismo símbolo, y eso lo reconoce un AFD de cinco estados (ejercicio 3). La intuición no basta: hay que demostrarlo.

El mismo techo vale para las expresiones regulares, y por eso los motores de expresiones regulares de uso diario traen extensiones que no son regulares. Es lo que se explora en la práctica.

### Práctica (en el navegador): Una «expresión regular» que cuenta paréntesis

Vas a ver en regex101.com qué sabores de expresión regular aceptan un patrón con recursión. No necesitas registrarte.

1. Abre [regex101.com](https://regex101.com/) y elige el sabor **PCRE2**.
2. Pega el patrón `^(\((?1)*\))*$`. En el texto de prueba escribe, una por línea, `()`, `(())()`, `((()))()(())`, `(()` y `())(`, y activa la bandera `m` (varias líneas).
3. Abre el **depurador** (*regex debugger*) con la cadena `(())()` y mira cómo el grupo 1 se llama a sí mismo.
4. Cambia el sabor a **Python**, a **ECMAScript** y a **Golang**.

**Qué observar:** con PCRE2 las tres primeras cadenas coinciden y las dos últimas no: la expresión reconoce $\text{PAREN}$. El trabajo lo hace `(?1)`, que aplica el grupo 1 dentro de sí mismo: una **gramática** disfrazada de expresión regular, que por el teorema de esta sección no es una del capítulo 4. Los otros sabores no aceptan la recursión y marcan error.

## El lema de bombeo, demostrado y usado como juego contra un adversario

La demostración anterior usó el palomar a mano, con $\text{PAREN}$. El **lema de bombeo** (*pumping lemma*) la vuelve una herramienta general. La idea cabe en una calle: Ciudad Ejemplo tiene 8 barrios, así que cualquier recorrido de 9 paradas pasa dos veces por algún barrio. El tramo entre las dos visitas es un circuito, y se puede dar cero veces, una o mil, y el recorrido sigue siendo un recorrido válido que llega al mismo destino. En un autómata, los barrios son los estados y el circuito es un trozo de la cadena que se puede **bombear** (repetir).

**Teorema 5.4** (lema de bombeo para lenguajes regulares). Si $L$ es regular, existe un número $p \ge 1$, la **longitud de bombeo** (*pumping length*), tal que toda cadena $s \in L$ con $|s| \ge p$ se puede escribir como $s = xyz$ con

1. $|y| \ge 1$,
2. $|xy| \le p$, y
3. $x y^i z \in L$ para todo $i \ge 0$.

Lo demostraron en 1961 Bar-Hillel, Perles y Shamir.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#c5-bombeo).** Sea $M$ un AFD con $L(M) = L$ y sea $p$ su número de estados. Tomemos $s = s_1 s_2 \cdots s_n \in L$ con $n \ge p$. Sea $r_0 = q_0$ y $r_k = \delta(r_{k-1}, s_k)$: son los estados que visita $M$ al leer $s$, $n + 1$ en total, y $r_n \in F$ porque $s \in L$.

Miremos los primeros $p + 1$: $r_0, r_1, \dots, r_p$. Como $M$ tiene solo $p$ estados, el palomar dice que hay dos iguales: $r_a = r_b$ con $0 \le a < b \le p$. Definimos $x = s_1 \cdots s_a$, $y = s_{a+1} \cdots s_b$ y $z = s_{b+1} \cdots s_n$. Entonces $|y| = b - a \ge 1$ y $|xy| = b \le p$.

Leer $x$ lleva a $M$ a $r_a$. Leer $y$ desde $r_a$ lleva a $r_b = r_a$: es un bucle. Por eso, leer $y^i$ desde $r_a$, para cualquier $i \ge 0$, deja a $M$ otra vez en $r_a$. Y desde $r_a = r_b$, leer $z$ lleva a $r_n \in F$, como en la corrida original. Entonces $x y^i z$ termina en $r_n$, que es final, y está en $L$. $\blacksquare$

∎

*Diagrama: **La prueba, con $\text{DIV3}$ y la cadena `1001`.** El autómata de los múltiplos de 3 tiene $p = 3$ estados. La cadena `1001` recorre $q_0, q_1, q_2, q_1, q_0$: cinco visitas y solo tres estados distintos. El estado $q_1$ se repite después del primer y del tercer símbolo, así que $x = 1$, $y = 00$ (en rosa, el bucle) y $z = 1$. Abajo, las tres versiones bombeadas: sin bucle, `11`, vale 3; con el bucle una vez, `1001`, vale 9; con el bucle dos veces, `100001`, vale 33. Las tres terminan en $q_0$ y se aceptan.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-2))

Fíjate en el sentido de la implicación: **si $L$ es regular, entonces** se puede bombear. Se usa al revés, para demostrar que un lenguaje **no** es regular, y ahí la lógica de los cuantificadores se vuelve un juego. El lema dice $\exists p\ \forall s\ \exists xyz\ \forall i$ ("existe un $p$ tal que para toda cadena existe una partición tal que para todo $i$…"). Para refutarlo hay que mostrar la negación, con los cuantificadores invertidos: $\forall p\ \exists s\ \forall xyz\ \exists i$. Es un juego de cuatro turnos entre un adversario, que defiende «$L$ es regular», y tú:

1. **El adversario elige $p$.** Tú no sabes cuánto vale; tu argumento tiene que servir para cualquiera.
2. **Tú eliges una cadena $s \in L$ con $|s| \ge p$.** Se escribe en términos de $p$.
3. **El adversario parte $s = xyz$**, con $|y| \ge 1$ y $|xy| \le p$. Elige la partición que más le conviene.
4. **Tú eliges $i \ge 0$** y muestras que $x y^i z \notin L$.

Si tienes una estrategia que gana contra toda elección del adversario, $L$ no es regular. Veamos el lenguaje $a^n b^n = \{a^n b^n : n \ge 0\}$.

**Teorema 5.5** ($a^n b^n$ no es regular). El lenguaje $L = \{a^n b^n : n \ge 0\}$ no es regular.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#c5-anbn).** El adversario elige $p$. Elegimos $s = a^p b^p \in L$, que mide $2p \ge p$. Sea $s = xyz$ una partición con $|xy| \le p$ y $|y| \ge 1$. Como $xy$ cabe dentro de las primeras $p$ letras, y todas son $a$, resulta $y = a^k$ con $k \ge 1$. Elegimos $i = 2$: $x y^2 z = a^{p+k} b^p$ tiene $p + k$ letras $a$ y $p$ letras $b$, con $k \ge 1$, así que no está en $L$. Ganamos contra toda partición. $\blacksquare$

∎

*Diagrama: **El juego del bombeo con $a^n b^n$ y $p = 3$.** A la izquierda, los cuatro pasos, en rosa los del adversario y en azul los tuyos: $p = 3$; la cadena $s = aaabbb$; una partición legal; y tu $i$. A la derecha, las seis particiones legales de `aaabbb` (todas las $x, y$ con $|xy| \le 3$ y $|y| \ge 1$), y la cadena que queda con $i = 2$. Como $y$ siempre está formada solo por letras $a$, en las seis sobran $a$: ninguna está en el lenguaje.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-3))

Con las mismas ideas caen otros lenguajes; lo importante es **cómo se elige $s$**.

- **$\text{PAREN}$.** Se elige $s = (^p )^p$ y el argumento es el mismo: $y$ cae entre las aperturas. En cambio, si eliges $s = ()()\cdots()$, con $p$ pares, el adversario parte $y = $ `()`, y esa pareja se puede repetir o borrar sin salir de $\text{PAREN}$: pierdes la partida, sin que eso demuestre nada. La cadena buena es la que obliga a $y$ a caer en una zona donde repetir rompe algo.
- **Los números primos.** Sea $L = \{a^q : q \text{ es primo}\}$. Dado $p$, se toma un primo $q \ge p$ y $s = a^q$. Toda partición tiene $y = a^k$ con $1 \le k \le q$. Con $i = q + 1$, $x y^i z$ tiene $q + qk = q(1 + k)$ letras, un producto de dos números mayores que 1: no es primo.
- **Bombear hacia abajo.** Sea $L = \{a^i b^j : i > j\}$ y $s = a^{p+1} b^p$. Toda partición tiene $y = a^k$ con $k \ge 1$, y con $i = 0$ la cadena $a^{p+1-k} b^p$ tiene a lo sumo $p$ letras $a$: no está en $L$. Bombear hacia arriba no sirve aquí; hay que quitar $y$.
- **Con la clausura.** Sea $E$ el de las cadenas sobre $\{a, b\}$ con igual cantidad de $a$ y de $b$. Si fuera regular, $E \cap a^* b^* = \{a^n b^n\}$ también, porque los regulares se cierran por intersección (el producto del capítulo 2). Pero no lo es, así que $E$ tampoco.

> **Laboratorio interactivo: El juego del bombeo: el adversario elige p, tú eliges la cadena, él la parte y tú la bombeas fuera del lenguaje**
>
> Elige un lenguaje y mueve «El adversario elige p». Escribe una cadena $s$ del lenguaje (el botón «La cadena que conviene» propone una) y mira la lista de particiones legales. Cada fila dice si existe un $i$ que saca la cadena del lenguaje. Haz clic en una fila para que el adversario la elija, mueve $i$ y mira la cadena bombeada. Prueba «Una cadena que no conviene» en PAREN y en $a^nb^n$, y después los dos lenguajes regulares del final de la lista: ahí el adversario siempre tiene una partición segura, como dice el lema.
>
> Rojo, x y z; rosa, y. Con una partición elegida y un i, la cadena bombeada xyⁱz se escribe arriba. Cada fila de la lista dice si existe algún i (de 0 a 12) que saque la cadena del lenguaje: si en todas las filas lo hay, ganas la partida; si en una no, el adversario tiene una partición segura.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-lab-1

### Práctica (en la terminal): Buscar a mano todas las particiones que sobreviven

Un programa que prueba todas las particiones legales de una cadena y cuenta cuáles sobreviven a bombear, sobre $a^nb^n$, sobre $\text{PAREN}$ con una cadena buena y una mala, y sobre $\text{DIV3}$, que es regular. Usa la carpeta `teoria`, el entorno virtual y el módulo `afd.py` del capítulo 2 (de él importa `DIV3`).

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c05_bombeo.py`, en la misma carpeta que `afd.py`:

```
"""El juego del bombeo: ¿sobrevive alguna partición de s a bombear?

Uso: python c05_bombeo.py
"""
import sys
from itertools import product
from afd import DIV3

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

def particiones(s, p):
    """Todas las maneras legales de escribir s = x y z con |xy| <= p y |y| >= 1."""
    for ly in range(1, p + 1):
        for lx in range(0, p - ly + 1):
            if lx + ly <= len(s):
                yield s[:lx], s[lx:lx + ly], s[lx + ly:]

def sobreviven(en_l, s, p, imax=8):
    """Las particiones para las que x y^i z sigue en el lenguaje con i = 0, 1, ..., imax."""
    return [(x, y, z) for x, y, z in particiones(s, p)
            if all(en_l(x + y * i + z) for i in range(imax + 1))]

def en_anbn(w):
    n = len(w) // 2
    return w == "a" * n + "b" * n

def en_paren(w):
    nivel = 0
    for c in w:
        nivel += 1 if c == "(" else -1
        if nivel < 0:
            return False
    return nivel == 0

def veredicto(nombre, en_l, s, p):
    assert en_l(s) and len(s) >= p
    vivas = sobreviven(en_l, s, p)
    total = len(list(particiones(s, p)))
    print(f"{nombre}: s = {s!r}, p = {p}: sobreviven {len(vivas)} de {total} particiones", vivas[:2])

veredicto("a^n b^n", en_anbn, "aaabbb", 3)
veredicto("PAREN con la cadena buena", en_paren, "((()))", 3)
veredicto("PAREN con la cadena mala", en_paren, "()()()", 3)

# DIV3 es regular: el lema dice que, con p = 3 (sus estados), toda cadena de largo >= 3 se puede bombear
buenas = ["".join(t) for n in range(3, 11) for t in product("01", repeat=n) if DIV3.acepta("".join(t))]
todas = all(sobreviven(DIV3.acepta, w, 3) for w in buenas)
print(f"DIV3: {len(buenas)} cadenas aceptadas de largo 3 a 10; todas tienen una partición que sobrevive: {todas}")
```

2. Corre `python c05_bombeo.py`.
3. Cambia `"aaabbb", 3` por `"aaaabbbb", 4` y vuelve a correrlo. Después prueba `"()()()"` con `p = 2`.

**Qué observar:** para $a^3b^3$ sobreviven 0 de las 6 particiones, como en la figura. Con `((()))` también 0 de 6, pero con `()()()` sobreviven 2: es una cadena mala. En $\text{DIV3}$ se aceptan 684 cadenas de largo 3 a 10 y todas tienen una partición que sobrevive, como asegura el lema con $p = 3$. Un «0» del programa no demuestra nada (probó $i$ hasta 8 y un $p$ fijo).

Una advertencia: el lema de bombeo es **necesario** pero no **suficiente**: hay lenguajes no regulares que se bombean.

**Ejemplo 5.6** (un lenguaje no regular que se bombea). Sea $L = \{b^m c^n : m, n \ge 0\} \cup \{a^k b^n c^n : k \ge 1,\ n \ge 0\}$. Se bombea con $p = 1$: en toda cadena no vacía de $L$, $y = $ su primer símbolo sirve. Si es una $b$ o una $c$, repetirla o borrarla deja la cadena en $b^* c^*$, contenido en $L$. Si es una $a$, borrarla deja $a^{k-1} b^n c^n$ (en $L$ también cuando $k - 1 = 0$) y repetirla da $a^{k+1} b^n c^n$. Pero $L$ no es regular: $L \cap a b^* c^* = \{a b^n c^n\}$ no lo es (con $s = a b^p c^p$, si $y$ contiene la $a$, $i = 0$ la quita; si no, son $b$ y con $i = 2$ sobran), y los regulares se cierran por intersección.

Necesitamos una herramienta que sirva en los dos sentidos: que diga **exactamente** cuándo un lenguaje es regular.

## El teorema de Myhill-Nerode: clases de equivalencia y estados

En un autómata, dos cadenas que llevan al mismo estado tienen el mismo futuro. John Myhill (1957) y Anil Nerode (1958) dieron la vuelta a esa observación: partir del lenguaje y **agrupar las cadenas según su futuro**. Cada grupo será un estado.

> **Imagínalo así.** Dos clientes de la máquina de pasajes del metro, uno con monedas de 2 y 1 y otro con tres de 1, llevan 3 pagados: para la máquina son lo mismo, porque lo que falta pagar es igual, y basta un estado «3 pagados». Quien lleva 4 es otro: con una moneda de 5 más, uno llega a 8 y el otro a 9. Se comparan los **futuros**, no los pasados.

**Definición 5.7** (cadenas indistinguibles). Sea $L$ un lenguaje sobre $\Sigma$. Dos cadenas $x, y \in \Sigma^*$ son **indistinguibles** (*indistinguishable*) por $L$, y se escribe $x \equiv_L y$, si para toda cadena $z \in \Sigma^*$ vale $xz \in L \iff yz \in L$. Si existe una $z$ con una sola de las dos en $L$, se dice que $z$ las **distingue**.

La relación $\equiv_L$ es reflexiva, simétrica y transitiva (cada propiedad se hereda del «si y solo si»), así que parte $\Sigma^*$ en **clases de equivalencia** (*equivalence classes*), que llamaremos **clases de Myhill-Nerode**. Su número, que puede ser infinito, es el **índice** (*index*) de $L$. Dos hechos que se usan una y otra vez: si $x \equiv_L y$ entonces $xa \equiv_L ya$ para todo símbolo $a$ (es una **congruencia por la derecha**, *right congruence*), porque $xaz = x(az)$; y si $x \equiv_L y$ entonces $x \in L \iff y \in L$ (tomando $z = \varepsilon$).

**Teorema 5.8** (teorema de Myhill-Nerode). Un lenguaje $L$ es regular si y solo si $\equiv_L$ tiene un número finito de clases. Además, ese número es el de estados del AFD mínimo de $L$, y todo AFD mínimo de $L$ es igual a él salvo el nombre de los estados.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#c5-mn).** ($\Rightarrow$) Sea $M$ un AFD para $L$ con estados $Q$. Si $\delta^*(q_0, x) = \delta^*(q_0, y)$, para toda $z$ las cadenas $xz$ e $yz$ terminan en el mismo estado, y se aceptan las dos o ninguna: $x \equiv_L y$. Así, hay a lo sumo $|Q|$ clases.

($\Leftarrow$) Supongamos que $\equiv_L$ tiene un número finito de clases. Construimos el AFD $M_L = (Q_L, \Sigma, \delta_L, q_L, F_L)$ con estados las clases, $Q_L = \{[x] : x \in \Sigma^*\}$; inicio $q_L = [\varepsilon]$; $\delta_L([x], a) = [xa]$; finales $F_L = \{[x] : x \in L\}$. La función $\delta_L$ está bien definida porque $\equiv_L$ es una congruencia por la derecha, y $F_L$ lo está porque las cadenas de una misma clase están todas en $L$ o todas fuera. Por inducción en $|w|$, $\delta_L^*([\varepsilon], w) = [w]$. Entonces $M_L$ acepta $w$ si y solo si $[w] \in F_L$, es decir, si y solo si $w \in L$. Así $L$ es regular.

(Mínimo.) Sea $M$ un AFD para $L$ sin estados inaccesibles. Por el primer párrafo, las cadenas que alcanzan un estado $q$ están en una clase $f(q)$, y $f$ es sobreyectiva, así que $|Q| \ge |Q_L|$. Si son iguales, $f$ es biyectiva y respeta transiciones, inicio y finales ($f(\delta(q, a)) = [xa] = \delta_L(f(q), a)$): $M$ es $M_L$ con otros nombres. $\blacksquare$

∎

El teorema es una fábrica: contando clases se sabe cuántos estados hacen falta. Veamos tres lenguajes.

**Los múltiplos de 3.** $x \equiv_{\text{DIV3}} y$ si y solo si $x$ e $y$ tienen el mismo resto al dividir su valor entre 3. En efecto, $v(xz) = 2^{|z|} v(x) + v(z)$, así que si $x$ e $y$ tienen el mismo resto, $xz$ e $yz$ también lo tienen, para toda $z$. Si los restos son $r \ne s$, tomamos $|z| = 2$: como $2^2 = 4 \equiv 1 \pmod 3$, $v(xz) \equiv r + v(z)$ y $v(yz) \equiv s + v(z)$, y entre `00`, `01`, `10` y `11` (valores 0, 1, 2 y 3) hay una $z$ con $v(z) \equiv -r \pmod 3$: entonces $xz \in \text{DIV3}$ y $yz \notin \text{DIV3}$. Hay tres clases, una por resto: son los tres estados del AFD del capítulo 2.

**$a^n b^n$.** Para $i \ne j$, las cadenas $a^i$ y $a^j$ se distinguen con $z = b^i$: $a^i b^i \in L$, pero $a^j b^i \notin L$. Entonces hay infinitas clases, una por cada $a^i$, y $L$ no es regular. Con $\text{PAREN}$ pasa igual, con $z = )^i$.

*Diagrama: **Las clases de dos lenguajes.** A la izquierda, $\text{DIV3}$: tres cajas, una por resto, con cadenas de ejemplo en cada una (la del resto 0 tiene $\varepsilon$, `0`, `11`, `110`, `1001`). Cada caja es un estado del autómata. A la derecha, para $a^n b^n$, una tabla con las filas $\varepsilon$, `a`, `aa`, `aaa`, `aaaa` y las columnas $b^0$ a $b^4$: la marca de pertenencia está solo en la diagonal, porque $a^i b^j \in L$ exactamente si $i = j$. Todas las filas son distintas, así que cada $a^i$ es una clase aparte: hay infinitas.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-4))

**El $n$-ésimo símbolo desde el final.** El [capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html) demostró que todo AFD para $L_n$, las cadenas binarias cuyo $n$-ésimo símbolo desde el final es 1, necesita $2^n$ estados. Con Myhill-Nerode esa prueba es un conteo de clases: las $2^n$ cadenas de largo $n$ son **distinguibles de a pares**, porque si difieren en la posición $j$, la cadena $z = 0^{j-1}$ deja ese símbolo en el lugar $n$-ésimo desde el final y solo una de las dos queda en $L_n$. Entonces $\equiv_{L_n}$ tiene al menos $2^n$ clases, y ningún truco evita pagar la cuenta si se quiere un AFD: con $n = 3$, un AFN de 4 estados da un AFD mínimo de 8.

En resumen: $\text{DIV3}$ tiene 3 clases, $(a \cup b)^* abb$ tiene 4, $L_3$ tiene 8, y $a^n b^n$ y $\text{PAREN}$ tienen infinitas.

El lema de bombeo es solo una condición necesaria; Myhill-Nerode es un «si y solo si» y además entrega el mejor autómata posible, que es el siguiente tema.

## Minimización de autómatas: el algoritmo de Hopcroft

Dos autómatas pueden reconocer el mismo lenguaje con distinto número de estados. El producto de $\text{DIV3}$ con «el valor es par» (capítulo 2) tiene 6 estados alcanzables y reconoce los múltiplos de 6, que necesitan 4; la construcción de subconjuntos de $(a \cup b)^* abb$ (capítulo 3) da 5 y bastan 4. ¿Cómo se sabe cuándo se puede reducir, y cómo?

Trabajamos con autómatas sin estados inaccesibles (los que no se alcanzan desde $q_0$ se borran antes, con un recorrido del grafo). Los estados $p$ y $q$ son **equivalentes** (*equivalent*), $p \approx q$, si para toda cadena $w$ se cumple que $\delta^*(p, w) \in F \iff \delta^*(q, w) \in F$. Si no, $w$ los **distingue**. Es $\equiv_L$, ahora entre estados.

**Marcado de pares.** El algoritmo clásico (de Edward Moore, 1956, en la forma de tabla de Hopcroft y Ullman) marca los pares distinguibles por rondas:

- **Ronda 0:** se marcan los pares $\{p, q\}$ con exactamente un estado final.
- **Ronda $k$:** se marca un par $\{p, q\}$ todavía sin marcar si para algún símbolo $a$ el par $\{\delta(p, a), \delta(q, a)\}$ ya está marcado.
- Se repite hasta que una ronda no marca nada.

Los pares que quedan sin marcar son los equivalentes.

**Teorema 5.9** (corrección del marcado). Un par $\{p, q\}$ se marca en la ronda $k$ si y solo si la cadena más corta que lo distingue tiene largo $k$. En particular, al terminar, los pares sin marcar son exactamente los equivalentes.

**Demostración · [Teorema 5.9](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#c5-marcado).** Por inducción en $k$. Con $k = 0$: $\varepsilon$ distingue a $p$ de $q$ exactamente cuando uno es final y el otro no. Para $k > 0$: si la cadena más corta que distingue a $p$ de $q$ es $aw$ con $|aw| = k$, entonces $w$ es la más corta que distingue a $\delta(p, a)$ de $\delta(q, a)$ (una más corta daría una $aw'$ más corta para $p$ y $q$), así que ese par se marcó en la ronda $k - 1$ y $\{p, q\}$ en la $k$. Recíprocamente, si $\{p, q\}$ se marca en la ronda $k$ por un símbolo $a$, el par de llegada tiene una cadena $w$ de largo $k - 1$ que lo distingue, y $aw$ distingue a $p$ de $q$. $\blacksquare$

∎

Con el resultado se construye el autómata mínimo: un estado por cada clase de equivalentes, con transiciones y finales heredados (bien definidos: si $p \approx q$ pero $\delta(p, a) \not\approx \delta(q, a)$, una cadena $w$ distinguiría el par de llegada y $aw$ distinguiría a $p$ de $q$). Cada estado corresponde a una clase de Myhill-Nerode, porque si $x$ lleva a $p$ e $y$ lleva a $q$, entonces $x \equiv_L y \iff p \approx q$. Por el teorema de Myhill-Nerode, es **el** AFD mínimo.

El resto módulo 6 con finales $\{0, 3\}$ es el ejemplo del curso: $\delta(r, b) = (2r + b) \bmod 6$, seis estados, de los que sobra información para saber si el valor es múltiplo de 3.

*Diagrama: **El marcado de pares en el resto módulo 6.** A la izquierda, la tabla triangular de los 15 pares. En la ronda 0 se marcan 8 (en rosa): los que mezclan un final, 0 o 3, con un no final. En la ronda 1 se marcan 4 más (en morado): por ejemplo $\{1, 2\}$, porque con el símbolo 1 van a $\{3, 5\}$, ya marcado. En la ronda 2 no se marca nada. Quedan en verde los pares $\{0,3\}$, $\{1,4\}$ y $\{2,5\}$, equivalentes. A la derecha, el autómata que resulta de fusionarlos: tres estados, el de $\text{DIV3}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-5))

El marcado da, con los datos del curso:

| Autómata | Estados | Mínimo | Se fusionan |
|---|---|---|---|
| Resto módulo 6, finales $\{0, 3\}$ | 6 | 3 | $\{0,3\}$, $\{1,4\}$, $\{2,5\}$ |
| $\text{DIV3} \cap$ «valor par» (múltiplos de 6) | 6 | 4 | los dos estados de resto 1, y los dos de resto 2 |
| $\text{DIV3} \cup$ «valor par» | 6 | 5 | los dos de resto 0 |
| $(a \cup b)^* abb$ por subconjuntos | 5 | 4 | $A$ y $C$ |
| $L_3$ por subconjuntos | 8 | 8 | ninguno: ya es mínimo |

> **Laboratorio interactivo: Minimización: marca los pares de estados distinguibles y mira fusionarse los equivalentes**
>
> Elige un autómata y pulsa «Siguiente ronda»: la tabla marca los pares ronda por ronda. Toca una celda para ver la cadena más corta que distingue ese par. Al terminar, las celdas verdes son los pares equivalentes: el dibujo de la izquierda pinta del mismo color los estados que se fusionan, y el de la derecha es el autómata mínimo. Prueba los cinco: el último ya es mínimo.
>
> Ronda 0: se marca todo par con exactamente un estado final. Cada ronda siguiente marca el par {p, q} si algún símbolo lleva a un par ya marcado. Los pares que nunca se marcan son equivalentes y se fusionan; los estados de un mismo color del dibujo de la izquierda terminan en el mismo estado del autómata mínimo.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-lab-2

El marcado es fácil de seguir a mano, pero con $n$ estados y $k$ símbolos cuesta $O(k n^2)$. En 1971, John Hopcroft dio un algoritmo de tiempo $O(k\, n \log n)$, uno de los que usan los generadores de analizadores léxicos (*lexer generators*, los que cortan el texto en palabras y símbolos). En vez de mirar pares, **refina una partición** de los estados.

```
P ← { F, Q ∖ F }                 (sin bloques vacíos)
W ← { el más chico de los dos }  (los bloques que faltan por usar como separadores)
mientras W no esté vacío:
    saca un bloque A de W
    para cada símbolo c:
        X ← { q : δ(q, c) ∈ A }
        para cada bloque Y de P que X parte (Y ∩ X y Y ∖ X no vacíos):
            reemplaza Y en P por Y ∩ X y Y ∖ X
            si Y estaba en W: lo reemplaza en W por las dos mitades
            si no: agrega a W la mitad más chica
```

Al terminar, los bloques de $P$ son las clases. Con el resto módulo 6, $P = \{\{0, 3\}, \{1, 2, 4, 5\}\}$ y $W = \{\{0, 3\}\}$. Con $A = \{0, 3\}$, el símbolo 0 da $X = \{0, 3\}$, que no parte nada; el símbolo 1 da $X = \{1, 4\}$ (los que con un 1 van a 0 o a 3) y parte $\{1, 2, 4, 5\}$ en $\{1, 4\}$ y $\{2, 5\}$. Con $\{1, 4\}$ como separador ya nada se parte. Quedan los mismos tres bloques del marcado.

*Diagrama: **El refinamiento de particiones en el resto módulo 6.** De arriba abajo, tres bandas. La partición inicial $\{F, Q \setminus F\}$: los bloques $\{0, 3\}$ y $\{1, 2, 4, 5\}$, separados por $\varepsilon$. Con el separador $\{0, 3\}$ y el símbolo 1, $X = \{1, 4\}$ parte el segundo bloque: queda $\{0, 3\}$, $\{1, 4\}$ y $\{2, 5\}$; la cadena `1` distingue a $\{1, 4\}$ de $\{2, 5\}$, porque $1 \to 3$ (final) y $2 \to 5$ (no). Abajo, los tres bloques se ven estables: con cualquier separador y símbolo, ningún bloque se parte más. Son los tres estados de $\text{DIV3}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-7))

**Por qué es correcto.** El invariante es que *dos estados de bloques distintos siempre son distinguibles*; así nunca se separan estados equivalentes. Al empezar se cumple: $\varepsilon$ separa $F$ de $Q \setminus F$. Si un paso parte $Y$ con el separador $A$ y el símbolo $c$, hay $p, q \in Y$ con $\delta(p, c) \in A$ y $\delta(q, c) \notin A$; los destinos están en bloques distintos, así que por el invariante los distingue alguna $w$, y $cw$ distingue a $p$ de $q$. Al terminar, ningún bloque se parte más (la mitad más chica basta: lo que parte la grande es la diferencia entre lo que parte el bloque entero y la chica): con cada símbolo, todos los estados de un bloque van al mismo bloque, y por inducción en $|w|$ también con cada $w$. Como un bloque es todo final o todo no final, sus estados son equivalentes. Los bloques son las clases de equivalencia y, por Myhill-Nerode, los estados del AFD mínimo.

La velocidad viene de «agregar la mitad más chica»: cada vez que un estado vuelve a $W$, su bloque mide a lo sumo la mitad, así que entra a lo sumo $\log_2 n$ veces. Y minimizar un **AFN** al más pequeño posible es mucho más difícil: es PSPACE-difícil (*PSPACE-hard*: al menos tan difícil como todo lo que se resuelve con memoria polinomial; una pregunta para investigar).

### Práctica (en la terminal): Un minimizador de AFD en veinte líneas

El marcado de pares sobre el resto módulo 6 y sobre el AFD de $(a \cup b)^* abb$, comprobando que el mínimo responde igual que el original. Usa la carpeta `teoria` y su módulo `afd.py` (clase `AFD`).

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c05_minimizar.py`:

```
"""Minimiza un AFD marcando pares de estados distinguibles, ronda por ronda.

Uso: python c05_minimizar.py
"""
import sys
from itertools import combinations, product
from afd import AFD

sys.stdout.reconfigure(encoding="utf-8")

def minimizar(estados, alfabeto, delta, finales):
    """Devuelve (clases, rondas): las clases de estados equivalentes y los pares marcados en cada ronda."""
    marcados = {frozenset(par) for par in combinations(estados, 2) if (par[0] in finales) != (par[1] in finales)}
    rondas = [sorted(tuple(sorted(p)) for p in marcados)]
    while True:
        nuevos = {frozenset((p, q)) for p, q in combinations(estados, 2)
                  if frozenset((p, q)) not in marcados
                  and any(frozenset((delta[p, a], delta[q, a])) in marcados for a in alfabeto)}
        if not nuevos:
            break
        marcados |= nuevos
        rondas.append(sorted(tuple(sorted(p)) for p in nuevos))
    clases = []
    for p in estados:
        if not any(p in c for c in clases):
            clases.append([q for q in estados if q == p or frozenset((p, q)) not in marcados])
    return clases, rondas

def mostrar(nombre, estados, alfabeto, delta, inicial, finales):
    clases, rondas = minimizar(estados, alfabeto, delta, finales)
    print(f"{nombre}: {len(estados)} estados -> {len(clases)}")
    for k, r in enumerate(rondas):
        print(f"  ronda {k}: {len(r)} pares marcados")
    print("  clases:", clases)
    # el autómata mínimo: un estado por clase
    donde = {q: i for i, c in enumerate(clases) for q in c}
    delta_min = {(i, a): donde[delta[c[0], a]] for i, c in enumerate(clases) for a in alfabeto}
    original = AFD(delta, inicial, finales)
    minimo = AFD(delta_min, donde[inicial], {donde[q] for q in finales})
    iguales = all(original.acepta(w) == minimo.acepta(w)
                  for n in range(0, 11) for w in ("".join(t) for t in product(alfabeto, repeat=n)))
    print(f"  mismas respuestas en todas las cadenas de largo <= 10: {iguales}")

# 1. El resto módulo 6, con finales {0, 3}: debe reducirse a DIV3
est = list(range(6))
delta6 = {(r, b): (2 * r + int(b)) % 6 for r in est for b in "01"}
mostrar("resto mod 6", est, "01", delta6, 0, {0, 3})

# 2. El AFD de (a|b)*abb por subconjuntos (capítulos 3 y 4)
delta_t = {("A", "a"): "B", ("A", "b"): "C", ("B", "a"): "B", ("B", "b"): "D", ("C", "a"): "B", ("C", "b"): "C",
           ("D", "a"): "B", ("D", "b"): "E", ("E", "a"): "B", ("E", "b"): "C"}
mostrar("(a|b)*abb", list("ABCDE"), "ab", delta_t, "A", {"E"})
```

2. Corre `python c05_minimizar.py`.
3. Cambia los finales del resto módulo 6 a `{0, 2, 4}` (los pares) y vuelve a correrlo.

**Qué observar:** el resto módulo 6 pasa de 6 a 3 estados, con las clases $\{0,3\}$, $\{1,4\}$ y $\{2,5\}$ y 8 y 4 pares marcados en las rondas 0 y 1. El de $(a|b)^*abb$ pasa de 5 a 4, fusionando $A$ y $C$, con 4, 3 y 2 pares marcados. En los dos casos el mínimo responde igual que el original en todas las cadenas de largo hasta 10. Con finales $\{0, 2, 4\}$ el lenguaje es «el valor es par» y el mínimo tiene 2 estados.

## Propiedades decidibles: vacuidad, finitud y equivalencia

Una ventaja de los lenguajes regulares es que casi toda pregunta sobre ellos se puede contestar con un algoritmo que siempre termina. Cada pregunta es un **problema de decisión** (*decision problem*), y como en el capítulo 1 se identifica con el lenguaje de las entradas cuya respuesta es «sí». Tres con nombre fijo en el curso:

$$
A_{\text{AFD}} = \{\langle M, w \rangle : M \text{ es un AFD que acepta } w\}, \qquad E_{\text{AFD}} = \{\langle M \rangle : M \text{ es un AFD y } L(M) = \emptyset\},
$$

$$
EQ_{\text{AFD}} = \{\langle M_1, M_2 \rangle : M_1, M_2 \text{ son AFD y } L(M_1) = L(M_2)\}.
$$

$\langle M \rangle$ es el autómata codificado como cadena. Un lenguaje es **decidible** (*decidable*) si hay un algoritmo que siempre termina y responde bien; se define con máquinas de Turing en el capítulo [8](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html) y se estudia en el [9](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html).

**Teorema 5.10** (las propiedades básicas de los regulares son decidibles). $A_{\text{AFD}}$, $E_{\text{AFD}}$ y $EQ_{\text{AFD}}$ son decidibles, y también lo es decidir si $L(M)$ es finito.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#c5-decidibles).** **Pertenencia.** Simular $M$ sobre $w$: $|w|$ pasos.

**Vacuidad.** $L(M) \ne \emptyset$ si y solo si algún estado final es alcanzable desde $q_0$ en el grafo del autómata (un camino de $q_0$ a un final lee una cadena aceptada, y una cadena aceptada es un camino). Un recorrido del grafo decide en tiempo $O(|Q||\Sigma|)$.

**Finitud.** Afirmamos que $L(M)$ es infinito si y solo si existe un estado $q$ que es alcanzable desde $q_0$, desde el cual se alcanza un final, y que está en un ciclo. ($\Leftarrow$) El camino $q_0 \to q$, el ciclo repetido $m$ veces y el camino $q \to F$ dan cadenas aceptadas de largo creciente con $m$: infinitas. ($\Rightarrow$) Hay solo finitas cadenas de largo menor que $|Q|$, así que si $L(M)$ es infinito hay una cadena aceptada de largo $\ge |Q|$. Su corrida tiene $|Q| + 1$ o más estados, así que repite uno, $q$, que entonces está en un ciclo, es alcanzable (la corrida llegó a él) y desde él se alcanza el final de la corrida. El algoritmo borra los estados que no son alcanzables o desde los que no se llega a un final, y busca un ciclo en lo que queda.

**Equivalencia.** Los regulares se cierran por complemento (se cambian finales por no finales) y por intersección y unión (el producto del capítulo 2). Entonces $L(M_1) \triangle L(M_2) = (L_1 \cap \overline{L_2}) \cup (\overline{L_1} \cap L_2)$, la **diferencia simétrica** (*symmetric difference*), es regular y se construye un AFD para ella con $|Q_1||Q_2|$ estados. $L(M_1) = L(M_2)$ si y solo si esa diferencia es vacía, y la vacuidad ya se sabe decidir. $\blacksquare$

∎

*Diagrama: **Tres preguntas, tres recorridos del grafo.** Vacuidad: del estado inicial se alcanzan $p_0$ y $p_1$, y el final $p_2$ no, así que el lenguaje es vacío. Finitud: el autómata de $\{a, ab\}$ solo tiene un ciclo, en el estado trampa $d$, que no llega a ningún final: el lenguaje es finito. Equivalencia: se construye el producto de los dos autómatas y se comprueba que ningún par alcanzable acepta en uno solo; en el ejemplo, los 6 pares alcanzables de $M_1$ (el resto módulo 6) con $M_2$ ($\text{DIV3}$) coinciden.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html#05-diagrama-6))

Con $M_1$, el resto módulo 6 con finales $\{0, 3\}$, y $M_2$, el de $\text{DIV3}$, el producto tiene 6 pares alcanzables, $(r_6, r_6 \bmod 3)$, y en ninguno se acepta en uno solo: $r_6 \in \{0, 3\}$ exactamente cuando $r_6 \bmod 3 = 0$. Otra forma es minimizar los dos y comparar: por Myhill-Nerode, el lenguaje es el mismo si y solo si los mínimos son iguales salvo nombres.

Con un AFN o una expresión regular como entrada, la pertenencia y la vacuidad siguen siendo polinomiales (se recorre el AFN sin convertirlo, como en el [capítulo 3](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html)), pero la equivalencia y la universalidad (¿acepta todas las cadenas?) se disparan, y la equivalencia de dos expresiones regulares es **PSPACE-completa** (*PSPACE-complete*: de lo más difícil que cabe en memoria polinomial; Meyer y Stockmeyer, 1972). Con un lenguaje **libre de contexto** (*context-free*, el del [capítulo 6](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html)), la vacuidad y la pertenencia siguen siendo decidibles (la pertenencia, con el algoritmo **CYK** de Cocke, Younger y Kasami que se ve en ese capítulo), pero la equivalencia de dos gramáticas ya es indecidible (el [capítulo 7](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html) lo enuncia). La pregunta más inocente pierde su algoritmo más arriba en la escalera.

> **En la práctica.** **Lo regular donde ocurre.** Los analizadores léxicos de los compiladores se escriben como expresiones regulares, se convierten en un AFD y se minimizan: así trabaja `flex`, un generador de analizadores léxicos. El tope de lo regular explica por qué dejan el anidamiento de paréntesis, llaves y etiquetas para una segunda etapa, el analizador sintáctico (*parser*), que ve gramáticas (capítulo 6 y [Compiladores](https://aaramirez.github.io/compiladores/temario.html)). Es también la razón de un clásico de los foros: no se analiza HTML con una expresión regular, porque las etiquetas se anidan sin tope. Y motores como RE2 (de Google) garantizan tiempo lineal porque solo aceptan lo regular y recorren un autómata, sin la explosión del retroceso del capítulo 4.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Con el AFD de $\text{DIV3}$ ($p = 3$) y la cadena $s = 1001$, escribe la partición $s = xyz$ que da la demostración del lema de bombeo y comprueba que $x y^i z$ se acepta para $i = 0$ y para $i = 3$.

**Pista.** Escribe los estados que visita el autómata al leer $1001$ y busca el primero que se repite.

**Solución.** La corrida es $q_0, q_1, q_2, q_1, q_0$. Se repite $q_1$, después del primer y del tercer símbolo: $x = 1$, $y = 00$, $z = 1$, con $|xy| = 3 \le p$. Con $i = 0$ queda $11$ (3): se acepta. Con $i = 3$ queda $10000001$, que vale $129 = 3 \cdot 43$: se acepta.

**Ejercicio 5.2** ★★☆. Demuestra con el lema de bombeo que $L = \{a^{n^2} : n \ge 0\}$ (la cantidad de $a$ es un cuadrado perfecto) no es regular.

**Pista.** Elige $s = a^{p^2}$ y mira qué cuadrados hay después de $p^2$.

**Solución.** El adversario elige $p$; tomamos $s = a^{p^2} \in L$, de largo $p^2 \ge p$. Toda partición tiene $y = a^k$ con $1 \le k \le p$. Con $i = 2$, la cadena tiene $p^2 + k$ letras, con $p^2 < p^2 + k \le p^2 + p < p^2 + 2p + 1 = (p+1)^2$. Un número estrictamente entre dos cuadrados consecutivos no es un cuadrado, así que $x y^2 z \notin L$. Ganamos contra toda partición.

**Ejercicio 5.3** ★★☆. Demuestra que el lenguaje $L$ de las cadenas de $\{0, 1\}^*$ que empiezan y terminan con el mismo símbolo es regular dando un AFD, y explica por qué $L$ es el lenguaje de las cadenas con igual número de apariciones de `01` y de `10`.

**Pista.** Cuatro estados que recuerdan el primer símbolo y el último, más uno inicial.

**Solución.** Los estados son $i$ (inicial y final, porque $\varepsilon \in L$) y $(f, l)$, con $f, l \in \{0, 1\}$ el primer y el último símbolo. Desde $i$, el símbolo $c$ lleva a $(c, c)$; desde $(f, l)$, el símbolo $c$ lleva a $(f, c)$. Son finales $i$, $(0, 0)$ y $(1, 1)$. Para la equivalencia: los cambios de símbolo se alternan, así que con un número par hay tantos de cada tipo y la cadena termina en su primer símbolo, y con uno impar termina en el otro. Es mínimo, con 5 estados.

**Ejercicio 5.4** ★★☆. Cuenta las clases de Myhill-Nerode del lenguaje $L$ de las cadenas sobre $\{a, b\}$ que contienen la subcadena `ab`, y da el AFD mínimo.

**Pista.** Agrupa las cadenas por lo que les falta para entrar en $L$: ya contienen `ab`, o terminan en `a` sin contenerla, o ni la contienen ni terminan en `a`.

**Solución.** Hay tres clases. $[\varepsilon]$ son las cadenas $b^i$ (sin `ab` y que no terminan en `a`); $[a]$, las $b^i a^j$ con $j \ge 1$ (sin `ab`, terminan en `a`); $[ab]$, todas las que ya contienen `ab`. Son distinguibles de a pares: $z = b$ separa $\varepsilon$ de $a$ (`b` $\notin L$, `ab` $\in L$) y $z = \varepsilon$ separa $[ab]$ de las otras dos. Y no hay más: $b^i z \in L$ si y solo si $z \in L$, igual que para $\varepsilon$; y $b^i a^j z \in L$ si y solo si $z \in L$ o $z$ empieza con `b`, igual que para `a`. El AFD mínimo tiene tres estados: $\varepsilon \xrightarrow{a} a$, $\varepsilon \xrightarrow{b} \varepsilon$, $a \xrightarrow{a} a$, $a \xrightarrow{b} ab$, y $ab$ es final y se queda en sí mismo con $a$ y con $b$.

## La idea clave

Un autómata finito recuerda solo su estado, así que no puede contar sin tope: los paréntesis balanceados, $a^n b^n$ y los números primos quedan fuera de lo regular. El lema de bombeo dice que en toda cadena larga de un lenguaje regular hay un trozo que se puede repetir sin salir del lenguaje; se usa como un juego contra un adversario, y es una condición necesaria, no suficiente. Myhill y Nerode agrupan las cadenas por su futuro: cada grupo es un estado, un número finito de grupos es exactamente un autómata, y el AFD mínimo es único. Con eso se minimiza, con el marcado de pares o con el algoritmo de Hopcroft, y se decide la vacuidad, la finitud y la equivalencia. Un lenguaje es regular si y solo si tiene un número finito de clases de Myhill-Nerode.

## Pruébate

### Pruébate

- **¿Por qué ningún AFD reconoce $\text{PAREN}$?**
  Respuesta: Con $p$ estados, dos de las $p + 1$ cadenas $(^0, \dots, (^p$ caen en el mismo estado. Como $(^i )^i$ se acepta, también se aceptaría $(^j )^i$, que no está balanceada.
- **¿En qué sentido se usa el lema de bombeo?**
  Respuesta: Solo para demostrar que un lenguaje no es regular: es una condición necesaria. Que un lenguaje se pueda bombear no prueba que sea regular.
- **¿Qué cuenta el teorema de Myhill-Nerode?**
  Respuesta: Las clases de cadenas indistinguibles ($xz \in L \iff yz \in L$ para toda $z$). Son finitas si y solo si $L$ es regular, y su número es el de estados del AFD mínimo, único salvo el nombre de los estados.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el lema de bombeo de Ogden y qué agrega al de los lenguajes regulares?
   Pista: busca «Ogden's lemma context-free» (se usa con las gramáticas del capítulo 6).
2. ¿Por qué minimizar un AFN al más pequeño posible es PSPACE-difícil?
   Pista: busca «Jiang Ravikumar minimal NFA problems are hard».
3. ¿Qué es una bisimulación y en qué se parece a la minimización de un autómata?
   Pista: busca «bisimulation equivalence partition refinement Paige Tarjan».
4. ¿Qué son los lenguajes sin estrella (*star-free*) y qué dice el teorema de Schützenberger?
   Pista: busca «star-free languages Schützenberger theorem aperiodic monoid».
5. ¿Qué son los lenguajes de Dyck y qué dice el teorema de Chomsky-Schützenberger sobre ellos?
   Pista: busca «Chomsky–Schützenberger representation theorem Dyck language».

## Para saber más

### Para saber más

- [Lema de bombeo](https://es.wikipedia.org/wiki/Lema_de_bombeo) · el artículo en castellano, con el enunciado y varios ejemplos
- [Teorema de Myhill-Nerode](https://es.wikipedia.org/wiki/Teorema_de_Myhill-Nerode) · el enunciado y las clases de equivalencia, en castellano
- [DFA minimization](https://en.wikipedia.org/wiki/DFA_minimization) · los algoritmos de Moore, Hopcroft y Brzozowski comparados, en inglés
- [Regular Expression Matching Can Be Simple And Fast](https://swtch.com/~rsc/regexp/regexp1.html) · de Russ Cox, por qué los autómatas le ganan al retroceso, en inglés

---

# Gramáticas libres de contexto

*Una expresión regular describe un lenguaje por cómo se lee; una gramática lo describe por cómo se construye. Con unas pocas reglas de sustitución se generan infinitas cadenas, y con ellas lo que un autómata finito no podía: paréntesis anidados, expresiones aritméticas, bloques de un lenguaje de programación. Este capítulo presenta las gramáticas libres de contexto, los árboles que dibujan cada cadena, la ambigüedad que hace que una misma frase tenga dos lecturas, la forma normal de Chomsky y el algoritmo CYK (de Cocke, Younger y Kasami), que decide en tiempo cúbico si una cadena pertenece.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Chomsky (1956) y la gramática de las lenguas

Hasta aquí, un lenguaje se describía **reconociéndolo**: una máquina lee la cadena y responde sí o no. Las gramáticas hacen lo contrario: describen cómo **generar** todas las cadenas del lenguaje, y solo ellas. Hacia el siglo IV a. C., el gramático indio Pāṇini escribió el *Aṣṭādhyāyī*, unas cuatro mil reglas breves que producen las formas correctas del sánscrito: el antecedente más antiguo de una gramática formal.

> **Imagínalo así.** Piensa en un formulario cuyos casilleros se llenan con otros formularios. «Oración» es [sujeto][verbo][complemento]; «sujeto» es [artículo][sustantivo]; y un sustantivo puede ser una palabra o [sustantivo][«de»][sustantivo]. Con un puñado de plantillas que se meten unas dentro de otras, como muñecas rusas, se arman infinitas oraciones. Una **gramática** es el juego de plantillas, y cada oración armada lleva consigo el dibujo de qué plantilla fue dentro de cuál.

En 1956, el lingüista Noam Chomsky publicó «Three models for the description of language» (*Tres modelos para la descripción del lenguaje*), y al año siguiente *Syntactic Structures*. Quería saber qué máquina matemática puede generar las oraciones de una lengua natural, y mostró que los modelos de estados finitos de los capítulos anteriores se quedan cortos: el idioma anida frases dentro de frases sin tope. Su ejemplo famoso, «las ideas verdes incoloras duermen furiosamente», tiene una estructura impecable y ningún sentido: es la separación entre sintaxis y semántica de [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/01-lenguaje-formal.html).

Chomsky clasificó las gramáticas en cuatro tipos, según qué tan libres sean sus reglas. El curso recorre esa **jerarquía de Chomsky** (*Chomsky hierarchy*) de abajo hacia arriba:

| Tipo | Gramática | Máquina que la reconoce | Capítulos |
|---|---|---|---|
| 3 | regular | autómata finito | 2 a 5 |
| 2 | **libre de contexto** | autómata de pila | 6 y 7 |
| 1 | sensible al contexto | autómata linealmente acotado (*linear bounded automaton*) | 7 |
| 0 | sin restricciones | máquina de Turing | 8 |

Los lenguajes del tipo 3 ya los conocemos. Este capítulo trata el tipo 2, el que describe la estructura anidada de los lenguajes de programación. Y el tipo 3 queda dentro del 2: toda máquina de estados finitos se puede escribir como gramática.

**Teorema 6.1** (los regulares son libres de contexto). Todo lenguaje regular se genera con una gramática cuyas reglas son de la forma $A \to aB$ o $A \to \varepsilon$.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#c6-regular).** Sea $M = (Q, \Sigma, \delta, q_0, F)$ un AFD. Tomamos una variable $R_q$ por cada estado $q$, con inicial $R_{q_0}$, y las reglas $R_q \to a\, R_{\delta(q, a)}$ para cada $q$ y cada $a$, más $R_q \to \varepsilon$ para cada $q \in F$. Una derivación $R_{q_0} \Rightarrow a_1 R_{q_1} \Rightarrow a_1 a_2 R_{q_2} \Rightarrow \cdots$ sigue exactamente una corrida de $M$ y solo puede terminar eliminando la variable con $R_q \to \varepsilon$ cuando $q$ es final. Entonces la gramática genera $w$ si y solo si la corrida de $M$ sobre $w$ termina en un estado final. $\blacksquare$

∎

Para $\text{DIV3}$ sale $R_0 \to 0R_0 \mid 1R_1 \mid \varepsilon$, $R_1 \to 0R_2 \mid 1R_0$ y $R_2 \to 0R_1 \mid 1R_2$, donde $R_r$ es «lo que falta si llevo resto $r$». La inclusión es estricta: el capítulo [5](https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html) demostró que $\text{PAREN}$ no es regular, y tiene una gramática de dos reglas.

## Reglas, derivaciones y árboles sintácticos

**Definición 6.2** (gramática libre de contexto). Una **gramática libre de contexto** (GLC; *context-free grammar*, CFG) es una cuádrupla $G = (V, \Sigma, R, S)$: un conjunto finito $V$ de **variables** (o **no terminales**, *nonterminals*), un alfabeto $\Sigma$ de **terminales** (*terminals*) disjunto de $V$, un conjunto finito $R$ de **reglas** $A \to \alpha$ con $A \in V$ y $\alpha \in (V \cup \Sigma)^*$, y una variable inicial $S \in V$. Se escribe $\alpha A \beta \Rightarrow \alpha \gamma \beta$ si $A \to \gamma$ es una regla, y $\Rightarrow^*$ para cero o más pasos. El **lenguaje generado** es $L(G) = \{w \in \Sigma^* : S \Rightarrow^* w\}$, y un lenguaje es **libre de contexto** (LLC; *context-free language*) si algún $G$ lo genera.

«Libre de contexto» quiere decir que el lado izquierdo de una regla es **una sola variable**: se puede reemplazar sin mirar qué hay a su alrededor. Los dos ejemplos que recorren el curso son:

- $a^n b^n$: $S \to aSb \mid \varepsilon$. Cada vez que se aplica la primera regla se agrega una $a$ a la izquierda y una $b$ a la derecha; al aplicar la segunda se termina. Por inducción en el número de pasos, las formas con terminales son $a^n b^n$, y toda $a^n b^n$ se obtiene con $n$ veces la primera regla y una la segunda.
- $\text{PAREN}$: $S \to (S)S \mid \varepsilon$, y también $S \to SS \mid (S) \mid \varepsilon$. Dos gramáticas, un lenguaje. Las dos quedan abajo.

Para $(())()$, la derivación **más a la izquierda** (*leftmost derivation*), la que siempre reemplaza la variable más a la izquierda, con $S \to (S)S \mid \varepsilon$, es:

$$
S \Rightarrow (S)S \Rightarrow ((S)S)S \Rightarrow (()S)S \Rightarrow (())S \Rightarrow (())(S)S \Rightarrow (())()S \Rightarrow (())().
$$

Una derivación es una lista; la estructura de la cadena se ve mejor en un **árbol sintáctico** (*parse tree*, o *derivation tree*): la raíz es $S$; cada nodo interno es una variable $A$ cuyos hijos, de izquierda a derecha, son los símbolos de la parte derecha de la regla $A \to \alpha$ usada (o un solo hijo $\varepsilon$ si $\alpha = \varepsilon$); y las hojas, de izquierda a derecha, forman la cadena, llamada el **rendimiento** (*yield*) del árbol.

*Diagrama: **La derivación y el árbol de `(())()`.** A la izquierda, la derivación más a la izquierda con $S \to (S)S \mid \varepsilon$, en ocho formas, desde $S$ hasta la cadena, con la regla de cada paso. A la derecha, el mismo cálculo como árbol: la raíz $S$ tiene cuatro hijos, `(`, una $S$ que es el par interno `()`, `)` y otra $S$ que es el par final `()`. Las hojas leídas de izquierda a derecha son `(())()`. El árbol olvida el orden en que se aplicaron las reglas y guarda lo que importa: quién contiene a quién.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-diagrama-1))

**Teorema 6.3** (árboles y derivaciones más a la izquierda). Para una GLC $G$ y una cadena $w$: existe un árbol sintáctico con raíz $S$ y rendimiento $w$ si y solo si $S \Rightarrow^* w$. Además, los árboles con rendimiento $w$ están en correspondencia uno a uno con las derivaciones más a la izquierda de $w$.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#c6-arbol).** De un árbol se obtiene una derivación recorriendo la raíz y expandiendo siempre el nodo variable más a la izquierda: cada nodo interno es un paso con su regla, y al final solo quedan las hojas. De una derivación se arma el árbol por inducción en el número de pasos: el primer paso aplica $S \to X_1 \cdots X_k$ y da la raíz con $k$ hijos; las derivaciones de cada $X_i$ que sea variable, que ocurren en trozos disjuntos de la cadena, dan los subárboles. La correspondencia con las derivaciones más a la izquierda sale de que el árbol determina el orden de expansión (siempre la variable más a la izquierda) y, recíprocamente, una derivación más a la izquierda determina cuál regla se aplicó a cuál nodo, y por lo tanto el árbol. $\blacksquare$

∎

Por eso un compilador guarda el árbol, no la derivación: es lo que luego se evalúa o se traduce.

Falta comprobar que las gramáticas de $\text{PAREN}$ hacen lo que dicen. Hagámoslo con la segunda ($S \to (S)S \mid \varepsilon$). Recordemos que $w \in \text{PAREN}$ cuando ningún prefijo tiene más cierres que aperturas y $w$ tiene tantas aperturas como cierres.

**Teorema 6.4** (la gramática de PAREN). La gramática $G_2: S \to (S)S \mid \varepsilon$ genera exactamente $\text{PAREN}$, y cada cadena de $\text{PAREN}$ tiene un único árbol sintáctico.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#c6-paren).** ($\subseteq$) Por inducción en la longitud de la derivación, toda cadena derivada está en $\text{PAREN}$: $\varepsilon$ lo está, y si $u, v \in \text{PAREN}$ entonces $(u)v \in \text{PAREN}$ (los prefijos de $(u)v$ son prefijos de $(u$, con un abre más que los de $u$, o $(u)$ más prefijos de $v$, que están balanceados).

($\supseteq$) Por inducción fuerte en $|w|$. Si $w = \varepsilon$, se deriva con $S \to \varepsilon$. Si $w \in \text{PAREN}$ no es vacía, empieza con `(`. Sea $k$ la primera posición en la que el saldo (aperturas menos cierres) vuelve a 0; existe porque el saldo final es 0, y en $k$ hay un cierre. Escribimos $w = (u)v$ con $|(u)| = k$. En $u$ el saldo nunca baja de 0 (en $w$ nunca baja de 1 entre las posiciones $1$ y $k-1$) y termina en 0, así que $u \in \text{PAREN}$; $v$ tiene saldo 0 al final y nunca negativo, así que $v \in \text{PAREN}$. Como $u$ y $v$ son más cortas, por hipótesis $S \Rightarrow^* u$ y $S \Rightarrow^* v$, y $S \Rightarrow (S)S \Rightarrow^* (u)v = w$.

(Un solo árbol.) Por inducción en $|w|$. Si $w = \varepsilon$, solo la regla $S \to \varepsilon$ aplica. Si $w$ no es vacía, la primera regla tiene que ser $S \to (S)S$, y en $w = (u)v$ el cierre que corresponde al primer `(` es el de la posición $k$ definida arriba: es el primer lugar donde el saldo vuelve a 0, y eso no depende de cómo se derive. Así $u$ y $v$ están determinados, y por hipótesis cada uno tiene un único árbol. $\blacksquare$

∎

## Ambigüedad: el *else* colgante y la precedencia de operadores

Con la primera gramática de $\text{PAREN}$, $G_1: S \to SS \mid (S) \mid \varepsilon$, la cadena `()()()` se puede armar de dos maneras: como $(\,)(\,)$ agrupando los dos primeros pares y luego el tercero, o agrupando los dos últimos. Son dos árboles distintos para la misma cadena.

**Definición 6.5** (gramática ambigua). Una GLC es **ambigua** (*ambiguous*) si alguna cadena de su lenguaje tiene dos árboles sintácticos distintos; por el teorema anterior, es lo mismo que dos derivaciones más a la izquierda distintas. Si cada cadena tiene un único árbol, la gramática es **no ambigua**.

La ambigüedad es una propiedad de la **gramática**, no del lenguaje: $G_1$ es ambigua y $G_2$ no, y las dos generan $\text{PAREN}$. Con $G_1$ la cuenta de árboles crece rápido: $k$ pares contiguos `()()…()` tienen $1, 1, 2, 5, 14, 42, \dots$ árboles para $k = 1, 2, 3, \dots$, los **números de Catalan** (*Catalan numbers*). Se cuentan sobre la FNC de $G_1$ (más abajo), sin reglas vacías: en $G_1$ misma, $S \to SS$ con una $S$ vacía da infinitos árboles absurdos. Para un compilador es grave: dos árboles son dos significados.

El caso clásico son las expresiones aritméticas. Con $E \to E + E \mid E * E \mid (E) \mid n$, la cadena `1+2*3` tiene dos árboles:

- Agrupar $(1 + 2) * 3$: el producto queda arriba y el resultado es **9**.
- Agrupar $1 + (2 * 3)$: la suma queda arriba y el resultado es **7**.

Todo el mundo sabe que la respuesta correcta es 7, porque la multiplicación **precede** a la suma (la **precedencia**, *precedence*). Pero la gramática no lo dice. La solución es meter la precedencia en la gramática, con un nivel por cada prioridad: la expresión es una suma de **términos**, el término es un producto de **factores**, y el factor es un número o una expresión entre paréntesis.

$$
E \to E + T \mid T, \qquad T \to T * F \mid F, \qquad F \to (E) \mid n.
$$

Ahora `1+2*3` tiene un solo árbol, el del 7: el `*` solo puede aparecer **debajo** de un `+`, porque un $T$ no contiene sumas. Y las reglas $E \to E + T$ y $T \to T * F$, con la **recursión a la izquierda** (*left recursion*), fijan la **asociatividad** (*associativity*): con `-` en lugar de `+`, `1-2-3` se agrupa como $(1-2)-3 = -4$ y no como $1-(2-3) = 2$.

*Diagrama: **Una cadena, dos significados.** Tres árboles para `1+2*3` (con $n$ un número cualquiera, aquí las cifras 1, 2 y 3). Los dos primeros, de la gramática ambigua $E \to E+E \mid E*E \mid (E) \mid n$: en el árbol A la raíz es el producto, de una suma y un 3, y vale 9; en el B la raíz es la suma, de un 1 y un producto, y vale 7. El tercero es el único árbol de la gramática con niveles $E \to E+T \mid T$, $T \to T*F \mid F$, $F \to (E) \mid n$: la multiplicación queda debajo de la suma, y vale 7, como manda la precedencia.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-diagrama-2))

La otra ambigüedad famosa es la del **else colgante** (*dangling else*). Con la gramática $S \to \text{if } c \text{ then } S \mid \text{if } c \text{ then } S \text{ else } S \mid a$, la frase `if c then if c then a else a` tiene dos árboles: el `else` puede pertenecer al `if` de adentro o al de afuera. Es un asunto real: los dos programas dicen cosas distintas. C, Java y casi todos los lenguajes lo resuelven con una regla aparte: el `else` va con el `if` sin `else` más cercano. ALGOL 60 (de *ALGOrithmic Language*, lenguaje de 1960 que influyó en C y Pascal) lo evitó en la gramática, prohibiendo un `if` directamente después de `then`; Python lo evita con la sangría, porque el bloque de cada `if` queda delimitado por el margen.

*Diagrama: **El else colgante.** Los dos árboles de `if c then if c then a else a`. En el A, el `else` es del `if` de adentro y el de afuera no tiene `else`: es la regla de C y Java. En el B, el `else` es del `if` de afuera, y el de adentro queda sin `else`. La gramática, por sí sola, no dice cuál es el correcto.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-diagrama-5))

También se puede escribir una gramática no ambigua para el mismo lenguaje, separando los `if` «cerrados» ($M$, con todos sus `else`) de los «abiertos» ($U$):

$$
S \to M \mid U, \qquad M \to \text{if } c \text{ then } M \text{ else } M \mid a, \qquad U \to \text{if } c \text{ then } S \mid \text{if } c \text{ then } M \text{ else } U.
$$

La regla $U \to \text{if } c \text{ then } M \text{ else } U$ solo permite un `if` cerrado entre `then` y `else`, y eso obliga al `else` a ir con el `if` más cercano. Las dos gramáticas generan las mismas cadenas, pero en la segunda cada una tiene un solo árbol (la demostración sigue el estilo de la del teorema anterior y se omite).

> **Laboratorio interactivo: El generador de derivaciones: escribe una gramática y mira el árbol de cada cadena, o los dos árboles si es ambigua**
>
> Elige una gramática de ejemplo, o escribe la tuya, y una cadena; pulsa «Derivar». El laboratorio busca los árboles sintácticos y dibuja hasta dos, con la derivación más a la izquierda de cada uno. Prueba `()()()` con las dos gramáticas de PAREN, `1+2*3` con la ambigua (verás 9 y 7) y con la de niveles (un solo árbol, con 7), y el else colgante antes y después de la gramática sin ambigüedad.
>
> Cada árbol es una manera distinta de derivar la cadena. Si hay dos o más, la gramática es ambigua para esa cadena. Para no caer en ciclos infinitos con ε, la búsqueda no repite la misma variable sobre el mismo trozo en un camino del árbol. Si los terminales son números y + y *, cada árbol muestra el valor que calcularía.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-lab-1

No siempre se puede quitar la ambigüedad. Un lenguaje es **inherentemente ambiguo** (*inherently ambiguous*) si todas sus gramáticas lo son. Rohit Parikh mostró en 1961 el primer ejemplo, $\{a^i b^j c^k : i = j \text{ o } j = k\}$, cuyas cadenas $a^n b^n c^n$ siempre admiten dos lecturas, una como «igual número de $a$ y $b$» y otra como «igual número de $b$ y $c$». Y decidir si una gramática dada es ambigua no tiene algoritmo: es indecidible, un resultado que sale del problema de correspondencia de Post (capítulo [10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html)).

### Práctica (en la terminal): El árbol sintáctico de Python

El intérprete de Python trae su propio analizador, y el módulo `ast` muestra el árbol que construye. Vas a ver cómo la precedencia y la asociatividad de la sección están escritas en el árbol, no en la cadena. Necesitas Python 3.9 o más reciente.

```
# Windows (PowerShell)
python -c "import ast; print(ast.dump(ast.parse('1+2*3', mode='eval'), indent=2))"
python -c "import ast; print(ast.dump(ast.parse('(1+2)*3', mode='eval'), indent=2))"
python -c "import ast; print(ast.dump(ast.parse('1-2-3', mode='eval'), indent=2))"
python -c "import ast; print(ast.dump(ast.parse('2**3**2', mode='eval'), indent=2))"

# macOS y Linux
python3 -c "import ast; print(ast.dump(ast.parse('1+2*3', mode='eval'), indent=2))"
python3 -c "import ast; print(ast.dump(ast.parse('(1+2)*3', mode='eval'), indent=2))"
python3 -c "import ast; print(ast.dump(ast.parse('1-2-3', mode='eval'), indent=2))"
python3 -c "import ast; print(ast.dump(ast.parse('2**3**2', mode='eval'), indent=2))"
```

**Qué observar:** para `1+2*3`, la raíz es `BinOp` con `Add`, y su hijo derecho es otro `BinOp` con `Mult`: el producto cuelga de la suma, el árbol de 7 y no el de 9. Con `(1+2)*3` los paréntesis ya no aparecen, solo su efecto: la raíz es `Mult` y la suma queda dentro. `1-2-3` agrupa a la izquierda, `(1-2)-3`, que es la asociatividad izquierda de $E \to E + T$. En cambio `2**3**2` agrupa a la derecha, $2^{(3^2)} = 512$: la gramática de Python usa una regla recursiva a la derecha para la potencia. El analizador de Python no devuelve la cadena con sus paréntesis sino el **árbol de sintaxis abstracta** (*abstract syntax tree*, AST), lo que queda del árbol sintáctico cuando se tiran los símbolos de puntuación.

## La forma normal de Chomsky

Las reglas de una gramática pueden ser de cualquier largo y mezclar variables y terminales, lo que estorba para demostrar cosas y para el algoritmo de la siguiente sección. Existe una forma ordenada a la que toda gramática se puede llevar.

**Definición 6.6** (forma normal de Chomsky). Una GLC está en **forma normal de Chomsky** (FNC; *Chomsky normal form*, CNF) si todas sus reglas son de la forma $A \to BC$, con $B$ y $C$ variables distintas de la inicial, o $A \to a$, con $a$ un terminal; y además se permite $S \to \varepsilon$ si $S$ es la variable inicial y no aparece a la derecha de ninguna regla.

Una aclaración de siglas: en **Lógica simbólica**, FNC es la forma normal **conjuntiva**; aquí es la de Chomsky, y en el capítulo [12](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) se escribe «forma normal conjuntiva» completo para no confundirlas.

**Teorema 6.7** (toda gramática tiene una FNC equivalente). Para toda GLC $G$ existe una GLC $G'$ en forma normal de Chomsky con $L(G') = L(G)$.

**Demostración · [Teorema 6.7](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#c6-fnc).** Se aplican cinco transformaciones, cada una conserva el lenguaje.

1. **Inicio nuevo (START).** Se agrega $S_0 \to S$ y $S_0$ pasa a ser la inicial: ya no aparece a la derecha, y $L$ no cambia.
2. **Terminales aislados (TERM).** En cada regla de largo al menos 2, cada terminal $a$ se reemplaza por una variable nueva $U_a$ con la regla $U_a \to a$. Cada derivación vieja se imita aplicando también $U_a \to a$, y viceversa.
3. **Reglas binarias (BIN).** $A \to X_1 X_2 \cdots X_k$ con $k \ge 3$ se reemplaza por $A \to X_1 A_1$, $A_1 \to X_2 A_2$, …, $A_{k-2} \to X_{k-1} X_k$, con variables nuevas que solo se usan en esa cadena de reglas: usar la primera obliga a usar todas, así que se contrae a la regla vieja.
4. **Sin reglas vacías (DEL).** Una variable es **anulable** (*nullable*) si $A \Rightarrow^* \varepsilon$: las $A$ con $A \to \varepsilon$ y, repitiendo, las que tienen una regla con todas sus variables anulables. Para cada regla $A \to \alpha$ se agregan las que resultan de borrar de $\alpha$ algunas variables anulables (sin dejar la parte derecha vacía) y se eliminan las $A \to \varepsilon$, salvo $S_0 \to \varepsilon$. Un árbol viejo se poda de los subárboles que derivan $\varepsilon$, y cada nodo con hijos podados usa una regla nueva; al revés, se restauran los hijos borrados, que son anulables.
5. **Sin reglas unitarias (UNIT).** Una regla $A \to B$ con $B$ variable es **unitaria**. Para cada par $(A, B)$ con $A \Rightarrow^* B$ por reglas unitarias y cada regla no unitaria $B \to \alpha$ se agrega $A \to \alpha$, y se borran las unitarias: toda derivación vieja es una cadena de unitarias y una regla no unitaria, y se acorta a un paso.

El orden importa: DEL puede crear reglas unitarias (de $A \to BC$ con $C$ anulable sale $A \to B$), así que UNIT va después; y conviene BIN antes que DEL, porque borrar subconjuntos de una parte derecha de largo $k$ puede dar $2^k$ reglas. $\blacksquare$

∎

El ejemplo del curso es la gramática ambigua de $\text{PAREN}$, $S \to SS \mid (S) \mid \varepsilon$, que lleva a la FNC $S \to SS \mid LR \mid LT$, $T \to SR$, $L \to ($, $R \to )$, más $S_0 \to SS \mid LR \mid LT \mid \varepsilon$ para incluir la cadena vacía. La figura sigue el orden clásico de Sipser (inicio, vacías, unitarias, binarias). El orden de la demostración (TERM, BIN, DEL, UNIT) da otra gramática equivalente, con $T \to SR \mid )$ y sin $R$; el curso usa la de Sipser, que es la del CYK de abajo.

*Diagrama: **De $S \to SS \mid (S) \mid \varepsilon$ a la forma normal de Chomsky.** Cinco cajas. La gramática original. Paso 1, inicio nuevo: $S_0 \to S$. Paso 2, sin reglas vacías: $S_0 \to S \mid \varepsilon$ y $S \to SS \mid S \mid (S) \mid ()$ (la regla $S \to S$ queda sin efecto). Paso 3, sin unitarias: $S_0 \to SS \mid (S) \mid () \mid \varepsilon$. Paso 4, binarias y terminales aislados, con las variables nuevas $T \to SR$, $L \to ($ y $R \to )$: $S_0 \to SS \mid LT \mid LR \mid \varepsilon$ y $S \to SS \mid LT \mid LR$. Cada paso conserva las mismas cadenas de $\text{PAREN}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-diagrama-3))

La forma normal tiene una consecuencia limpia: los árboles son **binarios** y su tamaño está determinado por la cadena.

**Teorema 6.8** (derivaciones de largo 2n − 1). Si $G$ está en FNC y $w \ne \varepsilon$ tiene largo $n$, toda derivación de $w$ desde $S$ tiene exactamente $2n - 1$ pasos.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#c6-2n).** Por inducción en $n$, para cualquier variable $A$ (no solo la inicial). Si $n = 1$, $A \Rightarrow w$ tiene que ser una regla $A \to a$: 1 paso, $2 \cdot 1 - 1 = 1$. Si $n \ge 2$, el primer paso es $A \to BC$ (una regla $A \to a$ no puede dar una cadena de largo 2 o más). Entonces $w = uv$ con $B \Rightarrow^* u$, $C \Rightarrow^* v$, $|u| = n_1 \ge 1$ y $|v| = n_2 \ge 1$, $n_1 + n_2 = n$ (en FNC ninguna variable distinta de la inicial produce $\varepsilon$). Por hipótesis los pasos son $1 + (2n_1 - 1) + (2n_2 - 1) = 2n - 1$. $\blacksquare$

∎

Con eso, decidir si $w \in L(G)$ es **decidible**: basta probar las derivaciones de $2n - 1$ pasos, que son finitas. Es exponencial; falta uno mejor.

## El algoritmo CYK: decidir si una cadena pertenece en O(n³)

La idea es de **programación dinámica** (*dynamic programming*), igual que en [Algoritmos](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html): si $A \to BC$ y $w$ se parte en $u v$ con $B$ generando $u$ y $C$ generando $v$, el problema de «¿$A$ genera $w$?» se reduce a dos más chicos. En vez de explorar derivaciones, se llena una tabla de abajo hacia arriba con las respuestas de todos los trozos de $w$.

Para $w = w_1 \cdots w_n$, sea $T[i, \ell]$ el conjunto de variables que generan el trozo de largo $\ell$ que empieza en la posición $i$. Se llena así:

- **Largo 1:** $T[i, 1] = \{A : A \to w_i \text{ es una regla}\}$.
- **Largo $\ell \ge 2$:** $T[i, \ell]$ contiene a $A$ si existe una regla $A \to BC$ y un corte $k$ con $1 \le k < \ell$ tal que $B \in T[i, k]$ y $C \in T[i + k, \ell - k]$.
- $w \in L(G)$ si y solo si $S \in T[1, n]$.

El algoritmo lleva las iniciales de John Cocke, Daniel Younger y Tadao Kasami, que lo descubrieron por separado a mediados de los años sesenta.

**Teorema 6.9** (corrección de CYK). Para una gramática en FNC y una cadena $w$ no vacía, $A \in T[i, \ell]$ si y solo si $A \Rightarrow^* w_i \cdots w_{i + \ell - 1}$. En particular, el algoritmo decide $w \in L(G)$.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#c6-cyk).** Por inducción en $\ell$. Para $\ell = 1$, $A \Rightarrow^* w_i$ en FNC solo puede ser la regla $A \to w_i$ (por el teorema de las derivaciones), y es la definición de $T[i, 1]$. Para $\ell \ge 2$, $A \Rightarrow^* w_i \cdots w_{i+\ell-1}$ si y solo si el primer paso es una regla $A \to BC$ con $B \Rightarrow^* w_i \cdots w_{i+k-1}$ y $C \Rightarrow^* w_{i+k} \cdots w_{i+\ell-1}$ para algún $1 \le k < \ell$ (la cadena es de largo $\ge 2$, así que hay un corte). Por hipótesis inductiva, esas dos condiciones son $B \in T[i, k]$ y $C \in T[i+k, \ell-k]$, que son justamente las de la definición. $\blacksquare$

∎

**El costo.** La tabla tiene $n(n+1)/2$ celdas, y cada celda de largo $\ell$ prueba $\ell - 1$ cortes. El número de pares (celda, corte) es

$$
\sum_{\ell=2}^{n} (n - \ell + 1)(\ell - 1) = \frac{(n-1)\,n\,(n+1)}{6} = \binom{n+1}{3},
$$

porque cada par (celda, corte) queda fijado por tres «fronteras» distintas entre los $n + 1$ huecos que dejan las $n$ letras (principio de la celda, corte y final), y elegir 3 huecos de $n + 1$ es $\binom{n+1}{3}$. Son $O(n^3)$ comprobaciones, cada una de costo proporcional al número de reglas, $O(n^3 |G|)$ en total. Con $n = 6$ son 35; con $n = 10$, 165; con $n = 20$, 1.330: duplicar el largo multiplica el trabajo por unas 8. La tabla se llena por largo creciente, y tiene forma de pirámide, como en la figura.

El ejemplo del curso: la cadena $(())()$ con la FNC de $\text{PAREN}$. Con largo 1 se leen las variables de cada símbolo; con largo 2, `()` en las posiciones 2 y 5 da $S$ ($S \to LR$); con largo 3, `())` en la posición 2 da $T$ ($T \to SR$, con $S$ en `()` y $R$ en `)`); con largo 4, `(())` da $S$ ($S \to LT$); con largo 5 no hay nada, y con largo 6 la celda de arriba contiene $S$, por el corte $4 + 2$ ($S \to SS$ con `(())` y `()`). La cadena pertenece. Con `(()` la celda de arriba queda vacía, y con `()()` aparece $S$.

*Diagrama: **La tabla de CYK de `(())()`.** Una pirámide con el largo 1 abajo y el 6 arriba; la celda de largo $\ell$ y comienzo $i$ está sobre los $\ell$ símbolos desde el $i$. Abajo: $L, L, R, R, L, R$. Largo 2: $S$ en las posiciones 2 y 5. Largo 3: $T$ en la posición 2. Largo 4: $S$ en la posición 1. Largo 5: ninguna. Largo 6: $S$, por el corte $4 + 2$, que usa las dos celdas rosa: $S \to SS$ con `(())` y `()`. Se hicieron 35 comprobaciones de corte, el valor de $(n-1)n(n+1)/6$ con $n = 6$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-diagrama-4))

> **Laboratorio interactivo: La tabla de CYK que se llena diagonal por diagonal**
>
> Escribe una cadena (la de ejemplo es `(())()`) y pulsa «Llenar la siguiente fila»: la tabla crece de abajo hacia arriba, una fila por largo. Toca una celda llena para ver qué corte y qué regla produjeron la variable, y qué celdas hijas la sostienen. El contador compara las comprobaciones hechas con $(n-1)n(n+1)/6$. Prueba `(()` y `()()`, y cambia a $a^nb^n$ y a los palíndromos pares.
>
> La celda de la fila «largo l» y la columna «inicio i» tiene las variables que generan los l símbolos desde el i. Se llena por largo creciente. Toca una celda llena para ver qué particiones y qué reglas la produjeron: las dos celdas de las que sale se marcan en rosa.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html#06-lab-2

CYK es un **reconocedor**: dice si $w \in L(G)$. Para tener también el árbol, se guarda en cada celda la regla y el corte que produjeron cada variable; el árbol se recorre desde la celda de arriba. Y si en vez de «¿está?» se guarda «cuántos árboles hay», el mismo cálculo cuenta las lecturas de una cadena ambigua, como hace la práctica.

### Práctica (en la terminal): CYK y la cuenta de árboles

Vas a correr CYK sobre la FNC de $\text{PAREN}$, ver la misma tabla de la figura, y usar el cálculo para contar cuántos árboles tiene cada cadena. Usa la carpeta `teoria` y su entorno virtual (el programa no usa paquetes externos).

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c06_cyk.py`:

```
"""CYK sobre la forma normal de Chomsky de PAREN, con la cuenta de árboles.

Uso: python c06_cyk.py
"""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# S -> SS | LR | LT ;  T -> SR ;  L -> ( ;  R -> )
BINARIAS = [("S", "S", "S"), ("S", "L", "R"), ("S", "L", "T"), ("T", "S", "R")]
TERMINALES = {"(": ["L"], ")": ["R"]}

def cyk(w):
    """Tabla t[(inicio, largo)] = {variable: número de árboles}, y cuántas particiones se probaron."""
    n = len(w)
    t = {(i, 1): {A: 1 for A in TERMINALES.get(c, [])} for i, c in enumerate(w)}
    pruebas = 0
    for largo in range(2, n + 1):
        for i in range(n - largo + 1):
            celda = {}
            for k in range(1, largo):
                pruebas += 1
                for A, B, C in BINARIAS:
                    if B in t[i, k] and C in t[i + k, largo - k]:
                        celda[A] = celda.get(A, 0) + t[i, k][B] * t[i + k, largo - k][C]
            t[i, largo] = celda
    return t, pruebas

for w in ["(())()", "(()", "()()", "()()()", "()()()()"]:
    t, pruebas = cyk(w)
    arboles = t[0, len(w)].get("S", 0)
    print(f"{w:10} {'pertenece' if arboles else 'no pertenece':13} árboles: {arboles}   particiones probadas: {pruebas}")

print()
t, _ = cyk("(())()")
for largo in range(1, 7):
    print(f"largo {largo}:", [" ".join(sorted(t[i, largo])) or "-" for i in range(7 - largo)])
```

2. Corre `python c06_cyk.py`.
3. Agrega `"()()()()()"` a la lista de cadenas y vuelve a correrlo.

**Qué observar:** `(())()` pertenece, con un solo árbol y 35 particiones probadas, y la tabla por largos es la de la figura: `L L R R L R`, luego `- S - - S`, `- T - -`, `S - -`, `- -` y `S`. `(()` no pertenece (4 particiones) y `()()` sí (10). `()()()` tiene 2 árboles y `()()()()` tiene 5, los números de Catalan de la sección anterior: con la FNC de la gramática ambigua, la ambigüedad sigue ahí. Con `()()()()()` salen 14 árboles. El número de particiones crece como $(n-1)n(n+1)/6$: 35 para $n = 6$ y también para `()()()`, 84 para $n = 8$.

CYK sirve para cualquier gramática, ambigua o no. Los lenguajes de programación no lo usan, porque $O(n^3)$ sobre un programa de un millón de símbolos es impensable: usan gramáticas restringidas, las del tipo **LL** (*Left-to-right, Leftmost derivation*) y **LR** (*Left-to-right, Rightmost derivation*), que se analizan en tiempo lineal (en [Compiladores](https://aaramirez.github.io/compiladores/temario.html)). En 1975, Leslie Valiant mostró que el reconocimiento libre de contexto cuesta lo mismo que multiplicar matrices, $O(M(n))$: con el algoritmo de Strassen baja de $O(n^3)$ a $O(n^{2{,}81})$, y con los multiplicadores actuales a menos de $O(n^{2{,}4})$, aunque en la práctica no se usa.

## BNF y la gramática de un lenguaje real; los analizadores LL y LR están en Compiladores

Para escribir la gramática de un lenguaje de programación hacía falta una notación cómoda. En 1959, John Backus propuso una para describir ALGOL 58, y Peter Naur la usó en 1960 en el informe de ALGOL 60: es la **forma de Backus-Naur** (*Backus-Naur form*, BNF). Es una GLC con otra apariencia: la variable entre ángulos, `::=` en lugar de la flecha, `|` para alternativas.

```
<expr>   ::= <expr> "+" <term> | <term>
<term>   ::= <term> "*" <factor> | <factor>
<factor> ::= "(" <expr> ")" | <numero>
```

Es la gramática con niveles de la sección anterior. Las variantes extendidas, **EBNF** (*Extended BNF*) y la **ABNF** (*Augmented BNF*) de los documentos de Internet ([RFC 5234](https://www.rfc-editor.org/rfc/rfc5234)), agregan abreviaturas que se pueden quitar con una regla recursiva: EBNF usa `[ ... ]` para algo opcional y `{ ... }` para repetir cero o más veces; ABNF usa `[ ... ]` y el prefijo `*` (cero o más). Así se ve, en estilo EBNF, un fragmento de JSON (*JavaScript Object Notation*, el formato de intercambio de datos de casi toda la web), simplificado del [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259):

```
valor   ::= objeto | arreglo | cadena | numero | "true" | "false" | "null"
objeto  ::= "{" [ miembro { "," miembro } ] "}"
miembro ::= cadena ":" valor
arreglo ::= "[" [ valor { "," valor } ] "]"
```

Fíjate en dos cosas. Primero, `valor` aparece dentro de `arreglo`, que a su vez es un `valor`: es la **recursión** que permite anidar sin tope, y que ningún autómata finito tiene. Segundo, `cadena` y `numero` no se definen: son **terminales** de la gramática, pero cada uno es, a su vez, un lenguaje regular (un número es un signo opcional, dígitos, una parte decimal opcional…). El análisis de un lenguaje real se parte en dos pisos. El **analizador léxico** (*lexer*) usa lo regular de los capítulos 2 a 5 para cortar el texto en palabras y símbolos; el **analizador sintáctico** (*parser*) usa la gramática libre de contexto sobre esas piezas y arma el árbol. Esos dos pisos son el tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html), con los analizadores LL y LR que leen la entrada una vez, de izquierda a derecha, sin retroceso.

Los lenguajes reales no son libres de contexto de punta a punta. «Toda variable usada fue declarada antes» se parece a $\{ww\}$, que no es libre de contexto (lo demuestra el lema de bombeo del capítulo [7](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html)), así que se revisa después, en el análisis semántico. En C, `a * b;` es una multiplicación o la declaración de un puntero según `a` sea o no un tipo: la gramática no alcanza y el analizador consulta una tabla.

> **Un caso real.** Durante casi treinta años, el analizador de Python fue LL(1), con un solo símbolo de anticipación, y la gramática se escribía con rodeos para encajar en esa restricción. En 2020, Guido van Rossum, Pablo Galindo y Lysandros Nikolaou propusieron cambiarlo por uno basado en una **gramática de expresiones de análisis** (*parsing expression grammar*, PEG), que no es ambigua por construcción porque elige siempre la primera alternativa que sirve. La PEP 617 lo describe: llegó en Python 3.9 y el viejo se retiró en la 3.10. El lenguaje reconocido es el mismo.

> **En la práctica.** **Gramáticas donde no se ven.** Cada vez que se abre un archivo JSON, se compila una consulta SQL, se resalta código en un editor o se evalúa una fórmula de una hoja de cálculo, hay una gramática detrás. Herramientas como ANTLR, Lark o tree-sitter reciben la gramática en una notación tipo BNF y generan el analizador; tree-sitter, que usan varios editores para colorear código, reanaliza el texto en cada pulsación de tecla.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Da una gramática libre de contexto para $\{a^n b^{2n} : n \ge 0\}$ y deriva `aabbbb`.

**Pista.** Cada $a$ pide dos $b$: ponlas juntas en el extremo derecho.

**Solución.** $S \to aSbb \mid \varepsilon$. Derivación: $S \Rightarrow aSbb \Rightarrow aaSbbbb \Rightarrow aabbbb$. Cada vuelta de la primera regla agrega una $a$ y dos $b$.

**Ejercicio 6.2** ★☆☆. ¿Cuántos árboles sintácticos tiene `n+n+n+n` con la gramática $E \to E + E \mid n$? ¿Y con $E \to E + n \mid n$?

**Pista.** Cada árbol es una manera de poner paréntesis a la suma. Con tres signos, ¿de cuántas maneras?

**Solución.** Con $E \to E + E \mid n$ son 5, el número de Catalan $C_3$: $((a+b)+c)+d$, $(a+(b+c))+d$, $(a+b)+(c+d)$, $a+((b+c)+d)$ y $a+(b+(c+d))$. Con $E \to E + n \mid n$ hay uno solo: la recursión a la izquierda fuerza $((a+b)+c)+d$, y la gramática es no ambigua.

**Ejercicio 6.3** ★★☆. Lleva $S \to aSb \mid ab$ a la forma normal de Chomsky y usa CYK para decidir si `aabb` y `aab` están en el lenguaje.

**Pista.** Aísla los terminales con $A \to a$ y $B \to b$, y binariza $aSb$ con una variable $T \to SB$.

**Solución.** $S \to AB \mid AT$, $T \to SB$, $A \to a$, $B \to b$ (no hay reglas vacías ni unitarias que quitar). Tabla de `aabb`: largo 1: $A, A, B, B$; largo 2: $-, S, -$ (`ab` es $AB$); largo 3: $-, T$ (`abb` es $SB$ con $S$ en `ab`); largo 4: $S$ (`aabb` es $AT$ con $A$ en la primera $a$ y $T$ en `abb`). Pertenece. Para `aab`: largo 1: $A, A, B$; largo 2: $-, S$; largo 3: $-$ (cortes $A + S$, que no es una regla, y $-+B$): no pertenece.

**Ejercicio 6.4** ★★☆. Da una gramática libre de contexto para $L = \{a^i b^j c^k : i = j \text{ o } j = k\}$ y explica por qué la gramática que escribiste es ambigua.

**Pista.** Es la unión de dos lenguajes: «$i = j$, $k$ cualquiera» y «$i$ cualquiera, $j = k$».

**Solución.** $S \to XC \mid AY$, $X \to aXb \mid \varepsilon$, $C \to cC \mid \varepsilon$, $A \to aA \mid \varepsilon$, $Y \to bYc \mid \varepsilon$. La primera alternativa genera $a^n b^n c^k$, y la segunda, $a^i b^m c^m$. Las cadenas $a^n b^n c^n$ se pueden generar por las dos ramas ($XC$ con $k = n$, o $AY$ con $i = n$), así que tienen dos árboles. Parikh demostró que ninguna gramática de este lenguaje evita la ambigüedad.

**Ejercicio 6.5** ★★★. Demuestra que $S \to aSbS \mid bSaS \mid \varepsilon$ genera exactamente las cadenas sobre $\{a, b\}$ con igual número de $a$ y de $b$.

**Pista.** Una inclusión es una inducción sobre la derivación. Para la otra, mira en una cadena que empieza con $a$ el primer lugar donde la cuenta «$a$ menos $b$» vuelve a 0.

**Solución.** ($\subseteq$) Por inducción en el número de pasos, cada regla agrega a la cadena una $a$ y una $b$ más las de las dos $S$, que por hipótesis tienen igual número: se conserva la igualdad. ($\supseteq$) Por inducción fuerte en $|w|$. Si $w = \varepsilon$, se deriva con $S \to \varepsilon$. Si no, supongamos que empieza con $a$ (el caso $b$ es simétrico). Sea $k$ la primera posición en la que la cuenta ($a$ menos $b$) vuelve a ser 0; existe porque empieza en 1 y termina en 0, y en $k$ hay una $b$. Entonces $w = a\,u\,b\,v$ con $u$ y $v$ de igual número de $a$ y de $b$: $u$, porque la cuenta de $a\,u\,b$ es 0 y la de $a$ y la de $b$ aportan $+1$ y $-1$; $v$, porque la de $w$ es 0. Como $u$ y $v$ son más cortas, por hipótesis salen de $S$, y $S \Rightarrow aSbS \Rightarrow^* aubv = w$.

## La idea clave

Una gramática libre de contexto es un juego de reglas de sustitución $A \to \alpha$, con una sola variable a la izquierda, que genera un lenguaje en vez de reconocerlo. Cada cadena tiene un árbol sintáctico, que es su estructura, y con la recursión genera lo que ningún autómata finito: $a^n b^n$ y los paréntesis balanceados con $S \to (S)S \mid \varepsilon$. La ambigüedad, que una cadena tenga dos árboles, es propiedad de la gramática y no del lenguaje, y se corrige metiendo precedencia y asociatividad en niveles. Toda gramática se lleva a la forma normal de Chomsky, con reglas $A \to BC$ o $A \to a$, y entonces CYK llena una tabla de trozos de la cadena y decide la pertenencia en $O(n^3)$. Una gramática libre de contexto describe estructura anidada, y su árbol sintáctico es lo que lee un compilador.

## Pruébate

### Pruébate

- **¿Qué significa «libre de contexto»?**
  Respuesta: Que el lado izquierdo de cada regla es una sola variable, de modo que se puede reemplazar por el lado derecho sin mirar qué símbolos tiene alrededor.
- **¿Qué es un árbol sintáctico y qué relación tiene con las derivaciones?**
  Respuesta: Un árbol con la inicial en la raíz, una variable en cada nodo interno cuyos hijos son la parte derecha de una regla, y la cadena en las hojas. Cada árbol corresponde a una única derivación más a la izquierda.
- **¿Por qué `1+2*3` es ambigua con $E \to E+E \mid E*E \mid (E) \mid n$ y no lo es con la gramática de niveles?**
  Respuesta: La primera permite dos árboles, uno que vale 9 y otro que vale 7. En la de niveles, el producto solo puede aparecer dentro de un término, debajo de la suma, así que hay un único árbol, el que vale 7.
- **¿Cuántos pasos tiene la derivación de una cadena de largo $n$ en forma normal de Chomsky?**
  Respuesta: Exactamente $2n - 1$: $n - 1$ reglas binarias y $n$ reglas de terminal.
- **¿Por qué CYK cuesta $O(n^3)$?**
  Respuesta: La tabla tiene unas $n^2/2$ celdas, y cada celda de largo $\ell$ prueba $\ell - 1$ cortes: en total $(n-1)n(n+1)/6$ pares (celda, corte), cada uno con un trabajo constante para una gramática fija.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la forma normal de Greibach y por qué las reglas que empiezan con un terminal sirven para construir analizadores y autómatas de pila?
   Pista: busca «Greibach normal form context-free grammar».
2. ¿Qué es el algoritmo de Earley y en qué casos es mejor que CYK?
   Pista: busca «Earley parser complexity unambiguous grammars».
3. ¿Cómo detectan Yacc o Bison los conflictos de una gramática ambigua y qué hacen con ellos?
   Pista: busca «Yacc Bison shift/reduce conflict precedence dangling else».
4. ¿Qué es una gramática de atributos y cómo le agrega significado (tipos, valores) al árbol sintáctico?
   Pista: busca «attribute grammar Knuth semantics parse tree».
5. ¿Cómo reduce Valiant el reconocimiento de lenguajes libres de contexto a la multiplicación de matrices?
   Pista: busca «Valiant 1975 general context-free recognition in less than cubic time».

## Para saber más

### Para saber más

- [Three models for the description of language](https://chomsky.info/wp-content/uploads/195609-.pdf) · el artículo de Chomsky de 1956, en inglés
- [Gramática libre de contexto](https://es.wikipedia.org/wiki/Gram%C3%A1tica_libre_de_contexto) · el artículo en castellano, con ejemplos y la relación con los autómatas de pila
- [CYK algorithm](https://en.wikipedia.org/wiki/CYK_algorithm) · el algoritmo con su pseudocódigo y la versión probabilística, en inglés
- [Dangling else](https://en.wikipedia.org/wiki/Dangling_else) · cómo lo resuelven distintos lenguajes, en inglés
- [PEP 617: nuevo analizador PEG para CPython](https://peps.python.org/pep-0617/) · el caso real de esta sección, en inglés

---

# Autómatas de pila y la jerarquía de Chomsky

*Un autómata finito no puede comprobar que los paréntesis cierran, porque para eso tendría que contar hasta un número cualquiera. Dale una pila, el mismo recurso que usa tu computadora para anidar llamadas a funciones, y puede. Este capítulo muestra que esa máquina reconoce exactamente los lenguajes de las gramáticas libres de contexto, que el no determinismo aquí sí aporta poder, que aⁿbⁿcⁿ queda fuera de su alcance, y cierra la escalera de Chomsky con dos escalones más: los autómatas linealmente acotados y las máquinas de Turing.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un autómata con una pila

En el capítulo 5 vimos que un autómata finito no reconoce los paréntesis balanceados $\text{PAREN}$: le faltan estados para contar los paréntesis abiertos. En el capítulo 6, en cambio, una gramática sí lo describe con dos reglas: $S \to (S)S \mid \varepsilon$. Una gramática es una receta para **generar**; falta la máquina que **reconozca**. La que buscamos es el autómata finito más una memoria que crece y se vacía.

> **Imagínalo así.** Piensa en una pila de platos en una cafetería: solo ves y tocas el de arriba. Cada «(» que lees es un plato que pones; cada «)» es un plato que quitas. Si intentas quitar un plato y la pila está vacía, había un «)» de más; si al terminar quedan platos, había un «(» sin cerrar. No necesitas recordar cuántos platos hay: la pila lo sabe por ti. Es lo que hace tu computadora con la **pila de llamadas** (*call stack*): cada función que llama a otra deja su lugar apilado hasta que la otra termina.

Un **autómata de pila** (*pushdown automaton*, **AP**, *PDA*) es un autómata finito con una pila infinita. Anthony Oettinger lo usó en 1961 para traducir idiomas, y Chomsky, Evey y Schützenberger (1962-1963) demostraron su equivalencia con las gramáticas.

**Definición 7.1** (autómata de pila). Un AP es una séxtupla $P = (Q, \Sigma, \Gamma, \delta, q_0, F)$ donde $Q$ es un conjunto finito de estados, $\Sigma$ el alfabeto de entrada, $\Gamma$ el alfabeto de la pila, $q_0 \in Q$ el estado inicial, $F \subseteq Q$ los estados finales, y

$$
\delta : Q \times \Sigma_\varepsilon \times \Gamma_\varepsilon \to \mathcal{P}(Q \times \Gamma_\varepsilon)
$$

la función de transición, con $\Sigma_\varepsilon = \Sigma \cup \{\varepsilon\}$ y $\Gamma_\varepsilon = \Gamma \cup \{\varepsilon\}$. La transición «$a, b \to c$» de $q$ a $r$ significa $(r, c) \in \delta(q, a, b)$: **lee** $a$ de la entrada, **saca** $b$ del tope de la pila y **mete** $c$. Si $a = \varepsilon$ no lee; si $b = \varepsilon$ no saca; si $c = \varepsilon$ no mete.

Una **configuración** (*configuration*) es una terna $(q, x, \gamma)$: estado actual, lo que falta leer y el contenido de la pila, con el tope a la izquierda. El AP **acepta** $w$ si alguna sucesión de transiciones lleva de $(q_0, w, \varepsilon)$ a una configuración $(q, \varepsilon, \gamma)$ con $q \in F$. La pila empieza vacía, y como no se puede preguntar «¿está vacía?», se acostumbra meter primero un símbolo de fondo, `$`, y pedir que sea el último en salir. Como en el capítulo 3, la definición es no determinista: hay varios caminos y basta uno que acepte. El lenguaje del AP, $L(P)$, es el de las cadenas que acepta.

Este es el AP de $\text{PAREN}$ que usa todo el curso:

*Diagrama: **El AP de los paréntesis balanceados.** Cuatro transiciones. De $q_1$ a $q_2$, sin leer ni sacar, mete el fondo `$`. En $q_2$ hay dos lazos: «$($, ε → $($» mete un paréntesis por cada abierto, y «$)$, $($ → ε» saca uno por cada cerrado. De $q_2$ a $q_3$, «ε, $ → ε» saca el fondo cuando la pila no tiene nada más. $q_1$ es inicial y también final, para aceptar la cadena vacía, y $q_3$ es final.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-1))

Lo ejecutamos sobre `(())()`. Cada fila es una configuración: el estado, lo que falta leer y la pila con el tope a la izquierda.

| Paso | Estado | Falta leer | Pila |
|---|---|---|---|
| 0 | $q_1$ | `(())()` | vacía |
| 1 | $q_2$ | `(())()` | `$` |
| 2 | $q_2$ | `())()` | `($` |
| 3 | $q_2$ | `))()` | `(($` |
| 4 | $q_2$ | `)()` | `($` |
| 5 | $q_2$ | `()` | `$` |
| 6 | $q_2$ | `)` | `($` |
| 7 | $q_2$ | $\varepsilon$ | `$` |
| 8 | $q_3$ | $\varepsilon$ | vacía |

Son 8 pasos, uno por símbolo más el de entrada y el de salida del fondo: $|w| + 2$ en general. La pila llegó a tener 3 símbolos, el fondo y dos paréntesis, y esa altura máxima es lo que mide cuánto anidamiento hay. Con `(()` el AP termina en $q_2$ con `($` en la pila, que no es final, y rechaza; con `())(` se atasca en el segundo `)`, porque saca de una pila donde solo queda el fondo.

*Diagrama: **La pila al leer `(())()`.** Nueve instantáneas, una por fila de la tabla anterior, con la pila como columna y el tope arriba: sube a tres cajas en el paso 3, baja, vuelve a subir en el paso 6 y queda vacía en el 8. Mete, en ámbar; saca, en azul.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-2))

> **Laboratorio interactivo: El autómata de pila animado: mira la pila crecer y vaciarse**
>
> Elige el lenguaje (paréntesis balanceados, 0ⁿ1ⁿ o wwᴿ), escribe una cadena y pulsa «Paso». Arriba a la izquierda ves el autómata con su estado actual encendido y, debajo, la cinta de entrada con el cabezal; a la derecha, una tarjeta por cada cálculo vivo, con su pila. En wwᴿ el autómata adivina dónde está la mitad: la lectura enseña todos los cálculos que siguen vivos, no solo uno.
>
> El estado encendido es donde está el autómata. Cada tarjeta es un cálculo vivo: su estado, lo que le falta leer y su pila con el tope marcado. En PAREN y 0ⁿ1ⁿ casi siempre hay uno o dos cálculos vivos y mueren pronto; en wwᴿ se acumulan, porque el autómata se bifurca en cada símbolo («¿es la mitad?») y casi todas las ramas mueren al comparar. Prueba 0110, 010010 y 0111.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-lab-1

### Práctica (en la terminal): Un simulador de autómatas de pila en Python

Vas a escribir un simulador no determinista, ejecutar el AP de los paréntesis sobre `(())()` y comparar con tu propia función de balanceo. Usa la carpeta `teoria` con el entorno virtual del capítulo 2 (si no lo tienes: `python -m venv .venv`).

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\activate

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c07_pila.py`:

```
"""Autómata de pila (capítulo 7): simulador no determinista y la construcción GLC -> AP.

Una transición «a, b -> c» (a lee, b saca, c mete) se guarda como delta[(q, a, b)] = {(r, c), ...}.
'' es ε. La pila empieza vacía; su tope es el primer carácter del texto de la pila.
Un AP acepta si, al terminar la cadena, algún cálculo está en un estado final (como en Sipser).
"""
import sys
from collections import deque
from itertools import product

class AP:
    def __init__(self, delta, inicial, finales, limite_pila=60):
        self.delta = {k: set(v) for k, v in delta.items()}
        self.inicial = inicial
        self.finales = set(finales)
        self.limite_pila = limite_pila

    def sucesores(self, conf, w):
        q, i, pila = conf
        lecturas = [''] + ([w[i]] if i < len(w) else [])
        topes = [''] + ([pila[0]] if pila else [])
        for a in lecturas:
            for b in topes:
                for r, c in self.delta.get((q, a, b), ()):
                    nueva = c + pila[len(b):]
                    if len(nueva) <= self.limite_pila:
                        yield (r, i + len(a), nueva)

    def traza(self, w):
        """El cálculo que acepta w, como lista de (estado, lo que falta leer, pila), o None."""
        inicio = (self.inicial, 0, '')
        padre = {inicio: None}
        cola = deque([inicio])
        while cola:
            conf = cola.popleft()
            if conf[1] == len(w) and conf[0] in self.finales:
                camino = []
                while conf is not None:
                    camino.append((conf[0], w[conf[1]:], conf[2]))
                    conf = padre[conf]
                return camino[::-1]
            for s in self.sucesores(conf, w):
                if s not in padre:
                    padre[s] = conf
                    cola.append(s)
        return None

    def acepta(self, w):
        return self.traza(w) is not None

def de_gramatica(reglas, inicial='S'):
    """La construcción del capítulo: de una GLC a un AP de tres estados.

    reglas: {'S': ['(S)S', '']}, con las variables en mayúscula y '' por ε.
    q0 mete $ y S; q1 expande variables o compara terminales; q2 acepta al ver $.
    """
    delta = {('q0', '', ''): {('q1', inicial + '$')}}
    for A, cuerpos in reglas.items():
        for cuerpo in cuerpos:
            delta.setdefault(('q1', '', A), set()).add(('q1', cuerpo))
    terminales = {c for cs in reglas.values() for cuerpo in cs for c in cuerpo if c not in reglas}
    for a in terminales:
        delta[('q1', a, a)] = {('q1', '')}
    delta[('q1', '', '$')] = {('q2', '')}
    return AP(delta, 'q0', {'q2'})

# Los paréntesis balanceados: el AP del curso (q1 inicial y final, acepta ε)
PAREN = AP({
    ('q1', '', ''): {('q2', '$')},
    ('q2', '(', ''): {('q2', '(')},
    ('q2', ')', '('): {('q2', '')},
    ('q2', '', '$'): {('q3', '')},
}, 'q1', {'q1', 'q3'})

# wwᴿ sobre {0, 1}: el no determinismo adivina dónde está la mitad
PALINDROMO = AP({
    ('r0', '', ''): {('r1', '$')},
    ('r1', '0', ''): {('r1', '0')},
    ('r1', '1', ''): {('r1', '1')},
    ('r1', '', ''): {('r2', '')},
    ('r2', '0', '0'): {('r2', '')},
    ('r2', '1', '1'): {('r2', '')},
    ('r2', '', '$'): {('r3', '')},
}, 'r0', {'r3'})

def cadenas(alfabeto, largo_max):
    for n in range(largo_max + 1):
        for t in product(alfabeto, repeat=n):
            yield ''.join(t)

def balanceada(w):
    nivel = 0
    for c in w:
        nivel += 1 if c == '(' else -1
        if nivel < 0:
            return False
    return nivel == 0

if __name__ == '__main__':
    sys.stdout.reconfigure(encoding='utf-8')
    for q, resto, pila in PAREN.traza('(())()'):
        print(f'{q}  falta leer {resto or "ε":>7}  pila {pila or "(vacía)"}')
    G = de_gramatica({'S': ['(S)S', '']})
    malos = [w for w in cadenas('()', 8) if G.acepta(w) != balanceada(w) or PAREN.acepta(w) != balanceada(w)]
    print('cadenas donde los autómatas discrepan de balanceada():', malos)
    print('wwR:', [w for w in cadenas('01', 6) if PALINDROMO.acepta(w)][:10])
```

2. Corre `python c07_pila.py`.
3. Agrega al final del bloque `__main__` la línea `print(PAREN.acepta('())('), PAREN.acepta('(()'))` y vuelve a correr.

**Qué observar:** la traza imprime las 9 filas de la tabla de la sección, con la pila más alta (`(($`) en la cuarta fila, y la pila vacía al final. Las dos cadenas nuevas salen `False False`. La lista de discrepancias sale vacía: el AP escrito a mano y el que construye `de_gramatica` a partir de $S \to (S)S \mid \varepsilon$ coinciden con `balanceada` en las 511 cadenas de largo 8 o menos sobre `()`. En `wwR` salen `''`, `00`, `11`, `0000`, `0110`, `1001`, `1111`, `000000`, `001100` y `010010`: los palíndromos de largo par.

### Práctica (en la terminal): El mismo autómata con la biblioteca automata-lib

Vas a escribir el AP de los paréntesis con una biblioteca pública y comprobar que coincide con tu simulador. La biblioteca usa pilas con símbolo inicial: no permite sacar «de la nada», así que `$` ya está en la pila al empezar y las transiciones se escriben sobre el tope.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\activate
pip install automata-lib

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
pip install automata-lib
```

1. Guarda este programa como `c07_automata_lib.py`:

```
from automata.pda.npda import NPDA

from c07_pila import PAREN, cadenas

# transiciones[estado][símbolo leído][tope de la pila] = {(estado nuevo, símbolos que se meten)}
# el primer símbolo de la tupla queda en el tope; () es sacar sin meter
transiciones = {
    'q0': {
        '(': {'$': {('q0', ('(', '$'))}, '(': {('q0', ('(', '('))}},
        ')': {'(': {('q0', ())}},
        '': {'$': {('q1', ('$',))}},
    },
}
p = NPDA(states={'q0', 'q1'}, input_symbols={'(', ')'}, stack_symbols={'(', '$'},
         transitions=transiciones, initial_state='q0', initial_stack_symbol='$',
         final_states={'q1'}, acceptance_mode='final_state')

for w in ['', '(())()', '(()', '())(', '()()']:
    print(repr(w), p.accepts_input(w))

distintas = [w for w in cadenas('()', 10) if p.accepts_input(w) != PAREN.acepta(w)]
print('cadenas donde las dos implementaciones discrepan:', distintas)
```

2. Corre `python c07_automata_lib.py`.
3. Quita la transición `')'` (la que saca) y vuelve a correr: ¿qué lenguaje reconoce ahora?

**Qué observar:** las cinco cadenas salen `True`, `True`, `False`, `False`, `True`, en ese orden, y la lista de discrepancias sale vacía en las 2.047 cadenas de largo 10 o menos. Al quitar la transición que saca, el autómata solo acepta la cadena vacía: cualquier `(` se queda en la pila y cualquier `)` lo atasca. El poder de la máquina sale de las transiciones que **sacan**. Y dos implementaciones independientes de la definición del capítulo (la tuya, con pila vacía al empezar; automata-lib, con símbolo inicial) reconocen lo mismo.

## La equivalencia entre autómatas de pila y gramáticas

El resultado central del capítulo dice que las dos descripciones, la que genera (gramática) y la que reconoce (autómata), definen los mismos lenguajes.

**Teorema 7.2** (autómatas de pila y gramáticas libres de contexto reconocen lo mismo). Un lenguaje es libre de contexto si y solo si algún autómata de pila lo reconoce.

La demostración tiene dos mitades. La primera es una máquina que **adivina una derivación**: usa la pila para guardar lo que falta por derivar.

**Lema 7.3** (de la gramática al autómata). Si $L$ es generado por una gramática libre de contexto (*context-free grammar*, **GLC**, *CFG*) $G = (V, \Sigma, R, S)$, existe un AP que reconoce $L$.

**Demostración · [Lema 7.3](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#c7-glc-ap).** Construimos $P$ con tres estados: $q_0$ (inicial), $q_1$ y $q_2$ (final). La pila usa como alfabeto $V \cup \Sigma \cup \{ 0 \}$. Las transiciones son:

1. De $q_0$ a $q_1$: sin leer ni sacar, mete $S 0 $ (primero el fondo, luego $S$, que queda arriba).
2. En $q_1$, para cada regla $A \to \alpha$ de $R$: sin leer, saca $A$ y mete $\alpha$ (con su primer símbolo arriba).
3. En $q_1$, para cada terminal $a$: «$a, a \to \varepsilon$»: lee $a$ y saca la $a$ del tope.
4. De $q_1$ a $q_2$: sin leer, saca `$`.

Una regla que mete una cadena entera es una abreviatura: se ejecuta con estados intermedios que meten un símbolo a la vez.

*Invariante.* En $q_1$, después de haber leído el prefijo $u$ de la entrada, la pila contiene $\alpha 0 $ y $u\alpha$ es una **forma sentencial** (*sentential form*: lo que hay escrito en un instante de la derivación) de una derivación por la izquierda de $G$. Vale al entrar a $q_1$ ($u = \varepsilon$, $\alpha = S$). Si el tope es una variable $A$, la transición 2 la reemplaza por el cuerpo de una regla: es un paso de derivación por la izquierda y el invariante se conserva. Si el tope es un terminal $a$, solo la transición 3 puede continuar, y solo si la entrada tiene $a$; el prefijo leído pasa a $ua$ y el tope sale.

*($\Rightarrow$)* Si $w \in L(G)$, tiene una derivación por la izquierda $S \Rightarrow \cdots \Rightarrow w$. $P$ elige, en cada variable del tope, la regla de esa derivación, y compara cada terminal con la entrada. Al final, $u = w$ y $\alpha = \varepsilon$: queda `$`, y la transición 4 lleva a $q_2$ con la entrada consumida.

*($\Leftarrow$)* Si $P$ acepta $w$, en el instante en que saca `$` la pila era `$`, es decir $\alpha = \varepsilon$, y por el invariante $w = u$ es el final de una derivación por la izquierda. Entonces $w \in L(G)$. $\blacksquare$

∎

Con la gramática no ambigua $S \to (S)S \mid \varepsilon$, el AP reconoce `()` en 7 pasos. La pila va así, con el tope a la izquierda: `S$` → `(S)S$` → (lee `(`) `S)S$` → `)S$` → (lee `)`) `S$` → `$` → vacía. Cada variable que se expande es un paso de la derivación $S \Rightarrow (S)S \Rightarrow ()S \Rightarrow ()$.

*Diagrama: **De una gramática a un autómata de pila.** A la izquierda, la gramática $S \to (S)S \mid \varepsilon$. Al centro, el AP de tres estados: $q_0$ mete `S$`; $q_1$ tiene un lazo por cada regla («ε, S → (S)S» y «ε, S → ε») y uno por cada terminal («(, ( → ε» y «), ) → ε»); $q_2$ se alcanza al sacar `$`. A la derecha, la pila al reconocer `()`: `S$`, `(S)S$`, `S)S$`, `)S$`, `S$`, `$`, y vacía, en paralelo con la derivación $S \Rightarrow (S)S \Rightarrow ()S \Rightarrow ()$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-3))

La segunda mitad va al revés: dado un AP, una gramática. Hace falta una idea: mirar el AP no por instantes, sino por **tramos**. Un tramo que empieza en $p$ y termina en $q$ con la pila al mismo nivel con que empezó, sin tocar nunca lo que había debajo. Cada tramo será una variable.

**Lema 7.4** (del autómata a la gramática). Si un AP reconoce $L$, existe una GLC que genera $L$.

**Demostración · [Lema 7.4](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#c7-ap-glc).** **Preparación.** Cualquier AP se puede modificar, sin cambiar su lenguaje, para que (i) tenga un único estado final $q_a$; (ii) vacíe la pila antes de aceptar (con un lazo que saca todo hasta el fondo `$`); y (iii) cada transición meta un símbolo o saque uno, pero no ambas cosas ni ninguna (una transición que hace las dos se parte en dos con un estado intermedio, y una que no toca la pila se cambia por una que mete un símbolo y la siguiente lo saca).

**Las variables.** Para cada par de estados $p, q$, una variable $A_{pq}$, con la intención de que $A_{pq}$ genere exactamente las cadenas $x$ que llevan a $P$ de $p$ a $q$ con la pila igual al comienzo y al final y sin consultar lo de abajo. La variable inicial es $A_{q_0 q_a}$. Las reglas son:

- $A_{pp} \to \varepsilon$, para cada estado $p$.
- $A_{pq} \to A_{pr}\,A_{rq}$, para cada $p, q, r$.
- $A_{pq} \to a\,A_{rs}\,b$, para cada $p, q, r, s$, cada $t \in \Gamma$ y cada $a, b \in \Sigma_\varepsilon$ tales que $(r, t) \in \delta(p, a, \varepsilon)$ y $(q, \varepsilon) \in \delta(s, b, t)$.

La tercera regla dice: el primer paso mete $t$ y el último lo saca; lo de en medio es otro tramo de $r$ a $s$.

**Afirmación.** $A_{pq} \Rightarrow^* x$ si y solo si $x$ lleva $(p, \varepsilon)$ a $(q, \varepsilon)$ sin que la pila baje de su nivel inicial.

*($\Rightarrow$)* Inducción sobre el número de pasos de la derivación. Con 1 paso solo se aplica $A_{pp} \to \varepsilon$, y la cadena vacía lleva de $p$ a $p$. Con más pasos, la primera regla es una de las otras dos. Si es $A_{pq} \to A_{pr}A_{rq}$, por hipótesis $x = yz$ con $y$ llevando de $p$ a $r$ y $z$ de $r$ a $q$, y se pegan. Si es $A_{pq} \to aA_{rs}b$, $x = ayb$ con $y$ llevando de $r$ a $s$ sin bajar de su nivel; el primer paso mete $t$ y el último lo saca, y entre ambos $t$ no se toca.

*($\Leftarrow$)* Inducción sobre el número de pasos del AP. Con 0 pasos, $p = q$ y $x = \varepsilon$: se usa $A_{pp} \to \varepsilon$. Con más pasos, el primer paso mete un símbolo $t$ (el AP solo puede meter, porque la pila empieza al nivel mínimo). Hay dos casos. Si $t$ se saca antes del último paso, en algún estado $r'$, se parte el cálculo en dos tramos que llevan de $p$ a $r'$ y de $r'$ a $q$, y se usa $A_{pq} \to A_{pr'}A_{r'q}$ con la hipótesis en cada uno. Si $t$ se saca recién en el último paso, el cálculo es: meter $t$ (leyendo $a$, de $p$ a $r$), un tramo de $r$ a $s$ con $t$ intacto debajo, y sacar $t$ (leyendo $b$, de $s$ a $q$); se usa $A_{pq} \to aA_{rs}b$ con la hipótesis en el tramo del medio.

Como $P$ acepta $x$ exactamente cuando lleva $(q_0, \varepsilon)$ a $(q_a, \varepsilon)$, la gramática con inicial $A_{q_0q_a}$ genera $L(P)$. $\blacksquare$

∎

*Diagrama: **Las tres reglas de la construcción del AP a la GLC.** Tres filas, una por regla, con $p$, $r$, $s$ y $q$ como estados del AP. Fila 1: $A_{pp} \to \varepsilon$, un tramo vacío que empieza y termina en $p$. Fila 2: $A_{pq} \to A_{pr}A_{rq}$, dos tramos seguidos, partidos en el estado $r$ donde se saca el primer símbolo metido. Fila 3: $A_{pq} \to aA_{rs}b$, un primer paso que lee $a$ y mete $t$, un tramo de $r$ a $s$ que deja $t$ intacto debajo y un último paso que lee $b$ y saca $t$. Bajo la fila 3, el perfil de la pila: sube un nivel, se mantiene y baja al nivel inicial. Cada variable $A_{pq}$ es un tramo; la gramática no hace más que armar tramos grandes con tramos chicos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-7))

Las dos mitades prueban el teorema [Teorema 7.2](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#c7-equiv). Aquí la recursión de la gramática es la pila de la máquina, y por eso un **analizador sintáctico** (*parser*, el programa que descubre la estructura de un texto según una gramática) lleva una pila: los analizadores LL (*left-to-right, leftmost*: leen de izquierda a derecha y derivan por la izquierda) y LR (*left-to-right, rightmost*) de [Compiladores](https://aaramirez.github.io/compiladores/temario.html) son autómatas de pila hechos a la medida de una gramática. El algoritmo CYK (de Cocke, Younger y Kasami, el del capítulo 6) decide la pertenencia sin pila, en $O(n^3)$; el AP determinista de la sección siguiente lo hace en $O(n)$ cuando existe.

## Deterministas y no deterministas: aquí sí hay diferencia

En el capítulo 3 vimos que quitar el no determinismo de un autómata finito cuesta estados, pero no poder. Con pila es distinto.

Un **autómata de pila determinista** (*deterministic pushdown automaton*, **APD**, *DPDA*) es un AP que en cada configuración tiene a lo sumo una transición aplicable, contando las que no leen o no sacan nada: si hay una transición que lee $a$ y saca $b$, no puede haber otra que no lea (o no saque) en la misma situación. Los lenguajes que reconoce se llaman **libres de contexto deterministas** (*deterministic context-free languages*). Un APD nunca adivina: siempre sabe qué hacer.

Los paréntesis balanceados y $0^n1^n$ son deterministas. El AP del curso para $\text{PAREN}$ tiene una pequeña competencia (la transición que saca el fondo compite con las que leen), pero se quita recordando en el estado si en la pila solo queda el fondo. En cambio, el lenguaje de los palíndromos de largo par, $\{ww^R : w \in \{0,1\}^*\}$, tampoco es determinista (la demostración formal, que aquí no damos, está en Hopcroft, Motwani y Ullman), y la intuición se ve al leer: después de `01`, el siguiente `1` puede ser el primero de la segunda mitad (la cadena `0110`) o la continuación de la primera (la cadena `011110`). El AP no puede saberlo sin ver el resto, así que **adivina** dónde está la mitad. Un APD tendría que decidirlo por regla, y para cada regla hay una cadena que la contradice.

**Teorema 7.5** (el no determinismo aumenta el poder del AP). Todo lenguaje reconocido por un APD es libre de contexto, pero hay lenguajes libres de contexto que ningún APD reconoce: por ejemplo $L_1 = \{a^ib^jc^k : i = j \text{ o } j = k\}$, que demostramos abajo. (También lo es $\{ww^R\}$, pero esa demostración no se incluye aquí: está en Hopcroft, Motwani y Ullman.)

La demostración se apoya en dos resultados. El primero, de Schützenberger (1963): **los lenguajes deterministas se cierran bajo complemento**, porque en un APD se puede completar la función de transición y, al final, invertir cuáles estados son finales. El segundo, que el lenguaje $M = \{a^ib^jc^k : i \ne j \text{ y } j \ne k\}$ no es libre de contexto, que se demuestra con el lema de Ogden (una versión del lema de bombeo de la sección 4 que marca posiciones; está en el libro de Hopcroft, Motwani y Ullman). Con eso: $L_1 = \{a^ib^jc^k : i = j \text{ o } j = k\}$ es libre de contexto, pues es la unión de dos lenguajes libres de contexto. Si fuera determinista, su complemento sería libre de contexto, y su intersección con el regular $a^*b^*c^*$ también (cierre de la sección 5): esa intersección es $M$. Contradicción. Luego $L_1$ es libre de contexto y no es determinista.

Significa que existen dos clases: los **libres de contexto** (los que reconoce un AP, sin más) y los **deterministas**, estrictamente dentro. La segunda es la que usan los lenguajes de programación. Donald Knuth demostró en 1965 que las gramáticas **LR(k)** generan exactamente los lenguajes deterministas, y por eso los compiladores usan analizadores que avanzan sin retroceder y en tiempo lineal, y los diseñadores evitan la ambigüedad y ordenan la sintaxis. Y hay un resultado muy difícil: la equivalencia de dos APD es decidible (Géraud Sénizergues, 1997, premio Gödel 2002), mientras que la de dos AP no deterministas, como veremos, no lo es.

## El lema de bombeo para lenguajes libres de contexto: aⁿbⁿcⁿ

En el capítulo 5 usamos el lema de bombeo para demostrar que un lenguaje no es regular. Hay uno para los libres de contexto, con una diferencia: la cadena se parte en cinco trozos, y se bombean **dos** a la vez.

> **Imagínalo así.** En una gramática, la cadena que es muy larga tiene que repetir alguna variable en su árbol, como un camino largo en un mapa de pocas ciudades tiene que pasar dos veces por alguna. El pedazo de árbol entre las dos visitas puede repetirse una vez más, o ninguna, y la cadena resultante sigue en el lenguaje. En la cadena se repiten **dos** trozos, uno a cada lado.

**Teorema 7.6** (lema de bombeo para lenguajes libres de contexto (Bar-Hillel, Perles y Shamir, 1961)). Si $A$ es un lenguaje libre de contexto, existe un $p \ge 1$ (la **longitud de bombeo**, *pumping length*) tal que toda cadena $s \in A$ con $|s| \ge p$ se puede escribir como $s = uvxyz$ con:

1. $uv^ixy^iz \in A$ para todo $i \ge 0$,
2. $|vy| > 0$,
3. $|vxy| \le p$.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#c7-bombeo).** Sea $G$ una gramática de $A$. Sea $b \ge 2$ el largo máximo del cuerpo de una regla y sea $p = b^{|V|+1}$.

Tomemos $s \in A$ con $|s| \ge p$ y, de entre todos los árboles de derivación de $s$, uno $\tau$ con el menor número de nodos. Un árbol donde cada nodo tiene a lo más $b$ hijos y altura $h$ tiene a lo más $b^h$ hojas. Como $\tau$ tiene al menos $p = b^{|V|+1}$ hojas, su altura es al menos $|V| + 1$. Elegimos desde ahora un camino **más largo** de $\tau$ (de la raíz a una hoja, con el mayor número posible de aristas): tiene al menos $|V| + 1$ variables. En ese camino, entre las últimas $|V| + 1$ variables hay una repetida; llamémosla $R$ y sean $\tau_1$ el subárbol de la aparición superior de $R$ y $\tau_2$ el de la inferior, dentro de $\tau_1$.

El subárbol $\tau_2$ genera una subcadena $x$; $\tau_1$ genera $vxy$, con $v$ y $y$ lo que $\tau_1$ genera a los lados de $\tau_2$; y $s = uvxyz$ con $u$ y $z$ lo que queda afuera de $\tau_1$.

1. **Bombeo.** Reemplazar $\tau_2$ por una copia de $\tau_1$ da un árbol válido para $uv^2xy^2z$, y repetir lo mismo $i - 1$ veces da $uv^ixy^iz$. Reemplazar $\tau_1$ por $\tau_2$ da $uxz$ ($i = 0$). Todos son árboles de $G$, así que las cadenas están en $A$.
2. **$|vy| > 0$.** Si $v = y = \varepsilon$, cambiar $\tau_1$ por $\tau_2$ daría un árbol de la misma cadena $s$ con menos nodos que $\tau$, contra la minimalidad.
3. **$|vxy| \le p$.** La aparición superior de $R$ está entre las últimas $|V| + 1$ variables del camino elegido, así que $\tau_1$ tiene altura a lo más $|V| + 1$ (un camino más largo dentro de $\tau_1$ alargaría el elegido) y a lo más $b^{|V|+1} = p$ hojas. $\blacksquare$

∎

*Diagrama: **Cómo sale la partición uvxyz.** Un árbol de derivación con la variable $R$ repetida en un camino: la aparición alta abarca $vxy$ y la baja, solo $x$. Debajo, la cadena en cinco trozos y, a la derecha, lo que sale al repetir $v$ y $y$ juntos: $uxz$ ($i = 0$), la original y $uv^2xy^2z$ ($i = 2$).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-4))

Como en el caso regular, se usa como juego: tú afirmas «$A$ es libre de contexto con longitud $p$», el adversario nombra $p$, tú eliges una cadena $s$ de largo al menos $p$, el adversario la parte en $uvxyz$ cumpliendo 2 y 3, y tú ganas si encuentras un $i$ con $uv^ixy^iz \notin A$.

**Ejemplo 7.7** (aⁿbⁿcⁿ no es libre de contexto). Supongamos que $\text{ABC} = \{a^nb^nc^n : n \ge 0\}$ es libre de contexto, con longitud de bombeo $p$. Tomamos $s = a^pb^pc^p$, de largo $3p \ge p$. Como $|vxy| \le p$, la parte $vxy$ no puede tocar a la vez una $a$ y una $c$: entre las últimas $a$ y las primeras $c$ hay $p$ letras $b$. Dos casos:

- $vxy$ no tiene ninguna $c$. Entonces $v$ e $y$ solo tienen $a$ o $b$, y como $|vy| > 0$, la cadena $uv^2xy^2z$ tiene más $a$ o más $b$ que antes, pero exactamente $p$ letras $c$: los tres conteos dejan de coincidir.
- $vxy$ no tiene ninguna $a$. El argumento es simétrico: sube la cuenta de $b$ o de $c$, pero no la de $a$.

En ambos casos $uv^2xy^2z \notin \text{ABC}$, contra el lema. Luego $\text{ABC}$ no es libre de contexto. $\blacksquare$

Es el lenguaje que marca el escalón: un AP puede comparar el número de $a$ con el de $b$ vaciando la pila, pero al hacerlo la pierde, y ya no puede compararla con las $c$. Dos pilas harían falta, y dos pilas, como veremos al final, ya son una máquina de Turing. En el capítulo 8 la máquina que sí lo reconoce está programada paso a paso.

El lema vale también para $\{ww : w \in \{a,b\}^*\}$: con $s = a^pb^pa^pb^p$, toda partición con $|vxy| \le p$ cae en alguna mitad de $s$ o en la frontera entre mitades, y bombearla desalinea las dos copias (el ejercicio 3 lo pide completo). Copiar es difícil para una pila, que entrega los símbolos al revés; comparar con el reverso, $ww^R$, es fácil.

> **Laboratorio interactivo: La jerarquía de Chomsky interactiva: ubica cada lenguaje en su escalón y mira el contraejemplo del escalón de abajo**
>
> Elige un lenguaje del curso y mueve la longitud de bombeo $p$. La escalera de arriba enciende el escalón al que pertenece. Para los que no caben en el escalón de abajo, el laboratorio construye la cadena que usarías en el juego del bombeo y prueba **todas** las particiones permitidas: te cuenta cuántas hay y en cuántas el bombeo saca la cadena del lenguaje.
>
> Los cinco escalones, de menos a más poderoso: regulares, libres de contexto deterministas, libres de contexto, sensibles al contexto y recursivamente enumerables. El escalón punteado es el de abajo, el que el juego del bombeo intenta engañar. Rojo: los trozos v e y que se repiten; ámbar: x. Para wwᴿ y para PAREN el juego se juega contra los regulares; para aⁿbⁿcⁿ y ww, contra los libres de contexto.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-lab-2

## Propiedades de cierre y lo que no se puede decidir

**Definición 7.8** (propiedades de cierre de los lenguajes libres de contexto). Si $A$ y $B$ son libres de contexto, también lo son $A \cup B$, $AB$ (concatenación), $A^*$, $A^R$ y $A \cap R$ para todo lenguaje regular $R$. No lo son, en general, $A \cap B$ ni el complemento $\overline{A}$.

Las tres primeras salen de las gramáticas, con símbolos iniciales $S_A$ y $S_B$ y variables distintas: para la unión, $S \to S_A \mid S_B$; para la concatenación, $S \to S_AS_B$; para la estrella, $S \to S_AS \mid \varepsilon$. El reverso se obtiene invirtiendo el cuerpo de cada regla. La intersección con un regular es la construcción producto del capítulo 2: se corre el AP y el autómata finito determinista (**AFD**, *DFA*) a la vez, con estados $(q, r)$ y la misma pila; acepta si ambos aceptan.

La falla de la intersección se ve con aⁿbⁿcⁿ otra vez. Los lenguajes $L_1 = \{a^nb^nc^m : n, m \ge 0\}$ y $L_2 = \{a^mb^nc^n : n, m \ge 0\}$ son libres de contexto (una pila para comparar las dos primeras letras, y un conteo ignorado para las demás; y a la inversa), pero $L_1 \cap L_2 = \text{ABC}$ no lo es. Y el complemento no puede cerrar: si $\overline{A}$ fuera siempre libre de contexto, $A \cap B = \overline{\overline{A} \cup \overline{B}}$ también lo sería, por las leyes de De Morgan.

Lo que **sí** se decide, en cambio, depende de la pregunta. Son decidibles:

- **$A_{\text{GLC}}$**: dada una gramática $G$ y una cadena $w$, ¿$w \in L(G)$? Es el algoritmo CYK del capítulo 6, en $O(n^3)$.
- **$E_{\text{GLC}}$**: ¿es vacío $L(G)$? Se marcan las variables que generan alguna cadena de terminales: primero las que tienen una regla solo con terminales, luego las que tienen una regla cuyos símbolos están todos marcados o son terminales, hasta que nada cambia. $L(G) = \emptyset$ si y solo si $S$ no quedó marcada. Cada ronda marca una variable más, así que se hacen a lo más $|V|$ rondas.

Y **no** son decidibles: si una GLC es ambigua (el capítulo 10 lo demuestra con el **problema de correspondencia de Post**, *Post correspondence problem*, **PCP**); si dos GLC tienen alguna cadena en común (la intersección no vacía, que el capítulo 10 deja como ejercicio); si dos GLC generan el mismo lenguaje ($EQ_{\text{GLC}}$, cuya prueba el capítulo 10 bosqueja); y si una GLC genera todas las cadenas ($\text{TODAS}_{\text{GLC}}$), que también es indecidible (ver Sipser). El contraste con el capítulo 5 es el del curso: para los autómatas finitos las tres preguntas (vacío, universalidad y equivalencia) tienen algoritmo; con una sola pila, la universalidad y la equivalencia ya no lo tienen, y solo el vacío sigue decidible.

> **En la práctica.** **La pila está en todas partes.** Verificar que un archivo JSON (*JavaScript Object Notation*) o XML (*Extensible Markup Language*) esté bien anidado es el AP de los paréntesis con más tipos de paréntesis: una pila de etiquetas abiertas. La pila de llamadas de un programa guarda un marco por cada función activa, y el «desbordamiento de pila» (*stack overflow*) es una pila con límite. Las máquinas virtuales como la de Java ejecutan expresiones con una pila de operandos. El analizador sintáctico de un compilador, como los que generan `yacc`, `bison` o ANTLR (*ANother Tool for Language Recognition*), es un autómata de pila a partir de una gramática; el analizador léxico de Python lleva una pila de sangrías para saber cuándo un bloque termina.

## La jerarquía de Chomsky completa: autómatas linealmente acotados y lenguajes sensibles al contexto

En 1956 Chomsky clasificó las gramáticas por el tipo de regla que usan. Con el resto del curso ya tenemos tres de los cuatro escalones; falta el segundo, el que ocupa aⁿbⁿcⁿ.

| Tipo | Reglas permitidas | Lenguajes | Máquina | Dónde |
|---|---|---|---|---|
| 3 | $A \to aB$, $A \to a$, $A \to \varepsilon$ | regulares | autómata finito | capítulos 2 a 5 |
| 2 | $A \to \alpha$, con $\alpha$ cualquier cadena | libres de contexto | autómata de pila | capítulos 6 y 7 |
| 1 | $\alpha A \beta \to \alpha \gamma \beta$, con $\gamma \ne \varepsilon$ | sensibles al contexto | autómata linealmente acotado | este capítulo |
| 0 | $\alpha \to \beta$, sin restricción | recursivamente enumerables | máquina de Turing | capítulos 8 y 9 |

Una gramática de tipo 1 (**sensible al contexto**, *context-sensitive*) solo puede reemplazar una variable si está rodeada del contexto correcto, y nunca acorta la forma sentencial. Esto último permite una variante equivalente: reglas $\alpha \to \beta$ con $|\alpha| \le |\beta|$ (**no contrayentes**, *noncontracting*). Con ella, aⁿbⁿcⁿ para $n \ge 1$ se genera con siete producciones:

$$
S \to aSBC \mid aBC, \quad CB \to BC, \quad aB \to ab, \quad bB \to bb, \quad bC \to bc, \quad cC \to cc. \quad \text{(ABC)}\tag{7.1}
$$

Primero se genera $a^nB^nC^n$; la regla $CB \to BC$ ordena las $B$ antes que las $C$; y luego cada $B$ y cada $C$ se vuelve minúscula si ya tiene a su izquierda una letra de su misma clase o la anterior. Por ejemplo, $aabbcc$ sale así: $S \Rightarrow aSBC \Rightarrow aaBCBC \Rightarrow aaBBCC \Rightarrow aabBCC \Rightarrow aabbCC \Rightarrow aabbcC \Rightarrow aabbcc$. Una búsqueda exhaustiva de todas las formas sentenciales de largo a lo más 9 solo produce `abc`, `aabbcc` y `aaabbbccc`.

La máquina correspondiente es el **autómata linealmente acotado** (*linear bounded automaton*, **ALA**, *LBA*), de John Myhill (1960) y Peter Landweber (1963), con la formulación de Sige-Yuki Kuroda (1964): una máquina de Turing cuya cinta tiene exactamente el largo de la entrada, con marcas en los extremos que no puede cruzar. El ALA tiene memoria proporcional a la entrada, y puede leerla y reescribirla varias veces. Para aⁿbⁿcⁿ basta tachar una letra de cada clase por pasada, que es la máquina del capítulo 8 sin usar un solo cuadro más allá de la entrada.

Lo que sabemos del escalón:

- **Decidible, pero caro.** Dada una gramática sensible al contexto y una cadena, decidir si pertenece es decidible, pues solo hay un número finito de formas sentenciales de largo a lo más $|w|$; se hace en espacio lineal, y hay lenguajes sensibles al contexto cuya pertenencia es **PSPACE-completa** (*polynomial space*: los problemas que se resuelven con memoria polinomial; capítulo 13).
- **Cierra bajo complemento.** Neil Immerman y Róbert Szelepcsényi lo demostraron cada uno en 1987, y fue una sorpresa: se creía que no. Es el mismo resultado que da $\text{NL} = \text{coNL}$ en el capítulo 13 (NL, *nondeterministic logarithmic space*, es el espacio logarítmico no determinista; coNL, el de sus complementos).
- **Sigue abierto el primer problema de los ALA:** si los deterministas reconocen los mismos lenguajes que los no deterministas, planteado por Kuroda en 1964.
- **El vacío es indecidible**, a diferencia de los libres de contexto: es la primera propiedad que se pierde al subir.

Y arriba, el tipo 0. Las gramáticas sin restricción generan exactamente los lenguajes que una máquina de Turing **reconoce** (sin exigir que se detenga con «no»): son los **recursivamente enumerables** (*recursively enumerable*), del capítulo 9. Hay más lenguajes allá arriba, y hay lenguajes que no están ni siquiera en el tipo 0: el contable del capítulo 1 es el pretexto, y el complemento de $A_{\text{MT}}$, la prueba.

*Diagrama: **La jerarquía de Chomsky con los lenguajes del curso.** Cuatro óvalos concéntricos: regulares ($\text{DIV3}$); libres de contexto ($\text{PAREN}$, $0^n1^n$ y $ww^R$, con los dos primeros además en una franja «deterministas»); sensibles al contexto ($\text{ABC}$ y $ww$); recursivamente enumerables ($A_{\text{MT}}$). Fuera de todo, el complemento de $A_{\text{MT}}$. En cada borde, el argumento que separa un escalón del de adentro: los dos bombeos y la diagonalización del capítulo 9.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-5))

Queda una cuenta pendiente: la promesa del patrón del capítulo, que **dos pilas** bastan para una máquina de Turing. Una cinta infinita en ambas direcciones se corta en el cabezal en dos mitades: lo que está a su izquierda, que se apila con lo más cercano arriba, y lo que está en la celda y a su derecha, apilado igual. Mover el cabezal a la derecha es sacar un símbolo de la pila derecha y meterlo en la izquierda; escribir es cambiar el tope de la derecha. Una máquina de Turing es, entonces, un autómata finito con **dos pilas**. La pila agrega memoria que solo se lee en orden inverso, y la segunda permite recorrerla en ambos sentidos.

*Diagrama: **Dos pilas son una cinta.** Arriba, una cinta con el contenido `X Y a b b c` y el cabezal sobre la `a`. Debajo, la misma cinta partida en dos pilas enfrentadas: la izquierda con `Y` en el tope y `X` abajo, la derecha con `a` en el tope y `b b c` debajo. Entre ellas, el control finito, con flechas: mover a la derecha saca `a` de la pila derecha y la mete en la izquierda; mover a la izquierda es el movimiento inverso.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#07-diagrama-6))

## Ejercicios

**Ejercicio 7.1** ★☆☆. Escribe la gramática y el AP que salen de la construcción del lema [Lema 7.3](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html#c7-glc-ap) para $S \to 0S1 \mid \varepsilon$, y la secuencia de pilas para la cadena `0011`.

**Pista.** Una transición por regla en $q_1$, dos por terminales, una de salida.

**Solución.** En $q_1$: «$\varepsilon, S \to 0S1$», «$\varepsilon, S \to \varepsilon$», «$0, 0 \to \varepsilon$» y «$1, 1 \to \varepsilon$». Pilas: `S$` → `0S1$` → (lee 0) `S1$` → `0S1 1$` → (lee 0) `S11$` → `11$` → (lee 1) `1$` → (lee 1) `$` → vacía, y acepta.

**Ejercicio 7.2** ★★☆. Demuestra que $\{a^nb^m : n \ne m\}$ es libre de contexto, dando una gramática.

**Pista.** Si $n \ne m$, o hay más $a$ o hay más $b$. Une dos lenguajes.

**Solución.** $S \to S_1 \mid S_2$, con $S_1 \to aS_1b \mid aS_1 \mid a$ (más $a$ que $b$) y $S_2 \to aS_2b \mid S_2b \mid b$ (más $b$ que $a$). Cada cadena de $L(S_1)$ es $a^{n}b^{m}$ con $n > m$, y recíprocamente toda cadena así se obtiene aplicando $m$ veces la primera regla, $n - m - 1$ veces la segunda y una vez la tercera ($S_1 \to a$).

**Ejercicio 7.3** ★★☆. Demuestra con el lema de bombeo que $\{ww : w \in \{a, b\}^*\}$ no es libre de contexto.

**Pista.** Toma $s = a^pb^pa^pb^p$. Mira dónde puede caer $vxy$, que mide a lo más $p$: ¿en la primera mitad, en la segunda o a caballo?

**Solución.** Si $\{ww\}$ fuera libre de contexto, su intersección con el regular $a^*b^*a^*b^*$ también (cierre de la sección 5), y esa intersección es $\{a^ib^ja^ib^j\}$. Tomamos $s = a^pb^pa^pb^p$, de cuatro bloques con exponentes $(i, j, k, l)$ y la condición $i = k$, $j = l$. Como $|vxy| \le p$, la parte $vxy$ toca a lo más dos bloques seguidos. Si $v$ o $y$ contienen dos letras distintas, $uv^2xy^2z$ ya no tiene la forma $a^*b^*a^*b^*$ y queda fuera. Si no, bombear con $i = 2$ aumenta los exponentes de uno o de dos bloques **contiguos** y deja los demás: los bloques 1 y 3 (o 2 y 4) no son contiguos, así que alguno de los pares queda con un solo extremo aumentado y la igualdad se rompe. Contradicción.

**Ejercicio 7.4** ★★★. Demuestra que $\{a^{2^n} : n \ge 0\}$ no es libre de contexto.

**Pista.** Toma $s = a^{2^k}$ con $2^k \ge p$ y bombea una vez ($i = 2$): ¿entre qué potencias de 2 queda el largo?

**Solución.** Sea $s = a^{2^k}$ con $2^k > p$. Si $s = uvxyz$ con $0 < |vy| \le |vxy| \le p$, entonces $uv^2xy^2z$ tiene largo $2^k + |vy|$, con $2^k < 2^k + |vy| \le 2^k + p < 2^k + 2^k = 2^{k+1}$. Ese largo queda estrictamente entre dos potencias de 2 consecutivas, así que no es una potencia de 2 y la cadena no está en el lenguaje.

## La idea clave

Un autómata de pila es un autómata finito con una pila, y reconoce exactamente los lenguajes libres de contexto: la gramática y la máquina son la misma idea, la recursión, escrita de dos maneras. La pila permite contar un anidamiento, pero solo una vez: aⁿbⁿcⁿ y $ww$ quedan fuera, y el lema de bombeo se demuestra con un árbol de derivación que repite una variable. A diferencia del caso finito, aquí el no determinismo da poder: $\{a^ib^jc^k : i = j \text{ o } j = k\}$ lo necesita (y, con una prueba más larga, también $ww^R$). El escalón siguiente, los autómatas linealmente acotados, reconoce aⁿbⁿcⁿ y los sensibles al contexto; y el último, la máquina de Turing, se obtiene sin más que agregar una segunda pila: ese es el tema del [capítulo 8](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html).

## Pruébate

### Pruébate

- **¿Qué lee, qué saca y qué mete la transición «$a, b \to c$»?**
  Respuesta: Lee $a$ de la entrada, saca $b$ del tope de la pila y mete $c$. Si alguno es $\varepsilon$, esa parte no se hace.
- **¿Cómo acepta el AP que sale de una gramática?**
  Respuesta: Mete `S$`, expande la variable del tope con cada regla, compara cada terminal con la entrada y, cuando el tope es `$` y la entrada se agotó, pasa al estado final.
- **¿Por qué $ww^R$ parece necesitar no determinismo?**
  Respuesta: Porque el autómata no puede saber dónde está la mitad de la cadena sin ver el resto, así que tiene que adivinar y probar todas las posibilidades. Es la intuición; la prueba que damos en el capítulo es la de $\{a^ib^jc^k : i = j \text{ o } j = k\}$.
- **¿Por qué la parte $vxy$ del lema de bombeo mide a lo más $p$?**
  Respuesta: Porque la aparición superior de la variable repetida está entre las últimas $|V|+1$ del camino más largo, así que su subárbol tiene altura acotada y pocas hojas.
- **¿Qué cierre falla en los libres de contexto y cuál es el contraejemplo?**
  Respuesta: La intersección y el complemento: $\{a^nb^nc^m\} \cap \{a^mb^nc^n\} = \text{ABC}$, que no es libre de contexto.
- **¿Qué máquina reconoce los lenguajes sensibles al contexto?**
  Respuesta: El autómata linealmente acotado: una máquina de Turing cuya cinta mide lo mismo que la entrada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los lenguajes de un contador (*one-counter languages*) y dónde caen entre los regulares y los libres de contexto?
   Pista: busca «one-counter automata languages context-free».
2. ¿Qué es el teorema de Chomsky-Schützenberger y cómo une las gramáticas con los lenguajes de Dyck, los paréntesis?
   Pista: busca «Chomsky–Schützenberger representation theorem Dyck».
3. ¿Cómo funciona un analizador LR(1) y por qué es un autómata de pila determinista?
   Pista: busca «LR parser shift reduce stack automaton».
4. ¿Qué son los autómatas de pila visible (*visibly pushdown*) y por qué sirven para verificar XML?
   Pista: busca «visibly pushdown languages Alur Madhusudan».
5. ¿Qué relación hay entre el primer problema de los ALA y la igualdad de las clases de espacio $\text{DSPACE}(n)$ y $\text{NSPACE}(n)$?
   Pista: busca «LBA problem DSPACE(n) NSPACE(n) context-sensitive deterministic».

## Para saber más

### Para saber más

- [Autómata con pila](https://es.wikipedia.org/wiki/Aut%C3%B3mata_con_pila) · el concepto con ejemplos, en castellano
- [Jerarquía de Chomsky](https://es.wikipedia.org/wiki/Jerarqu%C3%ADa_de_Chomsky) · los cuatro tipos con sus máquinas, en castellano
- [Pushdown automaton](https://en.wikipedia.org/wiki/Pushdown_automaton) · la definición formal y las variantes, en inglés
- [Chomsky hierarchy](https://en.wikipedia.org/wiki/Chomsky_hierarchy) · la jerarquía con ejemplos de lenguajes de cada nivel, en inglés
- [Documentación de automata-lib](https://automata.readthedocs.io) · la biblioteca de la práctica, con autómatas finitos, de pila y máquinas de Turing, en inglés
- [Jeff Erickson, apuntes de modelos de computación](https://jeffe.cs.illinois.edu/teaching/algorithms/) · notas con la prueba del lema de bombeo y de los autómatas de pila, en inglés

---

# Máquinas de Turing y la tesis de Church-Turing

*En 1936, un joven matemático de Cambridge quiso decir con precisión qué es calcular, y para eso imaginó a una persona con un lápiz, una tira de papel y poca memoria. De ese experimento salió la máquina más importante de la computación: una cinta, un cabezal y una tabla de reglas. No es un diseño para construir sino una definición, tan simple que se puede razonar sobre ella y tan poderosa que todo programa cabe adentro. Este capítulo la define, la programa, la hace simular a otra máquina y examina la tesis que dice que no existe nada más fuerte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo de Turing (1936): una persona que calcula con lápiz y papel

Hasta 1936 «calcular» era una palabra sin definición matemática. Las matemáticas tenían métodos, algoritmos como el de Euclides, pero nadie había dicho qué quiere decir que **cualquier** método exista. Sin eso no se podía demostrar que algo no tiene método, que es justo lo que pedía el *Entscheidungsproblem* del capítulo 1. Alan Turing lo resolvió en el artículo *On Computable Numbers, with an Application to the Entscheidungsproblem*, escrito en 1936 y publicado entre 1936 y 1937: en vez de adivinar una fórmula, **observó a quien calcula**.

> **Imagínalo así.** Piensa en una persona sumando a mano, con una hoja cuadriculada, un lápiz y una goma. Mira un cuadrito, escribe o borra un símbolo y, según lo que ve y lo que «tiene en mente» («estoy llevando una»), pasa a otro. Turing notó que todo eso se puede **limitar** sin perder nada: los símbolos son finitos, lo que mira a la vez es finito, sus estados mentales son finitos, y la hoja se puede cortar en renglones y pegar en una tira. Queda una **cinta** de celdas, un **cabezal** que lee y escribe una celda y un **control** con estados finitos. Lo único ilimitado es la cinta.

Eso es una **máquina de Turing** (*Turing machine*, **MT**, *TM*). Cada paso consulta una tabla con dos datos, el estado y el símbolo bajo el cabezal, y hace tres cosas: escribe un símbolo en esa celda, mueve el cabezal una celda a la izquierda o a la derecha, y cambia de estado. Comparada con un autómata finito, tiene dos ventajas: puede **escribir**, y puede **volver** sobre lo ya leído. Comparada con un autómata de pila, ve cualquier símbolo, a cambio de caminar hasta él.

*Diagrama: **El modelo de Turing.** Arriba, la cinta, una fila de celdas con `X a Y b Z c ⊔ ⊔ …` (la cinta de `aabbcc` tras la primera marca de cada letra), que sigue a la derecha sin fin. Debajo, el cabezal como un triángulo apuntando a la segunda `b`, unido por una línea a la caja «control finito» con el estado actual $q_3$. A la derecha, la tabla de reglas con una fila resaltada: «en $q_3$, leyendo $b$: escribe $b$, mueve a la izquierda, pasa a $q_3$». A la izquierda, la correspondencia con la persona de la analogía: la hoja es la cinta, la mirada es el cabezal y el estado mental es el estado.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-diagrama-1))

## Definición formal y configuraciones

**Definición 8.1** (máquina de Turing). Una máquina de Turing (determinista, de una cinta) es una séptupla $M = (Q, \Sigma, \Gamma, \delta, q_0, q_{\text{acepta}}, q_{\text{rechaza}})$ donde:

1. $Q$ es un conjunto finito de **estados**;
2. $\Sigma$ es el **alfabeto de entrada**, que no contiene el **blanco** $\sqcup$;
3. $\Gamma$ es el **alfabeto de la cinta**, con $\sqcup \in \Gamma$ y $\Sigma \subseteq \Gamma$;
4. $\delta : Q \times \Gamma \to Q \times \Gamma \times \{\text{I}, \text{D}\}$ es la **función de transición**, y se escribe $\delta(q, a) = (r, b, \text{I}|\text{D})$: en el estado $q$, leyendo $a$, escribe $b$, mueve a la izquierda (I) o a la derecha (D) y pasa a $r$;
5. $q_0 \in Q$ es el estado inicial; $q_{\text{acepta}} \ne q_{\text{rechaza}}$ son los estados de parada.

La cinta empieza con la entrada $w$ en las primeras celdas y blancos en el resto, el cabezal sobre la primera celda y la máquina en $q_0$. Cuando la máquina entra en $q_{\text{acepta}}$ o en $q_{\text{rechaza}}$ se detiene y no hay más transiciones. En el código, los estados de parada se llaman `qa` y `qr`, y el blanco se escribe `_`, porque `⊔` es incómodo de teclear. La cinta se extiende solo hacia la derecha, como en Sipser: en la primera celda, ir a la izquierda es quedarse.

**Definición 8.2** (configuración). Una **configuración** (*configuration*) es una foto de la máquina: lo que hay en la cinta, la posición del cabezal y el estado. Se escribe $u\,q\,v$: la cinta tiene $uv$ (y blancos después), el estado es $q$ y el cabezal está sobre el primer símbolo de $v$. La configuración **inicial** con entrada $w$ es $q_0 w$. La configuración $C_1$ **produce** $C_2$ si $C_2$ se obtiene de $C_1$ con un paso de $\delta$; **acepta** si su estado es $q_{\text{acepta}}$ y **rechaza** si es $q_{\text{rechaza}}$.

La máquina **acepta** $w$ si, partiendo de $q_0w$, llega a una configuración que acepta. Si llega a una que rechaza, la **rechaza**. Y hay una tercera posibilidad que no existe en los autómatas finitos ni de pila: puede **no detenerse nunca**, y entonces entra en un bucle (*loop*). El lenguaje de $M$, $L(M)$, son las cadenas que acepta. Un lenguaje es **reconocible** (*Turing-recognizable*) si alguna MT lo reconoce, y **decidible** (*decidable*) si alguna MT lo reconoce y además se detiene con toda entrada. La diferencia entre las dos palabras es el tema del capítulo 9.

**Convención de pasos del curso.** Un **paso** es una transición de la tabla, incluida la que entra a $q_{\text{acepta}}$ o a $q_{\text{rechaza}}$. Si en la tabla no hay una regla para la pareja actual, la máquina rechaza en ese momento, sin gastar un paso más. Así, las cifras de los ejemplos de abajo son las que da el programa de la práctica.

Un ejemplo mínimo: la máquina que hace lo mismo que el autómata finito determinista (**AFD**, *DFA*) de $\text{DIV3}$ del capítulo 2. Lee a la derecha sin escribir nada nuevo, sus estados $q_0, q_1, q_2$ son el resto, $\delta(q_r, b) = (q_{(2r+b) \bmod 3}, b, \text{D})$, y al ver el blanco acepta desde $q_0$ y rechaza desde $q_1$ o $q_2$. Con `1001` (9):

$$
q_0\,1001 \vdash 1\,q_1\,001 \vdash 10\,q_2\,01 \vdash 100\,q_1\,1 \vdash 1001\,q_0\,\sqcup \vdash 1001\sqcup\, q_{\text{acepta}}\tag{8.1}
$$

cinco pasos, con los mismos estados $q_0\,q_1\,q_2\,q_1\,q_0$ del capítulo 2. Con `1101` (13) rechaza en 5 pasos. Como nunca escribe algo nuevo ni vuelve atrás, esta MT muestra que **todo AFD es una máquina de Turing**.

## Programar una máquina de Turing: aⁿbⁿcⁿ

El lenguaje $\text{ABC} = \{a^nb^nc^n : n \ge 0\}$ es el que ninguna pila puede reconocer (capítulo 7). Con una cinta es fácil, si se piensa como una persona con lápiz. **La idea**: tachar una $a$, una $b$ y una $c$ por vuelta, y volver al principio; si se acaban las tres a la vez, aceptar. Para «tachar» se usan marcas: $X$ para una $a$ ya contada, $Y$ para una $b$, $Z$ para una $c$.

Cada vuelta: $q_0$ cambia la primera $a$ por $X$; $q_1$ salta las $a$ y las $Y$ hasta una $b$, que cambia por $Y$; $q_2$ salta las $b$ y las $Z$ hasta una $c$, que cambia por $Z$; $q_3$ vuelve a la izquierda hasta la $X$ y regresa a $q_0$. Cuando $q_0$ ve una $Y$ en vez de una $a$, $q_4$ comprueba que solo queden $Y$ y $Z$ y acepta al llegar al blanco. Si falta una letra, no hay regla y rechaza.

La tabla completa tiene 17 reglas (lo que no aparece va a $q_{\text{rechaza}}$):

| Estado | Lee | Escribe | Mueve | Pasa a |
|---|---|---|---|---|
| $q_0$ | $a$ | $X$ | D | $q_1$ |
| $q_0$ | $Y$ | $Y$ | D | $q_4$ |
| $q_0$ | $\sqcup$ | $\sqcup$ | D | `qa` |
| $q_1$ | $a$, $Y$ | igual | D | $q_1$ |
| $q_1$ | $b$ | $Y$ | D | $q_2$ |
| $q_2$ | $b$, $Z$ | igual | D | $q_2$ |
| $q_2$ | $c$ | $Z$ | I | $q_3$ |
| $q_3$ | $a$, $b$, $Y$, $Z$ | igual | I | $q_3$ |
| $q_3$ | $X$ | $X$ | D | $q_0$ |
| $q_4$ | $Y$, $Z$ | igual | D | $q_4$ |
| $q_4$ | $\sqcup$ | $\sqcup$ | D | `qa` |

*Diagrama: **La máquina de aⁿbⁿcⁿ como grafo.** Los nodos $q_0$ a $q_3$ en una fila (con el regreso de $q_3$ a $q_0$ por arriba), $q_4$ debajo de $q_0$ y `qa` con doble círculo; `qr` no se dibuja. Cada flecha lleva «lee → escribe, mueve»; las dos entradas a `qa` salen de $q_0$ y de $q_4$ con $\sqcup$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-diagrama-2))

Con $aabbcc$, tras la primera vuelta (9 pasos) la cinta es `XaYbZc`; tras la segunda (18), `XXYYZZ`; y los últimos 5 pasos comprueban que no sobra nada: **23 pasos** en total.

*Diagrama: **La cinta de aⁿbⁿcⁿ al empezar cada vuelta, con aabbcc.** Cuatro cintas, una debajo de otra, con el cabezal marcado: paso 0, estado $q_0$, `aabbcc`, cabezal en la primera celda; paso 9, estado $q_0$, `XaYbZc`, cabezal en la segunda; paso 18, estado $q_0$, `XXYYZZ`, cabezal en la tercera, sobre una $Y$; paso 23, `qa`, `XXYYZZ`. A la izquierda de cada cinta, las marcas $X$, $Y$ y $Z$ en distinto color; entre cintas, el número de pasos de la vuelta: 9, 9 y 5.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-diagrama-3))

**Teorema 8.3** (la máquina reconoce aⁿbⁿcⁿ en 4n² + 3n + 1 pasos). La máquina de la tabla decide $\text{ABC}$: acepta exactamente las cadenas $a^nb^nc^n$ y rechaza todas las demás, y con $a^nb^nc^n$ gasta $4n^2 + 3n + 1$ pasos.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#c8-abc).** *Invariante.* Para cualquier entrada $w$, en la $k$-ésima visita a $q_0$ ($k = 0, 1, \ldots$) el cabezal está sobre la celda $k$, las celdas $0, \ldots, k-1$ tienen $X$ (así que $w$ empieza con $a^k$) y el resto de la cinta es $w$ con sus primeras $k$ letras $b$ cambiadas por $Y$ y sus primeras $k$ letras $c$ por $Z$. Con $w = a^nb^nc^n$ es $X^k\,a^{n-k}\,Y^k\,b^{n-k}\,Z^k\,c^{n-k}$. Vale con $k = 0$. De la visita $k$ a la $k+1$: $q_0$ cambia por $X$ la $a$ de la celda $k$; $q_1$ solo cruza $a$ e $Y$, así que lo primero distinto, si es una $b$, es la primera $b$ sin marcar, y la cambia por $Y$ (si no, no hay regla); igual $q_2$ con $b$, $Z$ y la primera $c$; $q_3$ retrocede hasta la primera $X$, que es la de la celda $k$ (las $X$ solo ocupan las celdas $0$ a $k$), y $q_0$ queda sobre la celda $k + 1$.

*Si acepta, la entrada es $a^nb^nc^n$.* Solo se entra a $q_{\text{acepta}}$ desde $q_0$ o desde $q_4$, leyendo un blanco. Desde $q_0$ en la visita $k$: la celda $k$ es un blanco, así que $w$ no tiene letras más allá de la celda $k-1$ y no caben las $k$ letras $b$ marcadas; luego $k = 0$ y $w = \varepsilon$. Desde $q_4$: $q_0$ vio una $Y$ en la celda $k$ y $q_4$ solo cruza $Y$ y $Z$ hasta el blanco, así que desde la celda $k$ la cinta es $Y^iZ^j$, sin $a$, $b$ ni $c$ sin marcar. Por el invariante, $w$ tiene exactamente $k$ letras $b$ y $k$ letras $c$, ninguna $a$ después de las $k$ primeras, y las $b$ van antes que las $c$ por el orden de las marcas: $w = a^kb^kc^k$.

*Si la entrada es $a^nb^nc^n$, acepta.* Con $k = n$ la cinta es $X^nY^nZ^n$, con el cabezal sobre la primera $Y$ (o sobre el blanco, si $n = 0$): $q_0$ pasa a $q_4$, que cruza las $Y$ y las $Z$ y acepta en el blanco.

*Rechazo.* Cada vuelta convierte una $a$ en $X$ y nunca crea una, así que hay a lo más tantas vueltas como letras $a$: la máquina siempre se detiene, y si no acepta, es porque no hay regla y rechaza.

*Cuenta de pasos.* La vuelta $k$ gasta $1$ (leer $a$) $+ (n-1)$ ($q_1$ cruza $a$ e $Y$) $+ 1$ (la $b$) $+ (n - 1)$ ($q_2$ cruza $b$ y $Z$) $+ 1$ (la $c$) $+ (2n - 1)$ ($q_3$ cruza lo que hay hasta la $X$) $+ 1$ (la $X$): $4n + 1$ pasos, igual para todas las vueltas. Las $n$ vueltas cuestan $4n^2 + n$. El cierre gasta $1$ ($q_0$ ve la $Y$) $+ (2n - 1)$ (las $n - 1$ letras $Y$ restantes y las $n$ letras $Z$) $+ 1$ (el blanco) $= 2n + 1$. En total, $4n^2 + n + 2n + 1 = 4n^2 + 3n + 1$. $\blacksquare$

∎

Se verifica con la tabla de pasos del programa: $n = 0$ da 1 paso; $n = 1$, 8; $n = 2$, 23; $n = 3$, 46; $n = 4$, 77; $n = 5$, 116. Los rechazos tienen su propia cuenta: `aabbc` rechaza en 13 pasos, `aabcc` en 9 y `abcabc` en 7. El tiempo es **cuadrático**: cada vuelta recorre la cinta entera, y hay $n$ vueltas.

> **Laboratorio interactivo: La máquina de Turing animada: escribe la tabla de reglas, carga la cinta y mira el cabezal trabajar**
>
> Elige una máquina (aⁿbⁿcⁿ, el resto módulo 3 o sumar uno en binario) o edita las reglas a mano, escribe la cinta y pulsa «Paso». El cabezal avanza, la celda cambia, el estado se enciende en el grafo y el contador cuenta pasos. «Hasta el final» corre hasta que se detenga o llegue al límite que pongas.
>
> Una regla por línea: `q0,a -> q1,X,D` (estado, símbolo → estado nuevo, escribe, mueve I o D). El blanco es `_` y se muestra ⊔. Los estados `qa` y `qr` paran; si falta la regla, rechaza.
>
> Cada «Paso» aplica una regla: escribe en la celda, mueve el cabezal y cambia de estado. La rueda de estados resalta el estado actual y la flecha de la última regla. Prueba aabbcc (23 pasos), aabbc (rechaza en 13) y, en «Sumar uno», 1011 (acepta en 8 pasos y deja 1100).
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-lab-1

### Práctica (en la terminal): Una máquina de Turing en Python: mt.py

Vas a escribir un simulador de máquinas de Turing, correr la máquina de aⁿbⁿcⁿ y comprobar la fórmula $4n^2 + 3n + 1$. Usa la carpeta `teoria` con el entorno virtual del capítulo 2.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\activate

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `mt.py`:

```
"""Máquina de Turing de una cinta (capítulo 8).

El blanco es '_' (en el texto del curso se escribe ⊔). Las reglas son un diccionario
{(estado, símbolo): (estado_nuevo, símbolo_escrito, 'I' o 'D')}. Los estados finales son 'qa'
(acepta) y 'qr' (rechaza); si no hay regla para (estado, símbolo), la máquina rechaza.

Convención de pasos del curso: un paso es una transición de la tabla, incluida la que entra a
'qa' o 'qr'. Cuando falta la regla, rechaza en ese momento sin gastar un paso más.

Cinta infinita a la derecha, como en Sipser: si el cabezal está en la celda 0 y se mueve a la
izquierda, se queda en la celda 0. Con dos_lados=True la cinta es infinita a ambos lados
(variante equivalente; la usan los castores afanosos).
"""
import sys

BLANCO = '_'

class MT:
    def __init__(self, reglas, inicial='q0', dos_lados=False):
        self.reglas = dict(reglas)
        self.inicial = inicial
        self.dos_lados = dos_lados

    def configuraciones(self, w, limite=10**6):
        """Genera (estado, cabezal, cinta, pasos) antes de cada paso; la cinta es un dict {posición: símbolo}."""
        cinta = dict(enumerate(w))
        q, h, pasos = self.inicial, 0, 0
        yield q, h, cinta, pasos
        while q not in ('qa', 'qr') and pasos < limite:
            clave = (q, cinta.get(h, BLANCO))
            if clave not in self.reglas:
                yield 'qr', h, cinta, pasos        # falta la regla: rechaza sin gastar un paso
                return
            q, escribe, mueve = self.reglas[clave]
            cinta[h] = escribe
            h += 1 if mueve == 'D' else -1
            if h < 0 and not self.dos_lados:
                h = 0
            pasos += 1
            yield q, h, cinta, pasos

    def correr(self, w, limite=10**6):
        """Devuelve (resultado, pasos, cinta): 'acepta', 'rechaza' o 'limite'; la cinta final como texto."""
        for q, h, cinta, pasos in self.configuraciones(w, limite):
            pass
        resultado = 'acepta' if q == 'qa' else 'rechaza' if q == 'qr' else 'limite'
        return resultado, pasos, texto_cinta(cinta)

def texto_cinta(cinta):
    """La cinta como texto, sin blancos a los lados (los del medio se conservan)."""
    if not cinta:
        return ''
    lo, hi = min(cinta), max(cinta)
    s = ''.join(cinta.get(i, BLANCO) for i in range(lo, hi + 1))
    return s.strip(BLANCO)

def reglas_desde_texto(texto):
    """Lee reglas en la forma 'q0,a -> q1,X,D', una por línea (# comenta)."""
    reglas = {}
    for linea in texto.splitlines():
        linea = linea.split('#')[0].strip()
        if not linea:
            continue
        izq, der = linea.split('->')
        q, a = [x.strip() for x in izq.split(',')]
        r, b, m = [x.strip() for x in der.split(',')]
        reglas[(q, a)] = (r, b, m)
    return reglas

# La máquina de aⁿbⁿcⁿ: 17 reglas, q0 a q4, y lo que no está va a qr.
ABC = MT({
    ('q0', 'a'): ('q1', 'X', 'D'), ('q0', 'Y'): ('q4', 'Y', 'D'), ('q0', BLANCO): ('qa', BLANCO, 'D'),
    ('q1', 'a'): ('q1', 'a', 'D'), ('q1', 'Y'): ('q1', 'Y', 'D'), ('q1', 'b'): ('q2', 'Y', 'D'),
    ('q2', 'b'): ('q2', 'b', 'D'), ('q2', 'Z'): ('q2', 'Z', 'D'), ('q2', 'c'): ('q3', 'Z', 'I'),
    ('q3', 'a'): ('q3', 'a', 'I'), ('q3', 'b'): ('q3', 'b', 'I'), ('q3', 'Y'): ('q3', 'Y', 'I'),
    ('q3', 'Z'): ('q3', 'Z', 'I'), ('q3', 'X'): ('q0', 'X', 'D'),
    ('q4', 'Y'): ('q4', 'Y', 'D'), ('q4', 'Z'): ('q4', 'Z', 'D'), ('q4', BLANCO): ('qa', BLANCO, 'D'),
})

if __name__ == '__main__':
    sys.stdout.reconfigure(encoding='utf-8')
    print(f'ABC tiene {len(ABC.reglas)} reglas')
    for w in ['', 'abc', 'aabbcc', 'aaabbbccc', 'aabbc', 'aabcc', 'abcabc']:
        resultado, pasos, cinta = ABC.correr(w)
        print(f'{w or "ε":>10}  {resultado:8} {pasos:3} pasos   cinta final: {cinta or "(vacía)"}')
    for n in range(8):
        pasos = ABC.correr('a' * n + 'b' * n + 'c' * n)[1]
        print(f'n = {n}: {pasos} pasos, 4n²+3n+1 = {4 * n * n + 3 * n + 1}')
```

2. Corre `python mt.py`.
3. Agrega al final del archivo la máquina de $\text{DIV3}$ de la sección 2 y verifica que `1001` acepta en 5 pasos y `1101` rechaza en 5:

```
DIV3 = MT({(f'q{r}', b): (f'q{(2 * r + int(b)) % 3}', b, 'D') for r in range(3) for b in '01'}
          | {('q0', BLANCO): ('qa', BLANCO, 'D'), ('q1', BLANCO): ('qr', BLANCO, 'D'), ('q2', BLANCO): ('qr', BLANCO, 'D')})
print(DIV3.correr('1001'), DIV3.correr('1101'))
```

**Qué observar:** `ε` acepta en 1 paso, `abc` en 8, `aabbcc` en 23 y `aaabbbccc` en 46; `aabbc` rechaza en 13, `aabcc` en 9 y `abcabc` en 7. La cinta final de las aceptadas queda `XⁿYⁿZⁿ` (`XXYYZZ` con $n = 2$): la máquina dejó el trabajo escrito. Las dos cifras de cada fila del segundo bloque coinciden (116 pasos con $n = 5$, 218 con $n = 7$), que es el teorema. La MT de $\text{DIV3}$ imprime `('acepta', 5, '1001') ('rechaza', 5, '1101')`.

### Programar a ciegas: los castores afanosos

Se puede preguntar lo contrario de programar: de todas las máquinas de $n$ estados que **se detienen** con la cinta en blanco, ¿cuál escribe más unos? Tibor Radó la llamó en 1962 el **castor afanoso** (*busy beaver*). Usa cinta infinita a ambos lados y dos símbolos; $\Sigma(n)$ es el mayor número de unos y $S(n)$ el mayor número de pasos, contando el que se detiene. En la tabla, `A0 1DB` es «en $A$ leyendo 0: escribe 1, mueve a la derecha y pasa a $B$»; $H$ es la parada.

- **2 estados:** `A0 1DB, A1 1IB, B0 1IA, B1 1DH` deja **4 unos en 6 pasos**. Hay $12^4 = 20.736$ máquinas de 2 estados (cada una de las 4 celdas tiene $2 \cdot 2 \cdot 3$ acciones), y probarlas todas confirma $\Sigma(2) = 4$ y $S(2) = 6$.
- **3 estados:** `A0 1DB, A1 1DH, B0 0DC, B1 1DB, C0 1IC, C1 1IA` deja 6 unos en 14 pasos. $\Sigma(3) = 6$ y $S(3) = 21$ (Lin y Radó, 1965); el máximo de pasos lo logra otra máquina, `A0 1DB, A1 0DH, B0 1IB, B1 0DC, C0 1IC, C1 1IA`.
- **4 estados:** `A0 1DB, A1 1IB, B0 1IA, B1 0IC, C0 1DH, C1 1ID, D0 1DD, D1 0DA` deja 13 unos en 107 pasos ($\Sigma(4) = 13$, $S(4) = 107$; Brady, 1983).
- **5 estados:** $\Sigma(5) = 4.098$ y $S(5) = 47.176.870$. Heiner Marxen y Jürgen Buntrock hallaron la máquina en 1989, y que no hay mejor se demostró en 2024 con el proyecto *bbchallenge*, con una prueba verificada en Coq (hoy Rocq, un asistente de demostración).
- **6 estados:** nadie sabe. La mejor máquina conocida escribe más de $2\uparrow\uparrow\uparrow 5$ unos, y algunas, como *Antihydra*, se detienen si y solo si se cumple una propiedad parecida a las de Collatz, aún sin resolver.

La lista se atasca por el tema del capítulo 9: **ningún programa calcula $S(n)$**. Si existiera, bastaría correr una máquina de $n$ estados $S(n)$ pasos para saber si se detiene, y eso decidiría el problema de la parada. Radó probó más: $\Sigma(n)$ crece más rápido que cualquier función calculable. Incomputable no es «difícil con la tecnología de hoy»: ningún programa puede igualar esa función.

> **Laboratorio interactivo: El castor afanoso: prueba máquinas de 2 y 3 estados y busca la que más unos escribe antes de detenerse**
>
> Elige una máquina conocida, genera una al azar o edita las acciones de la tabla, y corre. El laboratorio cuenta unos y pasos, avisa si pasó el límite sin detenerse y guarda la mejor de tus pruebas. El botón «Probar las 20.736 de 2 estados» las recorre todas y te muestra qué máquinas llegan a 4 unos y a 6 pasos.
>
> Cada celda es `A0 1DB`: en el estado A leyendo 0, escribe 1, mueve a la derecha (D) o a la izquierda (I) y pasa a B. `H` es la parada. Separa las celdas con comas.
>
> La cinta empieza toda en ceros y se extiende a los dos lados. Cuentan los unos que quedan escritos y los pasos, incluido el que entra a H. La mejor máquina que hayas probado en esta sesión aparece en la lectura. Si una máquina no se detiene, el límite la corta y no cuenta.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-lab-2

### Práctica (en la terminal): Todas las máquinas de 2 estados

Vas a recorrer las 20.736 máquinas de 2 estados y comprobar que el campeón escribe 4 unos en 6 pasos. Cada castor se convierte también en un objeto `MT` de tu `mt.py`, con cinta a los dos lados.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\activate

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c08_castor.py`:

```
"""Castores afanosos (capítulo 8): las máquinas campeonas y la fuerza bruta sobre las de 2 estados.

Una máquina se escribe como una tabla de texto: 'A0 1DB, A1 1IB, B0 1IA, B1 1DH' significa
«en el estado A leyendo 0: escribe 1, mueve a la derecha (D) y pasa a B», etc.; H es la parada.
La cinta es infinita a ambos lados y empieza en blanco (todo ceros).
"""
import sys
from itertools import product

from mt import MT

CAMPEONES = {
    2: 'A0 1DB, A1 1IB, B0 1IA, B1 1DH',
    3: 'A0 1DB, A1 1DH, B0 0DC, B1 1DB, C0 1IC, C1 1IA',
    4: 'A0 1DB, A1 1IB, B0 1IA, B1 0IC, C0 1DH, C1 1ID, D0 1DD, D1 0DA',
}

def leer(tabla):
    """De 'A0 1DB, ...' a {(estado, bit): (escribe, mueve, estado_nuevo)}."""
    t = {}
    for celda in tabla.split(','):
        clave, accion = celda.split()
        t[(clave[0], int(clave[1]))] = (int(accion[0]), accion[1], accion[2])
    return t

def correr(t, limite=10_000):
    """Devuelve (unos, pasos), o None si no se detiene antes del límite. El paso que entra a H cuenta."""
    cinta, pos, q, pasos = {}, 0, 'A', 0
    while q != 'H':
        if pasos >= limite:
            return None
        e, m, q = t[(q, cinta.get(pos, 0))]
        cinta[pos] = e
        pos += 1 if m == 'D' else -1
        pasos += 1
    return sum(cinta.values()), pasos

def a_mt(tabla):
    """La misma máquina como objeto MT del capítulo: el 0 es el blanco '_' y H es 'qa'."""
    reglas = {}
    for (q, bit), (e, m, r) in leer(tabla).items():
        reglas[(q, '_' if bit == 0 else '1')] = ('qa' if r == 'H' else r, '_' if e == 0 else '1', m)
    return MT(reglas, inicial='A', dos_lados=True)

def todas(n):
    """Las (2·2·(n+1))^(2n) máquinas de n estados, como tablas."""
    estados = 'ABCDE'[:n]
    acciones = [f'{e}{m}{r}' for e in '01' for m in 'DI' for r in estados + 'H']
    claves = [f'{q}{b}' for q in estados for b in '01']
    for combo in product(acciones, repeat=len(claves)):
        yield ', '.join(f'{k} {a}' for k, a in zip(claves, combo))

if __name__ == '__main__':
    sys.stdout.reconfigure(encoding='utf-8')
    for n, tabla in CAMPEONES.items():
        unos, pasos = correr(leer(tabla))
        r, p, cinta = a_mt(tabla).correr('')
        print(f'{n} estados: {unos} unos en {pasos} pasos  (con MT: {r}, {p} pasos, cinta {cinta})')
    mejor_unos = mejor_pasos = total = paran = 0
    for tabla in todas(2):
        total += 1
        r = correr(leer(tabla), limite=100)
        if r:
            paran += 1
            mejor_unos, mejor_pasos = max(mejor_unos, r[0]), max(mejor_pasos, r[1])
    print(f'2 estados: {total} máquinas, {paran} se detienen, máximo de unos {mejor_unos}, máximo de pasos {mejor_pasos}')
```

2. Corre `python c08_castor.py`. Tarda menos de un segundo.
3. Cambia `limite=100` por `limite=5` en el bucle de la fuerza bruta y vuelve a correr; luego prueba `limite=6`.

**Qué observar:** salen `2 estados: 4 unos en 6 pasos`, `3 estados: 6 unos en 14 pasos` y `4 estados: 13 unos en 107 pasos`, y la versión con `MT` coincide en pasos y en unos. La fuerza bruta recorre 20.736 máquinas: 9.784 se detienen y ninguna escribe más de 4 unos ni tarda más de 6 pasos. Con `limite=5` se detienen 9.744 y el mejor da 3 unos; con `limite=6` vuelven a ser 9.784: las que se detienen lo hacen en 6 pasos o menos, y las otras 10.952 no se detienen nunca. Con 3 estados ya son 16.777.216 máquinas y la fuerza bruta ingenua no escala.

## Variantes equivalentes: varias cintas, no determinismo, cinta infinita a ambos lados

La definición tiene decisiones arbitrarias (una cinta, un cabezal, determinismo). Si cambiarlas no cambia lo que se puede calcular, «calculable» no depende de ellas: es evidencia de que se tocó algo esencial.

### Varias cintas

Una MT de $k$ cintas (*multitape*) tiene $k$ cabezales independientes y $\delta : Q \times \Gamma^k \to Q \times \Gamma^k \times \{\text{I}, \text{D}\}^k$. Es mucho más cómoda: con dos cintas, aⁿbⁿ se hace copiando las $a$ y comparando con las $b$ en una sola pasada.

**Teorema 8.4** (una MT de varias cintas equivale a una de una cinta). Toda MT de $k$ cintas que usa tiempo $t(n)$ tiene una MT equivalente de una cinta que usa tiempo $O(t(n)^2)$.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#c8-multicinta).** Sea $M$ de $k$ cintas. $S$ guarda las $k$ cintas una tras otra en la suya, separadas por $\#$, y marca el cabezal de cada una con una versión **punteada** del símbolo ($\dot{a}$ en lugar de $a$); el alfabeto sigue siendo finito.

Para simular un paso de $M$, $S$ barre su cinta de izquierda a derecha y anota en su estado los $k$ símbolos punteados (caben, porque $k$ y $|\Gamma|$ son constantes); consulta $\delta$, y hace un segundo barrido que escribe los símbolos nuevos y mueve los puntos. Si un cabezal se sale de su zona, $S$ **corre** el resto una celda para hacer sitio. Tras $t$ pasos de $M$ cada cinta tiene a lo más $t$ celdas escritas, así que la cinta de $S$ mide $O(t)$, cada barrido cuesta $O(t)$ y cada paso simulado exige un número constante de barridos: en total $O(t^2)$. $\blacksquare$

∎

*Diagrama: **De dos cintas a una, y de la adivinanza a la búsqueda.** A la izquierda, una MT de dos cintas; una flecha lleva a una sola cinta con `# a ḃ b # ẋ y #`: las dos cintas separadas por $\#$, con un punto sobre cada celda con cabezal. A la derecha, el árbol de configuraciones de una MT no determinista, con una rama aceptadora en verde y un recorrido por niveles.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-diagrama-4))

### Cinta infinita a ambos lados

Con cinta infinita a ambos lados, $S$ la guarda **doblada**: la celda $i \ge 0$ y la celda $-i-1$ van juntas en una celda de dos pistas, con una marca en el borde. Es lo que usan los castores, que se salen de la hoja por la izquierda, y se simula con un factor constante.

### No determinismo

Una **máquina de Turing no determinista** (*nondeterministic Turing machine*, **MTN**, *NTM*) tiene $\delta : Q \times \Gamma \to \mathcal{P}(Q \times \Gamma \times \{\text{I}, \text{D}\})$ y **acepta** si **alguna** secuencia de opciones llega a $q_{\text{acepta}}$: es la idea del capítulo 3 sobre el árbol de cálculos.

**Teorema 8.5** (una MT no determinista equivale a una determinista). Todo lenguaje reconocido por una MT no determinista lo reconoce una MT determinista.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#c8-nodet).** Sea $N$ una MTN y $b$ el máximo número de opciones que $\delta$ ofrece en una pareja (estado, símbolo); numeramos las opciones $1, \ldots, b$. Una **dirección** es una cadena sobre $\{1, \ldots, b\}$ y representa un camino del árbol de cálculos: «2, 1, 3» es «toma la opción 2, luego la 1, luego la 3».

La MT determinista $D$ de tres cintas guarda $w$ en la primera, simula en la segunda y lleva una dirección en la tercera. Con la dirección $\varepsilon$ en la cinta 3, $D$ repite: (1) copia $w$ en la cinta 2 y simula a $N$ eligiendo, en cada paso, la opción que dice la dirección (si la dirección se acaba o la opción no existe, va a 3); (2) si la simulación llega a $q_{\text{acepta}}$, **acepta**; (3) cambia la dirección por la siguiente, en orden de largo y luego alfabético, y vuelve a (1).

Si $N$ acepta $w$, hay una dirección de largo $\ell$ que llega a $q_{\text{acepta}}$, y $D$ la alcanza tras revisar a lo más $b^{\ell+1}$ direcciones: acepta. Si $N$ no acepta, ninguna dirección acepta y $D$ no acepta. Por el teorema [Teorema 8.4](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#c8-multicinta), $D$ tiene una equivalente de una cinta. $\blacksquare$

∎

El recorrido es **por anchura** y no por profundidad, porque una rama infinita de $N$ atraparía a $D$ y nunca revisaría las demás. Y cuesta: si la rama que acepta tiene largo $t$, $D$ gasta $2^{O(t)}$. Esa es la diferencia entre adivinar y buscar, la pregunta de P contra **NP** (*nondeterministic polynomial time*) del capítulo 11.

## La máquina universal y el programa almacenado

Todas las máquinas vistas son **de propósito fijo**: la tabla de aⁿbⁿcⁿ solo sirve para eso. Turing, en la sección 6 de su artículo de 1936, preguntó si se puede escribir una sola máquina, la **máquina universal** (*universal Turing machine*), que haga el trabajo de **cualquier** otra, si se le da la descripción de la otra en la cinta.

> **Imagínalo así.** Una calculadora de bolsillo tiene la suma escrita en su circuito: es de propósito fijo. Un teléfono sabe leer **programas**: le entregas un archivo y se vuelve calculadora, juego o cámara. La máquina universal es el primer teléfono: el programa deja de ser el circuito y pasa a ser un dato.

Para entregar una máquina como dato hay que escribirla con símbolos. Un **código** de una MT $M$ es una cadena $\langle M \rangle$ que la describe del todo. Por ejemplo, sobre $\{0, 1\}$: numeramos los estados y los símbolos; una regla $\delta(q_i, a_j) = (q_k, a_l, d)$ se escribe $0^{i+1}\,1\,0^{j+1}\,1\,0^{k+1}\,1\,0^{l+1}\,1\,0^{m}$, con $m = 1$ si $d = \text{I}$ y $m = 2$ si $d = \text{D}$; y las reglas van separadas por $11$. El castor de 2 estados, con $A = q_0$, $B = q_1$, $H = q_2$ y los símbolos $0, 1$ como $a_0, a_1$, se escribe con **56 bits**:

`01010010010011010010010010110010101001011001001000100100`

Es una cadena como cualquier otra, y una MT puede leerla. Que **cualquier** MT tenga un código es lo que permite hablar de «una máquina que recibe máquinas».

**Teorema 8.6** (existe una máquina de Turing universal (Turing, 1936)). Existe una MT $U$ que, con entrada $\langle M, w \rangle$ (el código de una MT $M$ y una cadena $w$), **simula** a $M$ con la entrada $w$: acepta si $M$ acepta a $w$, rechaza si $M$ rechaza a $w$, y no se detiene si $M$ no se detiene con $w$.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#c8-universal).** $U$ tiene tres cintas (por el teorema [Teorema 8.4](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#c8-multicinta), equivale a una de una cinta):

- **Cinta 1:** el código $\langle M \rangle$ de las reglas, que no cambia.
- **Cinta 2:** la cinta de $M$, escrita con el código de sus símbolos.
- **Cinta 3:** el estado actual de $M$, escrito con el código de los estados.

$U$ empieza validando que la entrada tenga la forma $\langle M, w \rangle$, copia $w$ en la cinta 2 (con el cabezal al principio) y pone en la cinta 3 el código del estado inicial. Luego repite:

1. Si la cinta 3 tiene el código de $q_{\text{acepta}}$, **acepta**; si tiene el de $q_{\text{rechaza}}$, **rechaza**.
2. Si no, lee en la cinta 2 el código del símbolo bajo el cabezal de $M$.
3. **Busca** en la cinta 1, de regla en regla, una cuyo estado y símbolo de entrada coincidan con los de las cintas 3 y 2. Si no hay ninguna, rechaza.
4. Con la regla encontrada: escribe en la cinta 2 el símbolo nuevo, mueve el cabezal de la cinta 2 en el sentido indicado y copia en la cinta 3 el código del estado nuevo. Vuelve al paso 1.

Cada vuelta del ciclo hace exactamente lo que $M$ hace en un paso, así que, por inducción en el número de pasos, después de $t$ vueltas las cintas 2 y 3 contienen la cinta y el estado de $M$ después de $t$ pasos. Por eso $U$ acepta, rechaza o se cuelga exactamente cuando $M$ lo hace. $\blacksquare$

∎

*Diagrama: **La máquina universal por dentro.** Tres cintas con su cabezal unidas a la caja «control de $U$»: la 1, «programa», con el código de las reglas de $M$ y la que coincide resaltada; la 2, «datos», con la cinta de $M$; la 3, «estado», con el código del estado actual. A la derecha, el ciclo: leer símbolo, buscar regla, aplicar, repetir.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-diagrama-5))

Hay **programa** (la cinta 1), **datos** (la 2) y **registro de estado** (la 3), y el control repite «busca la instrucción y ejecútala»: la arquitectura que John von Neumann describió para el EDVAC (*Electronic Discrete Variable Automatic Computer*) en 1945, con el programa en memoria como cualquier dato. Un computador RV32I (el conjunto básico de instrucciones enteras de 32 bits de RISC-V, *RISC-V 32-bit integer*), como el de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html), hace en silicio lo que hace $U$. Es la idea de los intérpretes y los emuladores: cada juego es un dato.

La universalidad cuesta poco: $U$ simula $t$ pasos de $M$ en $O(t\,|\langle M \rangle|)$ pasos. Y puede ser muy pequeña: Marvin Minsky dio en 1962 una de 7 estados y 4 símbolos. Por eso $A_{\text{MT}} = \{\langle M, w \rangle : M \text{ acepta } w\}$ es **reconocible** (lo reconoce $U$); que no sea decidible es el capítulo 9.

> **Laboratorio interactivo: La máquina universal: carga la descripción de otra máquina en la cinta y mira cómo la simula**
>
> Elige la máquina $M$ y su entrada. El laboratorio muestra el código de $M$ en la cinta 1, la cinta simulada en la 2 y el estado en la 3. Cada «Paso de M» resalta las reglas que la universal compara hasta encontrar la que aplica, la ejecuta y cuenta cuántas comparaciones gastó. El contador de pasos simulados coincide con el de la máquina original; el de comparaciones muestra lo que cuesta la universalidad.
>
> En cada «Paso de M», la universal recorre las reglas de la cinta 1 en orden: las que compara y no coinciden quedan en ámbar, y la que coincide, en verde. Después aplica esa regla en la cinta 2 y cambia la cinta 3. Los pasos simulados son los de M (con aabbcc, 23); las comparaciones son el trabajo extra de buscar en el programa. El código binario escribe cada regla como 0ⁱ⁺¹ 1 0ʲ⁺¹ 1 0ᵏ⁺¹ 1 0ˡ⁺¹ 1 0ᵐ con m = 1 si va a la izquierda y 2 si va a la derecha, y separa las reglas con 11. La cinta crece solo a la derecha, salvo en el castor, que usa cinta a los dos lados.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-lab-3

## Otros modelos equivalentes: el cálculo lambda, las funciones recursivas y los sistemas de reescritura

La máquina de Turing no fue el único intento de definir «calcular». En 1936 aparecieron otros, de personas que no se hablaban:

- **Cálculo lambda** (*lambda calculus*, Alonzo Church): todo es una función que se aplica a otra, sin cinta ni estados; es la semilla de los lenguajes funcionales (se estudia a fondo en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html)).
- **Funciones recursivas** (*recursive functions*; Gödel, Herbrand y Kleene): se construyen desde la suma, el sucesor y las proyecciones con composición, recursión y minimización $\mu$ (buscar el menor $n$ tal que…).
- **Sistemas de Post** y de **reescritura** (*rewriting systems*; Post, Thue, Márkov): cadenas y reglas «reemplaza esto por aquello». Con «`+1` → `1+`» el signo avanza hasta el final, y con «`+` → nada» se borra: `111+11` termina en `11111`.
- Después, las **máquinas de registros** (*register machines*) de Minsky (1961) y la RAM (*random access machine*, máquina de acceso aleatorio) de Algoritmos, los **autómatas celulares** (*cellular automata*; la Regla 110 y el Juego de la Vida son universales) y los lenguajes de programación.

**Teorema 8.7** (los modelos coinciden). Una función de números naturales es calculable por una máquina de Turing si y solo si es $\lambda$-definible si y solo si es recursiva general (Church, Kleene y Turing, 1936-1937).

La demostración es un conjunto de simulaciones, de cada modelo en los otros. Y un compilador hace lo mismo hacia abajo: lleva un programa a las instrucciones de un computador, que es una MT con memoria finita.

*Diagrama: **Seis definiciones de calcular que coinciden.** La máquina de Turing al centro, con flechas de doble sentido hacia el cálculo lambda, las funciones recursivas, los sistemas de Post, las máquinas de registros y RAM, los autómatas celulares y los lenguajes de programación. En una esquina, con línea punteada: «lo que no cabe: la parada», que enlaza con el capítulo 9.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html#08-diagrama-6))

Hay sistemas universales **sin proponérselo**: la instrucción `mov` de x86, las animaciones de PowerPoint y el juego Magic: The Gathering ([arxiv.org/abs/1904.09828](https://arxiv.org/abs/1904.09828)). Decir que una herramienta es **completa en el sentido de Turing** (*Turing-complete*) es decir que simula a cualquier MT, salvo por la memoria finita de la realidad.

> **En la práctica.** **¿Para qué sirve saber que algo es Turing-completo?** Quien diseña un lenguaje paga con ello la posibilidad de verificar: por eso muchas plantillas y lenguajes de consulta son más débiles a propósito, los scripts de Bitcoin no tienen bucles, y la máquina virtual de Ethereum, que sí es Turing-completa, acota la ejecución con el «gas», un presupuesto de pasos. Y si el lenguaje es completo, «¿termina siempre?» no tiene algoritmo (capítulo 9).

## La tesis de Church-Turing y lo que afirma de verdad

Modelos definidos de formas muy distintas resultaron equivalentes. Church y Turing lo tomaron como señal: la clase de lo calculable **no depende del modelo**. Es la **tesis de Church-Turing** (*Church-Turing thesis*).

**Definición 8.8** (tesis de Church-Turing). Todo lo que puede calcularse mediante un procedimiento efectivo, un método mecánico con pasos finitos y claros que una persona podría seguir con lápiz y papel, puede calcularse con una máquina de Turing.

Es una **tesis** y no un teorema, porque une un concepto informal («procedimiento efectivo») con uno formal («máquina de Turing»). Su respaldo es triple: **convergencia** (todos los modelos razonables desde 1936 coinciden), el **análisis de Turing** de la primera sección (las limitaciones de quien calcula son las de la máquina) y el **fracaso de los contraejemplos** (todo algoritmo escrito en cualquier lenguaje se traduce a una MT).

Conviene separar tres afirmaciones. La **tesis** habla de qué se puede computar, no de cuánto tarda. La **tesis física** es una familia de afirmaciones sobre qué pueden hacer los sistemas del mundo real; la de Robin Gandy (1980) trata de los dispositivos mecánicos discretos y deterministas, y dice que todo lo que calculan se simula con una MT. La **tesis extendida** dice que cualquier modelo razonable se simula **con costo polinomial**, y se cree que la computación cuántica le lleva la contraria (capítulo 13 y [Computación cuántica](https://aaramirez.github.io/computacion-cuantica/temario.html)).

No dice que el cerebro sea una MT ni que toda pregunta tenga respuesta calculable. Al contrario, es la herramienta para **demostrar imposibilidades**: lo que ninguna MT calcula, no lo calcula ningún procedimiento mecánico, y no es una limitación de la tecnología actual. Esa es la dirección útil, y el tema del capítulo 9.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Escribe las configuraciones de la máquina de $\text{DIV3}$ con la entrada `110` (6) y di cuántos pasos gasta.

**Pista.** Una configuración por paso, más la inicial.

**Solución.** $q_0\,110 \vdash 1\,q_1\,10 \vdash 11\,q_0\,0 \vdash 110\,q_0\,\sqcup \vdash 110\sqcup\,q_{\text{acepta}}$: 4 pasos (tres símbolos y el blanco). Acepta, porque 6 es múltiplo de 3.

**Ejercicio 8.2** ★★☆. Diseña una MT, con una descripción por vueltas como la de aⁿbⁿcⁿ, que decida $\{ww : w \in \{a, b\}^*\}$, el lenguaje que ninguna pila reconoce.

**Pista.** Primero ubica la mitad; después compara las parejas de letras tachándolas.

**Solución.** *Hallar la mitad:* marca de afuera hacia adentro la primera letra libre de la izquierda y la última de la derecha; si sobra una sin pareja, el largo es impar y rechaza. *Comparar:* toma la primera letra sin tachar de la mitad izquierda, recuerda en el estado si es $a$ o $b$, táchala, ve a la primera sin tachar de la derecha, comprueba que sea la misma, táchala y vuelve. Si una pareja difiere, rechaza; si todas coinciden, acepta. Son $|w|/2$ vueltas de a lo más $|w|$ celdas: $O(n^2)$.

**Ejercicio 8.3** ★★★. Demuestra que si $L$ y su complemento $\overline{L}$ son reconocibles, entonces $L$ es decidible.

**Pista.** Corre las dos máquinas «a la vez», un paso de cada una.

**Solución.** Sean $M_1$ y $M_2$ máquinas que reconocen $L$ y $\overline{L}$. $D$, con entrada $w$, alterna un paso de $M_1$ y un paso de $M_2$ (con dos cintas). Como $w \in L$ o $w \in \overline{L}$, una de las dos acepta en un número finito de pasos: si es $M_1$, $D$ acepta; si es $M_2$, $D$ rechaza. $D$ siempre se detiene y decide $L$. $\blacksquare$

**Ejercicio 8.4** ★★★. Una **máquina de dos pilas** tiene un control finito y dos pilas, sin cinta. Argumenta con la figura del capítulo 7 que simula a una MT.

**Pista.** Una pila guarda lo que está a la izquierda del cabezal y la otra, la celda del cabezal y lo que está a su derecha.

**Solución.** Un paso con $\delta(q, a) = (r, b, \text{D})$ saca $a$ de la pila derecha, mete $b$ en la izquierda y pasa a $r$. Un paso con $\delta(q, a) = (r, b, \text{I})$ saca $a$ de la derecha, saca $c$ de la izquierda (un blanco si está vacía), mete $b$ y luego $c$ en la derecha, de modo que $c$ queda en el tope (bajo el cabezal), y pasa a $r$. Cada paso de $M$ cuesta un número constante de operaciones, y una pila vacía se lee como blancos infinitos.

## La idea clave

Una máquina de Turing es una cinta, un cabezal y una tabla finita de reglas: lo que una persona haría con lápiz y papel, sin cansarse. Se puede programar (aⁿbⁿcⁿ en $4n^2 + 3n + 1$ pasos) y sus variantes, con varias cintas, cinta doble o no determinismo, no ganan poder; solo cambian el costo. Lo central es la máquina universal, que recibe el programa de otra como un dato: la idea del computador de programa almacenado. Y todos los modelos propuestos para «calcular» coinciden, la tesis de Church-Turing. Lo que no cabe en el modelo no cabe en ninguno: el [capítulo 9](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html) muestra qué es y cómo se prueba.

## Pruébate

### Pruébate

- **¿Cuántos pasos gasta la máquina de aⁿbⁿcⁿ con $n = 3$?**
  Respuesta: 46, por $4n^2 + 3n + 1$: cada vuelta cuesta $4n + 1$ y el cierre $2n + 1$.
- **¿Qué es una configuración?**
  Respuesta: Una foto de la máquina, $u\,q\,v$: la cinta es $uv$, el estado es $q$ y el cabezal está sobre el primer símbolo de $v$.
- **¿Qué tres comportamientos tiene una MT con una entrada?**
  Respuesta: Acepta, rechaza o no se detiene nunca.
- **¿Por qué la simulación de una MT no determinista es por anchura?**
  Respuesta: Porque una rama infinita atraparía una búsqueda por profundidad, que nunca revisaría las ramas que sí aceptan.
- **¿Qué guardan las tres cintas de la universal?**
  Respuesta: El código de las reglas de $M$ (programa), la cinta de $M$ (datos) y su estado actual.
- **¿Por qué la tesis de Church-Turing no es un teorema?**
  Respuesta: Porque une una noción informal, el procedimiento efectivo, con una formal, la máquina de Turing.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la máquina de Turing universal más pequeña conocida y cómo se demuestra que lo es?
   Pista: busca «smallest universal Turing machine Neary Woods».
2. ¿Qué «decididores» (*deciders*) usó bbchallenge para probar que millones de máquinas de 5 estados no se detienen nunca?
   Pista: busca «bbchallenge deciders non-halting machines».
3. ¿Qué es una máquina de Turing con oráculo?
   Pista: busca «oracle Turing machine Turing degrees».
4. ¿Cómo se demostró que la Regla 110 es universal?
   Pista: busca «Rule 110 universality Matthew Cook».

## Para saber más

### Para saber más

- [On Computable Numbers](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf) · el artículo original de Turing, de 1936, en inglés
- [Máquina de Turing](https://es.wikipedia.org/wiki/M%C3%A1quina_de_Turing) · el modelo con ejemplos y variantes, en castellano
- [Máquina de Turing universal](https://es.wikipedia.org/wiki/M%C3%A1quina_de_Turing_universal) · la construcción y las más pequeñas conocidas, en castellano
- [Tesis de Church-Turing](https://es.wikipedia.org/wiki/Tesis_de_Church-Turing) · la tesis y sus versiones, en castellano
- [Busy beaver](https://en.wikipedia.org/wiki/Busy_beaver) · los valores conocidos y el estado de BB(5) y BB(6), en inglés
- [bbchallenge](https://bbchallenge.org) · el proyecto colaborativo que demostró BB(5), en inglés
- [Magic: The Gathering is Turing Complete](https://arxiv.org/abs/1904.09828) · el artículo de Churchill, Biderman y Herrick, en inglés

---

# Indecidibilidad y el problema de la parada

*Hasta aquí cada pregunta tenía una máquina que la contestaba. En este capítulo aparece la primera que no: dado un programa y una entrada, ¿el programa termina o se queda dando vueltas para siempre? Nadie escribirá jamás un programa que lo responda para todos los programas, y no es falta de ingenio: se puede demostrar con una página de lógica. La demostración es una diagonal, la misma de Cantor, y de ella sale el mapa de lo que una máquina puede decidir, lo que solo puede reconocer y lo que ni siquiera puede reconocer.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html.

El material de Computación está en proceso de curado: puede tener errores.

## Decidir y reconocer: la máquina que siempre responde y la que puede quedarse pensando

Piensa en dos ventanillas. En la primera, el funcionario revisa tu expediente y siempre te contesta, «sí» o «no», aunque tarde. En la segunda, el funcionario te contesta «sí» cuando el expediente cumple; cuando no cumple, puede decirte «no» o puede quedarse revisando para siempre, y tú no sabes si es que está trabajando o si ya no hay nada que hacer. La primera ventanilla es una **máquina que decide**; la segunda, una **máquina que reconoce**.

> **Imagínalo así.** Una ventanilla que siempre responde es un buzón que devuelve un acuse de recibo cada vez. Una que solo reconoce es un buzón que a veces nunca devuelve nada: si ya pasó una semana sin respuesta, no sabes si tu carta se perdió o si todavía la están leyendo. Cuando la respuesta es «sí», el silencio acaba; cuando es «no», el silencio puede ser eterno. Casi todo este capítulo gira en torno a esa asimetría.

Con las máquinas de Turing del [capítulo 8](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html), una máquina $M$ con entrada $w$ tiene tres desenlaces posibles: acepta (llega a $q_{\text{acepta}}$), rechaza (llega a $q_{\text{rechaza}}$) o **cicla** (*loops*): nunca llega a ninguno de los dos. La máquina de $a^n b^n c^n$ del capítulo 8 nunca cicla: acepta `aabbcc` en 23 pasos y rechaza `aabbc` en 13. Pero basta cambiar una regla para que cicle, y esa posibilidad es lo que cambia todo.

**Definición 9.1** (decidir y reconocer). Sea $L$ un lenguaje sobre $\Sigma$.

- Una máquina de Turing (*Turing machine*, MT) $M$ **reconoce** (*recognizes*) a $L$ si $M$ acepta exactamente las cadenas de $L$: $w \in L \iff M$ acepta $w$. Si $w \notin L$, $M$ puede rechazar o ciclar. $L$ es **reconocible** (*Turing-recognizable*; en la literatura clásica, **recursivamente enumerable**, *r.e.*). Una MT que reconoce a $L$ es un **reconocedor** (*recognizer*).
- Una MT $M$ **decide** (*decides*) a $L$ si además se detiene con toda entrada: acepta si $w \in L$ y rechaza si $w \notin L$. Esa $M$ es un **decididor** (*decider*) y $L$ es **decidible** (*decidable*; antes, *recursivo*).

Todo lenguaje decidible es reconocible, pero el recíproco es justamente lo que está en juego. Los lenguajes de la parte 1 y de la parte 2 son todos decidibles, como veremos en la sección siguiente. Un ejemplo que todavía no sabemos clasificar es la sucesión de Collatz: se parte de un entero positivo $n$; si es par se divide entre 2, si es impar se calcula $3n + 1$, y se repite hasta llegar a 1. Desde 27 se llega a 1 en 111 pasos, subiendo hasta 9.232 en el camino. El programa que simula la sucesión **reconoce** el lenguaje de los $n$ que llegan a 1, y decide si y solo si siempre termina, que es la conjetura de Collatz: nadie la ha demostrado. (Se ha comprobado con computadoras para un número enorme de casos, y eso no es una demostración.)

Para hablar de máquinas dentro de otras máquinas hace falta algo del capítulo 8: toda MT $M$ se escribe como una cadena $\langle M \rangle$ sobre un alfabeto fijo, su **codificación** (*encoding*), y de la pareja de una máquina y una entrada se escribe $\langle M, w \rangle$. Es lo que permite que la máquina universal $U$ lea $\langle M, w \rangle$ en su cinta y simule a $M$ con $w$. Un programa también es un dato.

*Diagrama: **Tres desenlaces, dos tipos de máquina.** A la izquierda, una máquina $M$ con una cadena $w$ en la cinta. De ella salen tres flechas: «acepta» (verde), «rechaza» (azul) y «cicla» (rojo, una flecha que da vueltas sobre sí misma). Debajo, dos recuadros. El decididor solo tiene las dos primeras flechas: siempre llega a una respuesta. El reconocedor tiene la de «acepta» y las otras dos mezcladas en una zona gris rotulada «el silencio: ¿rechaza, cicla o está pensando?». En la zona gris se ve que desde afuera no se distingue «tarda mucho» de «nunca terminará».* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-diagrama-1))

## Lenguajes decidibles sobre autómatas y gramáticas

Antes del primer lenguaje **indecidible** (*undecidable*: ninguna máquina lo decide), conviene ver cuánto sí se decide. Una **pregunta sobre máquinas** es también un lenguaje: la pregunta «¿este autómata finito determinista (*deterministic finite automaton*, AFD) acepta esta cadena?» es el lenguaje de todas las parejas $\langle B, w \rangle$ para las que la respuesta es sí. Con los nombres del curso:

$$
A_{\text{AFD}} = \{\langle B, w \rangle : B \text{ es un AFD que acepta } w\}, \quad E_{\text{AFD}} = \{\langle B \rangle : L(B) = \emptyset\},
$$

$$
EQ_{\text{AFD}} = \{\langle B, C \rangle : B \text{ y } C \text{ son AFD y } L(B) = L(C)\}.\tag{9.1}
$$

**Teorema 9.2** (las preguntas sobre AFD son decidibles). $A_{\text{AFD}}$, $E_{\text{AFD}}$ y $EQ_{\text{AFD}}$ son decidibles.

**Demostración · [Teorema 9.2](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-afd-dec).** **$A_{\text{AFD}}$.** La máquina $T_1$ recibe $\langle B, w \rangle$. Comprueba que $B$ sea la descripción de un AFD (si no lo es, rechaza). Simula a $B$ símbolo a símbolo: guarda el estado actual y aplica $\delta$ a cada símbolo de $w$. Al terminar $w$, acepta si el estado es de $F$ y rechaza si no. Hace exactamente $|w|$ pasos de simulación, así que siempre se detiene.

**$E_{\text{AFD}}$.** $L(B) = \emptyset$ si y solo si ningún estado final es alcanzable desde $q_0$ en el diagrama de $B$. La máquina $T_2$ marca $q_0$; luego repite: si hay un estado marcado $q$ y una transición $q \to r$ con $r$ sin marcar, marca $r$. Cada vuelta marca un estado nuevo o termina, así que hay a lo sumo $|Q|$ vueltas. Acepta si al final no hay ningún estado de $F$ marcado. Es correcto porque un estado se marca si y solo si alguna cadena lleva de $q_0$ a él.

**$EQ_{\text{AFD}}$.** Con la construcción producto y el complemento del [capítulo 2](https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html) se construye un AFD $C$ para la **diferencia simétrica** (*symmetric difference*)

$$
L(C) = \bigl(L(B_1) \cap \overline{L(B_2)}\bigr) \cup \bigl(\overline{L(B_1)} \cap L(B_2)\bigr).
$$

Esta contiene exactamente las cadenas en las que $B_1$ y $B_2$ discrepan, así que $L(B_1) = L(B_2)$ si y solo si $L(C) = \emptyset$. La máquina $T_3$ construye $C$, ejecuta $T_2$ sobre $\langle C \rangle$ y da su misma respuesta. Todas las etapas terminan. $\blacksquare$

∎

*Diagrama: **Decidir la equivalencia de dos AFD.** De izquierda a derecha: $B_1$ y $B_2$ entran; arriba y abajo se calculan sus complementos (se invierten los finales); cuatro autómatas intermedios se combinan con la construcción producto en dos intersecciones ($B_1 \cap \overline{B_2}$ y $\overline{B_1} \cap B_2$) y una unión que da $C$; por último, la prueba de vacuidad $E_{\text{AFD}}$ (marcar estados alcanzables) responde «equivalentes» si ningún final queda marcado y «distintos» si alguno sí, y en ese caso el camino de marcas es una cadena que distingue a los dos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-diagrama-2))

Como un autómata finito no determinista (*nondeterministic finite automaton*, AFN) y una expresión regular se convierten en un AFD (capítulos 3 y 4), las mismas preguntas sobre ellos son decidibles. Con las **gramáticas libres de contexto** (*context-free grammars*, GLC) pasa casi igual:

**Teorema 9.3** (pertenencia y vacuidad de gramáticas). $A_{\text{GLC}} = \{\langle G, w \rangle : G \text{ es una GLC que genera } w\}$ y $E_{\text{GLC}} = \{\langle G \rangle : L(G) = \emptyset\}$ son decidibles.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-glc-dec).** **$A_{\text{GLC}}$.** La máquina convierte $G$ a forma normal de Chomsky (*Chomsky normal form*, FNC; capítulo 6) y corre el algoritmo CYK (por Cocke, Younger y Kasami), que decide $w \in L(G)$ en $O(|w|^3)$ pasos. (Alternativa sin tablas: en una gramática en FNC, toda derivación de una cadena $w \ne \varepsilon$ dura exactamente $2|w| - 1$ pasos, y hay un número finito de derivaciones de esa longitud, que se pueden probar todas.) El caso $w = \varepsilon$ se decide mirando si la gramática tiene la regla $S_0 \to \varepsilon$.

**$E_{\text{GLC}}$.** Se marca cada terminal. Luego se repite: si hay una regla $A \to X_1 \cdots X_k$ con todos los $X_i$ marcados, se marca $A$. Se para cuando una vuelta no marca nada nuevo, y se acepta si $S$ quedó sin marcar. Por inducción en la altura de los árboles, una variable queda marcada si y solo si deriva alguna cadena de terminales; y hay a lo sumo una vuelta por variable. $\blacksquare$

∎

Un corolario importante: **todo lenguaje libre de contexto es decidible**, porque para una gramática fija $G$ basta correr la máquina de $A_{\text{GLC}}$ con $G$ de dato; y todo lenguaje regular también. La escalera queda $\text{regulares} \subset \text{libres de contexto} \subset \text{decidibles} \subset \text{reconocibles}$. Lo que no es decidible, ni siquiera para gramáticas, es la equivalencia: $EQ_{\text{GLC}}$ es indecidible, resultado que sale con las herramientas del [capítulo 10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html). Entre los AFD y las gramáticas, entonces, no cambia solo el poder: cambia también lo que se puede preguntar (los autómatas de pila están en el [capítulo 7](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html)).

## El problema de la parada es indecidible, demostrado por diagonalización

La pregunta que Turing contestó en 1936 es la más práctica de la computación: **¿se puede escribir un programa que, mirando el código de otro programa y una entrada, diga si el segundo termina?** Es el **problema de la parada** (*halting problem*), y sería el depurador soñado. Su versión en lenguajes formales usa aceptar en lugar de detenerse:

$$
A_{\text{MT}} = \{\langle M, w \rangle : M \text{ es una MT y } M \text{ acepta } w\}. \quad \text{(el lenguaje de aceptación)}\tag{9.2}
$$

**Teorema 9.4** (A_MT es reconocible). $A_{\text{MT}}$ es reconocible.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-amt-reconocible).** La máquina universal $U$ del capítulo 8 recibe $\langle M, w \rangle$, simula a $M$ con $w$ y hace lo que $M$ haga: acepta si $M$ acepta, rechaza si $M$ rechaza, y cicla si $M$ cicla. Acepta $\langle M, w \rangle$ si y solo si $M$ acepta $w$. $\blacksquare$

∎

La máquina $U$ no decide $A_{\text{MT}}$, porque cicla cuando $M$ cicla. ¿Habrá otra que sí? La respuesta es no, y la demostración es un argumento de **diagonalización** (*diagonalization*).

**La idea.** Imagina una tabla infinita. Las filas son todas las MT, $M_1, M_2, \ldots$; las columnas son sus codificaciones $\langle M_1 \rangle, \langle M_2 \rangle, \ldots$ (todas las cadenas se pueden listar, como en el capítulo 1). La celda $(i, j)$ dice si $M_i$ acepta $\langle M_j \rangle$. Si hubiera un decididor $H$ para $A_{\text{MT}}$, $H$ podría llenar cualquier celda. Entonces se construye una máquina $D$ que recorre la diagonal y hace lo contrario: es una fila que difiere de cada $M_i$ en la columna $i$. Pero $D$ es una máquina, y tiene que estar en la lista. Es el truco de Cantor con la diferencia de que aquí la fila nueva se construye con un programa.

**Teorema 9.5** (Turing, 1936). $A_{\text{MT}}$ no es decidible.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada).** Por contradicción: supongamos que una MT $H$ decide $A_{\text{MT}}$. Es decir, con $\langle M, w \rangle$ de entrada, $H$ acepta si $M$ acepta $w$ y rechaza si no la acepta (rechazando o ciclando), y siempre se detiene.

Construimos una nueva máquina $D$ que, dada una cadena $\langle M \rangle$ (si no es la codificación de una MT, rechaza):

1. Ejecuta $H$ sobre $\langle M, \langle M \rangle \rangle$, es decir, pregunta si $M$ acepta **su propio código**.
2. Si $H$ acepta, $D$ rechaza; si $H$ rechaza, $D$ acepta.

Como $H$ siempre termina, $D$ siempre termina. Ahora le damos a $D$ su propio código:

$$
D \text{ acepta } \langle D \rangle \iff H \text{ rechaza } \langle D, \langle D \rangle \rangle \iff D \text{ no acepta } \langle D \rangle.
$$

Esto es una contradicción: $D$ acepta su código si y solo si no lo acepta. Por lo tanto, $H$ no existe. $\blacksquare$

∎

*Diagrama: **La diagonal.** Una tabla de cinco filas ($M_1$ a $M_5$) por cinco columnas ($\langle M_1 \rangle$ a $\langle M_5 \rangle$) más una sexta columna $\langle D \rangle$, con una celda por cada «$M_i$ acepta $\langle M_j \rangle$» (A) o «no acepta» (N). La diagonal está resaltada. Debajo, una fila nueva, $D$, cuyo valor en cada columna es el contrario del de la diagonal: N, A, N, A, N. Así, $D$ se distingue de cada $M_i$ al menos en la columna $i$. En la columna de $\langle D \rangle$ hay un signo de interrogación rojo: la celda $(D, \langle D \rangle)$ tendría que ser A si es N, y N si es A.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-diagrama-3))

En términos de programas, es la historia de siempre. Si alguien te da una función `se_detiene(programa, entrada)` que supuestamente funciona, tú escribes este programa y la función falla justo con él:

```
def D(programa):
    if se_detiene(programa, programa):   # el supuesto detector
        while True:                      # dice que se detiene: entonces yo no
            pass
    return                               # dice que no: entonces me detengo
```

¿Qué pasa con `D(D)`? Si el detector dice que `D(D)` se detiene, `D` entra al `while True` y no se detiene; si dice que no se detiene, `D` retorna. Dijera lo que dijera, se equivoca. Ojo: esto no prueba que **cada** detector falle en algún programa difícil; prueba que, dado cualquier detector, el programa $D$ construido a partir de él es un contraejemplo, y por eso el detector universal no puede existir.

> **Laboratorio interactivo: El programa paradójico: elige un detector de parada, construye el programa que lo contradice y mira dónde falla**
>
> Elige un detector candidato (siempre dice que sí, siempre dice que no, uno que mira si hay un `while`, o uno que simula hasta un límite de pasos y se rinde). El laboratorio arma el programa $D$ a partir de él y muestra qué responde el detector sobre $D$, qué hace $D$ de verdad y por qué las dos respuestas chocan. Con el detector que simula, mueve el límite de pasos: sea cual sea, $D$ lo espera, tarda un poco más y se detiene justo después de que el detector se rindió.
>
> D se construye con el detector elegido y se ejecuta sobre su propio código. Sea cual sea la respuesta del detector, D hace lo contrario. En la tabla ves los cinco detectores a la vez: ninguno acierta con su D. La moneda cambia cada vez que pulsas el botón.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-lab-1

Con esto, la parada se obtiene como corolario. Definimos

$$
\text{PARADA}_{\text{MT}} = \{\langle M, w \rangle : M \text{ es una MT que se detiene con } w\}.\tag{9.3}
$$

**Teorema 9.6** (la parada). $\text{PARADA}_{\text{MT}}$ es reconocible y no es decidible.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada-def).** Reconocible: la máquina universal simula a $M$ con $w$ y acepta si la simulación termina. No decidible: supongamos que $R$ decide $\text{PARADA}_{\text{MT}}$ y construyamos $S$ para $A_{\text{MT}}$. $S$, con $\langle M, w \rangle$ de entrada, ejecuta $R$. Si $R$ rechaza, $M$ cicla, así que $S$ rechaza. Si $R$ acepta, $M$ se detiene y $S$ puede simularla hasta el final sin riesgo de ciclar: acepta si $M$ aceptó y rechaza si $M$ rechazó. $S$ decide $A_{\text{MT}}$, que contradice el teorema [Teorema 9.5](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada). $\blacksquare$

∎

Fíjate en el movimiento de esta última demostración: «si pudiera resolver la parada, resolvería $A_{\text{MT}}$». Es el patrón de la **reducción** (*reduction*), y ocupa el [capítulo 10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html).

### Práctica (en la terminal): El programa paradójico en Python: tres detectores y tres derrotas

Vas a construir, para cada detector candidato, el programa $D$ del texto y comprobar con código que el detector se equivoca con $D$. Usa la carpeta `teoria` del curso y su entorno virtual (el mismo del capítulo 8; este capítulo no instala nada).

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

Guarda este programa como `c09_paradoja.py` y córrelo con `python c09_paradoja.py`:

```
"""El programa paradójico: a cada detector de parada se le construye un programa D que lo contradice.

Uso: python c09_paradoja.py
"""
import inspect
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

def construir_D(detector):
    """Dado un supuesto detector `detector(programa) -> bool` («se detiene»), devuelve el programa D."""
    def D():
        if detector(D):          # el detector dice que D se detiene...
            while True:          # ...entonces D se queda dando vueltas
                pass
        return "D se detuvo"     # el detector dice que no se detiene: D se detiene
    return D

# Tres detectores candidatos
def siempre_si(programa):
    return True

def siempre_no(programa):
    return False

def sin_bucles(programa):
    """«Se detiene si el código no contiene un while». Mira el texto, no ejecuta."""
    return "while" not in inspect.getsource(programa)

for detector in (siempre_si, siempre_no, sin_bucles):
    D = construir_D(detector)
    dice = detector(D)
    print(f"\nDetector «{detector.__name__}»: sobre D dice «{'se detiene' if dice else 'no se detiene'}».")
    if dice:
        print("  D entra al while True: no se detiene nunca. El detector se equivocó.")
    else:
        print(f"  Se ejecuta D de verdad y devuelve «{D()}»: se detuvo. El detector se equivocó.")
```

**Qué observar:** los tres detectores se equivocan, cada uno por su lado. `siempre_si` dice «se detiene», y entonces `D` entra al `while True` (el programa no lo ejecuta, porque no volvería: lo lee en el código). Los otros dos dicen «no se detiene» y `D` se detiene de inmediato. En los tres, la respuesta falsa es consecuencia de lo que el propio detector contestó. Agrega un cuarto detector con tu mejor idea (por ejemplo, uno que cuente líneas) y comprueba que el programa también lo derrota. Para cualquier detector que escribas, `construir_D(detector)` es un contraejemplo.

## Reconocible y co-reconocible: decidible es ambas cosas

Un lenguaje $L$ es **co-reconocible** (*co-Turing-recognizable*) si su complemento $\overline{L} = \Sigma^* \setminus L$ es reconocible. Para $A_{\text{MT}}$: reconocible sí, co-reconocible no, como veremos en la sección siguiente. Un decididor lo es todo: sirve para reconocer $L$ y para reconocer $\overline{L}$ (basta invertir su respuesta). Y el recíproco también vale, que es lo que hace útil la idea.

**Teorema 9.7** (decidible = reconocible y co-reconocible). Un lenguaje $L$ es decidible si y solo si $L$ y $\overline{L}$ son reconocibles.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-dec-reco).** ($\Rightarrow$) Si $M$ decide $L$, $M$ reconoce a $L$; y la máquina que ejecuta $M$ e invierte la respuesta (aceptar por rechazar y rechazar por aceptar) decide, y por lo tanto reconoce, a $\overline{L}$.

($\Leftarrow$) Sean $M_1$ una MT que reconoce a $L$ y $M_2$ una que reconoce a $\overline{L}$. Construimos $N$ con entrada $w$: simula **en paralelo** a $M_1$ y a $M_2$ con $w$, alternando un paso de cada una (con dos cintas, una para cada simulación). Si $M_1$ acepta, $N$ acepta; si $M_2$ acepta, $N$ rechaza. Toda cadena $w$ está en $L$ o en $\overline{L}$, y entonces $M_1$ o $M_2$ acepta tras un número finito de pasos; como cada una se simula paso a paso, $N$ llega a la que acepta aunque la otra cicle. Así que $N$ se detiene siempre y decide $L$. $\blacksquare$

∎

Es la formalización de las dos ventanillas: dos funcionarios, uno que confirma los «sí» y otro que confirma los «no», trabajando a la vez, siempre darán una respuesta. Lo que impide la respuesta, entonces, es que un lado no tenga funcionario.

*Diagrama: **Dos reconocedores en paralelo.** La entrada $w$ se copia a dos máquinas, $M_1$ (reconoce $L$) y $M_2$ (reconoce $\overline{L}$), dibujadas lado a lado. Debajo, una línea de tiempo con paso 1, paso 2, paso 3, … en la que cada paso alterna una celda de $M_1$ (azul) y una de $M_2$ (naranja). Dos flechas de salida: si $M_1$ acepta, «$w \in L$: aceptar»; si $M_2$ acepta, «$w \notin L$: rechazar». Una nota dice que exactamente una de las dos acepta, tarde o temprano, así que $N$ siempre termina.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-diagrama-4))

> **Laboratorio interactivo: ¿Se detiene? Corre la sucesión de Collatz con un límite de pasos y mira por qué no hay respuesta general a la vista**
>
> Escribe un número $n$ y elige la regla (la de Collatz, $3n + 1$, o una variante $5n + 1$). El laboratorio traza la sucesión y dice cuántos pasos dio y cuál fue su máximo. Baja el límite de pasos y mira cómo el veredicto pasa de «llegó a 1» a «no lo sé»: un programa que simula no puede decir «no» nunca, solo «todavía no». Prueba 27, 97 y 871, y mira que con $5n + 1$ algunas sucesiones se repiten (ciclo, la respuesta es «no» de verdad) y otras crecen sin que nadie sepa si divergen.
>
> La escala vertical es logarítmica: así caben el 27 y su máximo de 9.232. Verde, llegó a 1; naranja, la sucesión repitió un valor (ciclo, nunca llegará a 1); ámbar, el programa se quedó sin pasos y no puede decir nada. La línea punteada es el límite de pasos.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-lab-2

*Diagrama: **La sucesión de Collatz desde 27.** Un gráfico de línea con los 112 valores de la sucesión, del paso 0 al 111, que sube desde 27, oscila y alcanza 9.232 hacia el paso 77, antes de caer hasta 1. Un marcador señala el máximo. Una línea punteada marca la altura de 27 como referencia. Debajo, una tabla pequeña con los tres números del capítulo: 27 llega en 111 pasos con máximo 9.232; 97 en 118 pasos (el que más tarda por debajo de 100); 871 en 178 pasos con máximo 190.996 (el que más tarda por debajo de 1.000).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-diagrama-5))

### Práctica (en la terminal): Collatz: el reconocedor que nunca puede decir «no»

Vas a escribir la simulación de Collatz con un límite de pasos y ver cuándo responde «sí» y cuándo solo puede decir «no lo sé». Usa la carpeta `teoria` y su entorno virtual del ejercicio anterior.

Guarda este programa como `c09_collatz.py`:

```
"""La sucesión de Collatz y el límite de pasos: un reconocedor que nunca puede decir «no».

Uso: python c09_collatz.py [n] [límite_de_pasos]
"""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

def collatz(n, limite):
    """Devuelve (pasos, máximo) si n llega a 1 dentro del límite; (None, máximo) si no."""
    pasos, maximo = 0, n
    while n != 1:
        if pasos >= limite:
            return None, maximo
        n = n // 2 if n % 2 == 0 else 3 * n + 1
        pasos += 1
        maximo = max(maximo, n)
    return pasos, maximo

n = int(sys.argv[1]) if len(sys.argv) > 1 else 27
limite = int(sys.argv[2]) if len(sys.argv) > 2 else 1000
pasos, maximo = collatz(n, limite)
if pasos is None:
    print(f"{n}: no llegó a 1 en {limite} pasos (máximo visto {maximo}). ¿Diverge, cicla o falta tiempo? No lo sé.")
else:
    print(f"{n}: llega a 1 en {pasos} pasos, con máximo {maximo}")

for tope in (100, 1000, 10000):
    mejor = max(range(1, tope), key=lambda k: collatz(k, 10**6)[0])
    p, m = collatz(mejor, 10**6)
    print(f"Entre 1 y {tope - 1}, el que más tarda es {mejor}: {p} pasos, máximo {m}")
```

Córrelo con los comandos de abajo.

```
python c09_collatz.py
python c09_collatz.py 27 50
python c09_collatz.py 871
```

**Qué observar:** 27 llega a 1 en 111 pasos con máximo 9.232; con el límite en 50 el programa no puede afirmar nada: el máximo visto es 1.780 y la respuesta es «no lo sé». El número que más tarda bajo 100 es 97 (118 pasos); bajo 1.000, 871 (178 pasos, máximo 190.996); bajo 10.000, 6.171 (261 pasos). Aumentar el límite nunca convierte «no lo sé» en «no»: solo los «sí» se confirman.

## Un lenguaje que no es ni siquiera reconocible

Ahora podemos pasar de una máquina que a veces calla a una pregunta que ninguna máquina puede ni siquiera confirmar.

**Teorema 9.8** (un lenguaje no reconocible). $\overline{A_{\text{MT}}}$, el complemento de $A_{\text{MT}}$, no es reconocible. Lo mismo vale para $\overline{\text{PARADA}_{\text{MT}}}$.

**Demostración · [Teorema 9.8](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-no-reconocible).** Por el teorema [Teorema 9.4](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-amt-reconocible), $A_{\text{MT}}$ es reconocible. Si $\overline{A_{\text{MT}}}$ también lo fuera, el teorema [Teorema 9.7](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-dec-reco) diría que $A_{\text{MT}}$ es decidible, lo que contradice el teorema [Teorema 9.5](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada). Para la parada, igual: $\text{PARADA}_{\text{MT}}$ es reconocible y no decidible, así que su complemento no puede ser reconocible. $\blacksquare$

∎

Eso completa el mapa. Todo lenguaje cae en uno de cuatro lugares: decidible; reconocible pero no co-reconocible (como $A_{\text{MT}}$); co-reconocible pero no reconocible (como $\overline{A_{\text{MT}}}$); o ni lo uno ni lo otro. Para este último cuarto hay candidatos. El lenguaje $EQ_{\text{MT}}$ de las parejas de máquinas que reconocen el mismo lenguaje está ahí: no se puede confirmar ni que dos programas son equivalentes ni que son distintos. Se demuestra en el [capítulo 10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html).

*Diagrama: **El mapa de los lenguajes.** Tres óvalos concéntricos y uno que se cruza. El grande, «todos los lenguajes», contiene dos óvalos que se solapan: «reconocibles» (izquierda) y «co-reconocibles» (derecha). La intersección, «decidibles», contiene un óvalo más pequeño con «regulares» y «libres de contexto», y marca $A_{\text{AFD}}$, $A_{\text{GLC}}$. La zona de reconocibles que no son co-reconocibles marca $A_{\text{MT}}$ y $\text{PARADA}_{\text{MT}}$. La de co-reconocibles que no son reconocibles marca $\overline{A_{\text{MT}}}$ y $E_{\text{MT}}$. Fuera de ambos óvalos queda $EQ_{\text{MT}}$. Una nota dice «la mayoría de los lenguajes está en la zona exterior: hay una cantidad no contable de lenguajes y solo una cantidad contable de máquinas».* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#09-diagrama-6))

La intuición de por qué se pierde el «no»: para confirmar un «sí» basta una **evidencia finita** (la ejecución que termina y acepta). Para confirmar «nunca termina» no hay evidencia finita que valga en general, porque siempre cabe la posibilidad de que termine un paso más adelante.

## Lo que esto significa para un programador: no existe el depurador perfecto

El teorema de Turing se lee en el trabajo diario así: **ninguna herramienta puede analizar cualquier programa y decir, sin falla, si termina**. Lo mismo para sus parientes: si el programa algún día imprime algo, si usa memoria sin liberar, si el valor de una variable es siempre positivo. El [capítulo 10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html) demuestra el teorema de Rice, que dice que casi toda pregunta sobre el comportamiento de un programa cae en esta categoría.

Eso no quiere decir que los analizadores sean inútiles; quiere decir que **eligen en qué equivocarse**:

- **Tiempos límite** (*timeouts*). Los sistemas de **integración continua** (*continuous integration*, los que prueban el código en cada cambio), los navegadores («esta página no responde») y los sistemas operativos matan lo que tarda demasiado. Es un reconocedor con límite: afirma «terminó» con certeza y, pasado el límite, solo puede decir «no lo sé» (como en el laboratorio de Collatz).
- **Análisis estático aproximado** (*static analysis*). Los compiladores y los *linters* (revisores automáticos de estilo y errores) dan alertas que pueden ser falsas (dicen «puede haber un error» donde no lo hay) o callar (no ven errores que sí hay). Un análisis que nunca da falsas alarmas y nunca calla sobre una propiedad de comportamiento general no puede existir.
- **Probadores de terminación.** Existen herramientas que intentan demostrar que un programa termina, como el proyecto Terminator de Byron Cook, Andreas Podelski y Andrey Rybalchenko (2006), que se probó con controladores de dispositivos de Windows. Cuando no pueden demostrarlo, contestan «no sé», no «no termina».
- **Lenguajes que renuncian a la generalidad.** Los asistentes de demostración como Coq (hoy Rocq), Agda y Lean solo aceptan funciones que demuestran terminar (por ejemplo, con recursión sobre estructuras que se achican). A cambio de esa restricción ganan una certeza: todo programa que aceptan, termina. Es la forma elegante de esquivar el teorema: se acota el lenguaje hasta que la pregunta es decidible.

> **En la práctica.** **Dos lugares donde la parada se ve.** En un compilador de optimización, la pregunta «¿este código se puede borrar porque nunca se ejecuta?» es, en el fondo, una variante de la parada, y por eso los compiladores borran solo lo que pueden demostrar que no se usa, y dejan el resto aunque en la práctica nunca corra. Y en los antivirus: Fred Cohen mostró en los años ochenta que decidir si un programa es un virus es, en general, indecidible, de modo que los antivirus combinan firmas, análisis heurístico y ejecución en un entorno aislado, y aceptan falsos positivos y negativos.

Un último eco. El castor afanoso del [capítulo 8](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html) es una función, $\Sigma(n)$ (los unos que escribe la mejor máquina de $n$ estados antes de detenerse), que **no es computable**: crece más rápido que cualquier función que una máquina pueda calcular. Radó demostró que crece más que toda función computable. La razón se ve con su pariente $S(n)$, el máximo de pasos que da una máquina de $n$ estados que se detiene: si $S$ fuera computable, se podría decidir la parada para máquinas con $n$ estados simulándolas hasta $S(n)$ pasos, y eso contradice el teorema de Turing. Y en el otro extremo está Collatz, un programa de cinco líneas cuya parada nadie conoce. John Conway demostró en 1972 que las generalizaciones de Collatz, con reglas distintas según el resto módulo un número, ya son indecidibles en general; pero para $3n + 1$ nadie sabe. La indecidibilidad no vive en lugares exóticos: está en el borde de problemas que caben en una servilleta.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Demuestra que $A_{\text{AFN}} = \{\langle N, w \rangle : N \text{ es un AFN que acepta } w\}$ es decidible.

**Pista.** Ya sabes pasar de un AFN a un AFD.

**Solución.** La máquina recibe $\langle N, w \rangle$, aplica la construcción de subconjuntos (capítulo 3) para obtener un AFD $B$ con $L(B) = L(N)$, y ejecuta sobre $\langle B, w \rangle$ el decididor de $A_{\text{AFD}}$ del teorema [Teorema 9.2](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-afd-dec), respondiendo lo mismo. La construcción termina porque produce a lo sumo $2^{|Q|}$ estados.

**Ejercicio 9.2** ★☆☆. Clasifica cada lenguaje como decidible o no sabemos (por ahora), y justifica en una línea: (a) las parejas $\langle M, w \rangle$ tales que $M$ acepta $w$ **en a lo sumo 1.000 pasos**; (b) las parejas $\langle M, w \rangle$ tales que $M$ acepta $w$ **en algún momento**.

**Pista.** En (a) la simulación tiene tope; en (b), no.

**Solución.** (a) Decidible: se simula a $M$ con $w$ durante 1.000 pasos y se acepta si aceptó dentro del tope; la simulación siempre termina. (b) Es $A_{\text{MT}}$, que es indecidible por el teorema [Teorema 9.5](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada) (aunque es reconocible).

**Ejercicio 9.3** ★★☆. Demuestra que los lenguajes decidibles son cerrados bajo unión y complemento, y que los reconocibles son cerrados bajo unión pero no bajo complemento.

**Pista.** Para el complemento de los reconocibles, usa el lenguaje $A_{\text{MT}}$.

**Solución.** Decidibles: si $M_1$ y $M_2$ son decididores, la máquina que ejecuta ambas y acepta si alguna acepta es decididor de la unión; invertir la respuesta de un decididor decide el complemento. Reconocibles: para la unión se simulan en paralelo $M_1$ y $M_2$ y se acepta si una acepta (si se simularan una tras otra, la primera podría ciclar). Para el complemento: $A_{\text{MT}}$ es reconocible y su complemento no lo es (teorema [Teorema 9.8](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-no-reconocible)).

**Ejercicio 9.4** ★★☆. Sea $L_d = \{\langle M \rangle : M \text{ es una MT que no acepta } \langle M \rangle\}$ el lenguaje de la diagonal. Demuestra que $L_d$ no es reconocible.

**Pista.** Supón que $M^*$ lo reconoce y pregúntate qué pasa con $M^*$ sobre $\langle M^* \rangle$.

**Solución.** Si $M^*$ reconociera a $L_d$, entonces $M^*$ acepta $\langle M^* \rangle \iff \langle M^* \rangle \in L_d \iff M^*$ no acepta $\langle M^* \rangle$: contradicción. Obsérvese que aquí no hizo falta ningún decididor hipotético: la diagonal sola basta. Es el lenguaje que $D$ del teorema [Teorema 9.5](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada) intentaba decidir.

**Ejercicio 9.5** ★★★. Demuestra que todo lenguaje reconocible e infinito tiene un subconjunto infinito decidible. (Pista de uso: $A_{\text{MT}}$ es infinito y reconocible.)

**Pista.** Usa un reconocedor para listar las cadenas del lenguaje en el orden en que aparecen, y quédate solo con las que son más largas, en orden alfabético, que todas las ya elegidas.

**Solución.** Sea $M$ un reconocedor de $L$. Ordenamos $\Sigma^*$ por longitud y luego alfabéticamente: $s_1, s_2, \ldots$. Se ejecutan en paralelo (alternando pasos, con cada vuelta agregando una simulación nueva) las simulaciones de $M$ sobre $s_1, s_2, \ldots$ y se listan en el orden en que aceptan: $y_1, y_2, \ldots$ (infinitas, porque $L$ es infinito). Sea $S$ el subconjunto formado por los $y_k$ que son estrictamente mayores, en ese orden de cadenas, que todos los $y_j$ anteriores; $S$ es infinito. Para decidir si $w \in S$: se ejecuta la lista hasta que aparezca el primer $y_k$ mayor o igual que $w$ (tiene que aparecer, porque la lista es infinita y hay solo un número finito de cadenas menores que $w$). Todos los $y_j$ anteriores son menores que $w$. Si $y_k = w$, entonces $w \in S$; si $y_k > w$, entonces $w \notin S$, porque ya apareció uno mayor antes de que (si acaso) apareciera $w$. La máquina siempre termina.

**Ejercicio 9.6** ★★★. Una empresa promete un «analizador de código perfecto» que, para cualquier programa y entrada, informa «termina» o «no termina», siempre acertando, y dice que su producto jamás tarda más de un minuto. Explica con el capítulo por qué la promesa es imposible, y qué versiones honestas del producto sí existen.

**Pista.** ¿Qué pasa si el analizador se aplica al programa $D$ construido a partir de él?

**Solución.** Un analizador perfecto sería un decididor de $\text{PARADA}_{\text{MT}}$, imposible por el teorema [Teorema 9.6](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html#c9-parada-def) (con programas de un lenguaje de propósito general, equivalentes a las MT). Además, el programa $D$ construido a partir del analizador lo contradice, tarde un minuto o un siglo. Las versiones honestas: aceptan tres respuestas («termina», «no termina», «no sé») y solo prometen acertar cuando responden; o restringen el lenguaje de los programas (sin recursión general, con bucles acotados), o dan un tiempo límite y responden «no sé» al agotarlo.

## La idea clave

Una máquina decide un lenguaje si siempre responde, y lo reconoce si solo está obligada a responder «sí» cuando corresponde. La pertenencia y el vacío de autómatas finitos y de gramáticas libres de contexto son decidibles, pero la pregunta «¿esta máquina de Turing acepta esta cadena?» no lo es: si un decididor $H$ existiera, el programa $D$ que invierte su respuesta sobre su propio código lo contradiría, con la diagonal de Cantor como molde. El problema de la parada es reconocible (basta simular) y no decidible, y un lenguaje es decidible exactamente cuando él y su complemento son reconocibles, de modo que el complemento de la parada no es ni siquiera reconocible. Para el programador: el depurador perfecto no existe, y cada herramienta real escoge en qué se equivoca. Si un programa pudiera predecir a todos los programas, podría predecirse a sí mismo y contradecirse.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre reconocer y decidir un lenguaje?**
  Respuesta: Reconocer exige aceptar exactamente las cadenas del lenguaje, pero con las demás puede rechazar o ciclar. Decidir exige además que la máquina se detenga con toda entrada.
- **¿Por qué $EQ_{\text{AFD}}$ es decidible?**
  Respuesta: Porque con la construcción producto se arma el AFD de la diferencia simétrica de los dos lenguajes, y los dos son iguales si y solo si ese autómata no acepta nada, lo que se decide marcando estados alcanzables.
- **¿Qué contradicción aparece cuando $D$ recibe su propio código?**
  Respuesta: $D$ acepta $\langle D \rangle$ si y solo si el supuesto decididor $H$ rechaza $\langle D, \langle D \rangle \rangle$, es decir, si y solo si $D$ no acepta $\langle D \rangle$.
- **¿Por qué $A_{\text{MT}}$ es reconocible aunque no sea decidible?**
  Respuesta: Porque la máquina universal simula a $M$ con $w$ y acepta si $M$ acepta. Si $M$ cicla, la simulación cicla: no hay forma de saber desde fuera que no va a terminar.
- **¿Por qué el complemento de $A_{\text{MT}}$ no es reconocible?**
  Respuesta: Si lo fuera, $A_{\text{MT}}$ sería reconocible y co-reconocible, y el teorema de «decidible = reconocible y co-reconocible» lo haría decidible.
- **¿Por qué un tiempo límite no resuelve el problema de la parada?**
  Respuesta: Porque solo confirma los «sí» que ocurren dentro del límite; pasado el límite, no distingue una ejecución lenta de una que nunca termina.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de recursión de Kleene y cómo permite que un programa se imprima a sí mismo (un *quine*)?
   Pista: busca «Kleene recursion theorem quine».
2. ¿Qué dice el primer teorema de incompletitud de Gödel y cómo se relaciona con la parada?
   Pista: busca «halting problem Gödel incompleteness proof».
3. ¿Qué es un oráculo para la parada y qué problemas siguen siendo indecidibles aun con él (la jerarquía aritmética)?
   Pista: busca «Turing jump arithmetical hierarchy».
4. ¿Hasta qué número se ha verificado la conjetura de Collatz y por qué eso no la demuestra?
   Pista: busca «Collatz conjecture verified computation 2^68 Barina».
5. ¿Por qué es indecidible saber si un juego de losetas (dominós de Wang) puede cubrir todo el plano?
   Pista: busca «Wang tiles undecidable Berger».

## Para saber más

### Para saber más

- [Problema de la parada](https://es.wikipedia.org/wiki/Problema_de_la_parada) · el artículo en castellano, con la prueba y su historia
- [Conjetura de Collatz](https://es.wikipedia.org/wiki/Conjetura_de_Collatz) · la sucesión, los resultados parciales y las generalizaciones de Conway
- [Teorema de Rice](https://es.wikipedia.org/wiki/Teorema_de_Rice) · preparación para el capítulo siguiente
- [Turing, «On Computable Numbers» (1936)](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf) · el artículo original, en inglés
- [Introduction to the Theory of Computation](https://math.mit.edu/~sipser/book.html) · la página del libro de Michael Sipser, con erratas y material, en inglés

---

# Reducciones y el teorema de Rice

*El capítulo 9 demostró con una diagonal que un problema es indecidible. Este capítulo trae la herramienta de uso diario: reducir. Si resolver B te permitiría resolver la parada, B es indecidible. Con ella caen el teorema de Rice, que dice que casi toda pregunta sobre lo que hace un programa es indecidible, y problemas de otro planeta: dominós, ecuaciones con enteros, fórmulas lógicas y la compresión perfecta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html.

El material de Computación está en proceso de curado: puede tener errores.

## Reducir: si pudiera resolver B, resolvería A

Un taller mecánico no sabe arreglar relojes, pero sí sabe arreglar motores. Si alguien le dice «traiga el reloj convertido en motor», el taller lo arregla y devuelve la respuesta. Para el cliente, **arreglar relojes se reduce a arreglar motores**: basta una traducción de ida, y la respuesta de vuelta sirve tal cual. Esa traducción dice algo sobre la dificultad: si arreglar motores fuera imposible, arreglar relojes lo sería también.

> **Imagínalo así.** Para pagar en otro país no hace falta saber hacer dinero: hace falta un cambista. Si tienes uno que convierte tus pesos a la moneda local (la reducción) y un cajero que cobra en ella (el solucionador de $B$), ya puedes pagar. El cambista tiene que terminar siempre: no puede hacer el trabajo del cajero en secreto.

Eso es una **reducción** (*reduction*) de $A$ a $B$: un método para resolver $A$ que usa, como **caja negra** (*black box*), un método para resolver $B$. Escribimos $A \le B$ y lo leemos «$A$ no es más difícil que $B$». El capítulo 9 ya hizo una sin nombrarla: si una máquina $R$ decidiera $\text{PARADA}_{\text{MT}}$, se podría decidir $A_{\text{MT}}$ (ejecutar $R$, y si dice «se detiene», simular). Como $A_{\text{MT}}$ no es decidible, tampoco lo es la parada.

La lógica de las reducciones siempre es la misma, y la dirección importa:

- Si $A \le B$ y $B$ es decidible, entonces $A$ es decidible (la caja negra existe).
- **Contrapositivo:** si $A \le B$ y $A$ es indecidible, entonces $B$ es indecidible.

El error más común es el inverso: para demostrar que $B$ es indecidible hay que reducir **un problema indecidible conocido a $B$** ($A_{\text{MT}} \le B$), y no al revés. Reducir $B$ a $A_{\text{MT}}$ solo diría que $B$ no es más difícil que $A_{\text{MT}}$, lo que no dice nada de $B$.

*Diagrama: **Reducir A a B.** Una entrada $w$ de $A$ pasa por la reducción $f$, que siempre termina y produce $f(w)$; esa entrada va a un decididor hipotético de $B$, cuya respuesta sale tal cual como respuesta de $A$. Las tres cajas juntas son el decididor de $A$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-diagrama-1))

## Reducciones por mapeo

La forma más sencilla de reducir es la de la analogía: una traducción de entradas, con la respuesta intacta.

**Definición 10.1** (reducción por mapeo). Una función $f : \Sigma^* \to \Sigma^*$ es **computable** (*computable*) si alguna máquina de Turing (*Turing machine*, MT), con $w$ en la cinta, se detiene con $f(w)$ en la cinta. El lenguaje $A$ es **reducible por mapeo** (*mapping reducible*, o *many-one reducible*) a $B$, y se escribe $A \le_m B$, si existe una función computable $f$ con

$$
w \in A \iff f(w) \in B \quad \text{para toda } w \in \Sigma^*.\tag{10.1}
$$

La función $f$ es la **reducción**.

**Teorema 10.2** (lo que hereda una reducción). Si $A \le_m B$, entonces: (a) si $B$ es decidible, $A$ es decidible; (b) si $B$ es reconocible, $A$ es reconocible; (c) si $A$ es indecidible, $B$ es indecidible; (d) si $A$ no es reconocible, $B$ tampoco.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-mapeo).** Sea $f$ la reducción y $M$ una máquina para $B$. (a) La máquina $N$: con $w$ de entrada, calcula $f(w)$, ejecuta $M$ sobre $f(w)$ y responde lo mismo. Por [(10.1)](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#eq:c10-mapeo), $N$ acepta $w$ exactamente cuando $f(w) \in B$, es decir, cuando $w \in A$. Si $M$ siempre termina, $N$ también (el cálculo de $f(w)$ termina por ser $f$ computable). (b) Es la misma $N$, solo que si $M$ solo reconoce, $N$ solo reconoce. (c) y (d) son los contrapositivos de (a) y (b). $\blacksquare$

∎

Si $f$ reduce $A$ a $B$, la misma $f$ reduce $\overline{A}$ a $\overline{B}$. Las reducciones por mapeo son más estrictas que la «caja negra» de la analogía, que puede consultar a $B$ muchas veces (una *reducción de Turing*, que consulta un **oráculo**, *oracle*: una caja negra que contesta sobre $B$); sirven justo por eso: conservan la reconocibilidad.

Veamos tres reducciones, que además dicen mucho de cómo es el truco: **la entrada de la reducción es una máquina y una cadena, y su salida es otra máquina diseñada para que su comportamiento refleje la pregunta.**

**Ejemplo 10.3** (de A_MT a la parada). $A_{\text{MT}} \le_m \text{PARADA}_{\text{MT}}$. La función $f$ envía $\langle M, w \rangle$ a $\langle M', w \rangle$, donde $M'$ es: «con la entrada $x$, ejecuta $M$ sobre $x$; si $M$ acepta, acepta; si $M$ rechaza, entra en un bucle infinito». Entonces $M'$ se detiene con $w$ si y solo si $M$ acepta $w$. (Las cadenas que no son codificaciones se envían a una cadena fija que no está en $\text{PARADA}_{\text{MT}}$.)

**Ejemplo 10.4** (de A_MT al lenguaje vacío). Sea $E_{\text{MT}} = \{\langle M \rangle : L(M) = \emptyset\}$. Entonces $A_{\text{MT}} \le_m \overline{E_{\text{MT}}}$. La función $f$ envía $\langle M, w \rangle$ a $\langle M_w \rangle$, donde $M_w$ es: «ignora tu entrada $x$; ejecuta $M$ sobre $w$; si acepta, acepta». Si $M$ acepta $w$, $M_w$ acepta **todo** y $L(M_w) = \Sigma^* \ne \emptyset$; si no, $L(M_w) = \emptyset$. Así, $M$ acepta $w \iff L(M_w) \ne \emptyset \iff \langle M_w \rangle \notin E_{\text{MT}}$. Por el teorema [Teorema 10.2](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-mapeo) y por el capítulo 9, $\overline{E_{\text{MT}}}$ es indecidible, y también $E_{\text{MT}}$. Más: con la observación del complemento, $\overline{A_{\text{MT}}} \le_m E_{\text{MT}}$, así que $E_{\text{MT}}$ ni siquiera es reconocible.

El segundo ejemplo da un lenguaje co-reconocible y no reconocible, el tercer lugar del mapa del capítulo 9. El cuarto, el de lo que ni se confirma ni se refuta, lo ocupa el teorema siguiente.

**Teorema 10.5** (la equivalencia de máquinas no es ni reconocible ni co-reconocible). Sea $EQ_{\text{MT}} = \{\langle M_1, M_2 \rangle : L(M_1) = L(M_2)\}$. Ni $EQ_{\text{MT}}$ ni su complemento son reconocibles.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-eq).** Para cada $\langle M, w \rangle$ sea $M_w$ la máquina del ejemplo anterior, que acepta todo si $M$ acepta $w$ y nada si no. Sea $M_\emptyset$ una máquina que rechaza todo, y $M_{\Sigma^*}$ una que acepta todo.

*$EQ_{\text{MT}}$ no es reconocible.* La función $\langle M, w \rangle \mapsto \langle M_\emptyset, M_w \rangle$ cumple: $M$ acepta $w \iff L(M_w) = \Sigma^* \ne \emptyset = L(M_\emptyset) \iff \langle M_\emptyset, M_w \rangle \notin EQ_{\text{MT}}$. Es una reducción $A_{\text{MT}} \le_m \overline{EQ_{\text{MT}}}$, así que $\overline{A_{\text{MT}}} \le_m EQ_{\text{MT}}$. Como $\overline{A_{\text{MT}}}$ no es reconocible, $EQ_{\text{MT}}$ tampoco, por [Teorema 10.2](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-mapeo), parte (d).

*$\overline{EQ_{\text{MT}}}$ no es reconocible.* La función $\langle M, w \rangle \mapsto \langle M_{\Sigma^*}, M_w \rangle$ cumple: $M$ acepta $w \iff L(M_w) = \Sigma^* = L(M_{\Sigma^*}) \iff \langle M_{\Sigma^*}, M_w \rangle \in EQ_{\text{MT}}$. Es una reducción $A_{\text{MT}} \le_m EQ_{\text{MT}}$, así que $\overline{A_{\text{MT}}} \le_m \overline{EQ_{\text{MT}}}$, y este último no puede ser reconocible. $\blacksquare$

∎

Esto responde la pregunta práctica: **no hay un método que confirme que dos programas son equivalentes, ni uno que confirme que son distintos**. El mismo truco, con $M_w$ cambiado, sirve para casi cualquier propiedad: es el **teorema de Rice** (*Rice's theorem*).

## El teorema de Rice, demostrado

Mira lo que tienen en común las preguntas «¿$L(M)$ es vacío?», «¿$L(M)$ es regular?», «¿$L(M)$ es infinito?», «¿$M$ acepta la cadena vacía?»: todas hablan del **lenguaje** de la máquina, de lo que hace, no de cómo está escrita. Henry Gordon Rice demostró en 1953 que todas son indecidibles, salvo las que son triviales.

Una **propiedad de lenguajes** (*language property*) es un conjunto $\mathcal{P}$ de lenguajes reconocibles. Es **no trivial** si algún lenguaje reconocible está en $\mathcal{P}$ y alguno no. El lenguaje asociado es

$$
L_{\mathcal{P}} = \{\langle M \rangle : M \text{ es una MT y } L(M) \in \mathcal{P}\}.\tag{10.2}
$$

**Teorema 10.6** (Rice, 1953). Si $\mathcal{P}$ es una propiedad de lenguajes no trivial, entonces $L_{\mathcal{P}}$ es indecidible.

**La idea.** Se repite el truco de $M_w$: de $\langle M, w \rangle$ se construye una máquina $M'$ cuyo lenguaje es «bueno» (está en $\mathcal{P}$) cuando $M$ acepta $w$, y «malo» ($\emptyset$) cuando no. Si pudiéramos decidir $L_{\mathcal{P}}$, decidiríamos $A_{\text{MT}}$.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-rice).** *Caso $\emptyset \notin \mathcal{P}$.* Como $\mathcal{P}$ es no trivial, hay una máquina $M_{\mathcal{P}}$ con $L(M_{\mathcal{P}}) \in \mathcal{P}$. Definimos $f(\langle M, w \rangle) = \langle M' \rangle$, donde $M'$ es: «con entrada $x$: 1. Ejecuta $M$ sobre $w$. Si $M$ no acepta (rechaza o cicla), $M'$ tampoco acepta (rechaza o cicla igual). 2. Si $M$ acepta $w$, ejecuta $M_{\mathcal{P}}$ sobre $x$ y da su respuesta».

La función $f$ es computable: solo escribe el texto de $M'$, con $\langle M \rangle$, $w$ y $\langle M_{\mathcal{P}} \rangle$ incrustados. Hay dos casos. Si $M$ acepta $w$, el paso 2 siempre se alcanza y $L(M') = L(M_{\mathcal{P}}) \in \mathcal{P}$. Si $M$ no acepta $w$, $M'$ no acepta nada y $L(M') = \emptyset \notin \mathcal{P}$. Entonces $\langle M, w \rangle \in A_{\text{MT}} \iff \langle M' \rangle \in L_{\mathcal{P}}$: $f$ reduce $A_{\text{MT}}$ a $L_{\mathcal{P}}$, y por [Teorema 10.2](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-mapeo), parte (c), $L_{\mathcal{P}}$ es indecidible.

*Caso $\emptyset \in \mathcal{P}$.* Sea $\overline{\mathcal{P}}$ la propiedad de los lenguajes reconocibles que **no** están en $\mathcal{P}$. Es no trivial y no contiene a $\emptyset$, así que el caso anterior da que $L_{\overline{\mathcal{P}}}$ es indecidible. Pero $L_{\overline{\mathcal{P}}}$ es el complemento de $L_{\mathcal{P}}$ (dentro de las codificaciones válidas de máquinas), y un decididor de uno daría un decididor del otro invirtiendo su respuesta. Luego $L_{\mathcal{P}}$ es indecidible. $\blacksquare$

∎

*Diagrama: **La máquina $M'$ de Rice.** Con entrada $x$, primero ejecuta $M$ sobre $w$. Si $M$ acepta, se comporta como $M_{\mathcal{P}}$ sobre $x$ y $L(M') \in \mathcal{P}$; si no acepta, $M'$ no acepta nada y $L(M') = \emptyset \notin \mathcal{P}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-diagrama-2))

**Qué dice Rice y qué no.** Cubre cualquier propiedad que dependa solo del lenguaje:

| Pregunta sobre $M$ | ¿Rice la cubre? | Resultado |
|---|---|---|
| ¿$L(M)$ es vacío? ¿finito? ¿infinito? | sí | indecidible |
| ¿$L(M)$ es regular? ¿libre de contexto? | sí | indecidible |
| ¿$M$ acepta $\varepsilon$? ¿$L(M) = \Sigma^*$? | sí | indecidible |
| ¿$M$ tiene al menos 5 estados? | no: habla de la tabla, no del lenguaje | decidible: se cuentan |
| ¿$M$ se detiene con $\varepsilon$ en a lo sumo 100 pasos? | no: depende de los pasos | decidible: se simula |

La regla práctica: una propiedad que se puede leer en el **texto** del programa o que acota los **pasos** es decidible; una propiedad de lo que el programa **hace**, de su lenguaje, casi nunca lo es. Para programas reales: «¿esta función siempre devuelve cero?», «¿alguna vez imprime algo?», «¿dos funciones hacen lo mismo?» son indecidibles en general. Por eso los analizadores estáticos aproximan y a veces contestan «no sé».

### Práctica (en la terminal): Rice en Python: de «¿M(w) se detiene?» a «¿esta función siempre devuelve 0?»

Vas a construir la reducción de la demostración con funciones de Python y ver por qué un «detector de siempre devuelve 0» que se base en pruebas no puede ser perfecto. Usa la carpeta `teoria` y su entorno virtual.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

Guarda este programa como `c10_rice.py`:

```
"""La reducción de Rice en Python: de «¿M(w) se detiene?» a «¿esta función siempre devuelve 0?».

Uso: python c10_rice.py
"""
import sys
import threading
import time

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

def reduccion(M, w):
    """Construye Mp(x). Mp siempre devuelve 0 si M(w) se detiene, y no devuelve nada si M(w) cicla."""
    def Mp(x):
        M(w)           # si M(w) no se detiene, Mp tampoco
        return 0
    return Mp

def con_tiempo(f, x, segundos=0.3):
    """Ejecuta f(x) hasta `segundos`. Devuelve ('valor', v) o ('no sé', None)."""
    r = []
    hilo = threading.Thread(target=lambda: r.append(f(x)), daemon=True)
    hilo.start()
    hilo.join(segundos)
    return ("valor", r[0]) if r else ("no sé", None)

def detector_con_pruebas(f):
    """Un «detector de "siempre devuelve 0"» que solo prueba con unas entradas y un límite de tiempo."""
    for x in range(20):
        estado, v = con_tiempo(f, x)
        if estado == "no sé":
            return "no sé (se agotó el tiempo)"
        if v != 0:
            return "no: devuelve algo distinto de 0"
    return "sí, en las 20 pruebas"

def se_detiene_rapido(w):
    return w + 1

def cicla(w):
    while True:
        pass

def tarda_un_segundo(w):
    time.sleep(1)

for nombre, M in [("se_detiene_rapido", se_detiene_rapido), ("tarda_un_segundo", tarda_un_segundo), ("cicla", cicla)]:
    Mp = reduccion(M, 7)
    print(f"M = {nombre}: el detector contesta «{detector_con_pruebas(Mp)}»")
```

Córrelo con `python c10_rice.py`.

**Qué observar:** con la `M` que se detiene rápido, `Mp` siempre devuelve 0 y el detector acierta (con pruebas, no con una demostración). Con `tarda_un_segundo`, `Mp` también devuelve siempre 0, pero el detector se rinde: contesta «no sé», igual que con `cicla`, cuya `Mp` jamás devuelve nada. Desde afuera se ven iguales. Un detector perfecto decidiría la parada.

## El problema de correspondencia de Post: dominós indecidibles

Emil Post planteó en 1946 un problema que parece un solitario de papel. Se tiene una colección finita de **fichas de dominó**, cada una con una cadena arriba y otra abajo, que se pueden repetir. ¿Hay una sucesión de fichas (al menos una) tal que, puestas en fila, la cadena de arriba coincida con la de abajo? Es el **problema de correspondencia de Post** (*Post correspondence problem*, PCP).

$$
\text{PCP} = \{\langle P \rangle : P \text{ es una colección de fichas } \tbinom{u_1}{v_1}, \ldots, \tbinom{u_n}{v_n} \text{ con una sucesión } i_1 \ldots i_k \text{ tal que } u_{i_1} \cdots u_{i_k} = v_{i_1} \cdots v_{i_k}\}.\tag{10.3}
$$

**Ejemplo 10.7** (tres colecciones de dominós). **Con solución (la de Sipser).** Las fichas 1, `b/ca`; 2, `a/ab`; 3, `ca/a`; 4, `abc/c`. La sucesión más corta es 2, 1, 3, 2, 4: arriba, `a·b·ca·a·abc`; abajo, `ab·ca·a·ab·c`; las dos dan `abcaaabc`. **Otra con solución:** 1, `a/baa`; 2, `ab/aa`; 3, `bba/bb`, con 3, 2, 3, 1, que da `bbaabbbaa` en las dos filas. **Sin solución:** `abc/ab`, `ca/c` y `acc/ba`: en cada ficha arriba hay más letras que abajo, así que en cualquier fila arriba es más larga, y nunca coinciden.

*Diagrama: **La solución más corta de las fichas de Sipser.** Arriba, las cuatro fichas; debajo, la sucesión 2, 1, 3, 2, 4 con las dos filas, que dicen `abcaaabc` aunque los cortes de las fichas no coinciden.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-diagrama-3))

> **Laboratorio interactivo: Los dominós de Post: busca una sucesión que haga coincidir arriba y abajo en tres colecciones, dos con solución y una sin ella**
>
> Elige una colección y pulsa fichas para armar la fila. El laboratorio muestra las dos cadenas alineadas, resalta en rojo el momento en que dejan de ser compatibles (una vía muerta) y dice cuánto le sobra a la fila más larga. «Buscar la más corta» ejecuta una búsqueda en anchura. En la colección sin solución, mira por qué la búsqueda nunca termina con éxito: arriba siempre es más larga.
>
> Cada ficha tiene su color. Las dos filas se leen de izquierda a derecha y las letras de arriba y abajo quedan alineadas. Una letra roja es el primer desacuerdo: la fila ya no puede completarse. Si una fila es prefijo de la otra, lo que sobra es lo que las fichas siguientes tienen que alcanzar.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-lab-1

¿Por qué importa? Porque PCP es **indecidible**, y la demostración es el modelo de lo que se llama **historias de cómputo** (*computation histories*): se escribe una ejecución entera de una máquina como una cadena y se obliga, con fichas, a que cualquier coincidencia sea una ejecución legal.

**Teorema 10.8** (Post, 1946). PCP es indecidible.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-pcp-indec).** Reducimos $A_{\text{MT}}$ a PCP en dos pasos. Primero a una variante, el **PCP modificado** (*modified PCP*, MPCP), en la que la sucesión **tiene que empezar con la primera ficha**.

*Paso 1: $A_{\text{MT}} \le_m \text{MPCP}$.* Dada $\langle M, w \rangle$ con $w = w_1 \cdots w_n$, con estados $Q$ y alfabeto de cinta $\Gamma$, una configuración se escribe $u\,q\,v$ (la cinta $uv$ y el cabezal sobre el primer símbolo de $v$). Suponemos, como Sipser, que $M$ nunca intenta mover el cabezal a la izquierda de la celda 0. No se pierde generalidad: donde la máquina del capítulo 8 se quedaría quieta en esa celda, otra máquina equivalente marca la celda 0 y, al verla, da un paso a la derecha y vuelve. Las fichas son (arriba/abajo):

1. La primera: $\binom{\#}{\#\, q_0\, w_1 \cdots w_n\, \#}$.
2. Para cada transición $\delta(q, a) = (r, b, \text{D})$: $\binom{q\,a}{b\,r}$. Para cada $\delta(q, a) = (r, b, \text{I})$ y cada $c \in \Gamma$: $\binom{c\,q\,a}{r\,c\,b}$.
3. Copias: $\binom{a}{a}$ para cada $a \in \Gamma$, y $\binom{\#}{\#}$. Y $\binom{\#}{\sqcup\, \#}$, para extender la cinta con un blanco.
4. Limpieza: $\binom{a\, q_{\text{acepta}}}{q_{\text{acepta}}}$ y $\binom{q_{\text{acepta}}\, a}{q_{\text{acepta}}}$ para cada $a \in \Gamma$, y la última, $\binom{q_{\text{acepta}}\, \#\#}{\#}$.

*Corrección.* ($\Rightarrow$) Si $M$ acepta $w$ con configuraciones $C_0, \ldots, C_m$, se parte de la primera ficha (abajo queda $\#C_0\#$). Para cada $i < m$, las fichas de copia cubren por arriba los símbolos de $C_i$ y la de transición el trozo junto al cabezal (la de movimiento a la izquierda usa el símbolo que hay allí, que existe por la suposición); abajo queda escrito $C_{i+1}\#$. En $C_m$, las fichas de limpieza consumen la cinta junto a $q_{\text{acepta}}$ y la última cierra la diferencia. ($\Leftarrow$) En una coincidencia que empieza con la primera ficha, arriba solo avanza con fichas cuya parte de arriba continúa lo que abajo ya escribió: copias y transiciones, y como $M$ es determinista hay una sola transición aplicable, así que abajo agrega siempre la configuración siguiente. Las de limpieza y la última exigen $q_{\text{acepta}}$ ya escrito. Entonces la coincidencia existe solo si abajo escribió $C_0, \ldots, C_m$ con $C_m$ aceptadora: una ejecución aceptadora de $M$ con $w$.

*Paso 2: MPCP $\le_m$ PCP.* Sean $\star$ y $\lozenge$ símbolos nuevos ($\lozenge$ solo cierra la fila). Para $x = x_1 \cdots x_m$ sean $\star x = \star x_1 \star x_2 \cdots \star x_m$, $x\star = x_1 \star x_2 \cdots x_m \star$ y $\star x \star = \star x_1 \cdots \star x_m \star$. Cada ficha $\binom{u}{v}$ pasa a $\binom{\star u}{v \star}$; la primera, $\binom{u_1}{v_1}$, se agrega además como $\binom{\star u_1}{\star v_1 \star}$; y se agrega la de cierre $\binom{\star \lozenge}{\lozenge}$. ($\Rightarrow$) Dada una solución de MPCP (empieza con la ficha 1), se usa la primera ficha con $\star$ en las dos cadenas, luego las demás de la solución y al final la de cierre: las dos filas tienen las mismas letras y abajo va un $\star$ por delante, que el cierre iguala. ($\Leftarrow$) En una coincidencia del PCP, la primera ficha es la que viene de la primera de MPCP, la única cuyas dos cadenas empiezan con $\star$ (ninguna cadena es vacía); y como $\lozenge$ solo está en la ficha de cierre, esta es la última. Al borrar los $\star$ y el cierre queda una solución de MPCP. Como ambos pasos son funciones computables, $A_{\text{MT}} \le_m \text{PCP}$, y PCP es indecidible por [Teorema 10.2](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-mapeo), parte (c). $\blacksquare$

∎

*Diagrama: **Una computación escrita con dominós.** Una máquina de dos reglas con entrada `00`: trece fichas en fila. La fila de abajo va una configuración adelante, y al final las dos filas coinciden.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-diagrama-4))

Este resultado sirve como **trampolín** para otros problemas, porque PCP es más fácil de reducir que una máquina. Un uso que se ve enseguida, con las gramáticas libres de contexto (*context-free grammars*, GLC):

**Teorema 10.9** (la ambigüedad de las GLC es indecidible). El lenguaje $\{\langle G \rangle : G \text{ es una GLC ambigua}\}$ es indecidible.

**Demostración · [Teorema 10.9](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-ambigua).** Dada una colección $\binom{u_1}{v_1}, \ldots, \binom{u_n}{v_n}$ de PCP, sean $a_1, \ldots, a_n$ símbolos nuevos, uno por ficha. Se construye la gramática con símbolo inicial $S$ y reglas

$$
S \to A \mid B, \quad A \to u_i\, A\, a_i \mid u_i\, a_i, \quad B \to v_i\, B\, a_i \mid v_i\, a_i \quad (i = 1, \ldots, n).
$$

Una cadena que deriva $A$ tiene la forma $u_{i_1} \cdots u_{i_k}\, a_{i_k} \cdots a_{i_1}$, y la sucesión de índices se lee de los $a_i$ del final, así que cada cadena de $A$ tiene un solo árbol; lo mismo vale para $B$. Entonces, la gramática es ambigua si y solo si alguna cadena se deriva tanto de $A$ como de $B$, es decir, si y solo si existen $i_1 \ldots i_k$ con $u_{i_1} \cdots u_{i_k} = v_{i_1} \cdots v_{i_k}$: una solución de PCP. La construcción es computable. $\blacksquare$

∎

Esa es la razón de fondo por la que Yacc y Bison no pueden decidir si una gramática es ambigua y avisan de **conflictos** (*shift/reduce*, *reduce/reduce*): si no hay conflictos, la gramática no es ambigua; si los hay, puede serlo o no. (Los analizadores LR, que leen de izquierda a derecha, están en Compiladores.) Con la misma construcción, el ejercicio 5 muestra que decidir si dos gramáticas generan lenguajes sin cadenas en común es indecidible, y de ahí, con el complemento de lenguajes libres de contexto deterministas (los de $A$ y $B$ lo son), sale la equivalencia $EQ_{\text{GLC}}$ que el capítulo 9 dejó pendiente.

PCP es indecidible con 5 fichas (Turlough Neary, 2015) y decidible con 2 (Ehrenfeucht, Karhumäki y Rozenberg, 1982).

### Práctica (en la terminal): El solitario de Post: la solución más corta por búsqueda en anchura

Vas a buscar las soluciones de tres colecciones de dominós con un programa que explora las filas por longitud. Usa la carpeta `teoria` y su entorno virtual.

Guarda este programa como `c10_pcp.py`:

```
"""El problema de correspondencia de Post: búsqueda en anchura de la solución más corta.

Uso: python c10_pcp.py
"""
import sys
from collections import deque

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

INSTANCIAS = {
    "Sipser (4 fichas)": [("b", "ca"), ("a", "ab"), ("ca", "a"), ("abc", "c")],
    "3 fichas": [("a", "baa"), ("ab", "aa"), ("bba", "bb")],
    "sin solución": [("abc", "ab"), ("ca", "c"), ("acc", "ba")],
}

def resolver(fichas, profundidad=14):
    """Devuelve la sucesión más corta (índices desde 1) y la cadena, o (None, None) si no la hay hasta `profundidad`."""
    cola = deque((([i + 1], u, v)) for i, (u, v) in enumerate(fichas))
    vistos = set()
    while cola:
        sec, arriba, abajo = cola.popleft()
        if arriba == abajo:
            return sec, arriba
        if len(sec) >= profundidad:
            continue
        if not (arriba.startswith(abajo) or abajo.startswith(arriba)):
            continue                                  # vía muerta: ya no pueden coincidir
        sobrante = (arriba[len(abajo):], abajo[len(arriba):])   # lo que sobra de la cadena más larga
        if sobrante in vistos:
            continue
        vistos.add(sobrante)
        for i, (u, v) in enumerate(fichas):
            cola.append((sec + [i + 1], arriba + u, abajo + v))
    return None, None

for nombre, fichas in INSTANCIAS.items():
    sec, cadena = resolver(fichas)
    if sec:
        print(f"{nombre}: solución más corta {' '.join(map(str, sec))} -> {cadena}")
    else:
        print(f"{nombre}: ninguna solución hasta profundidad 14")
    if all(len(u) > len(v) for u, v in fichas):
        print("   (en todas las fichas, arriba es más largo que abajo: no puede haber solución)")
```

Córrelo con `python c10_pcp.py`. Después prueba tu propia colección: cambia la tercera por `("ab", "b")`, `("b", "ab")` y mira qué encuentra.

**Qué observar:** la colección de Sipser da `2 1 3 2 4` y `abcaaabc`; la segunda, `3 2 3 1` y `bbaabbbaa`; la tercera, ninguna solución hasta la profundidad 14, y el programa avisa por qué: arriba siempre es más larga. Que la búsqueda no encuentre nada no demuestra que no exista (la solución puede ser larguísima): solo el argumento de las longitudes lo demuestra.

## La validez en lógica de primer orden es indecidible (la lógica está en Lógica simbólica)

En la lógica proposicional, saber si una fórmula es verdadera con cualquier valuación es decidible: se prueban las $2^n$ filas de la tabla de verdad. La **lógica de primer orden** (*first-order logic*), con cuantificadores sobre un dominio posiblemente infinito, es otra cosa. Se dice que una fórmula es **válida** (*valid*) si es verdadera en toda interpretación, y el problema de la validez fue la pregunta de Hilbert, el *Entscheidungsproblem* del capítulo 1. Alonzo Church y Alan Turing la respondieron en 1936: no existe tal algoritmo.

**Teorema 10.10** (Church y Turing, 1936). El lenguaje de las fórmulas válidas de la lógica de primer orden,

$$
\text{VALIDEZ} = \{\langle \varphi \rangle : \varphi \text{ es válida}\},
$$

es indecidible.

**Demostración · [Teorema 10.10](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-validez).** Reducimos PCP a VALIDEZ. Sea $\binom{u_1}{v_1}, \ldots, \binom{u_n}{v_n}$ una colección sobre el alfabeto $\Sigma = \{s_1, \ldots, s_m\}$. El lenguaje de la fórmula tiene una constante $c$, un símbolo de función unario $f_s$ por cada letra $s \in \Sigma$ y un predicado binario $P$. Para una cadena $x = x_1 \cdots x_j$ escribimos $f_x(t) = f_{x_j}(\cdots f_{x_1}(t) \cdots)$. Sean

$$
\psi_1 = \bigwedge_{i=1}^{n} P\bigl(f_{u_i}(c),\, f_{v_i}(c)\bigr), \qquad \psi_2 = \forall x\, \forall y \Bigl(P(x, y) \to \bigwedge_{i=1}^{n} P\bigl(f_{u_i}(x),\, f_{v_i}(y)\bigr)\Bigr),
$$

$$
\varphi = (\psi_1 \wedge \psi_2) \to \exists z\, P(z, z).
$$

La idea: $P(x, y)$ dice «las fichas pueden armar arriba $x$ y abajo $y$». Hay que ver que $\varphi$ es válida si y solo si PCP tiene solución.

($\Leftarrow$) Sea $i_1 \ldots i_k$ una solución, y sea $\mathcal{I}$ cualquier interpretación que cumpla $\psi_1 \wedge \psi_2$. Veamos por inducción en $j$ que $P$ vale en el par $\bigl(f_{u_{i_1} \cdots u_{i_j}}(c),\, f_{v_{i_1} \cdots v_{i_j}}(c)\bigr)$. Para $j = 1$ es una parte de $\psi_1$. El paso de $j$ a $j + 1$ es $\psi_2$ aplicada a ese par con la ficha $i_{j+1}$, porque $f_{xy}(t) = f_y(f_x(t))$. Para $j = k$ las dos cadenas son iguales, así que el par es de la forma $(d, d)$ y $\mathcal{I} \models \exists z\, P(z, z)$. Como $\mathcal{I}$ era cualquiera, $\varphi$ es válida.

($\Rightarrow$) Supongamos $\varphi$ válida. Sea $\mathcal{I}$ la interpretación con dominio $\Sigma^*$, $c$ la cadena vacía, $f_s(x) = x s$ (agregar la letra $s$ al final) y $P(x, y)$ verdadero si y solo si hay $i_1 \ldots i_k$, con $k \ge 1$, tales que $x = u_{i_1} \cdots u_{i_k}$ e $y = v_{i_1} \cdots v_{i_k}$. $\mathcal{I}$ cumple $\psi_1$ (con $k = 1$) y $\psi_2$ (agregando una ficha a la sucesión). Por validez, $\mathcal{I} \models \exists z\, P(z, z)$: alguna cadena $z$ es a la vez $u_{i_1} \cdots u_{i_k}$ y $v_{i_1} \cdots v_{i_k}$, que es una solución de PCP. La fórmula $\varphi$ se escribe a partir de la colección con un programa. $\blacksquare$

∎

Primero, VALIDEZ es **reconocible**: por la **completitud de Gödel** (*Gödel's completeness theorem*) toda fórmula válida tiene una demostración, y se recorre la lista de todas hasta hallar la de $\varphi$ (la completitud está en el [capítulo 6 de Lógica simbólica](https://aaramirez.github.io/logica-simbolica/06-correccion-y-completitud.html)). Por el capítulo 9, el complemento («existe un contramodelo») no es reconocible. Segundo, la indecidibilidad se pierde al restringir el lenguaje: la lógica proposicional y la aritmética de Presburger (solo suma) son decidibles.

## Ecuaciones diofánticas: el décimo problema de Hilbert y el teorema de Matiyasevich

En 1900, David Hilbert propuso 23 problemas para el siglo que comenzaba. El décimo pedía **un procedimiento que, dada una ecuación polinomial con coeficientes enteros, decida en un número finito de pasos si tiene soluciones enteras**. Esas ecuaciones se llaman **diofánticas** (*Diophantine*), por Diofanto de Alejandría. Un ejemplo: $x^3 + y^3 + z^3 = k$.

Entre 1950 y 1961, Martin Davis, Hilary Putnam y Julia Robinson redujeron el problema a encontrar una sola ecuación diofántica cuyas soluciones crezcan de manera exponencial. En 1970, Yuri Matiyasevich, de 22 años, completó la prueba usando los números de Fibonacci. El resultado, llamado **teorema DPRM** (por las iniciales de los cuatro) o de Matiyasevich, dice algo más fuerte de lo que Hilbert preguntaba:

**Teorema 10.11** (Matiyasevich-Davis-Putnam-Robinson). Un conjunto $S \subseteq \mathbb{N}$ es reconocible si y solo si existe un polinomio $p(a, x_1, \ldots, x_m)$ con coeficientes enteros tal que $a \in S \iff \exists x_1, \ldots, x_m \in \mathbb{N}\; p(a, x_1, \ldots, x_m) = 0$.

La demostración es larga y no se reproduce aquí. Lo que sí se puede ver es lo que implica para nuestro mapa.

**Teorema 10.12** (el décimo problema de Hilbert). El lenguaje de los polinomios con coeficientes enteros que tienen una raíz entera,

$$
\text{DIOF} = \{\langle p \rangle : p \text{ tiene una raíz entera}\},
$$

es indecidible, aunque sí es reconocible (*Diophantine*, DIOF).

**Demostración · [Teorema 10.12](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-hilbert10).** Reconocible: se recorren todas las listas de enteros $(x_1, \ldots, x_m)$ por orden de tamaño y se acepta si alguna anula $p$. Indecidible: sea $S$ un conjunto reconocible e indecidible (por ejemplo, el de las máquinas que se detienen con su propio código). Por el teorema [Teorema 10.11](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-dprm) hay un polinomio $p$ con $a \in S \iff \exists x\, p(a, x) = 0$ sobre $\mathbb{N}$. La función que envía $a$ al polinomio $p(a, x_1, \ldots, x_m)$ (con $a$ sustituido) es computable, y reduce $S$ a DIOF: pasar de $\mathbb{N}$ a $\mathbb{Z}$ solo exige sustituir cada $x_j$ por una suma de cuatro cuadrados (el teorema de Lagrange dice que todo natural lo es). Como $S$ es indecidible, DIOF también. $\blacksquare$

∎

**Cada programa se puede reescribir como una ecuación**: «el programa se detiene» equivale a «la ecuación tiene solución».

El caso $x^3 + y^3 + z^3 = k$ muestra que esto no es abstracto: los cubos dan resto 0, 1 u 8 módulo 9, así que ninguna $k$ con resto 4 o 5 tiene solución. Para las demás no hay método general: las de $k = 33$ y $k = 42$ se hallaron con computadoras en 2019 (Booker y Sutherland), con números de 17 dígitos.

### Práctica (en la terminal): Sumas de tres cubos: una búsqueda acotada y soluciones enormes verificadas

Vas a buscar soluciones de $x^3 + y^3 + z^3 = k$ con números pequeños, y a verificar las soluciones gigantes que se encontraron con computadoras. Usa la carpeta `teoria` y su entorno virtual.

Guarda este programa como `c10_diofantica.py`:

```
"""Ecuaciones diofánticas: x³ + y³ + z³ = k, con una búsqueda acotada y una solución enorme verificada.

Uso: python c10_diofantica.py
"""
import sys
from itertools import product

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

COTA = 60
cubos = {}
for x, y, z in product(range(-COTA, COTA + 1), repeat=3):
    k = x ** 3 + y ** 3 + z ** 3
    if 1 <= k <= 50 and k not in cubos:
        cubos[k] = (x, y, z)

print(f"Con |x|, |y|, |z| <= {COTA}, hay solución para k = {sorted(cubos)}")
print("Sin solución en ese rango:", [k for k in range(1, 51) if k not in cubos])
print("Imposibles por módulo 9 (k mod 9 es 4 o 5):", [k for k in range(1, 51) if k % 9 in (4, 5)])

# Soluciones enormes que se encontraron con computadoras (las de 33 y 42, Booker y Sutherland, 2019)
GRANDES = {
    30: (-283059965, -2218888517, 2220422932),
    33: (8866128975287528, -8778405442862239, -2736111468807040),
    39: (134476, 117367, -159380),
    42: (-80538738812075974, 80435758145817515, 12602123297335631),
}
for k, t in GRANDES.items():
    print(f"{k} =", " + ".join(f"({n})³" for n in t), "->", sum(n ** 3 for n in t))
```

Córrelo con `python c10_diofantica.py`.

**Qué observar:** en el rango $|x|, |y|, |z| \le 60$ hay solución para 34 de los 50 valores. De los 16 que faltan, 12 son imposibles por el módulo 9 (resto 4 o 5); los otros cuatro (30, 33, 39 y 42) sí tienen solución, con números mucho mayores que 60, que el programa verifica con enteros de precisión arbitraria. Se encontraron buscando con computadoras, y basta una suma para comprobarlas. Lo que no existe es un método que, para toda $k$, decida si hay solución.

## La complejidad de Kolmogorov y su incomputabilidad (la información está en Teoría de la información)

¿Cuánta información tiene una cadena? Un millón de ceros se describe en una línea; una cadena aleatoria de un millón de bits no se describe con menos que ella misma. Solomonoff (1960), Kolmogorov (1965) y Chaitin (1966), por separado, lo formalizaron: fijado un lenguaje universal $U$ (una MT universal, o Python), la **complejidad de Kolmogorov** (*Kolmogorov complexity*) de $x$ es la longitud del programa más corto que imprime $x$ y se detiene:

$$
K(x) = \min\{|p| : U(p) = x\}.\tag{10.4}
$$

El lenguaje fijado cambia $K(x)$ solo en una constante que no depende de $x$. Se cumple $K(x) \le |x| + c$ (el programa «imprime $x$», con $x$ escrito dentro) y, por conteo, hay cadenas incompresibles: de cada longitud $n$ hay $2^n$ cadenas y menos de $2^n$ programas de longitud menor que $n$, así que alguna cadena de longitud $n$ tiene $K(x) \ge n$.

La compresión perfecta sería calcular $K$. Pero:

**Teorema 10.13** (K no es computable). No existe ninguna MT que, con $x$ de entrada, calcule $K(x)$.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-k-incomputable).** Supongamos que $K$ es computable, por un programa $\kappa$. Para cada $n$ sea $Q_n$ el programa: «recorre las cadenas en orden de longitud y alfabético; para cada una calcula $K$ con $\kappa$; imprime la primera con $K(x) \ge n$ y se detiene». Esa cadena existe (por el conteo de arriba), así que $Q_n$ termina e imprime una cadena $x_n$ con $K(x_n) \ge n$. Pero $Q_n$ es un programa de longitud $c + \log_2 n$ aproximadamente: el texto fijo de $Q_n$ (que incluye $\kappa$) cuesta una constante $c$ que no depende de $n$, y escribir el número $n$ cuesta unos $\log_2 n$ bits. Entonces $K(x_n) \le c + \log_2 n$. Para $n$ grande, $n > c + \log_2 n$, y llegamos a $n \le K(x_n) \le c + \log_2 n < n$, una contradicción. $\blacksquare$

∎

Es la paradoja de Berry («el menor entero que no se puede definir con menos de veinte palabras») convertida en teorema; las paradojas están en el [capítulo 11 de Elementos de la matemática](https://aaramirez.github.io/mate-logica-y-conjuntos/11-paradojas-y-zfc.html). Lo que sí se puede es **acotar $K$ por arriba**: cualquier compresor (`zlib`, `gzip`) da un programa que reconstruye $x$. La información, la entropía y la compresión real están en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html).

*Diagrama: **Quién se reduce a quién.** Al centro, $A_{\text{MT}}$; de él salen flechas hacia la parada, «$L(M) \ne \emptyset$», PCP y DIOF (las ecuaciones diofánticas); de PCP, hacia VALIDEZ y AMBIGÜEDAD; del complemento de $A_{\text{MT}}$, hacia $EQ_{\text{MT}}$. Las líneas punteadas unen cada problema con su complemento. Rosa: reconocible no decidible; verde: co-reconocible no decidible; naranja: ni lo uno ni lo otro. Aparte, Kolmogorov, que no usa una reducción.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-diagrama-5))

> **Laboratorio interactivo: El tablero de reducciones: une problemas con flechas y mira cómo se propaga la indecidibilidad**
>
> Pulsa un problema de partida y luego otro de llegada para agregar la flecha «se reduce a». Empiezas con $A_{\text{MT}}$ marcado como indecidible y tres problemas de autómatas marcados como decidibles. Cada flecha que sale de un problema indecidible vuelve indecidible al que recibe; las flechas imposibles (por ejemplo, de la parada a un problema decidible) se rechazan con su explicación. Elige una meta y encuentra la cadena de reducciones que la alcanza.
>
> Pulsa el problema A y luego el problema B para agregar «A se reduce a B». Verde: decidible, ya sabido. Rojo: demostrado indecidible por tu cadena de flechas. Las líneas punteadas unen un problema con su complemento, y la indecidibilidad pasa por ellas. Las flechas imposibles se rechazan con su explicación.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#10-lab-2

> **En la práctica.** **Rice en el trabajo diario.** Cuando un IDE (*integrated development environment*, el editor de programas) o una herramienta de análisis de seguridad marca «posible vulnerabilidad», habla de una propiedad del comportamiento, y por Rice no puede ser exacta: se diseñan para equivocarse hacia el lado que menos cuesta.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Para cada pregunta sobre una MT $M$, di si el teorema de Rice la cubre, y si es decidible: (a) ¿$L(M)$ es infinito?; (b) ¿$M$ tiene al menos 5 estados?; (c) ¿$M$ acepta $\varepsilon$?; (d) ¿$M$ se detiene con $\varepsilon$ en a lo sumo 100 pasos?; (e) ¿$L(M)$ contiene alguna cadena de longitud par?

**Pista.** Rice habla de propiedades del lenguaje. Las que dependen del texto de la máquina o de la cantidad de pasos no son del lenguaje.

**Solución.** (a), (c) y (e) son propiedades no triviales del lenguaje: Rice las cubre y son indecidibles. (b) habla de la tabla de la máquina: no la cubre, y es decidible (se cuentan los estados). (d) depende de los pasos, no solo del lenguaje: no la cubre y es decidible (se simulan 100 pasos).

**Ejercicio 10.2** ★☆☆. Demuestra que $\text{PARADA}_{\text{MT}} \le_m A_{\text{MT}}$ (la reducción contraria a la del ejemplo [Ejemplo 10.3](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-ej-parada)).

**Pista.** Construye una máquina que acepte siempre que $M$ se detenga, sin importar cómo.

**Solución.** Sea $f(\langle M, w \rangle) = \langle M'', w \rangle$, donde $M''$ es: «con entrada $x$, ejecuta $M$ sobre $x$; si $M$ acepta o rechaza, acepta». Entonces $M''$ acepta $w \iff M$ se detiene con $w$. Con este ejercicio y el ejemplo, la parada y $A_{\text{MT}}$ son equivalentes: cada una se reduce a la otra.

**Ejercicio 10.3** ★★☆. Demuestra con el teorema de Rice que $\text{REGULAR}_{\text{MT}} = \{\langle M \rangle : L(M) \text{ es regular}\}$ es indecidible.

**Pista.** Define la propiedad $\mathcal{P}$ de los lenguajes reconocibles que son regulares y comprueba que no es trivial con dos lenguajes del curso.

**Solución.** Sea $\mathcal{P}$ el conjunto de los lenguajes reconocibles que son regulares. No es trivial: $\emptyset$ es regular (está en $\mathcal{P}$), y $\{a^n b^n c^n : n \ge 0\}$ es reconocible y no es regular (no está). Entonces $L_{\mathcal{P}} = \text{REGULAR}_{\text{MT}}$ es indecidible por el teorema [Teorema 10.6](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-rice).

**Ejercicio 10.4** ★★☆. (a) Demuestra que la colección `{abc/ab, ca/c, acc/ba}` no tiene solución. (b) Encuentra la solución más corta de la colección `{ab/a, b/bb, a/ab}`.

**Pista.** En (a), compara la longitud de arriba y de abajo en cada ficha. En (b), prueba primero con una sola ficha y luego con parejas.

**Solución.** (a) En cada ficha arriba hay más letras que abajo (3 contra 2, 2 contra 1 y 3 contra 2), así que en toda fila de $k \ge 1$ fichas la cadena de arriba es estrictamente más larga: nunca coinciden. (b) Ninguna ficha sola sirve (`ab` contra `a`, `b` contra `bb`, `a` contra `ab`). La pareja 1, 2 da arriba `ab·b = abb` y abajo `a·bb = abb`: coinciden. La solución más corta es 1, 2.

**Ejercicio 10.5** ★★★. Usa la gramática de la demostración [Teorema 10.9](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-ambigua) para demostrar que decidir si $L(G_1) \cap L(G_2) = \emptyset$, con $G_1$ y $G_2$ gramáticas libres de contexto, es indecidible.

**Pista.** Mira por separado las gramáticas de $A$ y de $B$.

**Solución.** Dada una colección de PCP, sea $G_1$ la gramática con inicial $A$ y $G_2$ la de inicial $B$ (de la demostración). Una cadena está en $L(G_1) \cap L(G_2)$ si y solo si es $u_{i_1} \cdots u_{i_k}\, a_{i_k} \cdots a_{i_1} = v_{i_1} \cdots v_{i_k}\, a_{i_k} \cdots a_{i_1}$, es decir, si y solo si la colección tiene solución. La intersección es vacía si y solo si PCP no tiene solución. Como el vacío de la intersección sería decidible, PCP lo sería: contradicción con el teorema [Teorema 10.8](https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html#c10-pcp-indec).

**Ejercicio 10.6** ★★★. Demuestra que $K(x) \le |x| + c$ para alguna constante $c$, y que para todo $n$ existe una cadena $x$ con $|x| = n$ y $K(x) \ge n$.

**Pista.** Para la segunda parte, cuenta cuántos programas hay con menos de $n$ bits.

**Solución.** Primera parte: el programa «imprime $x$» tiene el texto de $x$ más una constante fija $c$ (el código de la instrucción de imprimir). Segunda parte: hay $2^n$ cadenas de longitud $n$ y a lo sumo $1 + 2 + \cdots + 2^{n-1} = 2^n - 1$ programas de longitud menor que $n$. Cada programa imprime a lo sumo una cadena, así que alguna cadena de longitud $n$ no tiene programa de longitud menor que $n$, es decir, $K(x) \ge n$.

## La idea clave

Una reducción por mapeo $A \le_m B$ traduce cada entrada de $A$ en una de $B$ conservando la respuesta, y así transfiere la indecidibilidad de $A$ a $B$. Con ella, $E_{\text{MT}}$ y $EQ_{\text{MT}}$ salen de $A_{\text{MT}}$, y el teorema de Rice extiende el truco a toda propiedad no trivial del lenguaje de una máquina: casi toda pregunta sobre lo que hace un programa es indecidible, salvo las que miran su texto o acotan sus pasos. Las historias de cómputo escritas con fichas dan la indecidibilidad de PCP, y de él la de la ambigüedad de gramáticas y la de la validez en primer orden. Las ecuaciones diofánticas y la complejidad de Kolmogorov muestran que el fenómeno vive en la aritmética y en la compresión. Para mostrar que un problema es difícil, se reduce a él uno que ya se sabe difícil.

## Pruébate

### Pruébate

- **¿En qué dirección hay que reducir para demostrar que un problema $B$ es indecidible?**
  Respuesta: De un problema indecidible conocido a $B$: $A_{\text{MT}} \le_m B$. Reducir $B$ a un problema indecidible no dice nada sobre $B$.
- **¿Qué hace el reductor de la demostración de Rice con la pareja $\langle M, w \rangle$?**
  Respuesta: Construye una máquina $M'$ que primero ejecuta $M$ sobre $w$ y, si $M$ acepta, se comporta como una máquina fija $M_{\mathcal{P}}$ cuyo lenguaje está en $\mathcal{P}$. Si $M$ no acepta, $M'$ no acepta nada.
- **¿Por qué «¿$M$ tiene al menos 5 estados?» es decidible aunque parezca una pregunta sobre $M$?**
  Respuesta: Porque habla del texto de la máquina y no de su lenguaje: basta contar. Rice solo cubre propiedades del lenguaje.
- **¿Qué muestran las fichas `abc/ab`, `ca/c`, `acc/ba`?**
  Respuesta: Una colección de PCP sin solución, porque en cada ficha arriba hay más letras que abajo y, en toda fila, la cadena de arriba es más larga.
- **¿Por qué la validez de primer orden es reconocible pero no decidible?**
  Respuesta: Reconocible, porque por la completitud de Gödel toda fórmula válida tiene una demostración que se encuentra recorriendo todas. No decidible, porque PCP se reduce a ella.
- **¿Por qué $K$ no es computable?**
  Respuesta: Si lo fuera, habría un programa corto $Q_n$ que imprime la primera cadena con $K \ge n$, y su longitud sería del orden de $\log n$, menor que $n$: contradicción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la jerarquía aritmética y cómo cada salto de Turing crea problemas más difíciles que la parada?
   Pista: busca «Turing jump arithmetical hierarchy».
2. ¿Qué es la constante Ω de Chaitin y por qué solo se pueden conocer unos pocos de sus bits?
   Pista: busca «Chaitin Omega halting probability».
3. ¿Qué es la aritmética de Presburger y por qué es decidible mientras que la de Peano no lo es?
   Pista: busca «Presburger arithmetic decidable».
4. ¿Qué es el problema de la palabra para grupos y qué demostraron Novikov y Boone?
   Pista: busca «word problem for groups Novikov Boone undecidable».

## Para saber más

### Para saber más

- [Teorema de Rice](https://es.wikipedia.org/wiki/Teorema_de_Rice) · el enunciado y ejemplos de propiedades indecidibles
- [Problema de correspondencia de Post](https://es.wikipedia.org/wiki/Problema_de_correspondencia_de_Post) · las fichas, ejemplos y las variantes decidibles
- [Décimo problema de Hilbert](https://es.wikipedia.org/wiki/D%C3%A9cimo_problema_de_Hilbert) · la historia desde 1900 hasta Matiyasevich
- [Complejidad de Kolmogorov](https://es.wikipedia.org/wiki/Complejidad_de_Kolmogorov) · la definición y la incomputabilidad

---

# Tiempo, P y NP

*Hasta aquí la pregunta era si una máquina puede responder. Ahora importa cuánto tarda. Hay problemas que se resuelven con un buen algoritmo en un instante y otros para los que solo se conoce probar todas las posibilidades, que con cien elementos tardaría más que la edad del universo. Lo curioso es que en muchos de estos últimos, si alguien te da la respuesta, comprobarla es rápido. Ese contraste entre encontrar y verificar define las clases P y NP, y la pregunta de si son la misma sigue abierta desde 1971 con un millón de dólares de premio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html.

El material de Computación está en proceso de curado: puede tener errores.

## Medir el tiempo de una máquina de Turing

Una cerradura de cuatro dígitos se abre probando los 10.000 códigos. Si el amigo que la instaló te susurra el código, abrirla cuesta un intento. Ese contraste entre buscar y comprobar es el hilo de todo el capítulo. Para hablar de él con precisión hace falta primero una regla para medir el trabajo, y la regla es la de siempre: contar pasos de una máquina de Turing, en el peor caso, en función del tamaño de la entrada.

**Definición 11.1** (tiempo de una máquina que decide). Sea $M$ una máquina de Turing que se detiene con toda entrada. Su **tiempo de ejecución** (*running time*) es la función $t_M : \mathbb{N} \to \mathbb{N}$ tal que $t_M(n)$ es el máximo número de pasos que $M$ da con una entrada de largo $n$. Un **paso** es una transición aplicada, incluida la que entra a $q_{\text{acepta}}$ o a $q_{\text{rechaza}}$. Para una función $t$, la clase $\text{TIME}(t(n))$ es el conjunto de los lenguajes decididos por alguna máquina de Turing con $t_M(n) = O(t(n))$.

La notación $O$ y el modelo de cómputo con costos unitarios están en [Algoritmos, capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html); aquí solo la usamos. Veamos la máquina del capítulo 8 que decide $\text{ABC} = \{a^n b^n c^n : n \ge 0\}$. Con $a^n b^n c^n$ da $4n^2 + 3n + 1$ pasos: $\varepsilon$ en 1, $abc$ en 8, $aabbcc$ en 23, $aaabbbccc$ en 46. La cuenta sale de leer la máquina. Cada una de las $n$ rondas marca una $a$, una $b$ y una $c$: ir hasta la $c$ cuesta $2n + 1$ pasos y volver hasta la $X$ más reciente, $2n$; son $4n + 1$ por ronda, y $4n^2 + n$ en total. Después, la comprobación final, que recorre las $Y$ y las $Z$ hasta el blanco, cuesta $2n + 1$. Como la entrada mide $m = 3n$, el tiempo es unos $\tfrac{4}{9}m^2$: la máquina corre en tiempo $O(m^2)$, y $\text{ABC} \in \text{TIME}(n^2)$.

*Diagrama: **Los pasos de la máquina de ABC.** Eje horizontal: $n$, de 0 a 10, y debajo el largo $m = 3n$ de la entrada. Eje vertical: los pasos, de 0 a 450. Los puntos (1, 8), (2, 23), (4, 77), (7, 218) y (10, 431) caen sobre la parábola $4n^2 + 3n + 1$. Un recuadro resume la cuenta: tiempo $O(m^2)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-1))

Hay una pregunta incómoda: ¿el tiempo depende de qué máquina elegimos? Una máquina con varias cintas hace menos trabajo que una de una sola. Pero la diferencia es pequeña, y se puede acotar.

**Teorema 11.2** (una cinta cuesta un cuadrado). Toda máquina de Turing de $k$ cintas que corre en tiempo $t(n) \ge n$ tiene una equivalente de una sola cinta que corre en tiempo $O(t(n)^2)$.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-multicinta).** Sea $M$ la máquina de $k$ cintas. La de una cinta, $S$, guarda en la suya el contenido de las $k$ cintas una detrás de otra, separadas por $\#$, y marca con un punto sobre un símbolo la posición de cada cabeza. Para dar un paso de $M$, $S$ recorre toda su cinta de izquierda a derecha, lee los $k$ símbolos marcados, y con una segunda pasada actualiza cada cinta y mueve su marca. Si una cabeza llega al borde de su zona, $S$ desplaza hacia la derecha el resto del contenido para abrir un espacio. Después de $t$ pasos de $M$, ninguna cinta tiene más de $t$ celdas usadas, así que la cinta de $S$ mide a lo sumo $k(t+1) + 1 = O(t)$. Cada paso de $M$ se simula con $O(t)$ pasos de $S$, y los $t(n)$ pasos con $O(t(n)^2)$, más $O(n)$ para armar la cinta inicial. $\blacksquare$

∎

Con el mismo argumento, un modelo de memoria de acceso directo (la RAM, *random access machine*, de Algoritmos) se simula con una máquina de Turing con otro costo polinomial. La conclusión práctica es la **tesis de Church-Turing extendida** (*extended Church-Turing thesis*): todos los modelos deterministas razonables se simulan entre sí con un costo polinomial. No es un teorema, porque «razonable» no está definido, y la computación cuántica del capítulo 13 pone la tesis en duda. Por eso la frontera entre lo que se calcula con trabajo razonable y lo que no se dibuja con polinomios: un polinomio sigue siendo un polinomio al pasar de un modelo a otro.

Queda un detalle de oficio. El tamaño de la entrada es el largo de su descripción como cadena. Un grafo se escribe con su matriz o con su lista de adyacencia, y las dos descripciones difieren en un factor polinomial, así que da igual. Los números se escriben en binario: el número $N$ ocupa $\lceil \log_2 (N+1) \rceil$ símbolos, no $N$. Escribirlo en unario lo hace exponencialmente más largo, y un algoritmo que parecía lento se vuelve «rápido» por simple trampa de escritura. En este capítulo, números en binario siempre.

## La clase P: lo que se resuelve en tiempo polinomial

> **Imagínalo así.** Piensa en el cartero que arma su ruta. Con diez cartas más, la ruta tarda un poco más. Un buen algoritmo se parece a eso: al duplicar la entrada, el trabajo se multiplica por un factor fijo (dos, cuatro, ocho). Un mal algoritmo se parece a probar todas las llaves de un llavero que se duplica cada vez que agregas una puerta: al agregar una puerta, el trabajo se duplica; con cien puertas, no hay universo que alcance.

**Definición 11.3** (la clase P)

$$
\text{P} = \bigcup_{k \ge 1} \text{TIME}(n^k).
$$

Un lenguaje está en **P** (*polynomial time*) si alguna máquina de Turing determinista lo decide en tiempo $O(n^k)$ para algún $k$. La definición tiene tres virtudes. Es robusta: por el teorema anterior no cambia con el modelo. Es cerrada: si encadenas un algoritmo polinomial con otro, o lo llamas un número polinomial de veces, sigue siendo polinomial, porque la suma, el producto y la composición de polinomios son polinomios. Y recoge lo que en la práctica se considera «resolvible»: casi todo algoritmo útil conocido tiene exponente chico, como $n$, $n \log n$, $n^2$ o $n^3$. Es verdad que $n^{100}$ es polinomial y absurdo, pero lo que importa es el abismo entre un polinomio y una exponencial, que verás en el laboratorio de más abajo.

Ya conoces miembros de P. Los lenguajes regulares se deciden en tiempo $n$ con el autómata finito determinista (AFD, *DFA*); los libres de contexto, en $O(n^3)$ con el algoritmo CYK (Cocke-Younger-Kasami) del capítulo 6. Dos ejemplos nuevos, con su demostración. El primero es el problema **CAMINO** (*PATH*): dado un grafo dirigido $G$ y dos nodos $s$ y $t$, ¿hay un camino de $s$ a $t$?

**Teorema 11.4** (CAMINO está en P). El lenguaje $\text{CAMINO}$ de las ternas $\langle G, s, t \rangle$, con $G$ un grafo dirigido que tiene un camino de $s$ a $t$, está en $\text{P}$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-camino).** Usa la búsqueda en anchura ([Algoritmos, capítulo 8](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html)). Se marca $s$. Mientras algún arco $(u, v)$ salga de un nodo marcado $u$ hacia un nodo $v$ sin marcar, se marca $v$. Al final, se acepta si $t$ quedó marcado. Es correcto: si $t$ es alcanzable por un camino $s = u_0, u_1, \ldots, u_r = t$, por inducción en $i$ se marca cada $u_i$; y si $t$ se marca, la cadena de marcas es un camino. Con $n$ nodos, cada vuelta marca uno nuevo o termina, así que hay a lo sumo $n$ vueltas, y cada vuelta revisa a lo sumo $n^2$ pares de nodos. El trabajo total es $O(n^3)$ con la matriz de adyacencia (con lista de adyacencia, $O(n + m)$), polinomial en el tamaño de $G$. $\blacksquare$

∎

El segundo es **PRIMOS-ENTRE-SÍ** (*RELPRIME*): dados $x$ e $y$ en binario, ¿su máximo común divisor es 1? Probar todos los divisores tomaría tiempo exponencial en el número de bits. El algoritmo de Euclides, que calcula $\gcd(x, y)$ reemplazando $(x, y)$ por $(y, x \bmod y)$, es polinomial.

**Teorema 11.5** (Euclides es polinomial). Si $x > y \ge 1$, entonces $x \bmod y < x/2$. En consecuencia, el algoritmo de Euclides termina en a lo sumo $2\log_2 x$ vueltas, y $\text{PRIMOS-ENTRE-SÍ} \in \text{P}$.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-euclides).** Si $y \le x/2$, entonces $x \bmod y < y \le x/2$. Si $y > x/2$, entonces el cociente es 1 y $x \bmod y = x - y < x/2$. Cada vuelta reemplaza $(x, y)$ por $(y, x \bmod y)$, y cada dos vueltas el mayor de los dos números se reduce al menos a la mitad. Por tanto hay a lo sumo $2\log_2 x$ vueltas, lineal en el número de bits de $x$, y cada vuelta es una división de números de ese tamaño, polinomial. $\blacksquare$

∎

Cuidado con una trampa común. El problema de la **suma de subconjuntos** tiene una programación dinámica que corre en $O(n \cdot t)$, donde $t$ es la meta. Parece polinomial, pero $t$ está escrita en binario con $\log_2 t$ bits, así que $t$ puede ser exponencial en el tamaño de la entrada. Es un algoritmo **pseudopolinomial** (*pseudo-polynomial*): polinomial en el valor de los números, no en su largo. El ejercicio 5 lo desarma.

## La clase NP con verificadores: un certificado que se comprueba rápido

Mira el sudoku del periódico. Resolverlo cuesta; comprobar uno ya resuelto, no: miras las nueve filas, las nueve columnas y las nueve cajas, y listo. A la solución que acompaña la respuesta la llamamos **certificado** (*certificate*): una prueba corta de que la respuesta es «sí».

**Definición 11.6** (verificador y NP). Un **verificador** (*verifier*) para un lenguaje $L$ es una máquina de Turing determinista $V$ tal que

$$
w \in L \iff \exists c \; (V \text{ acepta } \langle w, c \rangle),
$$

donde $c$ es el **certificado**. Un verificador es **polinomial** si corre en tiempo polinomial en $|w|$, y entonces basta mirar certificados con $|c| \le |w|^k$ para algún $k$ fijo: uno más largo no se podría ni leer. La clase **NP** (*nondeterministic polynomial time*, tiempo polinomial no determinista) es el conjunto de los lenguajes que tienen un verificador polinomial.

NP no significa «no polinomial»: ya verás por qué. El ejemplo de siempre es **HAMPATH** (ruta hamiltoniana, *Hamiltonian path*): dado un grafo dirigido $G$ y dos nodos $s$ y $t$, ¿hay un camino de $s$ a $t$ que pase por cada nodo exactamente una vez?

**Teorema 11.7** (HAMPATH está en NP). $\text{HAMPATH} \in \text{NP}$.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-hampath).** El certificado es una lista de nodos $c = (u_1, \ldots, u_n)$, que mide $n$ nombres de nodo, polinomial. El verificador comprueba que $u_1 = s$ y $u_n = t$, que cada nodo del grafo aparece exactamente una vez, y que cada par $(u_i, u_{i+1})$ es un arco. Son $O(n^2)$ comparaciones. Si hay camino hamiltoniano, ese es un certificado que $V$ acepta. Si $V$ acepta algún $c$, ese $c$ es un camino hamiltoniano. $\blacksquare$

∎

La figura lo muestra en Ciudad Ejemplo (cada avenida vale por dos arcos), con la versión del agente viajero en forma de pregunta de sí o no: dado un límite $k$, ¿hay un ciclo que pase por los 8 barrios, sin repetir, con costo total de a lo sumo $k$ km? El certificado es el ciclo C–P–B–R–E–D–V–M–C, y el verificador suma 3 + 6 + 2 + 5 + 3 + 2 + 3 + 2 = 26. Con $k = 26$ la respuesta es sí; con $k = 25$ es no. Como son 5.040 recorridos posibles, la fuerza bruta de la ciudad es instantánea (véase [Algoritmos, capítulo 14](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)). Con 30 barrios, serían $29!$, casi $10^{31}$.

*Diagrama: **Un certificado y su verificador.** A la izquierda, el mapa de Ciudad Ejemplo con sus 14 avenidas y su largo en km; en trazo grueso rosa, el ciclo propuesto, el certificado. A la derecha, el verificador $V(w, c)$ en cuatro pasos: que la lista empiece y termine en el mismo barrio, que cada barrio aparezca una vez, que cada par seguido sea una avenida y que la suma sea a lo sumo $k = 26$. Son unas 25 operaciones, y no dependen de cuántos ciclos posibles hay.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-2))

**Teorema 11.8** (P está dentro de NP). $\text{P} \subseteq \text{NP}$.

**Demostración · [Teorema 11.8](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-p-np).** Si $L \in \text{P}$, decidida por $M$, el verificador $V$ ignora el certificado: con la entrada $\langle w, c \rangle$ corre $M$ sobre $w$ y responde lo que $M$ responda. Corre en tiempo polinomial, y $w \in L$ si y solo si $V$ acepta $\langle w, c \rangle$ para algún (cualquier) $c$. $\blacksquare$

∎

Un verificador no dice cómo encontrar el certificado, solo cómo reconocerlo. Esa es toda la diferencia.

> **Laboratorio interactivo: Encontrar frente a verificar: resuelve un sudoku y luego comprueba una solución dada, con lo que cuesta cada uno**
>
> Elige un sudoku y pulsa «Resolver por fuerza bruta»: el laboratorio prueba dígitos casilla por casilla, retrocede cuando se equivoca y cuenta cada intento. Después pulsa «Comprobar»: verifica la cuadrícula actual con las 27 reglas (9 filas, 9 columnas, 9 cajas) y cuenta las lecturas. Cambia una casilla con un clic y mira qué regla falla. Compara el fácil, el difícil y el adversario, que desborda el tope de intentos.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-lab-1

## NP con máquinas no deterministas: la misma clase

En el capítulo 3 el no determinismo era un autómata que «adivina». Con las máquinas de Turing pasa lo mismo: una **máquina de Turing no determinista** (*nondeterministic Turing machine*, MT no determinista) tiene una función de transición con varias opciones, $\delta : Q \times \Gamma \to \mathcal{P}(Q \times \Gamma \times \{\text{I}, \text{D}\})$, y acepta si **alguna** rama de su computación llega a $q_{\text{acepta}}$. Su tiempo es la profundidad de su rama más larga, y $\text{NTIME}(t(n))$ es la clase de lenguajes decididos por una MT no determinista de ese tiempo, con todas las ramas detenidas.

**Teorema 11.9** (dos definiciones de NP). $\text{NP} = \bigcup_{k \ge 1} \text{NTIME}(n^k)$.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-ntm).** ($\subseteq$) Sea $V$ un verificador de $L$ con certificados de largo a lo sumo $n^k$ y tiempo $n^k$. La MT no determinista $N$, con entrada $w$, escribe en una cinta un certificado: en cada paso elige entre escribir un símbolo del alfabeto o parar, hasta $|w|^k$ símbolos, y luego corre $V$ sobre $\langle w, c \rangle$. Todas las ramas son polinomiales, y una rama acepta si y solo si algún $c$ hace que $V$ acepte: $N$ decide $L$ en tiempo polinomial.

($\supseteq$) Sea $N$ una MT no determinista que decide $L$ en tiempo $n^k$, con a lo sumo $b$ opciones en cada paso. Cada rama de largo a lo sumo $n^k$ queda determinada por la sucesión de sus elecciones, un número entre 1 y $b$ por paso. Esa sucesión es el certificado, de largo $O(n^k)$. El verificador $V$, con $\langle w, c \rangle$, simula $N$ sobre $w$ siguiendo en cada paso la elección que dice $c$, y acepta si la simulación llega a $q_{\text{acepta}}$. Corre en tiempo polinomial, y $w \in L$ si y solo si alguna rama acepta, es decir, si y solo si algún certificado hace que $V$ acepte. $\blacksquare$

∎

Los dos puntos de vista son la misma idea. Con un verificador, la prueba la trae alguien de afuera; con una máquina no determinista, la máquina la adivina; y el certificado es la secuencia de las elecciones acertadas. La figura las junta.

*Diagrama: **Verificador y máquina no determinista.** A la izquierda, el verificador: recibe la instancia $w$ y el certificado $c$, y acepta o rechaza en tiempo polinomial. A la derecha, el árbol de una máquina no determinista que en cada paso elige entre dos transiciones: ocho ramas, de las cuales solo la de las elecciones 1, 0, 1 llega a $q_a$. Esa sucesión de elecciones es el certificado de la izquierda. Abajo, la advertencia: la profundidad es polinomial, pero el número de ramas es exponencial.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-3))

Una máquina no determinista no es una computadora real. Es un artificio para definir una clase: para simularla de verdad hay que recorrer todas sus ramas. Eso da la cota más simple que se conoce, con la clase **EXPTIME** (tiempo exponencial, *exponential time*).

**Teorema 11.10** (NP cabe en tiempo exponencial). $\text{NP} \subseteq \text{EXPTIME} = \bigcup_{k \ge 1} \text{TIME}(2^{n^k})$.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-np-exp).** Sea $V$ un verificador de $L \in \text{NP}$ con certificados de largo a lo sumo $n^k$ sobre un alfabeto de $s$ símbolos. La máquina determinista que, con entrada $w$, prueba todos los certificados de largo a lo sumo $|w|^k$ y corre $V$ con cada uno decide $L$. Hay a lo sumo $s^{n^k + 1} = 2^{O(n^k)}$ certificados, y cada uno cuesta un tiempo polinomial: en total, $2^{O(n^k)}$. $\blacksquare$

∎

Así queda la cadena $\text{P} \subseteq \text{NP} \subseteq \text{EXPTIME}$. Se sabe, por el teorema de jerarquía que verás en el capítulo 13, que $\text{P} \neq \text{EXPTIME}$, así que al menos una de las dos inclusiones es estricta. Cuál, nadie lo sabe.

## Ejemplos: ruta hamiltoniana, clique, suma de subconjuntos y el acertijo de la cebra

Un lenguaje de NP se reconoce por su certificado. Esta lista junta los que más aparecerán.

- **HAMPATH.** Instancia: un grafo dirigido, $s$ y $t$. Certificado: la lista de nodos del camino. El verificador comprueba que cada nodo aparece una vez y que cada par seguido es un arco.
- **CLIQUE.** Instancia: un grafo $G$ y un entero $k$. Certificado: $k$ nodos. Se comprueba que los $\binom{k}{2}$ pares están unidos.
- **Suma de subconjuntos** (*SUBSET-SUM*). Instancia: una lista (multiconjunto) de números $x_1, \ldots, x_n$, que pueden repetirse, y una meta $t$. Certificado: los índices elegidos. Se comprueba que suman exactamente $t$.
- **SAT** (*satisfiability*, satisfacibilidad). Instancia: una fórmula en forma normal conjuntiva. Certificado: una valuación. Se comprueba que cada cláusula tiene un literal verdadero.
- **Sudoku y la cebra.** Instancia: las pistas. Certificado: el tablero lleno. Se comprueban las reglas y las pistas.

Una **clique** (*clique*) de un grafo es un conjunto de nodos unidos todos de a dos. En Ciudad Ejemplo, Bellavista, Los Cedros y San Rafael forman una clique de tamaño 3, porque B–E (6 km), B–R (2) y E–R (5) son avenidas. Hay cinco triángulos en total, y ninguna clique de tamaño 4: hay $\binom{8}{4} = 70$ candidatas y ninguna pasa. Verificar $\{B, E, R\}$ cuesta 3 consultas; refutar el 4 por fuerza bruta cuesta 70. En la suma de subconjuntos con $\{4, 11, 16, 21, 27\}$, la meta 25 la cumple $\{4, 21\}$, un certificado que se comprueba con una suma; la meta 26 no tiene ninguno, y para saberlo hay que mirar los 32 subconjuntos.

Hay dos «sí» muy conocidos de este capítulo. El **sudoku** de $9 \times 9$ está en NP por la razón de arriba: el tablero lleno es el certificado y se comprueba con 27 lecturas de 9 casillas. Algoritmos, capítulo 14, lo resuelve con [retroceso](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html), y Lógica simbólica, capítulo 9, [lo codifica como fórmula SAT](https://aaramirez.github.io/logica-simbolica/09-sat.html) con 729 variables; ahí también está el **acertijo de la cebra**, con cinco casas, cinco atributos y 14 pistas, resuelto en milisegundos. Ampliado a tableros o casas de tamaño $n$, cualquiera de los dos tiene un verificador polinomial y pertenece a NP.

### Práctica (en la terminal): Encontrar frente a verificar en Ciudad Ejemplo

Vas a escribir tres verificadores (ciclo de Hamilton, clique y suma de subconjuntos), tres buscadores por fuerza bruta y comparar cuántas candidatas prueba cada buscador con lo que cuesta verificar una. Usa la carpeta `teoria` y el entorno virtual del capítulo 8; no instala nada.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c11_verificar.py`:

```
"""Encontrar frente a verificar: tres problemas de NP en Ciudad Ejemplo.

Uso: python c11_verificar.py [n_barrios]     (por defecto 9; el recorrido por fuerza bruta crece como (n-1)!)
"""
import sys
import time
from math import factorial
from itertools import combinations, permutations

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# La ciudad: avenida -> km (el grafo G de Ciudad Ejemplo)
AVENIDAS = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6, ("M", "V"): 3,
            ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2, ("E", "B"): 6, ("M", "R"): 7}
KM = {}
for (u, v), w in AVENIDAS.items():
    KM[u, v] = KM[v, u] = w
BARRIOS = sorted({b for par in AVENIDAS for b in par})

# ---------- los tres verificadores (tiempo polinomial) ----------
def verifica_ciclo(c, k):
    """c: lista de barrios que empieza y termina igual. ¿Es un ciclo de Hamilton de costo <= k?"""
    if len(c) != len(BARRIOS) + 1 or c[0] != c[-1] or set(c) != set(BARRIOS):
        return False
    if any((a, b) not in KM for a, b in zip(c, c[1:])):
        return False
    return sum(KM[a, b] for a, b in zip(c, c[1:])) <= k

def verifica_clique(s, k):
    """s: conjunto de barrios. ¿Son k barrios todos unidos de a dos por una avenida?"""
    return len(set(s)) == k and all((a, b) in KM for a, b in combinations(sorted(set(s)), 2))

def verifica_suma(numeros, t, indices):
    """indices: posiciones elegidas. ¿Suman exactamente t?"""
    return len(set(indices)) == len(indices) and sum(numeros[i] for i in indices) == t

# ---------- los tres buscadores (fuerza bruta) ----------
def busca_ciclo(k):
    probados = 0
    for p in permutations(BARRIOS[1:]):
        probados += 1
        c = [BARRIOS[0], *p, BARRIOS[0]]
        if verifica_ciclo(c, k):
            return c, probados
    return None, probados

def busca_clique(k):
    probados = 0
    for s in combinations(BARRIOS, k):
        probados += 1
        if verifica_clique(s, k):
            return s, probados
    return None, probados

def busca_suma(numeros, t):
    probados = 0
    for r in range(len(numeros) + 1):
        for ind in combinations(range(len(numeros)), r):
            probados += 1
            if verifica_suma(numeros, t, ind):
                return [numeros[i] for i in ind], probados
    return None, probados

print("1. Verificar un certificado dado")
print("   ciclo C-P-B-R-E-D-V-M-C con k = 26:", verifica_ciclo(list("CPBREDVMC"), 26))
print("   el mismo con k = 25:             ", verifica_ciclo(list("CPBREDVMC"), 25))
print("   clique {B, E, R}, k = 3:          ", verifica_clique("BER", 3))
print("   suma: [4, 11, 16, 21, 27], t = 25, posiciones 0 y 3:", verifica_suma([4, 11, 16, 21, 27], 25, [0, 3]))

print("\n2. Encontrar el certificado (cuántas candidatas se probaron)")
for k in (26, 25):
    c, n = busca_ciclo(k)
    print(f"   ciclo con costo <= {k}: {'-'.join(c) if c else 'no hay'}  ({n} candidatas de {5040})")
for k in (3, 4):
    s, n = busca_clique(k)
    print(f"   clique de {k}: {''.join(s) if s else 'no hay'}  ({n} candidatos)")
for t in (25, 26):
    s, n = busca_suma([4, 11, 16, 21, 27], t)
    print(f"   suma {t}: {s if s is not None else 'no hay'}  ({n} subconjuntos de 32)")

print("\n3. La brecha crece: ciclo de Hamilton en n barrios con avenidas entre todos (costo = |i - j|)")
tope = int(sys.argv[1]) if len(sys.argv) > 1 else 9
for n in range(5, tope + 1):
    costo = lambda c: sum(abs(a - b) for a, b in zip(c, c[1:]))
    t0 = time.perf_counter()
    mejor = min(costo([0, *p, 0]) for p in permutations(range(1, n)))
    t_busca = time.perf_counter() - t0
    c = [0, *range(1, n), 0]
    t0 = time.perf_counter()
    for _ in range(1000):
        costo(c)
    t_verif = (time.perf_counter() - t0) / 1000
    print(f"   n = {n:2d}: {factorial(n - 1):>8d} recorridos, "
          f"buscar {t_busca * 1000:9.1f} ms, verificar uno {t_verif * 1e6:5.1f} µs")
```

2. Corre `python c11_verificar.py`.
3. Corre `python c11_verificar.py 10` y compara el último renglón con el de $n = 9$.
4. Cambia en el programa la meta del ciclo de 26 a 27 y a 25.

**Qué observar:** los tres verificadores responden al instante, con unas decenas de operaciones. Los buscadores no: el ciclo con costo a lo sumo 26 aparece después de unos 3.000 de 5.040 recorridos y, con 25, tiene que mirar los 5.040 para decir que no existe; la clique de 4 obliga a mirar las 70 candidatas; y la suma 26, los 32 subconjuntos. En la tercera parte, el número de recorridos se multiplica por $n - 1$ en cada fila (24, 120, 720, 5.040, 40.320, 362.880) y el tiempo de buscar crece casi igual, mientras que verificar un recorrido tarda unos microsegundos, casi sin cambio. Los tiempos dependen de la máquina; las cuentas de recorridos, no.

> **Un caso real.** Un operador FTTH de la región planifica la ruta de una cuadrilla que debe pasar por todos los barrios de una ciudad una sola vez. Revisar una ruta propuesta es trabajo de un minuto en una hoja de cálculo: se suman los kilómetros y se mira que no falte ni sobre ningún barrio. Encontrar la mejor entre las rutas posibles con 20 barrios implicaría mirar unos $10^{17}$ recorridos. La planificación real no los recorre: usa una heurística que entrega una buena ruta, no necesariamente la mejor, y el verificador sirve para comparar rutas entre sí. Es el patrón de casi todo problema de NP en la práctica.

## P frente a NP: por qué importa y qué pasaría si fueran iguales

Todo lo que se resuelve en tiempo polinomial se verifica en tiempo polinomial: $\text{P} \subseteq \text{NP}$. La pregunta es la inversa: ¿todo lo que se verifica rápido se puede resolver rápido? Es la pregunta **P frente a NP** (*P versus NP*), y se formuló con claridad en 1971, en el artículo de Stephen Cook sobre la teoría de la complejidad de demostrar teoremas. Leonid Levin la planteó de forma independiente en la Unión Soviética en esos años. Antes, en 1956, Kurt Gödel le había preguntado en una carta a John von Neumann si la búsqueda de demostraciones de longitud $n$ en lógica se podía hacer en tiempo lineal o cuadrático en $n$: una pregunta muy cercana, cuya respuesta afirmativa implicaría $\text{P} = \text{NP}$. En 2000, el Instituto Clay la incluyó entre los siete problemas del milenio, con un millón de dólares para quien la resuelva.

¿Por qué importa tanto? Imagina que $\text{P} = \text{NP}$ con un algoritmo de exponente razonable. Todo problema cuya solución se pueda reconocer se podría también encontrar: el horario óptimo, la ruta más corta de visita, el plegamiento de una proteína de energía mínima, la demostración de un teorema siempre que exista una de longitud acotada. Y por la otra cara: la criptografía de clave pública, cuya seguridad descansa en que ciertos problemas son fáciles de verificar y difíciles de resolver, se vendría abajo en su mayor parte (el capítulo 13 vuelve sobre esto). Casi todos los investigadores piensan que $\text{P} \ne \text{NP}$: en la encuesta de William Gasarch de 2019, 109 de 124 respuestas (88 %) fueron por esa opción. Pero nadie tiene una demostración.

Dos precisiones que se olvidan. La primera: $\text{P} = \text{NP}$ no garantiza algoritmos útiles. Una demostración podría dar un algoritmo de tiempo $n^{1000}$, o no dar ninguno, solo probar que existe. La segunda: aun si $\text{P} \ne \text{NP}$, no se sabe qué problemas concretos están fuera de P. Un resultado de Richard Ladner de 1975 dice que, si $\text{P} \ne \text{NP}$, entre P y los problemas más difíciles de NP hay problemas de dificultad intermedia. Candidatos famosos: factorizar enteros y decidir si dos grafos son isomorfos, que László Babai llevó en 2015 a tiempo casi polinomial. Y las técnicas conocidas para atacar la pregunta (relativización, pruebas naturales, algebrización) se sabe que no bastan por sí solas.

> **Laboratorio interactivo: Crecimiento polinomial y exponencial: mueve $n$ y mira cuándo $2^n$ deja atrás a $n^3$**
>
> Mueve el deslizador de $n$ y mira $n^2$, $n^3$, $2^n$ y $n!$ como pasos y como tiempo a $10^9$ operaciones por segundo. Busca el primer $n$ a partir del cual $2^n$ supera a $n^3$, y comprueba que desde ahí no vuelve atrás. Después cambia la velocidad de la máquina, de $10^9$ a $10^{12}$ operaciones por segundo, y mira cuánto crece el tamaño que se resuelve en una hora: mucho con $n^3$, casi nada con $2^n$.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-lab-2

Una moraleja de ese laboratorio: una computadora mil veces más rápida resuelve, en una hora, un $n$ unas 10 veces mayor si el algoritmo es cúbico, pero solo unas 10 posiciones más (de 41 a 51) si es de tipo $2^n$. Esperar a que el hardware mejore no cura la exponencial.

*Diagrama: **Polinomio frente a exponencial.** Escala logarítmica, con $n$ de 1 a 60. Las curvas de $n^2$ (azul) y de $n^3$ (morado) se aplanan; $2^n$ (rosa) es una recta que sube sin freno. Se cruzan con $n^3$ en $n = 10$, donde $2^{10} = 1.024$ pasa a $10^3 = 1.000$. Tres líneas punteadas marcan lo que cabe en un segundo, un día y un año a $10^9$ operaciones por segundo: $2^{60}$ pasa del año; $60^3$ queda muy por debajo del segundo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-4))

## coNP y la asimetría entre probar sí y probar no

Todos los verificadores de arriba prueban un «sí». Para un «no» no hay nada parecido. ¿Cuál es el certificado de que un grafo **no** tiene un ciclo de Hamilton, o de que una fórmula **no** tiene modelo? Para una fórmula insatisfacible, Lógica simbólica [muestra demostraciones de resolución](https://aaramirez.github.io/logica-simbolica/09-sat.html), pero pueden ser enormes. La clase de los problemas en que lo que se verifica rápido es el «no» tiene su nombre.

**Definición 11.11** (la clase coNP). Para un lenguaje $L$, su complemento es $\overline{L} = \Sigma^* \setminus L$. La clase **coNP** es $\{L : \overline{L} \in \text{NP}\}$. Dicho con verificadores: $L \in \text{coNP}$ si hay un verificador polinomial $V$ con $w \notin L \iff \exists c \;(V \text{ acepta } \langle w, c \rangle)$. Es decir, cada instancia de «no» tiene un certificado corto.

Ejemplos: UNSAT (*unsatisfiable*, fórmulas sin modelo) y TAUT (*tautology*, fórmulas siempre verdaderas) están en coNP, porque su complemento está en NP: un modelo, un contraejemplo, es un certificado corto. $\text{P} \subseteq \text{NP} \cap \text{coNP}$, porque P se cierra bajo el complemento (basta cambiar las respuestas de la máquina). No se sabe si $\text{NP} = \text{coNP}$; casi todos creen que no. Hay una relación sencilla con la pregunta anterior.

**Teorema 11.12** (P = NP arrastra a coNP). Si $\text{P} = \text{NP}$, entonces $\text{NP} = \text{coNP}$.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-p-conp).** Sea $L \in \text{coNP}$. Entonces $\overline{L} \in \text{NP} = \text{P}$. Como P se cierra bajo el complemento, $L = \overline{\overline{L}} \in \text{P} = \text{NP}$. Así, $\text{coNP} \subseteq \text{NP}$. Recíprocamente, si $L \in \text{NP} = \text{P}$, entonces $\overline{L} \in \text{P} = \text{NP}$, y por definición $L \in \text{coNP}$. $\blacksquare$

∎

El caso de los números primos cuenta bien la historia. Decidir si $N$ es **compuesto** está en NP: el certificado es un divisor propio. Así que **PRIMOS** está en coNP. En 1975, Vaughan Pratt mostró que también está en NP, con un certificado corto de primalidad: PRIMOS $\in \text{NP} \cap \text{coNP}$, y por eso no parecía ser NP-difícil. En 2002, Manindra Agrawal, Neeraj Kayal y Nitin Saxena demostraron que PRIMOS está en P. Con la factorización, en cambio, no se sabe: su versión de decisión («¿$N$ tiene un divisor $d$ con $1 < d < k$?») está en $\text{NP} \cap \text{coNP}$, y nadie conoce un algoritmo polinomial.

*Diagrama: **El mapa hasta aquí.** La clase EXPTIME contiene a NP y a coNP, que se solapan. En la intersección está P, con CAMINO, el máximo común divisor y los primos. En NP están SAT, CLIQUE, HAMPATH, la suma de subconjuntos, el sudoku y la cebra; en coNP, UNSAT y las tautologías. La factorización, como pregunta de sí o no, vive en $\text{NP} \cap \text{coNP}$. Abajo, las tres preguntas abiertas: $\text{P} = \text{NP}$, $\text{NP} = \text{coNP}$ y $\text{P} = \text{NP} \cap \text{coNP}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-5))

> **En la práctica.** **Verificar es la parte que se automatiza.** Los solucionadores SAT modernos (programas que deciden satisfacibilidad), como Kissat o CaDiCaL, escriben en formato DRAT (*deletion resolution asymmetric tautology*) una demostración de cada «no» que responden, y un verificador independiente y pequeño la comprueba: es el patrón de coNP hecho producto. Del lado de los primos, las bibliotecas de criptografía generan los primos de las claves con la prueba probabilista de Miller-Rabin, porque es mucho más rápida que el algoritmo de Agrawal, Kayal y Saxena (AKS), aunque este demuestre que el problema está en P. Y las pruebas sucintas (*SNARK*, *succinct non-interactive argument of knowledge*) que usan algunas cadenas de bloques se apoyan en que comprobar una prueba cuesta mucho menos que producirla.

## Ejercicios

**Ejercicio 11.1** ★☆☆. La máquina de ABC da $4n^2 + 3n + 1$ pasos con $a^n b^n c^n$. ¿Cuántos pasos da con $n = 8$? ¿Y cuántas veces más que con $n = 4$? ¿Qué sugiere eso sobre el exponente?

**Pista.** Sustituye en la fórmula. Para la comparación, divide los dos resultados.

**Solución.** Con $n = 8$: $4 \cdot 64 + 24 + 1 = 281$ pasos. Con $n = 4$ son 77 pasos. La razón es $281/77 \approx 3{,}65$, cerca de 4: al duplicar $n$ (y con él el largo de la entrada), el trabajo se multiplica por casi cuatro. Es lo que corresponde a un tiempo cuadrático, $2^2 = 4$.

**Ejercicio 11.2** ★☆☆. ¿Es C–M–P–B–R–E–D–V–C un certificado válido para el agente viajero de Ciudad Ejemplo con $k = 28$? ¿Y con $k = 27$? Escribe qué comprueba el verificador y cuántas avenidas consulta.

**Pista.** Mira los pares seguidos y busca cada avenida en la tabla del capítulo.

**Solución.** Los pares seguidos son C–M (2 km), M–P (4), P–B (6), B–R (2), R–E (5), E–D (3), D–V (2) y V–C (4): las 8 son avenidas, y los 8 barrios aparecen una vez. La suma es $2 + 4 + 6 + 2 + 5 + 3 + 2 + 4 = 28$. Es un certificado válido con $k = 28$ y no con $k = 27$. El verificador consulta 8 avenidas y hace 8 sumas, más la comprobación de que no se repite ni falta ningún barrio.

**Ejercicio 11.3** ★★☆. Demuestra que NP es cerrada bajo la unión y bajo la intersección: si $L_1, L_2 \in \text{NP}$, entonces $L_1 \cup L_2$ y $L_1 \cap L_2$ están en NP. Escribe el certificado en cada caso.

**Pista.** Para la intersección, el certificado es un par. Para la unión, además de un certificado, hay que decir de cuál de los dos lenguajes es.

**Solución.** Sean $V_1$ y $V_2$ verificadores polinomiales de $L_1$ y $L_2$. Intersección: el certificado es el par $\langle c_1, c_2 \rangle$, y $V$ acepta $\langle w, \langle c_1, c_2 \rangle \rangle$ si $V_1$ acepta $\langle w, c_1 \rangle$ y $V_2$ acepta $\langle w, c_2 \rangle$. El largo es la suma de los dos y el tiempo, la suma de los dos. Unión: el certificado es $\langle i, c \rangle$ con $i \in \{1, 2\}$, y $V$ corre $V_i$ sobre $\langle w, c \rangle$. En ambos casos, $w$ está en el lenguaje si y solo si algún certificado hace que $V$ acepte, y el tiempo sigue siendo polinomial.

**Ejercicio 11.4** ★★☆. Demuestra por inducción que $2^n > n^3$ para todo $n \ge 10$. ¿Por qué falla con $n = 9$?

**Pista.** En el paso inductivo, compara $(1 + 1/n)^3$ con 2 usando $n \ge 10$.

**Solución.** Base: $2^{10} = 1.024 > 1.000 = 10^3$. Paso: sea $n \ge 10$ con $2^n > n^3$. Entonces $2^{n+1} = 2 \cdot 2^n > 2n^3$. Basta ver que $2n^3 \ge (n+1)^3$, es decir, $(1 + 1/n)^3 \le 2$. Con $n \ge 10$, $(1 + 1/n)^3 \le (1{,}1)^3 = 1{,}331 < 2$. Por tanto $2^{n+1} > (n+1)^3$. Con $n = 9$: $2^9 = 512 < 729 = 9^3$, así que la base no se cumple, y el cruce está justo en $n = 10$.

**Ejercicio 11.5** ★★★. La programación dinámica de la suma de subconjuntos corre en tiempo $O(n \cdot t)$, con la meta $t$ escrita en binario. Explica por qué eso no demuestra que $\text{SUBSET-SUM} \in \text{P}$. Da una familia de instancias, de largo $L$ creciente, donde la tabla tenga al menos $2^{L/11}$ celdas.

**Pista.** ¿Cuántos símbolos ocupa $t$ en la entrada? Fija $n = 10$ y deja crecer el número de bits de cada número.

**Solución.** El tamaño de la entrada es el largo de su escritura: $n$ números de a lo sumo $b$ bits y una meta $t$ de $\log_2 t$ bits. Un tiempo polinomial tendría que ser polinomial en ese largo, no en el valor de $t$. Una familia: $n = 10$ números de $b$ bits cada uno y una meta $t$ de $b$ bits, con $t \ge 2^{b-1}$. La entrada mide $L = 11b$ símbolos, y el algoritmo llena una tabla de $n \cdot t \ge 5 \cdot 2^{b}$ celdas, que es más de $2^{L/11}$: exponencial en $L$. Para la meta en unario, en cambio, el algoritmo sí es polinomial en el largo, y por eso se llama pseudopolinomial: el truco de cambiar el sistema de numeración cambia la clase de un algoritmo, pero no la del problema.

**Ejercicio 11.6** ★★★. Sea $\text{PRIMOS}$ el conjunto de los primos y $\text{COMPUESTOS}$ el conjunto de los $N \ge 2$ que no son primos, con $N$ en binario. Demuestra que $\text{COMPUESTOS} \in \text{NP}$ y concluye que $\text{PRIMOS} \in \text{coNP}$, sin el teorema de AKS.

**Pista.** El certificado de que $N$ es compuesto es un divisor.

**Solución.** Un número $N \ge 2$ es compuesto si tiene un divisor $d$ con $1 < d < N$. El certificado es $d$, que ocupa a lo sumo tantos bits como $N$; el verificador divide $N$ entre $d$ en tiempo polinomial en el número de bits y acepta si el resto es 0 y $1 < d < N$. Entonces $\text{COMPUESTOS} \in \text{NP}$. El complemento de COMPUESTOS (dentro de los $N \ge 2$) es PRIMOS, así que $\text{PRIMOS} \in \text{coNP}$.

## La idea clave

El tiempo de una máquina de Turing se cuenta en pasos, en el peor caso y en función del largo de la entrada, y las clases se definen con polinomios porque un polinomio sigue siendo polinomio al cambiar de modelo. P es lo que se resuelve en tiempo polinomial. NP es lo que se verifica en tiempo polinomial: tiene un certificado corto que un verificador comprueba, o, lo mismo, lo decide una máquina no determinista que adivina el certificado. Se sabe que $\text{P} \subseteq \text{NP} \subseteq \text{EXPTIME}$, y que el contraste entre buscar y comprobar aparece en problemas tan distintos como el sudoku, la clique, la suma de subconjuntos y el ciclo de Hamilton en Ciudad Ejemplo. coNP es la clase simétrica, donde se verifica el «no». Y la pregunta de si buscar es en el fondo más difícil que comprobar sigue abierta. NP es lo que se verifica rápido; P es lo que se resuelve rápido; nadie sabe si son lo mismo.

## Pruébate

### Pruébate

- **¿Cuántos pasos da la máquina de ABC con $aabbcc$ y cómo crece con $n$?**
  Respuesta: 23 pasos. Con $a^n b^n c^n$ da $4n^2 + 3n + 1$, así que crece como el cuadrado de $n$ y de la longitud de la entrada: tiempo $O(n^2)$.
- **¿Por qué se usan polinomios y no una constante para definir P?**
  Respuesta: Porque un polinomio sigue siendo polinomio al pasar de un modelo de cómputo a otro (una cinta cuesta un cuadrado), y la suma, el producto y la composición de polinomios son polinomios. Una constante exacta dependería de la máquina.
- **¿Qué es un certificado y por qué debe ser corto?**
  Respuesta: Una prueba de que la respuesta es «sí» que un verificador comprueba en tiempo polinomial. Debe medir a lo sumo un polinomio en el largo de la entrada; uno más largo no se podría ni leer en tiempo polinomial.
- **¿Por qué NP no significa «no polinomial»?**
  Respuesta: Significa tiempo polinomial no determinista: se decide en tiempo polinomial con una máquina que adivina. P está dentro de NP, así que NP incluye problemas fáciles.
- **¿Por qué $\text{NP} \subseteq \text{EXPTIME}$?**
  Respuesta: Se prueban todos los certificados de largo polinomial, que son $2^{O(n^k)}$, y cada uno se verifica en tiempo polinomial.
- **¿Cuál es la relación entre $\text{P} = \text{NP}$ y $\text{NP} = \text{coNP}$?**
  Respuesta: Si $\text{P} = \text{NP}$, entonces $\text{NP} = \text{coNP}$, porque P se cierra bajo el complemento. La inversa no se sabe.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la hipótesis del tiempo exponencial (ETH, *exponential time hypothesis*) y qué afirma sobre 3-SAT?
   Pista: busca «exponential time hypothesis Impagliazzo Paturi».
2. ¿Qué dice el teorema de Baker, Gill y Solovay y por qué las demostraciones que «relativizan» no pueden resolver P frente a NP?
   Pista: busca «relativization oracle P NP Baker Gill Solovay».
3. ¿Cómo demostraron Agrawal, Kayal y Saxena que PRIMOS está en P?
   Pista: busca «PRIMES is in P AKS 2002».
4. ¿Qué es la clase BPP (*bounded-error probabilistic polynomial time*) de los algoritmos aleatorios y qué lugar ocupa entre P y NP, como en la prueba de Miller-Rabin?
   Pista: busca «BPP complexity class Miller-Rabin».
5. ¿Qué son las «pruebas naturales» de Razborov y Rudich y por qué frenan las demostraciones de que P es distinto de NP?
   Pista: busca «natural proofs barrier Razborov Rudich».

## Para saber más

### Para saber más

- [El problema P frente a NP (Instituto Clay)](https://www.claymath.org/millennium/p-vs-np/) · la descripción oficial del problema del milenio, en inglés
- [P ?= NP, de Scott Aaronson](https://www.scottaaronson.com/papers/pnp.pdf) · un panorama muy legible de por qué la pregunta es tan difícil, en inglés
- [Clases de complejidad P y NP](https://es.wikipedia.org/wiki/Clases_de_complejidad_P_y_NP) · el artículo en castellano, con ejemplos y la historia
- [The Third P =? NP Poll, de William Gasarch](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/pollpaper3.pdf) · la encuesta de 2019 a investigadores sobre la respuesta, en inglés
- [Complexity Zoo](https://complexityzoo.net/Complexity_Zoo) · el catálogo de las clases de complejidad, en inglés

---

# NP-completitud y el teorema de Cook-Levin

*NP es una nube enorme de problemas muy distintos: rutas, horarios, acertijos, fórmulas lógicas. En 1971 Stephen Cook descubrió que no son tan distintos. Hay problemas en NP tan difíciles como todos los demás de la clase a la vez: si uno solo de ellos se resolviera en tiempo polinomial, todos los de NP se resolverían. En este capítulo se demuestra el primero, el de las fórmulas lógicas, escribiendo la ejecución completa de una máquina de Turing como una fórmula; y de ahí se baja por una cadena de reducciones hasta la clique, la cobertura de vértices, la suma de subconjuntos y el ciclo de Hamilton.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html.

El material de Computación está en proceso de curado: puede tener errores.

## Reducciones en tiempo polinomial

> **Imagínalo así.** Necesitas un contrato en un idioma que no hablas. Tienes un traductor rápido y, en otro país, alguien que sabe responder esa pregunta, aunque tarde. Una **reducción** es ese traductor: convierte instancias de un problema $A$ en instancias de otro, $B$, con la misma respuesta. Lo que importa aquí es que el traductor tenga plazo: tiempo polinomial.

En el capítulo 10 vimos las reducciones por mapeo, $A \le_m B$, para transferir indecidibilidad: la función de traducción solo tenía que ser computable. Ahora la pedimos eficiente, porque lo que se transfiere es dificultad en tiempo, la de las clases **P** (*polynomial time*, tiempo polinomial) y **NP** (*nondeterministic polynomial time*, tiempo polinomial no determinista) del capítulo 11.

**Definición 12.1** (reducción polinomial). Una función $f : \Sigma^* \to \Sigma^*$ es **computable en tiempo polinomial** (*polynomial-time computable*) si alguna máquina de Turing determinista, con la entrada $w$, se detiene en un número de pasos polinomial en $|w|$ con $f(w)$ en su cinta. El lenguaje $A$ es **reducible en tiempo polinomial** (*polynomial-time reducible*) al lenguaje $B$, y se escribe $A \le_p B$, si existe una $f$ así tal que

$$
w \in A \iff f(w) \in B \quad \text{para todo } w.
$$

La función $f$ es la **reducción** de $A$ a $B$.

Como una máquina que da $p(n)$ pasos escribe a lo sumo $p(n)$ símbolos, $|f(w)| \le p(|w|)$: la instancia traducida no puede ser más que polinomialmente más grande. La figura muestra la idea con el ejemplo del capítulo: la fórmula del acertijo de Mirador se traduce en un grafo y se le pregunta a un decisor de clique.

*Diagrama: **Una reducción polinomial.** Cuatro cajas de izquierda a derecha, dentro de un marco punteado que es el decisor de $A$: la instancia $x$ de $A$ (la fórmula de Mirador), la reducción $f$, que corre en tiempo polinomial, la instancia $f(x)$ de $B$ (un grafo de 18 nodos y 106 aristas con $k = 6$) y el decisor de $B$ (CLIQUE). Una flecha de regreso lleva el «sí» o el «no» a $x$: es la misma respuesta. Abajo, la cuenta del tiempo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-1))

**Teorema 12.2** (reducir transfiere facilidad). Si $A \le_p B$ y $B \in \text{P}$, entonces $A \in \text{P}$. Si $A \le_p B$ y $B \in \text{NP}$, entonces $A \in \text{NP}$.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-red-p).** Sea $f$ la reducción, calculada en tiempo $p(n)$. Si $B$ es decidido en tiempo $q(m)$, el decisor de $A$ con entrada $w$ calcula $f(w)$, de largo a lo sumo $p(n)$, y corre el decisor de $B$ sobre $f(w)$. Responde lo que este responda, que es correcto porque $w \in A \iff f(w) \in B$. Su tiempo es $p(n) + q(p(n))$, un polinomio. Para NP, si $V$ es un verificador polinomial de $B$, el verificador de $A$ con $\langle w, c \rangle$ calcula $f(w)$ y corre $V$ sobre $\langle f(w), c \rangle$; el certificado de $w$ es el de $f(w)$, de largo polinomial en $|w|$. $\blacksquare$

∎

**Lema 12.3** (la reducción compone). Si $A \le_p B$ y $B \le_p C$, entonces $A \le_p C$.

**Demostración · [Lema 12.3](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-transitiva).** Sean $f$ y $g$ las reducciones, en tiempos $p$ y $q$. La composición $g \circ f$ se calcula con $p(n) + q(p(n))$ pasos, un polinomio, y $w \in A \iff f(w) \in B \iff g(f(w)) \in C$. $\blacksquare$

∎

Un ejemplo de oficio. El **ciclo hamiltoniano** (HAMCICLO, *Hamiltonian cycle*) pregunta si un grafo tiene un ciclo que pasa por cada nodo una vez; el **agente viajero** (*traveling salesman*) pregunta si, con costos en cada par de nodos y un límite $k$, hay un ciclo por todos con costo a lo sumo $k$. Dado $G$ con $n$ nodos, se arma el grafo completo con costo 1 para las avenidas de $G$ y 2 para los demás pares, y $k = n$: un ciclo cuesta $n$ exactamente cuando todos sus pasos son avenidas de $G$. En Ciudad Ejemplo son 28 pares, 14 de costo 1 y 14 de costo 2, y $k = 8$; C–P–B–R–E–D–V–M–C cuesta 8. La reducción es una pasada sobre los pares, $O(n^2)$.

## NP-difícil y NP-completo

La reducción ordena los problemas por dificultad: si $A \le_p B$, $B$ es al menos tan difícil como $A$. Los más difíciles de NP son los que están en la cima de ese orden.

**Definición 12.4** (NP-difícil y NP-completo). Un lenguaje $B$ es **NP-difícil** (*NP-hard*) si todo $A \in \text{NP}$ cumple $A \le_p B$. Es **NP-completo** (*NP-complete*) si, además, $B \in \text{NP}$.

NP-difícil no implica estar en NP: la parada, del capítulo 9, es NP-difícil (el ejercicio 3 lo muestra) y es indecidible. Dos teoremas dicen por qué importan los completos.

**Teorema 12.5** (un completo en P hace P = NP). Si algún problema NP-completo está en P, entonces $\text{P} = \text{NP}$.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-npc-p).** Sea $B$ NP-completo con $B \in \text{P}$. Para cualquier $A \in \text{NP}$ se tiene $A \le_p B$, y por el teorema [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-red-p), $A \in \text{P}$. Entonces $\text{NP} \subseteq \text{P}$; y $\text{P} \subseteq \text{NP}$ ya se sabía. $\blacksquare$

∎

**Teorema 12.6** (cómo se demuestra que algo es NP-completo). Si $B$ es NP-completo, $C \in \text{NP}$ y $B \le_p C$, entonces $C$ es NP-completo.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-npc-cadena).** Sea $A \in \text{NP}$. Como $B$ es NP-difícil, $A \le_p B$; y como $B \le_p C$, el lema [Lema 12.3](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-transitiva) da $A \le_p C$. Con $C \in \text{NP}$ por hipótesis, $C$ es NP-completo. $\blacksquare$

∎

Esos dos resultados son el método de todo el capítulo: para mostrar que un problema es difícil, se reduce a él uno que ya se sabe difícil. Falta el primero, sin el cual la cadena no empieza.

## El teorema de Cook-Levin, demostrado: una computación entera escrita como fórmula

Las fórmulas del problema **SAT** (*satisfiability*, satisfacibilidad) son conjunciones de cláusulas, cada cláusula una disyunción de literales: lo que Lógica simbólica llama [forma normal conjuntiva](https://aaramirez.github.io/logica-simbolica/09-sat.html) (aquí escrita completa, para no confundirla con la forma normal de Chomsky de gramáticas). SAT es el conjunto de las fórmulas de ese tipo que tienen una valuación que las hace verdaderas.

**Teorema 12.7** (Cook-Levin (1971 y 1973)). SAT es NP-completo.

Stephen Cook lo publicó en 1971, en «The complexity of theorem-proving procedures», y Leonid Levin llegó por su cuenta a un resultado equivalente, publicado en 1973. La idea es sencilla. Una computación es una película de configuraciones (la cinta, el estado y la cabeza en cada cuadro), y cada cuadro sale del anterior por reglas **locales**: en un paso, la cabeza solo cambia lo que tiene debajo, su estado y su posición. Escritas como cláusulas, «existe una película que acepta» se vuelve «existe una valuación que cumple las cláusulas».

**Demostración · [Teorema 12.7](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-cook-levin).** **SAT está en NP.** El certificado es una valuación; el verificador revisa que cada cláusula tenga un literal verdadero, en tiempo lineal.

**SAT es NP-difícil.** Sea $A \in \text{NP}$. Por el teorema [Teorema 11.9](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html.html#c11-ntm) hay una máquina no determinista $N$ que decide $A$ en tiempo $t = n^k$, con alfabeto de cinta $\Gamma$, estados $Q$ y, para cada par $(q, a)$, un conjunto finito $\delta(q, a)$ de opciones $(r, b, d)$. Si un par no tiene opciones, se manda a $q_{\text{rechaza}}$ como en el capítulo 8. Podemos suponer $t \ge n$, y que la cinta usada cabe en las posiciones $1, \ldots, t + 1$ (en $t$ pasos la cabeza avanza a lo sumo $t$ celdas), y que si la cabeza está en la celda 1 e intenta ir a la izquierda, se queda. Dada una entrada $w = w_1 \cdots w_n$, vamos a construir una fórmula $\varphi_w$ tal que $w \in A \iff \varphi_w$ es satisfacible.

*Las variables.* Una por cada hecho posible del tablero, con $i \in \{0, \ldots, t\}$ (el tiempo) y $j \in \{1, \ldots, t + 1\}$ (la celda):

- $C_{i,j,a}$, para cada $a \in \Gamma$: «en el instante $i$, la celda $j$ contiene $a$»;
- $H_{i,j}$: «en el instante $i$, la cabeza está en la celda $j$»;
- $E_{i,q}$, para cada $q \in Q$: «en el instante $i$, el estado es $q$».

Son $(t+1)^2|\Gamma| + (t+1)^2 + (t+1)|Q| = O(t^2)$ variables.

*Las cláusulas.* Seis familias.

1. **Una sola cosa por casilla.** Para cada $(i, j)$: $\bigvee_a C_{i,j,a}$ y $\neg C_{i,j,a} \vee \neg C_{i,j,b}$ para $a \ne b$. Lo mismo para la cabeza ($\bigvee_j H_{i,j}$ y pares de posiciones distintas) y para el estado, en cada $i$.
2. **El inicio.** $E_{0,q_0}$, $H_{0,1}$, $C_{0,j,w_j}$ para $j \le n$ y $C_{0,j,\sqcup}$ para $j > n$: cláusulas de un solo literal.
3. **Lejos de la cabeza, todo se copia.** Para cada $i < t$, $j$ y $a$: $\neg C_{i,j,a} \vee H_{i,j} \vee C_{i+1,j,a}$.
4. **Las reglas de $N$.** Para cada $i < t$, $j$, estado $q$ que no sea de parada y símbolo $a$, con $\delta(q, a) = \{(r_1, b_1, d_1), \ldots, (r_m, b_m, d_m)\}$:

$$
\neg H_{i,j} \vee \neg E_{i,q} \vee \neg C_{i,j,a} \vee \bigvee_{l=1}^{m} \bigl( E_{i+1,r_l} \wedge C_{i+1,j,b_l} \wedge H_{i+1,j+d_l} \bigr),
$$

con $d_l = +1$ para D y $-1$ para I (la celda 0 se lee como 1). Para ponerla en cláusulas se distribuye la disyunción sobre las conjunciones, lo que da $3^m$ cláusulas de $m + 3$ literales, una constante porque $m$ depende solo de $N$. (Con una máquina determinista, $m = 1$ y salen 3 cláusulas.) Si $j + d_l$ sale del tablero, esa combinación se prohíbe: nunca ocurre en $t$ pasos. 5. **Las paradas se congelan.** Para $q_h \in \{q_{\text{acepta}}, q_{\text{rechaza}}\}$: $\neg E_{i,q_h} \vee E_{i+1,q_h}$, $\neg E_{i,q_h} \vee \neg H_{i,j} \vee H_{i+1,j}$ y $\neg E_{i,q_h} \vee \neg H_{i,j} \vee \neg C_{i,j,a} \vee C_{i+1,j,a}$. 6. **Acepta.** $E_{t,q_{\text{acepta}}}$.

Sea $\varphi_w$ la conjunción de todas. La familia 1 tiene $O(t^3)$ cláusulas (los pares de posiciones de la cabeza en cada instante) y las demás, $O(t^2)$; todas son de largo constante salvo las $t + 1$ de la forma $\bigvee_j H_{i,j}$, de largo $O(t)$. Así $\varphi_w$ tiene tamaño $O(t^3) = O(n^{3k})$, y se escribe con unos pocos ciclos anidados sobre $i$, $j$, $a$, $q$: tiempo polinomial en $n$.

*Si $w \in A$, $\varphi_w$ es satisfacible.* Hay una rama de $N$ que acepta en a lo sumo $t$ pasos; sean $c_0, c_1, \ldots, c_t$ sus configuraciones, repitiendo la última si paró antes. Se da a cada variable el valor que dice la configuración correspondiente. La familia 1 se cumple porque cada configuración tiene un solo estado, una sola cabeza y un símbolo por celda; la 2, porque $c_0$ es inicial; la 3, porque un paso solo cambia la celda de la cabeza; la 4, porque el paso de la rama es una de las opciones $(r_l, b_l, d_l)$ de $\delta$; la 5, por construcción de la repetición; la 6, porque la rama acepta.

*Si $\varphi_w$ es satisfacible, $w \in A$.* Sea $v$ una valuación que la cumple. Por la familia 1, cada fila $i$ describe una única configuración $c_i$. Por la 2, $c_0$ es la configuración inicial con $w$. Para pasar de $c_i$ a $c_{i+1}$: si $c_i$ está en un estado de parada, la familia 5 dice que $c_{i+1} = c_i$; si no, sean $q$, $j$ y $a$ el estado, la cabeza y el símbolo de $c_i$. Para toda celda $j' \ne j$, $H_{i,j'}$ es falsa y la familia 3 copia su símbolo. Para $j$, la cláusula de la familia 4 con esos $(q, a)$ tiene los tres primeros literales falsos, así que su disyunción final es verdadera: para algún $l$, la fila $i+1$ tiene estado $r_l$, símbolo $b_l$ en la celda $j$ y cabeza en $j + d_l$. Es decir, $c_{i+1}$ es un sucesor de $c_i$ según $\delta$. Entonces $c_0, \ldots, c_t$ es una computación de $N$ sobre $w$ y, por la familia 6, $c_t$ está en $q_{\text{acepta}}$. Luego $N$ acepta $w$.

Así, $w \mapsto \varphi_w$ es una reducción polinomial de $A$ a SAT. $\blacksquare$

∎

El no determinismo entra en la familia 4, como el «para algún $l$», y por eso SAT, que pregunta «¿existe una valuación?», es el lenguaje natural de NP. La figura dibuja el tablero de una máquina diminuta.

*Diagrama: **El tablero de Cook-Levin.** Cinco filas (el tiempo, $i = 0, \ldots, 4$) por cinco columnas (las celdas) de la máquina «par», que acepta si hay una cantidad impar de unos, con la entrada 111: la cabeza, en rosa, recorre las celdas y deja una $X$ en cada 1; el estado alterna entre $q_0$ y $q_1$ y la última fila queda en $q_a$. Un cuadro de tres celdas de la fila 1 decide la celda de abajo en la fila 2: lo que hay en el cuadro y la regla de la máquina fijan la casilla. A la derecha, las 145 variables y las 1.041 cláusulas por familia.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-2))

> **Laboratorio interactivo: El tablero de Cook-Levin: una máquina pequeña, su tabla de configuraciones y las cláusulas que la describen**
>
> Elige la entrada de la máquina «par» (tres cifras, cada una 0, 1 o «?» si la dejas libre) y mira el tablero fila por fila. Pulsa una familia de cláusulas para ver cuáles son, cuántas hay y qué casillas tocan; pulsa una casilla para ver las cláusulas que la fijan. Con la entrada completa, si la máquina acepta, la valuación que sale de correr la máquina cumple las 1.041 cláusulas. Con «?», «Buscar certificado» prueba las posibilidades y te dice cuáles hacen aceptar.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-lab-1

## De SAT a 3-SAT

Con cláusulas largas, el trabajo posterior se complica. Se pueden acotar sin perder nada: **3-SAT** es SAT restringido a fórmulas donde cada cláusula tiene exactamente tres literales (se permite repetir un literal).

**Teorema 12.8** (3-SAT es NP-completo). $\text{SAT} \le_p \text{3-SAT}$, y por tanto 3-SAT es NP-completo.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-3sat).** 3-SAT está en NP, como caso particular de SAT. Dada una fórmula $\varphi$, se reemplaza cada cláusula $C = (l_1 \vee \cdots \vee l_k)$ así:

- $k = 1$: $(l_1 \vee l_1 \vee l_1)$. $k = 2$: $(l_1 \vee l_2 \vee l_2)$. $k = 3$: queda igual. Son equivalentes.
- $k \ge 4$: con variables nuevas $y_1, \ldots, y_{k-3}$, las $k - 2$ cláusulas

$$
(l_1 \vee l_2 \vee y_1),\ (\neg y_1 \vee l_3 \vee y_2),\ \ldots,\ (\neg y_{k-4} \vee l_{k-2} \vee y_{k-3}),\ (\neg y_{k-3} \vee l_{k-1} \vee l_k).
$$

Veamos que $C$ es satisfacible si y solo si las nuevas cláusulas, $C'$, lo son. ($\Rightarrow$) Sea $l_i$ verdadero en una valuación que cumple $C$. Se da $y_j = $ V si $j \le i - 2$ y F si no. Cada cláusula $j$ de $C'$ se cumple: si contiene a $l_i$, por $l_i$; si no y $j \le i - 2$, por $y_j$; si no y $j \ge i$, por $\neg y_{j-1}$, que es verdadera porque $j - 1 \ge i - 1$. ($\Leftarrow$) Si todas las $l_i$ fueran falsas, la primera cláusula obliga a $y_1$, la segunda a $y_2$, y así hasta $y_{k-3}$; la última cláusula queda con sus tres literales falsos: contradicción. Entonces alguna $l_i$ es verdadera, y $C$ se cumple. Como las variables nuevas de cada cláusula son distintas, $\varphi$ es satisfacible si y solo si la fórmula nueva lo es. El tamaño crece de $k$ literales a $3(k-2)$: lineal. $\blacksquare$

∎

*Diagrama: **De SAT a 3-SAT.** Arriba, una cláusula de cinco literales $l_1 \ldots l_5$. Debajo, las tres cláusulas en que se parte, unidas por las variables nuevas $y_1$ y $y_2$: $(l_1 \vee l_2 \vee y_1)$, $(\neg y_1 \vee l_3 \vee y_2)$ y $(\neg y_2 \vee l_4 \vee l_5)$. Una explicación de $y_j$: «la literal verdadera está más a la derecha». Abajo, la regla para cláusulas cortas: se repite una literal, así $\{a\}$ da $(a \vee a \vee a)$ y $\{\neg a, \neg b\}$ da $(\neg a \vee \neg b \vee \neg a)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-3))

Con esta regla, las seis cláusulas de Mirador quedan en 3-SAT con literales repetidas, como $\{a\} \mapsto (a \vee a \vee a)$. Contrasta con 2-SAT, de cláusulas de a lo sumo dos literales, que se decide en tiempo polinomial ([Lógica simbólica](https://aaramirez.github.io/logica-simbolica/09-sat.html), ejercicio 3): el salto de dos a tres literales es el salto de P (si $\text{P} \neq \text{NP}$) a NP-completo.

## La cadena de Karp (1972): clique, cobertura de vértices, ciclo hamiltoniano y suma de subconjuntos

Un año después de Cook, Richard Karp, en «Reducibility among combinatorial problems», mostró que 21 problemas clásicos son NP-completos, cada uno por reducción desde otro. Aquí van cuatro, con su demostración, siguiendo la cadena de la figura.

*Diagrama: **La cadena de reducciones.** De izquierda a derecha: NP se reduce a SAT (Cook-Levin), SAT a 3-SAT (cláusulas de tres), 3-SAT a CLIQUE y a suma de subconjuntos. CLIQUE se reduce a COBERTURA pasando al grafo complemento, y COBERTURA a HAMCICLO con piezas de doce nodos por arista. Cada flecha es una reducción $A \le_p B$; todos los problemas del dibujo están en NP, así que son NP-completos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-5))

### De 3-SAT a clique

Una **clique** (*clique*) de $G$ es un conjunto de nodos unidos todos de a dos. CLIQUE pregunta si $G$ tiene una de tamaño $k$.

**Teorema 12.9** (3-SAT se reduce a CLIQUE). $\text{3-SAT} \le_p \text{CLIQUE}$. En consecuencia, CLIQUE es NP-completo.

**Demostración · [Teorema 12.9](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-3sat-clique).** CLIQUE está en NP (capítulo 11). Sea $\varphi$ con $k$ cláusulas de tres literales. El grafo $G$ tiene un nodo por cada literal de cada cláusula (incluidos los repetidos): $3k$ nodos, en $k$ grupos de tres. Se une cada par de nodos de **grupos distintos**, salvo si son literales contrarias ($x$ y $\neg x$). La instancia es $\langle G, k \rangle$, que se construye en tiempo $O(k^2)$.

($\Rightarrow$) Si $v$ cumple $\varphi$, se toma en cada cláusula un nodo cuyo literal sea verdadero bajo $v$. Son $k$ nodos de grupos distintos; dos de ellos no pueden ser contrarios, porque ambos son verdaderos; luego están unidos, y forman una clique de tamaño $k$. ($\Leftarrow$) Una clique de tamaño $k$ no puede tener dos nodos del mismo grupo (no hay aristas dentro de un grupo), así que tiene exactamente uno por grupo; sus literales no incluyen contrarias, así que se les puede dar valor verdadero a todos a la vez; las demás variables, se dan cualquier valor. Cada cláusula tiene un literal verdadero. $\blacksquare$

∎

Con Mirador, el grafo tiene 18 nodos, $\binom{18}{2} - 18 = 135$ pares de grupos distintos, de los que 29 son literales contrarias: quedan 106 aristas, y $k = 6$. El único modelo, $a = \text{V}$, $b = \text{F}$, $c = \text{V}$, da cliques como la de la figura: $a$ en la cláusula 1, $\neg b$ en la 2 y la 3, $a$ en la 4, $\neg b$ en la 5 y $c$ en la 6. Hay 12 cliques de tamaño 6, porque algunos literales verdaderos se repiten, y todas leen el mismo modelo.

*Diagrama: **3-SAT a CLIQUE con Mirador.** Seis grupos de tres nodos, uno por cláusula, rotulados con sus literales. Se unen todos los pares de grupos distintos menos las literales contrarias: 106 aristas. En rosa, una clique de seis nodos, un literal por grupo: $a$, $\neg b$, $\neg b$, $a$, $\neg b$, $c$, que se lee $a = \text{V}$, $b = \text{F}$, $c = \text{V}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-4))

> **Laboratorio interactivo: Reducción en vivo: de una fórmula a un grafo y de vuelta, o de un grafo de la ciudad a su cobertura**
>
> En el modo «Fórmula», escribe o cambia las cláusulas (Mirador viene cargada), mira el grafo que se arma, y pulsa «Buscar clique» para resolver el problema de clique y leer de ahí el modelo de la fórmula. En el modo «Ciudad», pulsa barrios del mapa para elegir un conjunto y mira si es una clique, un conjunto independiente (*independent set*) o una cobertura de vértices, y cómo cada uno corresponde al complemento.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-lab-2

### De clique a cobertura de vértices

Una **cobertura de vértices** (*vertex cover*) de $G$ es un conjunto de nodos que toca todas las aristas. COBERTURA pregunta si hay una de tamaño a lo sumo $k$. Un **conjunto independiente** es el opuesto de una clique: nodos sin ninguna arista entre ellos.

**Teorema 12.10** (CLIQUE se reduce a COBERTURA). Sea $\overline{G}$ el grafo complemento de $G$ (los mismos nodos; unidos exactamente los pares que no lo están en $G$). $G$ tiene una clique de tamaño $k$ si y solo si $\overline{G}$ tiene una cobertura de vértices de tamaño $n - k$. Por tanto $\text{CLIQUE} \le_p \text{COBERTURA}$ y COBERTURA es NP-completo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-clique-cob).** COBERTURA está en NP: el certificado es el conjunto, y se comprueba arista por arista. Sea $S \subseteq V$ con $|S| = k$. $S$ es una clique de $G$ $\iff$ todo par de $S$ es arista de $G$ $\iff$ ningún par de $S$ es arista de $\overline{G}$ $\iff$ toda arista de $\overline{G}$ tiene algún extremo fuera de $S$ $\iff$ $V \setminus S$ toca toda arista de $\overline{G}$, es decir, es una cobertura de tamaño $n - k$. El complemento se arma con una pasada sobre los pares: $O(n^2)$. $\blacksquare$

∎

La demostración trae un resultado más: $S$ es independiente en un grafo si y solo si $V \setminus S$ es una cobertura de ese mismo grafo. En Ciudad Ejemplo, la cobertura mínima es $\{B, C, D, M, R\}$, de tamaño 5, y su resto $\{E, P, V\}$ es un conjunto independiente de tamaño 3, el máximo. Y la clique $\{B, E, R\}$ de $G$ da, en el complemento, la cobertura $\{C, D, M, P, V\}$.

### De 3-SAT a suma de subconjuntos

Las cifras hacen el trabajo de las cláusulas. La instancia de **suma de subconjuntos** es una lista (multiconjunto) de números, que pueden repetirse, y una meta $t$, escritos en decimal.

**Teorema 12.11** (3-SAT se reduce a la suma de subconjuntos). $\text{3-SAT} \le_p \text{SUBSET-SUM}$, así que la suma de subconjuntos es NP-completa.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-3sat-suma).** Está en NP (capítulo 11). Sea $\varphi$ con variables $x_1, \ldots, x_n$ y cláusulas $c_1, \ldots, c_k$. Los números tienen $n + k$ cifras: una columna por variable y una por cláusula. Se crean:

- por cada variable $x_i$, dos números $y_i$ y $z_i$ con un 1 en la columna de $x_i$; además, $y_i$ tiene un 1 en la columna de cada cláusula que contiene a $x_i$, y $z_i$, en la de cada cláusula que contiene a $\neg x_i$;
- por cada cláusula $c_j$, dos números de holgura iguales, $g_j$ y $h_j$, con un 1 solo en la columna de $c_j$.

La meta tiene un 1 en cada columna de variable y un 3 en cada columna de cláusula. Son $2(n + k)$ números de $n + k$ cifras: tamaño polinomial. Ninguna columna suma más de 5 (a lo sumo tres literales y dos holguras), así que al sumar no hay acarreo y una suma es la meta si y solo si cada columna coincide.

($\Rightarrow$) Dada $v$ que cumple $\varphi$, se toma $y_i$ si $v(x_i)$ es verdadero y $z_i$ si no. Cada columna de variable suma 1. En la columna de $c_j$ suman $s \in \{1, 2, 3\}$ (los literales verdaderos de $c_j$), y se agregan $3 - s$ holguras. ($\Leftarrow$) Si un subconjunto suma la meta, cada columna de variable obliga a elegir exactamente uno de $y_i$ y $z_i$, lo que define una valuación. En la columna de $c_j$ las holguras aportan a lo sumo 2 y la meta pide 3: algún número elegido aporta un 1 que viene de un literal, y ese literal es verdadero en la valuación. $\blacksquare$

∎

Con Mirador hay 18 números de 9 cifras y la meta es $111333333$. Los números $y_a = 100100100$, $z_b = 010011010$ y $y_c = 001000001$ suman $111111111$, y las holguras $g_1, h_1, \ldots, g_6, h_6$ completan $111333333$: la solución $a = \text{V}, b = \text{F}, c = \text{V}$ en otro idioma.

*Diagrama: **La tabla de la reducción con Mirador.** Una fila por número, una columna por cifra: $a$, $b$, $c$ (variables) y $c_1$ a $c_6$ (cláusulas). Arriba los $y_i$ y $z_i$; luego las holguras $g_j = h_j$, con un solo 1; abajo la meta $111333333$. Resaltadas, $y_a$, $z_b$ e $y_c$, que suman $111111111$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-7))

### De cobertura de vértices a ciclo hamiltoniano

El último eslabón es el más ingenioso: hay que fabricar, con aristas, un grafo donde elegir una cobertura sea lo mismo que decidir un recorrido.

**Teorema 12.12** (COBERTURA se reduce a HAMCICLO). $\text{COBERTURA} \le_p \text{HAMCICLO}$ (con $k \le n$), así que HAMCICLO es NP-completo.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-cob-ham).** HAMCICLO está en NP, como HAMPATH. Dados $G = (V, E)$ y $k \le |V|$, se construye $H$ así. Por cada arista $e = \{u, v\}$ se pone una **pieza** de 12 nodos: $(u, e, 1), \ldots, (u, e, 6)$ unidos en camino, $(v, e, 1), \ldots, (v, e, 6)$ unidos en camino, y cuatro aristas cruzadas: $(u,e,3)$–$(v,e,1)$, $(v,e,3)$–$(u,e,1)$, $(u,e,6)$–$(v,e,4)$ y $(v,e,6)$–$(u,e,4)$. Para cada nodo $u$ de $G$ se ordenan sus aristas incidentes $e_1, \ldots, e_d$ y se encadenan sus piezas con las aristas $(u, e_j, 6)$–$(u, e_{j+1}, 1)$: la **cadena de $u$**. Por último, $k$ nodos selectores $a_1, \ldots, a_k$, cada uno unido a $(u, e_1, 1)$ y a $(u, e_d, 6)$, los dos extremos de la cadena, para todo $u$. $H$ tiene $12|E| + k$ nodos: tamaño polinomial.

*Lema de la pieza.* En un ciclo de Hamilton de $H$, cada pieza se recorre de una de tres maneras: (a) un camino de $(u,e,1)$ a $(u,e,6)$ que pasa por los doce nodos; (b) uno de $(v,e,1)$ a $(v,e,6)$ por los doce; (c) dos caminos, uno por todo el lado $u$ y otro por todo el lado $v$. Solo las cuatro esquinas tienen vecinos fuera de la pieza, así que el ciclo entra y sale por ellas; los nodos 2 y 5 de cada lado tienen grado 2, así que el ciclo usa sus dos aristas; y una revisión de casos, que es el ejercicio 4, deja solo esas tres.

($\Rightarrow$) Sea $C$ una cobertura con $|C| \le k$, completada con nodos cualesquiera hasta tener exactamente $k$ nodos $u_1, \ldots, u_k$. El ciclo sale de $a_1$, recorre la cadena de $u_1$ y llega a $a_2$, recorre la cadena de $u_2$, y así hasta volver a $a_1$ desde la cadena de $u_k$. Dentro de la cadena de $u$, cada pieza de una arista $\{u, v\}$ se recorre completa, por los doce nodos, si $v \notin C$ (caso a), y solo por el lado $u$ si $v \in C$ (caso c; el lado $v$ lo recorre la cadena de $v$). Como $C$ es cobertura, toda pieza queda cubierta por alguna de sus dos cadenas. ($\Leftarrow$) Por el lema, si una pieza se recorre por el lado $u$ (casos a y c), sus esquinas $u_1$ y $u_6$ usan sus aristas externas, que llevan a la pieza vecina de la cadena de $u$ o a un selector. Así, la cadena de $u$ se recorre entera de un selector a otro, o no se usa. Los selectores se alternan con cadenas, así que se recorren exactamente $k$ cadenas: $k$ nodos de $G$, el conjunto $C$. Cada pieza se recorre de las maneras (a), (b) o (c), y en cada una, algún lado se recorre dentro de la cadena de su dueño: toda arista $\{u, v\}$ tiene $u \in C$ o $v \in C$. $C$ es una cobertura de tamaño $k$. $\blacksquare$

∎

*Diagrama: **La pieza de una arista.** Arriba a la izquierda, la pieza sola: dos filas de seis nodos y cuatro aristas cruzadas, con las esquinas $u_1$, $u_6$, $v_1$ y $v_6$ en azul. Las otras tres figuras son las tres maneras de recorrerla con un ciclo de Hamilton, en rosa: un camino de $u_1$ a $u_6$ por los doce nodos (solo $u$ está en la cobertura), uno de $v_1$ a $v_6$ (solo $v$) y dos caminos, uno por lado ($u$ y $v$ están en la cobertura).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-6))

Con esto quedan demostrados los cuatro. HAMPATH, la ruta hamiltoniana del capítulo 11, también es NP-completa; Sipser la demuestra desde 3-SAT con una cadena de rombos.

### Práctica (en la terminal): Una reducción en Python: de Mirador a 3-SAT, clique y suma de subconjuntos

Vas a construir el grafo de la reducción de 3-SAT a clique con Mirador, resolver la clique con `networkx` y leer de ahí el modelo, y a armar los números de la reducción a la suma de subconjuntos. Usa la carpeta `teoria` y su entorno virtual del capítulo 8.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1
pip install networkx python-sat

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
pip install networkx python-sat
```

1. Guarda este programa como `c12_reduccion.py`:

```
"""Mirador, de 3-SAT a clique y a suma de subconjuntos, con comprobaciones.

Uso: python c12_reduccion.py
"""
import sys
from itertools import combinations

import networkx as nx
from pysat.solvers import Solver

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# Mirador: 1, 2, 3 = a, b, c, con a, b, c = «Alma/Benito/Celia es caballero»; un entero negativo es la negación
MIRADOR = [[1], [-1, -2, -3], [-1, -2], [1, 2], [-2, -3], [2, 3]]
N_VARS = 3
NOMBRE = {1: "a", 2: "b", 3: "c"}
lit = lambda x: ("¬" if x < 0 else "") + NOMBRE[abs(x)]

def a_3sat(clausulas):
    """Repite literales hasta tener exactamente 3 por cláusula (el método de Sipser)."""
    return [(c * 3)[:3] for c in clausulas]

def a_clique(clausulas3):
    """Un nodo por literal de cada cláusula; aristas entre grupos distintos, salvo literales contrarias."""
    nodos = [(i, p, l) for i, c in enumerate(clausulas3) for p, l in enumerate(c)]
    G = nx.Graph()
    G.add_nodes_from(nodos)
    G.add_edges_from((u, v) for u, v in combinations(nodos, 2) if u[0] != v[0] and u[2] != -v[2])
    return G, len(clausulas3)

def a_suma(clausulas, n_vars):
    """Los números y la meta de la reducción a suma de subconjuntos."""
    k = len(clausulas)

    def numero(col_var, clausulas_con):
        d = [0] * (n_vars + k)
        if col_var is not None:
            d[col_var] = 1
        for j in clausulas_con:
            d[n_vars + j] = 1
        return "".join(map(str, d))

    nums = {}
    for i in range(1, n_vars + 1):
        nums[f"y{NOMBRE[i]}"] = numero(i - 1, [j for j, c in enumerate(clausulas) if i in c])
        nums[f"z{NOMBRE[i]}"] = numero(i - 1, [j for j, c in enumerate(clausulas) if -i in c])
    for j in range(k):
        nums[f"g{j + 1}"] = nums[f"h{j + 1}"] = numero(None, [j])
    return nums, "1" * n_vars + "3" * k

c3 = a_3sat(MIRADOR)
print("La fórmula en 3-SAT:", " ".join("(" + " ∨ ".join(lit(x) for x in c) + ")" for c in c3))

G, k = a_clique(c3)
print(f"\nGrafo de la reducción: {G.number_of_nodes()} nodos, {G.number_of_edges()} aristas, k = {k}")
cliques = [c for c in nx.find_cliques(G) if len(c) == k]
print(f"Cliques de tamaño {k}: {len(cliques)}")
with Solver(name="cadical195", bootstrap_with=MIRADOR) as s:       # el mismo problema, directo en SAT
    if not s.solve():
        print("Un solucionador SAT dice: insatisfacible, y el grafo no tiene ninguna clique de tamaño k.")
        sys.exit()
    print("Modelo de un solucionador SAT:    ", ", ".join(f"{NOMBRE[abs(l)]} = {'V' if l > 0 else 'F'}" for l in s.get_model()))
modelo = {abs(l): l > 0 for _, _, l in cliques[0]}
print("Modelo leído de la primera clique:", ", ".join(f"{NOMBRE[v]} = {'V' if modelo[v] else 'F'}" for v in sorted(modelo)))

nums, meta = a_suma(MIRADOR, N_VARS)
print(f"\nSuma de subconjuntos: {len(nums)} números de {len(meta)} cifras, meta {meta}")
for nombre, valor in nums.items():
    print(f"  {nombre:3s} {valor}")
elegidos = [f"{'y' if modelo[i] else 'z'}{NOMBRE[i]}" for i in range(1, N_VARS + 1)]
suma = sum(int(nums[e]) for e in elegidos)
print("Con el modelo elijo", elegidos, "y suman", f"{suma:0{len(meta)}d}")
for j in range(1, len(MIRADOR) + 1):
    falta = 3 - int(f"{suma:0{len(meta)}d}"[N_VARS + j - 1])
    elegidos += [f"g{j}", f"h{j}"][:falta]
total = sum(int(nums[e]) for e in elegidos)
print("Con las holguras:", total, "==", int(meta), total == int(meta))
```

2. Corre `python c12_reduccion.py`.
3. Agrega la cláusula `[-1]` al final de `MIRADOR` («Alma no es caballero», que contradice su dicho) y vuelve a correr.
4. Deja `MIRADOR = [[-1, -2], [1, 2], [-2, -3], [2, 3]]`, que es el acertijo sin el dicho de Alma, y corre de nuevo.

**Qué observar:** Mirador queda en seis cláusulas de tres literales; el grafo tiene 18 nodos y 106 aristas con $k = 6$, y 12 cliques de tamaño 6, todas con la lectura $a = \text{V}$, $b = \text{F}$, $c = \text{V}$, igual que el solucionador SAT. La suma de subconjuntos tiene 18 números de 9 cifras y la meta $111333333$, y elegir $y_a$, $z_b$, $y_c$ más las holguras la alcanza. Con $\{\neg a\}$ de más, el grafo tiene 21 nodos y 145 aristas, $k = 7$ y ninguna clique de tamaño 7, y el solucionador responde insatisfacible. Sin el dicho de Alma, el grafo baja a 12 nodos y 40 aristas, con $k = 4$.

## NP-completo en la práctica: horarios, rutas, empaquetado y videojuegos

Con la cadena en la mano, los problemas NP-completos aparecen por todas partes; Garey y Johnson reunieron unos trescientos en 1979. Algunos:

- **Horarios.** Asignar clases a franjas y salas sin choques es NP-completo (Even, Itai y Shamir, 1976): variables $x_{m,h}$ y cláusulas de choque.
- **Rutas.** El agente viajero y su generalización, las rutas de vehículos, son NP-difíciles. Conectar solo algunos barrios con fibra, pudiendo pasar por otros, es el **árbol de Steiner**; conectarlos todos es el árbol generador mínimo (19 km en Ciudad Ejemplo), que está en P.
- **Empaquetado.** Cargar objetos en el menor número de cajas (*bin packing*) es NP-difícil.
- **Coloreo.** Asignar frecuencias a antenas vecinas sin choques es colorear un grafo; saber si bastan 3 colores ya es NP-completo.
- **Juegos.** El sudoku de $n^2 \times n^2$ es NP-completo (Yato y Seta, 2003), como el buscaminas (Kaye, 2000); son NP-difíciles el Tetris (Demaine y otros, 2003) y Super Mario Bros. (Aloupis y otros, 2012).

NP-completo no quiere decir «imposible»: quiere decir que no se conoce un algoritmo polinomial para **todas** las instancias. Las instancias reales casi siempre tienen una estructura que se aprovecha.

> **En la práctica.** **Dónde se esconde cada reducción.** Los solucionadores de restricciones y de teorías (OR-Tools, la biblioteca de optimización de Google, y Z3, de Microsoft) y las competencias de SAT trabajan con codificaciones: se traduce el problema (horarios, dependencias de paquetes, verificación de chips) a SAT y se deja el resto a un solucionador CDCL (*conflict-driven clause learning*, aprendizaje de cláusulas guiado por conflictos). Y el agente viajero tiene solucionadores exactos, como Concorde (véase [Algoritmos, capítulo 14](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)), que en 2006 resolvió una instancia de 85.900 ciudades, tomada de un diseño de chips: con estructura, lo «imposible» se vuelve rutina.

## Qué hacer frente a un NP-difícil

Saber que un problema es NP-completo orienta, no rinde. Hay cuatro caminos.

1. **Un solucionador.** Se codifica el problema como SAT (o como programación entera o restricciones) y un solucionador de tipo CDCL, con las codificaciones de sudokus, horarios y la cebra de [Lógica simbólica, capítulo 9](https://aaramirez.github.io/logica-simbolica/09-sat.html), suele terminar con las instancias reales.
2. **Aproximar con garantía.** Para la cobertura de vértices: mientras quede una arista sin cubrir, se toman sus dos extremos. Esas aristas no comparten nodos y toda cobertura necesita un extremo de cada una, así que el resultado mide a lo sumo el doble del óptimo. Para el agente viajero con la desigualdad triangular, el algoritmo de Christofides (1976) da un ciclo a lo sumo 1,5 veces más largo que el mejor. Esa teoría está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).
3. **Heurísticas.** Sin garantía, pero buenas: el vecino más cercano y la búsqueda local para el agente viajero ([Algoritmos, capítulo 14](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)).
4. **La estructura de la entrada.** Muchas variantes están en P: 2-SAT, las cláusulas de Horn, la cobertura con $k$ fijo.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Escribe en 3-SAT la cláusula $(x_1 \vee \neg x_2 \vee x_3 \vee \neg x_4 \vee x_5)$ y la cláusula $\{\neg a\}$. ¿Cuántas cláusulas y variables nuevas salen?

**Pista.** Con $k = 5$ hay $k - 2$ cláusulas y $k - 3$ variables nuevas. Con una sola literal, se repite.

**Solución.** $(x_1 \vee \neg x_2 \vee y_1)$, $(\neg y_1 \vee x_3 \vee y_2)$, $(\neg y_2 \vee \neg x_4 \vee x_5)$: 3 cláusulas y 2 variables nuevas. La otra: $(\neg a \vee \neg a \vee \neg a)$, sin variables nuevas.

**Ejercicio 12.2** ★★☆. Demuestra que $\le_p$ es **reflexiva** y **transitiva**, y que si $A \le_p B$ entonces $\overline{A} \le_p \overline{B}$. ¿Es simétrica?

**Pista.** Para el complemento, usa la misma función $f$. Para la simetría, mira SAT y un lenguaje trivial de P.

**Solución.** Reflexiva: la función identidad. Transitiva: el lema [Lema 12.3](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-transitiva). Complemento: $w \in A \iff f(w) \in B$ equivale a $w \notin A \iff f(w) \notin B$, es decir, $w \in \overline{A} \iff f(w) \in \overline{B}$: la misma $f$ sirve. No es simétrica: $\emptyset \le_p \text{SAT}$ (se manda toda cadena a la fórmula insatisfacible $x \wedge \neg x$), pero si $\text{SAT} \le_p \emptyset$ entonces SAT sería vacío, y no lo es.

**Ejercicio 12.3** ★★☆. Demuestra que $\text{PARADA}_{\text{MT}}$ es NP-difícil pero no está en NP. Para lo primero, reduce SAT a la parada.

**Pista.** Dada $\varphi$, escribe un programa que pruebe todas las valuaciones y se detenga solo si encuentra una que cumpla $\varphi$. Para lo segundo, recuerda el capítulo 9.

**Solución.** Dada $\varphi$, se construye la máquina $M_\varphi$ que prueba, una por una, las $2^n$ valuaciones y se detiene si alguna cumple $\varphi$, y si ninguna, entra en un ciclo infinito. La máquina se escribe en tiempo polinomial en $|\varphi|$ (es un programa fijo con $\varphi$ pegada). Entonces $\varphi \in \text{SAT} \iff \langle M_\varphi, \varepsilon \rangle \in \text{PARADA}_{\text{MT}}$. Como SAT es NP-difícil, la parada también lo es (por transitividad). Pero la parada es indecidible (capítulo 9), mientras que todo lenguaje de NP es decidible (por el teorema [Teorema 11.10](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html.html#c11-np-exp)); luego la parada no está en NP.

**Ejercicio 12.4** ★★★. Completa la demostración del lema de la pieza. Escribe $u_i$ por $(u,e,i)$ y $v_i$ por $(v,e,i)$. Prueba que un ciclo de Hamilton usa las aristas $u_1u_2$, $u_2u_3$, $u_4u_5$, $u_5u_6$ y las equivalentes de $v$; y que, según use $u_3u_4$ o $u_3v_1$, la pieza se recorre de una de las tres maneras (a), (b) o (c).

**Pista.** Los nodos $u_2$, $u_5$, $v_2$ y $v_5$ tienen grado 2. Cada extremo de un tramo $u_1u_2u_3$ necesita exactamente una arista más; las únicas aristas hacia afuera salen de $u_1$, $u_6$, $v_1$ y $v_6$. Analiza qué usa $u_3$.

**Solución.** Los nodos $u_2$, $u_5$, $v_2$ y $v_5$ no tienen vecinos fuera de su lado, y el ciclo da dos aristas a cada nodo: usa $u_1u_2$, $u_2u_3$, $u_4u_5$, $u_5u_6$ y las de $v$. Cada extremo de esos tramos recibe exactamente una arista más: $u_3$ elige entre $u_4$ y $v_1$; $u_1$, entre $v_3$ y el exterior; $v_3$, entre $u_1$ y $v_4$; y así los demás. *Caso $u_3u_4$:* $u_4$ queda completo, así que $v_1$ y $v_6$ salen hacia afuera. Si $u_1v_3$, forzosamente $v_4u_6$, y el camino es $v_1 v_2 v_3 u_1 u_2 u_3 u_4 u_5 u_6 v_4 v_5 v_6$ (patrón b). Si $u_1$ sale, $v_3$ solo puede ir a $v_4$ y $u_6$ sale: dos caminos, uno por lado (patrón c). *Caso $u_3v_1$:* $u_4$ solo puede unirse con $v_6$. Si además $u_1v_3$, se cierra el ciclo $u_1u_2u_3v_1v_2v_3$ de seis nodos, imposible. Entonces $u_1$ sale, $v_3$ va a $v_4$, $u_6$ sale, y el camino es $u_1 u_2 u_3 v_1 v_2 v_3 v_4 v_5 v_6 u_4 u_5 u_6$ (patrón a).

**Ejercicio 12.5** ★★★. Demuestra que si algún problema NP-completo está en coNP, entonces $\text{NP} = \text{coNP}$.

**Pista.** Si $A$ es NP-completo y $A \in \text{coNP}$, entonces $\overline{A} \in \text{NP}$. Usa el ejercicio 2 para llevar cualquier $L \in \text{NP}$ a $\overline{A}$.

**Solución.** Sea $A$ NP-completo con $A \in \text{coNP}$, es decir, $\overline{A} \in \text{NP}$. Sea $L \in \text{NP}$: $L \le_p A$, y por el ejercicio 2, $\overline{L} \le_p \overline{A}$. Como $\overline{A} \in \text{NP}$, el teorema [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-red-p) da $\overline{L} \in \text{NP}$, es decir, $L \in \text{coNP}$. Así, $\text{NP} \subseteq \text{coNP}$. Para la inclusión inversa, si $L \in \text{coNP}$, entonces $\overline{L} \in \text{NP} \subseteq \text{coNP}$, es decir, $L \in \text{NP}$. Entonces $\text{NP} = \text{coNP}$.

## La idea clave

Una reducción polinomial traduce un problema en otro sin cambiar la respuesta, y por eso transfiere facilidad hacia atrás y dificultad hacia adelante. Un problema NP-completo está en NP y recibe una reducción de todos los demás de la clase; si uno solo tuviera un algoritmo polinomial, todos lo tendrían. El teorema de Cook-Levin muestra que existe el primero: toda computación polinomial de una máquina no determinista cabe en un tablero de $t \times t$ casillas cuyas reglas locales son cláusulas, y SAT pregunta si esas cláusulas se pueden cumplir. De SAT se baja a 3-SAT partiendo cláusulas, y de ahí a la clique, la cobertura de vértices, la suma de subconjuntos y el ciclo hamiltoniano, y a los horarios, las rutas y los juegos. Frente a ellos se usa un solucionador, una aproximación, una heurística o la estructura de la entrada. Si un solo problema NP-completo se resuelve en tiempo polinomial, se resuelven todos.

## Pruébate

### Pruébate

- **¿Qué significa $A \le_p B$ y qué se transfiere con ella?**
  Respuesta: Hay una $f$ computable en tiempo polinomial con $w \in A \iff f(w) \in B$. Si $B$ es fácil, $A$ también; si $A$ es difícil, $B$ también.
- **¿Cuál es la diferencia entre NP-difícil y NP-completo?**
  Respuesta: Los dos exigen que todo problema de NP se reduzca a él, pero el NP-completo además está en NP. La parada es NP-difícil y no está en NP.
- **¿Qué hay que demostrar para probar que $C$ es NP-completo?**
  Respuesta: Que $C \in \text{NP}$ y que algún NP-completo conocido se reduce a $C$ en tiempo polinomial.
- **¿Cuál es la idea de Cook-Levin?**
  Respuesta: Escribir la computación aceptadora como un tablero tiempo por cinta y expresar con cláusulas locales que cada fila es una configuración, que la primera es la inicial, que cada paso respeta las reglas y que la última acepta.
- **¿Por qué una cláusula larga se parte con variables nuevas?**
  Respuesta: Porque $(l_1 \vee l_2 \vee y) \wedge (\neg y \vee l_3 \vee l_4)$ es satisfacible exactamente cuando lo es $(l_1 \vee l_2 \vee l_3 \vee l_4)$: $y$ dice de qué lado está la literal verdadera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es CIRCUIT-SAT (satisfacibilidad de circuitos) y cómo se demuestra su NP-completitud, la forma de Cook-Levin que usan muchos libros?
   Pista: busca «circuit satisfiability NP-complete Cook-Levin».
2. ¿Qué es un problema fuertemente NP-completo (*strongly NP-complete*) y por qué la suma de subconjuntos no lo es?
   Pista: busca «strongly NP-complete pseudo-polynomial».
3. ¿Cómo se demuestra que 3-COLOREO es NP-completo a partir de 3-SAT?
   Pista: busca «3-coloring NP-complete reduction from 3-SAT gadget».
4. ¿Qué dice el teorema PCP (*probabilistically checkable proofs*) sobre cuánto se puede aproximar un problema NP-difícil?
   Pista: busca «PCP theorem hardness of approximation».

## Para saber más

### Para saber más

- [The Complexity of Theorem-Proving Procedures](https://www.cs.toronto.edu/~sacook/homepage/1971.pdf) · el artículo de Stephen Cook de 1971, en inglés
- [Los 21 problemas NP-completos de Karp](https://en.wikipedia.org/wiki/Karp%27s_21_NP-complete_problems) · la lista del artículo de 1972 y cómo se reducen entre sí, en inglés
- [Lista de problemas NP-completos](https://en.wikipedia.org/wiki/List_of_NP-complete_problems) · un catálogo con la clasificación por áreas, en inglés
- [Teorema de Cook-Levin](https://es.wikipedia.org/wiki/Teorema_de_Cook) · el artículo en castellano
- [Tetris is Hard, Even to Approximate](https://arxiv.org/abs/cs/0210020) · el artículo sobre Tetris, en inglés

---

# Complejidad en espacio y el mapa de las clases

*El tiempo se gasta y no vuelve. La memoria, en cambio, se borra y se vuelve a escribir. Esa diferencia, que parece de sentido común, cambia por completo la teoría: en espacio, adivinar cuesta solo un cuadrado, jugar un juego de dos jugadores es el problema más difícil que cabe en memoria polinomial, y las clases se ordenan en un mapa del que se conocen muy pocas fronteras. Este capítulo recorre el mapa de L a EXPTIME, agrega el azar y lo cuántico, y termina en lo que sostiene a la criptografía.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html.

El material de Computación está en proceso de curado: puede tener errores.

## Medir el espacio: la memoria que se reutiliza

> **Imagínalo así.** Resuelves un problema en una pizarra. El **tiempo** es cuántos pasos escribes; el **espacio**, cuánto de la pizarra ocupas. La pizarra se borra: una cuenta de mil pasos cabe en una hoja si sobrescribes los resultados intermedios, pero ningún borrador te devuelve un minuto gastado. Todo el capítulo sale de ahí: el espacio se reutiliza y el tiempo no.

En los capítulos [11](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html) y [12](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) el costo fue el tiempo. Ahora se mide la otra cara. Para poder hablar de memorias más pequeñas que la entrada (como $\log n$), la máquina de Turing del [capítulo 8](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html) se dibuja con dos cintas: la de **entrada**, de solo lectura, y la de **trabajo**, donde escribe.

**Definición 13.1** (espacio de una máquina). Una MT con cinta de entrada de solo lectura y una cinta de trabajo decide $L$ en **espacio** (*space*) $f(n)$ si, con toda entrada de largo $n$, el cabezal de trabajo visita a lo sumo $f(n)$ casillas, en todas las ramas si la máquina es no determinista. $\text{SPACE}(f(n))$ es la clase de los lenguajes decididos por una MT determinista en espacio $O(f(n))$, y $\text{NSPACE}(f(n))$, por una no determinista.

Un ejemplo con el acertijo de Mirador de [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/09-sat.html). SAT se resuelve probando las $2^n$ asignaciones, y no hace falta guardarlas: un contador binario de $n$ casillas pasa por todas, y para cada una se revisan las cláusulas con unas pocas casillas más. Con $a$, $b$ y $c$ son 8 intentos en 3 casillas, y el sexto, $a = 1$, $b = 0$, $c = 1$, cumple las seis cláusulas. Mucho tiempo, $2^n$, y poco espacio, $O(n)$.

*Diagrama: **La misma pizarra, ocho veces.** Arriba, ocho tableros de tres casillas: las ocho asignaciones de $a$, $b$ y $c$, probadas una tras otra en las mismas casillas. Debajo de cada una, la primera cláusula de Mirador que incumple; la sexta, 101, cumple las seis y está en azul. Un corchete marca el espacio (3 casillas) y una flecha, el tiempo (8 intentos). Abajo, tres cajas: el espacio es lineal, el tiempo es $2^n$ y la cota general de configuraciones.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-diagrama-1))

El tiempo y el espacio se acotan mutuamente en una dirección fácil, $\text{TIME}(t) \subseteq \text{SPACE}(t)$ (no se visitan más casillas que pasos), y en otra que lleva una demostración.

**Teorema 13.2** (el espacio acota el tiempo). Si $f(n) \ge \log n$, entonces $\text{NSPACE}(f(n)) \subseteq \text{TIME}(2^{O(f(n))})$. En particular, $\text{SPACE}(f(n)) \subseteq \text{TIME}(2^{O(f(n))})$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-config).** Sea $N$ una MT no determinista de espacio $f(n)$, con $q$ estados y $g$ símbolos de cinta. Una **configuración** (*configuration*, capítulo 8) sobre una entrada de largo $n$ queda fijada por el estado, la posición en la entrada ($n$ opciones), la posición en la cinta de trabajo ($f(n)$) y el contenido de sus $f(n)$ casillas ($g^{f(n)}$). Hay a lo sumo $q \cdot n \cdot f(n) \cdot g^{f(n)} = 2^{O(f(n))}$ configuraciones, porque $n \le 2^{f(n)}$. El **grafo de configuraciones** (*configuration graph*) tiene un nodo por configuración y una flecha de $c$ a $c'$ si $N$ pasa de $c$ a $c'$ en un paso. $N$ acepta $w$ si y solo si en ese grafo hay un camino de la configuración inicial a una aceptadora, y una búsqueda en anchura lo decide en tiempo polinomial en el número de nodos, es decir, $2^{O(f(n))}$. Si $N$ es determinista, el grafo es un solo camino, y una máquina que se detiene no repite ninguna configuración (si lo hiciera, estaría en un ciclo): da a lo sumo ese número de pasos. $\blacksquare$

∎

La cota es gruesa. La MT de $a^nb^nc^n$ del capítulo 8 (7 estados, 7 símbolos) sobre `aaabbbccc` ocupa a lo sumo 11 casillas: $7 \cdot 9 \cdot 11 \cdot 7^{11} \approx 1{,}4 \times 10^{12}$ configuraciones, y usó 46 pasos. Lo que importa es que existe y que es exponencial en el espacio.

## PSPACE y el teorema de Savitch: el no determinismo cuesta poco en espacio

**Definición 13.3** (PSPACE y EXPTIME). $\text{PSPACE} = \bigcup_k \text{SPACE}(n^k)$, $\text{NPSPACE} = \bigcup_k \text{NSPACE}(n^k)$ y $\text{EXPTIME} = \bigcup_k \text{TIME}(2^{n^k})$.

PSPACE es *polynomial space* (espacio polinomial), NPSPACE su versión no determinista y EXPTIME, *exponential time* (tiempo exponencial).

**Teorema 13.4** (la cadena básica). $\text{P} \subseteq \text{NP} \subseteq \text{PSPACE} \subseteq \text{EXPTIME}$.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-cadena).** $\text{P} \subseteq \text{NP}$ es del capítulo 11. Para $\text{NP} \subseteq \text{PSPACE}$, sea $N$ una MT no determinista de tiempo $n^k$. Una máquina determinista recorre las ramas una por una: escribe la lista de elecciones de una rama ($n^k$ símbolos), simula $N$ con esa lista y, si no acepta, borra todo y pasa a la siguiente. Usa $O(n^k)$ casillas, porque cada rama reutiliza el espacio de la anterior. Por último, $\text{PSPACE} \subseteq \text{EXPTIME}$ es el teorema [Teorema 13.2](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-config) con $f(n) = n^k$. $\blacksquare$

∎

Falta una pregunta: ¿ayuda el no determinismo en espacio? En tiempo, simularlo cuesta, hasta donde se sabe, un exponencial (P frente a NP). En espacio es mucho más amable.

**Teorema 13.5** (teorema de Savitch (1970)). Si $f(n) \ge \log n$ y $f$ se calcula en espacio $O(f(n))$, entonces $\text{NSPACE}(f(n)) \subseteq \text{SPACE}(f(n)^2)$.

**Demostración · [Teorema 13.5](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-savitch).** Sea $N$ una MT no determinista que decide $L$ en espacio $f(n)$. Por el teorema [Teorema 13.2](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-config) hay a lo sumo $2^{d f(n)}$ configuraciones, para una constante $d$, y cada una se escribe en $O(f(n))$ casillas. Podemos suponer una sola configuración aceptadora $c_a$ (basta que $N$ borre su cinta antes de aceptar). Entonces $N$ acepta $w$ si y solo si hay un camino de la inicial $c_i$ a $c_a$ de a lo sumo $t = 2^{d f(n)}$ pasos. Sea CANYIELD$(c_1, c_2, t)$ el procedimiento que responde si $N$ puede ir de $c_1$ a $c_2$ en a lo sumo $t$ pasos:

1. Si $t = 1$: responde sí si $c_1 = c_2$ o si $c_1$ produce a $c_2$ en un paso.
2. Si no, para cada configuración $c_m$ (todas las que caben en $d f(n)$ casillas): si CANYIELD$(c_1, c_m, \lceil t/2 \rceil)$ **y** CANYIELD$(c_m, c_2, \lceil t/2 \rceil)$, responde sí.
3. Responde no.

Es correcto porque un camino de a lo sumo $t$ pasos pasa por una configuración del medio, a lo sumo $t/2$ pasos de cada extremo (inducción en $t$). La máquina determinista $M$ calcula CANYIELD$(c_i, c_a, 2^{d f(n)})$. **Espacio.** Cada nivel de la recursión guarda $c_1$, $c_2$, $t$ y $c_m$: $O(f(n))$ casillas. El valor $t$ se divide a la mitad en cada nivel, así que hay $\log_2 2^{d f(n)} = d f(n)$ niveles. Y la segunda llamada reutiliza el espacio de la primera, porque nunca hay más de una rama activa. En total, $O(f(n)) \cdot d f(n) = O(f(n)^2)$. $\blacksquare$

∎

Se ve mejor en un grafo. La búsqueda de camino en Ciudad Ejemplo («¿se llega de Puerto a Los Cedros en a lo sumo 4 avenidas?») es la misma recursión: `alcanza(u, v, t)` prueba cada barrio $w$ como punto medio. Con $t = 4$ hace 15 llamadas, pero la pila nunca pasa de 3 marcos.

*Diagrama: **Savitch en Ciudad Ejemplo.** Arriba, la raíz `alcanza(P, E, 4)`, que acierta con el punto medio Centro. A la izquierda, `alcanza(P, C, 2)`. A la derecha, `alcanza(C, E, 2)`, que prueba $w$ en orden C, P, M, V y D en una tabla: con C, P, M y V la segunda mitad falla, y con D las dos mitades se cumplen (C–D–E). Abajo a la izquierda, la pila en el punto más hondo (3 marcos), y a la derecha la cuenta del espacio: niveles por tamaño de un marco.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-diagrama-2))

El ahorro se nota en grafos grandes. Con $2^{20}$ nodos, un marco tiene 3 nombres de 20 bits y la pila 20 niveles: 1.200 bits, contra un bit por nodo (1.048.576) para marcar visitados, como en una búsqueda en anchura. A cambio, Savitch paga en tiempo: $2^{O(f(n)^2)}$, mucho peor que la búsqueda en anchura. El teorema cambia tiempo por espacio.

Dos consecuencias. Como el cuadrado de un polinomio es un polinomio, $\text{PSPACE} = \text{NPSPACE}$: en espacio polinomial, adivinar no da poder. Y $\text{NL} \subseteq \text{SPACE}(\log^2 n)$ (NL, espacio logarítmico no determinista, se define más adelante). La moraleja: las dos llamadas recursivas **comparten** la misma pizarra, y por eso el costo es un cuadrado y no un exponencial.

### Práctica (en la terminal): Savitch en Python: las llamadas y la pila sobre Ciudad Ejemplo

Vas a contar las llamadas y la pila del algoritmo de Savitch en Ciudad Ejemplo. Usa la carpeta `teoria` y su entorno virtual; no hay que instalar nada.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c13_savitch.py`:

```
"""Savitch sobre Ciudad Ejemplo, con contadores de llamadas y de pila.

Uso: python c13_savitch.py
"""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# Ciudad Ejemplo: 8 barrios y 14 avenidas (se pueden recorrer en los dos sentidos)
BARRIOS = ["C", "P", "M", "V", "D", "R", "E", "B"]
AVENIDAS = ["CP", "CM", "CV", "CD", "PM", "PB", "MV", "VD", "VR", "DE", "RE", "RB", "EB", "MR"]
vecinos = {b: set() for b in BARRIOS}
for a, b in AVENIDAS:
    vecinos[a].add(b)
    vecinos[b].add(a)

llamadas = 0
profundidad = 0

def alcanza(u, v, t, nivel=0):
    """Savitch: ¿hay un camino de u a v de a lo sumo t pasos? (t es potencia de 2)"""
    global llamadas, profundidad
    llamadas += 1
    profundidad = max(profundidad, nivel)
    if t == 1:
        return u == v or v in vecinos[u]
    return any(alcanza(u, w, t // 2, nivel + 1) and alcanza(w, v, t // 2, nivel + 1)
               for w in BARRIOS)

for t in (2, 4, 8):
    llamadas = profundidad = 0
    ok = alcanza("P", "E", t)
    print(f"P a E en a lo sumo {t} pasos: {ok}, {llamadas} llamadas, pila de {profundidad} niveles")
```

2. Corre `python c13_savitch.py`.
3. Cambia la `E` de `"P", "E"` por `"B"` y mira cómo cambian las llamadas.

**Qué observar:** con $t = 2$ la pila tiene 1 nivel y hay 13 llamadas; con $t = 4$, 2 niveles y 15; con $t = 8$, 3 niveles y 23: la pila crece como $\log_2 t$, aunque las llamadas se multipliquen.

## TQBF y los juegos: PSPACE-completo

> **Imagínalo así.** Un juego de mesa de dos jugadores que se turnan. «¿Tienes una estrategia que gane sin importar lo que yo haga?» tiene la forma «existe una jugada tuya, tal que para toda respuesta mía, existe una jugada tuya, tal que...».

**Definición 13.6** (fórmula booleana cuantificada y TQBF). Una **fórmula booleana cuantificada** (*quantified Boolean formula*, QBF) es $\psi = Q_1 x_1\, Q_2 x_2 \cdots Q_n x_n\, \varphi(x_1, \ldots, x_n)$, con cada $Q_i \in \{\exists, \forall\}$ y $\varphi$ una fórmula booleana sin cuantificadores. Se lee de izquierda a derecha: $\exists x$ es verdadera si algún valor de $x$ hace verdadero el resto, y $\forall x$, si los dos valores lo hacen. $\text{TQBF} = \{\langle \psi \rangle : \psi \text{ es una QBF verdadera}\}$.

SAT es el caso en que todos los cuantificadores son $\exists$. Con alternancia, el **orden** importa. Con $\varphi = (x \lor y) \land (\lnot x \lor \lnot y)$, que dice $x \ne y$: $\forall x\, \exists y\ \varphi$ es verdadera (el que responde, $y$, se adapta a $x$) y $\exists y\, \forall x\ \varphi$ es falsa (ningún $y$ sirve para los dos $x$).

**Teorema 13.7** (TQBF es PSPACE-completo (Stockmeyer y Meyer, 1973)). $\text{TQBF} \in \text{PSPACE}$, y todo lenguaje de PSPACE se reduce a TQBF en tiempo polinomial.

**Demostración · [Teorema 13.7](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-tqbf).** **TQBF está en PSPACE.** El algoritmo $T$ evalúa $\psi$ de forma recursiva. Si no quedan cuantificadores, evalúa $\varphi$ con los valores ya elegidos. Si $\psi = \exists x\, \psi'$, llama a $T$ sobre $\psi'$ con $x = 0$ y con $x = 1$ y acepta si alguna llamada acepta; si es $\forall x\, \psi'$, acepta si ambas aceptan. La recursión tiene profundidad $n$, y cada nivel solo recuerda el valor de una variable, y la segunda llamada reutiliza el espacio de la primera. Total: $O(|\psi|)$ casillas.

**Todo lenguaje de PSPACE se reduce a TQBF.** Sea $A$ decidido por $M$ en espacio $n^k$, y $w$ de largo $n$. Una configuración de $M$ se escribe con $O(n^k)$ variables booleanas; llamamos $c$ al grupo que la representa. Construimos $\varphi_{c_1, c_2, t}$, verdadera si y solo si $M$ va de $c_1$ a $c_2$ en a lo sumo $t$ pasos, para $t$ potencia de 2 hasta $2^{d n^k}$.

- Para $t = 1$, $\varphi_{c_1, c_2, 1}$ dice «$c_1 = c_2$ o $c_1$ produce a $c_2$ en un paso», sin cuantificadores y de tamaño $O(n^k)$ (se compara ventana por ventana, como en Cook-Levin, capítulo 12).
- Para $t > 1$, la idea de Savitch da $\exists m\,[\varphi_{c_1, m, t/2} \land \varphi_{m, c_2, t/2}]$, que es correcta pero **duplica el tamaño** en cada nivel y llegaría a tamaño exponencial. El truco es escribir $\varphi_{t/2}$ una sola vez y usar $\forall$ para repartirla entre las dos mitades:

$$
\varphi_{c_1, c_2, t} = \exists m\ \forall c_3\, \forall c_4\ \Big[ \big( (c_3 = c_1 \land c_4 = m) \lor (c_3 = m \land c_4 = c_2) \big) \to \varphi_{c_3, c_4, t/2} \Big].\tag{13.1}
$$

La fórmula [(13.1)](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#eq:c13-tqbf) pide que $\varphi_{c_3, c_4, t/2}$ valga para las parejas $(c_1, m)$ y $(m, c_2)$. Su tamaño es el de $\varphi_{t/2}$ más $O(n^k)$, así que con $d n^k$ niveles el total es $O(n^{2k})$, y la construcción es polinomial. Como $A \to \forall x\, B$ equivale a $\forall x\, (A \to B)$ si $x$ no aparece en $A$, los cuantificadores se sacan al frente. La fórmula $\varphi_{c_{\text{ini}}, c_{\text{acepta}}, 2^{d n^k}}$ es verdadera si y solo si $M$ acepta $w$. $\blacksquare$

∎

Una QBF es un juego. Dos jugadores fijan en orden $x_1, \ldots, x_n$: $\exists$ elige las variables con $\exists$, $\forall$ las otras, y gana $\exists$ si $\varphi$ queda verdadera. La QBF es verdadera si y solo si $\exists$ tiene una **estrategia ganadora** (*winning strategy*): una respuesta para cada jugada posible del rival.

*Diagrama: **El árbol del juego de $\exists x\, \forall y\, \exists z\ (x \lor y) \land (\lnot y \lor z) \land (x \lor \lnot z)$.** Cada nivel es una variable; la rama izquierda es 0 y la derecha, 1. Los nodos $\exists$ (azul) valen 1 si algún hijo vale 1; los $\forall$ (rosa), si los dos valen 1. Las hojas llevan el valor de la fórmula. Con $x = 0$, $\forall$ elige $y = 0$ y falla la primera cláusula. Con $x = 1$ gana $\exists$: en verde, su estrategia. Abajo, la regla: el recorrido solo guarda la rama actual.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-diagrama-3))

> **Laboratorio interactivo: El juego de fórmulas cuantificadas: tú y la máquina se turnan para fijar variables**
>
> Elige una matriz y un papel, $\exists$ o $\forall$, y juega: la máquina ocupa los turnos del otro y juega perfecto. Cambia el cuantificador de una variable y mira cómo la misma matriz pasa de verdadera a falsa. Prueba «Parejas» con $\exists\forall\exists\forall$ y luego con $\forall\exists\forall\exists$. Activa «Mostrar el valor de cada nodo» para ver el árbol completo, y mira cuántos nodos de los 31 visita el algoritmo recursivo y qué tan honda llega su pila.
>
> Cada nivel del árbol es una variable (de arriba abajo, x₁ a x₄); la rama izquierda es 0 y la derecha, 1. Azul, nodos ∃; rosa, nodos ∀; la línea gruesa es la partida. Cambia los cuantificadores y mira cómo el mismo conjunto de cláusulas pasa de verdadero a falso: el orden de los turnos importa.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-lab-1

Los juegos de verdad caen en esta familia. Un juego de **dos** jugadores con partidas de largo polinomial es de PSPACE, por el mismo recorrido de árbol. Son PSPACE-completos el Hex generalizado (Even y Tarjan, 1976), la geografía generalizada (Schaefer, 1978), el Sokoban (Culberson, 1997) y el Rush Hour (Flake y Baum, 2002). Si las partidas pueden durar un número exponencial de jugadas, se sube a EXPTIME: el ajedrez de $n \times n$ es EXPTIME-completo (Fraenkel y Lichtenstein, 1981); el de $8 \times 8$ es finito.

### Práctica (en la terminal): TQBF en Python: los nodos del recorrido y la profundidad de la pila

Vas a evaluar fórmulas booleanas cuantificadas con el algoritmo recursivo de la demostración y a contar los nodos que visita. Usa la carpeta `teoria` y su entorno virtual; no hay que instalar nada.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c13_tqbf.py`:

```
"""TQBF con contadores de tiempo (nodos visitados) y de espacio (profundidad).

Uso: python c13_tqbf.py
"""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# TQBF: ∃/∀ sobre cuatro variables y una matriz en forma normal conjuntiva (literal k > 0 es xk, k < 0 es ¬xk)
MIXTA = [[1, 2, -3], [-1, 3, 4], [-2, -4, 3], [1, -3, -4], [2, 3, 4]]
PAREJAS = [[-1, 2], [1, -2], [-3, 4], [3, -4]]          # (x1 ↔ x2) ∧ (x3 ↔ x4)

def cumple(fnc, a):
    return all(any((a[abs(l) - 1] == 1) == (l > 0) for l in c) for c in fnc)

def tqbf(fnc, prefijo, a=()):
    """Evalúa el prefijo de cuantificadores ('E' o 'A') sobre la matriz."""
    global nodos, hondo
    nodos += 1
    hondo = max(hondo, len(a))
    if len(a) == len(prefijo):
        return cumple(fnc, a)
    primero = tqbf(fnc, prefijo, a + (0,))
    if prefijo[len(a)] == "E" and primero:        # ∃: basta un hijo verdadero
        return True
    if prefijo[len(a)] == "A" and not primero:    # ∀: basta un hijo falso
        return False
    return tqbf(fnc, prefijo, a + (1,))

for nombre, fnc in (("mixta", MIXTA), ("parejas", PAREJAS)):
    for prefijo in ("EAEA", "AEAE"):
        nodos = hondo = 0
        valor = tqbf(fnc, prefijo)
        print(f"{nombre:8s} {prefijo}: {valor!s:5s} nodos visitados {nodos:2d} de 31, profundidad {hondo}")
```

2. Corre `python c13_tqbf.py`.
3. Cambia la matriz de `parejas` y mira el valor de cada prefijo.

**Qué observar:** `mixta` es verdadera con los dos órdenes, pero `parejas` es **falsa** con `EAEA` y **verdadera** con `AEAE`: el primero que elige pierde, porque el otro copia. Los nodos visitados cambian (14 a 21 de 31), y la profundidad es siempre 4, el número de variables: la memoria es lineal aunque el árbol tenga $2^n$ hojas.

## L y NL: la alcanzabilidad en un grafo

> **Imagínalo así.** Tienes un plano gigante que solo puedes mirar, sin marcarlo, y una libreta del tamaño de una tarjeta. ¿Hay ruta entre dos esquinas? Solo con la libreta: anota la esquina en que estás y cuántas calles llevas. Eso es memoria logarítmica: basta para señalar un punto de la entrada, no para copiarla.

**Definición 13.8** (L y NL). $\text{L} = \text{SPACE}(\log n)$ (*logarithmic space*, espacio logarítmico) y $\text{NL} = \text{NSPACE}(\log n)$ (su versión no determinista). En ambas, la entrada es de solo lectura y no cuenta; la memoria de trabajo sí.

Con $\log n$ bits se guarda una posición de la entrada o un contador hasta $n$. Los lenguajes regulares están en L (basta el estado). También PAREN (un contador de profundidad) y $\text{ABC} = \{a^n b^n c^n\}$, que ni siquiera es libre de contexto: dos contadores binarios comparan las tres rachas. Para $a^{1000}b^{1000}$, cada contador usa 10 bits: 20 casillas frente a 2.000 de entrada.

*Diagrama: **Memoria logarítmica para $a^n b^n$.** Arriba, la cinta de entrada, de solo lectura: mil $a$ seguidas de mil $b$, con su cabezal. Al centro, el control de estados finitos. Abajo, la memoria de trabajo: dos contadores binarios de 10 casillas, el de las $a$ con el valor 1.000 y el de las $b$ con 37, y a la derecha dos cuadros: 20 casillas en lugar de 2.000, y por qué $\text{L} \subseteq \text{P}$ (el número de configuraciones es un polinomio).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-diagrama-4))

El problema que define a NL es **CAMINO** (*PATH*) en un grafo dirigido: dados $G$, $s$ y $t$, ¿hay camino de $s$ a $t$? Una máquina no determinista guarda solo el nodo actual $u$ (empieza en $s$) y un contador de pasos. Repite hasta $n$ veces: si $u = t$ acepta; si no, adivina un vecino $v$ de $u$ y pone $u := v$. Son $2 \log_2 n$ bits, así que $\text{CAMINO} \in \text{NL}$. Como cada configuración de una máquina de espacio $\log n$ cabe en $O(\log n)$ bits, el teorema [Teorema 13.2](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-config) da $\text{L} \subseteq \text{NL} \subseteq \text{P}$, y Savitch, $\text{NL} \subseteq \text{SPACE}(\log^2 n)$.

Una **reducción en espacio logarítmico** (*logspace reduction*) $A \le_L B$ es una función $f$ con $w \in A \Leftrightarrow f(w) \in B$, calculada por una máquina de entrada de solo lectura, memoria de trabajo $O(\log n)$ y una cinta de salida de solo escritura, que no cuenta como memoria.

**Teorema 13.9** (CAMINO es NL-completo). $\text{CAMINO} \in \text{NL}$, y todo $A \in \text{NL}$ cumple $A \le_L \text{CAMINO}$.

**Demostración · [Teorema 13.9](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-path).** Falta la segunda parte. Sea $N$ una MT no determinista que decide $A$ en espacio $c \log n$, y sea $w$ una entrada. La reducción escribe el grafo de configuraciones de $N$ sobre $w$: un nodo por configuración (cada una cabe en $O(\log n)$ casillas), una flecha de $c$ a $c'$ si $N$ pasa de una a otra en un paso, y como $s$ y $t$ las configuraciones inicial y aceptadora. Para escribir las flechas recorre todas las parejas $(c, c')$ con dos contadores de $O(\log n)$ casillas y comprueba cada una mirando la tabla de $N$ y la entrada. Entonces $w \in A$ si y solo si hay un camino de $s$ a $t$. $\blacksquare$

∎

En tiempo, nadie sabe si NP es igual a coNP (capítulo 11). En espacio logarítmico sí:

**Teorema 13.10** (Immerman y Szelepcsényi (1987)). $\text{NL} = \text{coNL}$.

**Demostración · [Teorema 13.10](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-is).** Basta ver que el **complemento** de CAMINO está en NL: si $L \in \text{NL}$, entonces $L \le_L \text{CAMINO}$, la misma reducción da $\overline{L} \le_L \overline{\text{CAMINO}}$, luego $\overline{L} \in \text{NL}$. Así $\text{coNL} \subseteq \text{NL}$, y tomando complementos, $\text{NL} \subseteq \text{coNL}$.

Sea $R_i$ el conjunto de nodos alcanzables desde $s$ en a lo sumo $i$ pasos, y $c_i = |R_i|$. Se certifica $v \in R_i$ adivinando un camino de a lo sumo $i$ pasos, con $O(\log n)$ bits. **De $c_i$ a $c_{i+1}$.** Para cada nodo $v$, la máquina recorre todos los nodos $u$ y adivina si $u \in R_i$; si dice que sí, lo certifica (si falla, la rama muere) y suma 1 a una cuenta; si además $u = v$ o hay flecha $u \to v$, anota que $v \in R_{i+1}$. Al terminar, si la cuenta no es $c_i$, **la rama rechaza**: se saltó a algún nodo de $R_i$. Si es $c_i$, vio todos y sabe con certeza si $v \in R_{i+1}$. Contando los $v$ que cumplen, obtiene $c_{i+1}$ con solo $O(\log n)$ casillas.

Desde $c_0 = 1$ se llega a $c = c_{n-1}$, el número de alcanzables. Para decidir que $t$ **no** es alcanzable, recorre todos los nodos certificando los alcanzables, comprueba que contó exactamente $c$ y que ninguno es $t$, y acepta. Si $t$ no es alcanzable, la rama que adivina bien acepta. Si lo es, toda rama que cuente $c$ certificados incluye a $t$ (hay exactamente $c$ alcanzables): ninguna acepta. $\blacksquare$

∎

Para grafos **no dirigidos**, como las avenidas de Ciudad Ejemplo, Omer Reingold probó (2005; artículo de revista, 2008) que la conexidad en un grafo no dirigido se resuelve con memoria determinista logarítmica: está en L. Y el 2-SAT de Lógica simbólica es NL-completo: cada cláusula son dos implicaciones, es decir, aristas.

## Los teoremas de jerarquía: más tiempo permite resolver más

Hasta aquí todas las clases se pueden confundir. Los **teoremas de jerarquía** (*hierarchy theorems*) muestran que no: dar más recursos permite decidir más. Se pide que el límite se pueda medir: $f$ es **construible en espacio** (*space-constructible*) si la función $1^n \mapsto f(n)$ se calcula en espacio $O(f(n))$. Lo son $\log n$, $n^k$ y $2^n$.

**Teorema 13.11** (jerarquía de espacio). Si $f$ es construible en espacio, $f(n) \ge \log n$ y $g(n) = o(f(n))$, entonces $\text{SPACE}(g(n)) \subsetneq \text{SPACE}(f(n))$.

**Demostración · [Teorema 13.11](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-jer-espacio).** Diagonalizamos, como en el capítulo 9. Sea $D$ la máquina que, con entrada $w$ de largo $n$: (1) marca $f(n)$ casillas y rechaza si intenta usar más; (2) si $w$ no es de la forma $\langle M \rangle 1 0^*$ (una máquina, un 1 y ceros), rechaza; (3) simula $M$ sobre $w$ con un contador de $f(n)$ casillas y rechaza si pasan más de $2^{f(n)}$ pasos; (4) si $M$ acepta, rechaza; si $M$ rechaza, acepta: hace lo **contrario**. $D$ usa $O(f(n))$ casillas, así que $L(D) \in \text{SPACE}(f(n))$.

Supongamos que alguna $M$ decide $L(D)$ en espacio $g(n) = o(f(n))$. Simular $M$ cuesta a $D$ un factor constante $c$ (depende solo de $M$), y $M$ se detiene en a lo sumo $2^{O(g(n))}$ pasos. Como $g = o(f)$, para $n$ grande $c \cdot g(n) < f(n)$ y $2^{O(g(n))} < 2^{f(n)}$. Con $w = \langle M \rangle 1 0^k$ de ese largo (hay infinitos, por los ceros de relleno), la simulación termina dentro de los límites y $D(w)$ hace lo contrario de $M(w)$: $M$ no decide $L(D)$. Contradicción. $\blacksquare$

∎

Con el tiempo es igual, con un precio: simular una máquina cuesta un factor $\log$ (Hennie y Stearns, 1966). Si $f$ es construible en tiempo y $g(n) \log g(n) = o(f(n))$, entonces $\text{TIME}(g) \subsetneq \text{TIME}(f)$: el **teorema de jerarquía temporal** (Hartmanis y Stearns, 1965), la diagonal de la parada con un reloj. De ellos y de Savitch salen las dos separaciones que demostramos del mapa:

- $\text{P} \subseteq \text{TIME}(2^n) \subsetneq \text{TIME}(2^{2n}) \subseteq \text{EXPTIME}$, porque $2^n \log 2^n = n 2^n = o(2^{2n})$. Entonces $\text{P} \subsetneq \text{EXPTIME}$.
- $\text{NL} \subseteq \text{SPACE}(\log^2 n) \subseteq \text{SPACE}(n) \subsetneq \text{SPACE}(n^2) \subseteq \text{PSPACE}$. Entonces $\text{NL} \subsetneq \text{PSPACE}$, y como $\text{L} \subseteq \text{NL}$, también $\text{L} \subsetneq \text{PSPACE}$.

En la cadena $\text{L} \subseteq \text{NL} \subseteq \text{P} \subseteq \text{NP} \subseteq \text{PSPACE} \subseteq \text{EXPTIME}$ solo se sabe que no todas las inclusiones son igualdades: alguna entre $\text{NL}$ y $\text{PSPACE}$ es estricta, y alguna entre $\text{P}$ y $\text{EXPTIME}$. Cuál, nadie lo sabe. Un problema típico de cada piso: PAREN en L; CAMINO en NL; CYK (pertenencia a una gramática libre de contexto) en P; SAT en NP; TQBF, la equivalencia de dos AFN y la pertenencia a un lenguaje sensible al contexto en PSPACE (Stockmeyer y Meyer, 1973: el AFD tiene $2^n$ estados, pero se recorren de a uno sin guardarlos); y el ajedrez de $n \times n$ en EXPTIME. La pertenencia a un lenguaje sensible al contexto (que un autómata linealmente acotado del [capítulo 7](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html) acepte una cadena) es **PSPACE-completa**: está en NSPACE($n$), luego en PSPACE por Savitch, y con relleno simula espacio polinomial. La parada no está en el mapa: ningún tiempo ni espacio la resuelve.

*Diagrama: **El mapa de las clases.** Rectángulos anidados de afuera hacia adentro: EXPTIME, PSPACE, NP, P, NL y L, cada uno con un problema típico. A la derecha, la cadena $\text{P} \subseteq \text{BPP} \subseteq \text{BQP} \subseteq \text{PSPACE}$ de la sección siguiente, y un cuadro con lo demostrado ($\text{NL} \subsetneq \text{PSPACE}$ y $\text{P} \subsetneq \text{EXPTIME}$) y lo abierto (todas las demás inclusiones).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-diagrama-5))

> **Laboratorio interactivo: El mapa de las clases: elige un problema y suponga una igualdad**
>
> Elige un problema y mira en qué anillo vive y qué se sabe de él. Después marca igualdades entre clases vecinas, como $\text{P} = \text{NP}$, y mira cómo se funden los anillos y qué dice cada hipótesis. Marca $\text{NL} = \text{P}$ y $\text{P} = \text{NP}$ y $\text{NP} = \text{PSPACE}$ a la vez, y mira el aviso: es imposible, porque $\text{NL} \subsetneq \text{PSPACE}$.
>
> Sin marcar nada, el mapa es el que se cree: seis clases, cada una dentro de la siguiente. Marca una igualdad para suponer que dos clases vecinas coinciden y mira qué anillos se funden y qué dice cada hipótesis. Dos igualdades están demostradas imposibles, y el laboratorio las marca en rojo.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-lab-2

## Azar y cuántica: BPP y BQP

> **Imagínalo así.** Para estar seguro de algo, preguntas a un perito que acierta dos de cada tres veces. Con una opinión no te fías; con la mayoría de muchos peritos independientes, el error cae rapidísimo.

Una **MT probabilística** (*probabilistic TM*) es una no determinista en la que cada paso elige entre sus dos opciones con probabilidad $1/2$.

**Definición 13.12** (BPP). $\text{BPP}$ (*bounded-error probabilistic polynomial time*, tiempo polinomial probabilístico con error acotado; Gill, 1977) es la clase de los lenguajes $L$ con una MT probabilística $M$ de tiempo polinomial tal que: si $w \in L$, $\Pr[M \text{ acepta } w] \ge 2/3$; y si $w \notin L$, $\Pr[M \text{ acepta } w] \le 1/3$. El error es acotado: el $1/3$ puede ser cualquier constante menor que $1/2$.

**Teorema 13.13** (amplificación). La **amplificación** (*amplification*): repetir $M$ $k$ veces de forma independiente y responder con la mayoría reduce el error a $e^{-k/18}$ o menos. Con $k = 18\, p(n) \ln 2$ el error es a lo sumo $2^{-p(n)}$.

**Demostración · [Teorema 13.13](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-ampl).** La mayoría se equivoca solo si al menos $k/2$ corridas se equivocan, y cada una lo hace con probabilidad a lo sumo $1/3$. La frecuencia de error tendría que pasar de $1/3$ a $1/2$, un exceso de $1/6$. La desigualdad de Hoeffding acota esa probabilidad por $e^{-2k(1/6)^2} = e^{-k/18}$. Para que valga a lo sumo $2^{-p(n)}$ basta $k/18 \ge p(n) \ln 2$. $\blacksquare$

∎

La cota es holgada. El cálculo exacto con binomiales da 5,6 % de error con 21 corridas, una milésima con 81 y una millonésima con 193; Hoeffding pide 249 para esa millonésima. Por eso la constante $1/3$ es irrelevante.

*Diagrama: **El voto de la mayoría.** Error de la mayoría de $k$ corridas independientes, cada una con error $1/3$, en escala logarítmica, para $k$ impar de 1 a 201. La curva verde es el error exacto (suma de binomiales): 5,6 % con $k = 21$, unas $10^{-3}$ con 81 y $9{,}0 \cdot 10^{-7}$ con 193. La curva punteada es la cota de Hoeffding $e^{-k/18}$, que queda por encima.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#13-diagrama-6))

Hay dos relaciones fáciles. $\text{P} \subseteq \text{BPP}$. Y $\text{BPP} \subseteq \text{PSPACE}$: una máquina determinista recorre las $2^r$ cadenas de monedas que usa $M$, reutilizando el espacio, cuenta con $r + 1$ bits las que aceptan y acepta si son al menos $\tfrac{2}{3} 2^r$. Se sabe más: $\text{BPP} \subseteq \text{P/poly}$ (Adleman, 1978; P/poly, *polynomial advice*: circuitos de tamaño polinomial, uno por largo de entrada), y está en el segundo nivel de la **jerarquía polinomial** (*polynomial hierarchy*: la torre entre NP y PSPACE que alterna $\exists$ y $\forall$; Sipser, Gács y Lautemann, 1983).

Dos ejemplos de azar útil. **Freivalds** (1977) verifica si $AB = C$ sin multiplicar: compara $A(Br)$ con $Cr$ para un vector $r$ de ceros y unos al azar, en $O(n^2)$; si $AB \ne C$, se equivoca con probabilidad a lo sumo $1/2$ por ronda. **Miller y Rabin** (1976 y 1980) deciden si un número es primo sorteando bases que buscan un testigo de que es compuesto; un compuesto engaña a una base con probabilidad a lo sumo $1/4$. Agrawal, Kayal y Saxena probaron en 2002 que $\text{PRIMES} \in \text{P}$, y se cree que $\text{P} = \text{BPP}$ (Impagliazzo y Wigderson, 1997).

### Práctica (en la terminal): El azar a medida: Freivalds, el voto de la mayoría y Miller-Rabin

Vas a medir cuántas veces Freivalds deja pasar un producto de matrices mal hecho, a comparar el error exacto del voto de la mayoría con el de la figura, y a probar Miller-Rabin sobre primos, compuestos y un número de Carmichael. Usa la carpeta `teoria` y su entorno virtual.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c13_azar.py`:

```
"""El azar como herramienta: Freivalds, el voto de la mayoría y Miller-Rabin.

Uso: python c13_azar.py
"""
import random
import sys
from math import comb

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows
random.seed(13)

# 1. Freivalds: ¿A·B = C? Se compara A(Br) con Cr para un vector r de ceros y unos
N = 60
A = [[random.randint(0, 9) for _ in range(N)] for _ in range(N)]
B = [[random.randint(0, 9) for _ in range(N)] for _ in range(N)]
C = [[sum(A[i][k] * B[k][j] for k in range(N)) for j in range(N)] for i in range(N)]
C[17][42] += 1                                     # un solo elemento equivocado

def por_vector(M, v):
    return [sum(f[j] * v[j] for j in range(N)) for f in M]

def una_ronda():
    r = [random.randint(0, 1) for _ in range(N)]
    return por_vector(A, por_vector(B, r)) == por_vector(C, r)   # True = «parece bien»

PRUEBAS = 4000
for rondas in (1, 3, 10):
    engaño = sum(all(una_ronda() for _ in range(rondas)) for _ in range(PRUEBAS))
    print(f"Freivalds, {rondas:2d} ronda(s): no detecta el error en {engaño / PRUEBAS:.4f} de las veces "
          f"(teoría: {0.5 ** rondas:.4f})")

# 2. Amplificación: el voto de la mayoría de k corridas, cada una con error 1/3

def error_exacto(k, p=1 / 3):
    return sum(comb(k, j) * p ** j * (1 - p) ** (k - j) for j in range(k // 2 + 1, k + 1))

for k in (1, 3, 11, 21, 81, 193):
    print(f"mayoría de {k:3d} corridas: error exacto {error_exacto(k):.2e}")

# 3. Miller-Rabin: primalidad con azar

def miller_rabin(n, rondas=20):
    if n < 4:
        return n in (2, 3)
    if n % 2 == 0:
        return False
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    for _ in range(rondas):
        a = random.randrange(2, n - 1)
        x = pow(a, d, n)
        if x in (1, n - 1):
            continue
        for _ in range(s - 1):
            x = x * x % n
            if x == n - 1:
                break
        else:
            return False                           # a es un testigo: n es compuesto seguro
    return True                                    # «probablemente primo»

for n in (1009, 1022117, 561, 2 ** 61 - 1, (2 ** 61 - 1) * 1009):
    # 561 = 3·11·17 es un número de Carmichael: engaña al test de Fermat, no al de Miller-Rabin
    print(f"{n}: {'probablemente primo' if miller_rabin(n) else 'compuesto'}")
```

2. Corre `python c13_azar.py`.
3. Cambia el `10` de `(1, 3, 10)` por `20` y `PRUEBAS` por `20000`, y vuelve a correrlo.

**Qué observar:** con un solo elemento equivocado, Freivalds deja pasar el error casi la mitad de las veces con una ronda (0,4880 en nuestra corrida, contra 0,5 de la teoría), alrededor de 1/8 con tres y casi nunca con diez. El voto de la mayoría reproduce la figura: 5,57e-02 con 21 corridas, 9,73e-04 con 81 y 9,03e-07 con 193. En Miller-Rabin, $1009$ y $2^{61} - 1$ son primos y los otros tres, compuestos.

La otra clase usa **circuitos cuánticos** (*quantum circuits*). $\text{BQP}$ (*bounded-error quantum polynomial time*, tiempo polinomial cuántico con error acotado; Bernstein y Vazirani, 1993) son los lenguajes que decide, con error a lo sumo $1/3$, una familia uniforme de circuitos cuánticos de tamaño polinomial. Se sabe que $\text{P} \subseteq \text{BPP} \subseteq \text{BQP} \subseteq \text{PSPACE}$, y la última inclusión repite la moraleja: las amplitudes se calculan sumando sobre todos los caminos, de a uno, reutilizando la memoria. El algoritmo de Shor (1994) pone la factorización en BQP; no se sabe si está en P o en BPP, y tampoco se cree NP-completa. Los circuitos están en [Computación cuántica](https://aaramirez.github.io/computacion-cuantica/temario.html).

## Funciones de un solo sentido: la complejidad como base de la criptografía

> **Imagínalo así.** Mezclar pintura. Mezclar rojo con azul toma segundos; separar el morado en sus dos colores, nadie sabe. La criptografía necesita operaciones así: fáciles de hacer y difíciles de deshacer, salvo para quien tiene la llave.

Multiplicar $1009 \times 1013$ da $1.022.117$ al instante. Deshacerlo a mano exige probar divisores hasta unos 1.011. Con números de 2.048 bits la multiplicación sigue siendo instantánea y la mejor factorización conocida es subexponencial, inalcanzable (el récord público es RSA-250, de 829 bits, factorizado en 2020 con enorme esfuerzo de cómputo).

**Definición 13.14** (función de un solo sentido). Una función $f$ que conserva el largo ($|f(x)| = |x|$) es de **un solo sentido** (*one-way function*) si se calcula en tiempo polinomial y ningún algoritmo probabilístico de tiempo polinomial la invierte con probabilidad no despreciable: para todo $A$ y todo polinomio $p$, y $n$ grande, con $x$ al azar de largo $n$, $\Pr[f(A(f(x))) = f(x)] < 1/p(n)$.

**Teorema 13.15** (un solo sentido exige P ≠ NP). Si $\text{P} = \text{NP}$, no existen funciones de un solo sentido.

**Demostración · [Teorema 13.15](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html#c13-owf).** Sea $f$ calculable en tiempo polinomial y que conserva el largo, y sea $B = \{\langle y, u \rangle : \exists x \text{ con prefijo } u \text{ tal que } f(x) = y\}$. $B \in \text{NP}$: el certificado es $x$, y se verifica calculando $f(x)$. Si $\text{P} = \text{NP}$, hay un algoritmo determinista polinomial $D$ para $B$. Para invertir $y = f(x_0)$: se empieza con $u = \varepsilon$ y, para $i = 1, \ldots, n$, se pone $u := u0$ si $D$ acepta $\langle y, u0 \rangle$, y $u := u1$ si no. El invariante es «existe $x$ con prefijo $u$ y $f(x) = y$»: vale al inicio porque $y$ está en la imagen, y se conserva en cada paso, porque si ningún $x$ empieza con $u0$, alguno empieza con $u1$. Al final, $f(u) = y$. Son $n$ llamadas a $D$, y el algoritmo invierte $f$ con probabilidad 1. $\blacksquare$

∎

Por contrarrecíproca, si existe una función de un solo sentido, entonces $\text{P} \ne \text{NP}$. La implicación contraria no se conoce: P frente a NP habla del peor caso, y una función de un solo sentido debe ser difícil de invertir en **casi todas** las entradas. Russell Impagliazzo (1995) ordenó las posibilidades en cinco «mundos», de uno donde $\text{P} = \text{NP}$ y no hay criptografía a uno con funciones de un solo sentido y clave pública.

Ninguna función de un solo sentido está demostrada. Hay candidatas: la multiplicación de primos (invertirla es factorizar), la exponenciación modular (el logaritmo discreto) y las **funciones de hash** (*hash functions*: resumen un mensaje de cualquier largo en una cadena de largo fijo). La factorización, como problema de decisión, está en $\text{NP} \cap \text{coNP}$, así que casi nadie cree que sea NP-completa. Y una candidata puede caer: en 2017 se publicó la primera colisión de SHA-1. La criptografía vive de una suposición de complejidad, y se desarrolla en [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

> **Un caso real.** Cuando una biblioteca criptográfica genera una clave RSA, sortea un número impar de 1.024 bits y comprueba si es primo con Miller-Rabin, varias rondas. Es un algoritmo de BPP: si responde «compuesto», es seguro; si responde «primo», puede equivocarse con probabilidad a lo sumo $4^{-k}$ tras $k$ rondas. AKS es determinista pero más lenta: el azar con error controlado es, en la práctica, igual de confiable.

> **En la práctica.** **PSPACE donde no se ve.** Verificar que un sistema cumple una propiedad temporal (la **verificación de modelos** (*model checking*: comprobar automáticamente que un modelo cumple una propiedad) para LTL, *linear temporal logic* o lógica temporal lineal, de [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html)) es PSPACE-completo (Sistla y Clarke, 1985): $n$ bits dan $2^n$ estados, pero se recorren guardando solo la traza actual. Comparar dos expresiones regulares o dos AFN también es PSPACE-completo. Los solucionadores de QBF resuelven instancias reales, sin garantía en el peor caso.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Describe una máquina de memoria logarítmica que reconozca PAREN y calcula cuántos bits usa con una entrada de largo 1.000.

**Pista.** Un contador de profundidad y la posición del cabezal en la entrada.

**Solución.** Un contador $d$ empieza en 0. Con `(`, $d := d + 1$; con `)`, si $d = 0$ rechaza y si no $d := d - 1$. Al terminar, acepta si y solo si $d = 0$. El contador nunca pasa de $n = 1.000$, que cabe en 10 bits ($2^{10} = 1.024$), y la posición del cabezal, otros 10: unos 20 bits frente a 1.000 símbolos.

**Ejercicio 13.2** ★★☆. Evalúa $\forall x\, \exists y\ (x \ne y)$ y $\exists y\, \forall x\ (x \ne y)$ con el algoritmo recursivo y di quién tiene estrategia ganadora en cada una.

**Pista.** Dibuja el árbol de dos niveles y marca cada hoja con el valor de $x \ne y$.

**Solución.** En la primera, con $x = 0$ gana $y = 1$ y con $x = 1$ gana $y = 0$: las dos ramas valen 1, es verdadera y gana $\exists$, que responde después de ver a $\forall$. En la segunda, con $y = 0$ el jugador $\forall$ elige $x = 0$, y con $y = 1$ elige $x = 1$: las dos ramas valen 0, es falsa y gana $\forall$.

**Ejercicio 13.3** ★★☆. Con error $1/3$ por corrida, calcula el error exacto de la mayoría de 3 corridas y cuántas corridas pide la cota $e^{-k/18}$ para llegar a $10^{-6}$.

**Pista.** La mayoría de 3 se equivoca si fallan 2 o 3. Para la cota, despeja $k$ en $e^{-k/18} \le 10^{-6}$.

**Solución.** $3 \cdot (1/3)^2 (2/3) + (1/3)^3 = 7/27 \approx 0{,}259$. Para la cota, $k \ge 18 \ln 10^6 \approx 248{,}7$, es decir 249; el cálculo exacto dice que bastan 193.

**Ejercicio 13.4** ★★★. Usa Savitch y el teorema de jerarquía de espacio para probar $\text{NL} \ne \text{PSPACE}$. ¿Se sigue $\text{L} \ne \text{NL}$?

**Pista.** Encadena $\text{NL} \subseteq \text{SPACE}(\log^2 n)$ con una inclusión estricta entre dos espacios polinomiales.

**Solución.** $\text{NL} \subseteq \text{SPACE}(\log^2 n) \subseteq \text{SPACE}(n) \subsetneq \text{SPACE}(n^2) \subseteq \text{PSPACE}$, donde la inclusión estricta es la jerarquía ($n = o(n^2)$, y $n^2$ es construible). Si $\text{NL} = \text{PSPACE}$, entonces $\text{SPACE}(n^2) \subseteq \text{NL} \subseteq \text{SPACE}(n)$, y se contradice la jerarquía. De ahí no se sigue $\text{L} \ne \text{NL}$: sigue abierto, y Reingold (2005) probó algo distinto: que la conexidad en grafos **no dirigidos** está en L, lo que no decide $\text{L} = \text{NL}$.

**Ejercicio 13.5** ★★☆. Demuestra que si $\text{NP} = \text{PSPACE}$, entonces $\text{NP} = \text{coNP}$.

**Pista.** ¿Está PSPACE cerrada bajo complemento?

**Solución.** Dada una máquina determinista de espacio polinomial que decide $L$, la que invierte su respuesta decide $\overline{L}$ con el mismo espacio: $\text{PSPACE} = \text{coPSPACE}$. Si $\text{NP} = \text{PSPACE}$, al tomar complementos, $\text{coNP} = \text{coPSPACE} = \text{PSPACE} = \text{NP}$.

## La idea clave

El espacio se mide con la memoria de trabajo y se reutiliza: SAT cabe en espacio lineal aunque pruebe $2^n$ asignaciones, y por eso $\text{NP} \subseteq \text{PSPACE}$. De ahí sale lo demás: Savitch (las dos mitades de un camino comparten la pizarra) hace que adivinar cueste un cuadrado; TQBF, el juego de dos jugadores, es PSPACE-completo; con memoria logarítmica caben los contadores y la alcanzabilidad dirigida, y $\text{NL} = \text{coNL}$. Los teoremas de jerarquía fijan las dos separaciones que demostramos, $\text{NL} \subsetneq \text{PSPACE}$ (y de ahí $\text{L} \subsetneq \text{PSPACE}$) y $\text{P} \subsetneq \text{EXPTIME}$. BPP y BQP caben en PSPACE por el mismo recorrido, y las funciones de un solo sentido, base de la criptografía, solo existen si $\text{P} \ne \text{NP}$.

## Pruébate

### Pruébate

- **¿Por qué SAT está en espacio lineal si prueba $2^n$ asignaciones?**
  Respuesta: Porque las prueba una tras otra en las mismas $n$ casillas, como un contador que se reescribe. El tiempo es $2^n$; el espacio, $O(n)$.
- **¿Cuántos niveles tiene la recursión de Savitch y qué guarda cada uno?**
  Respuesta: $d f(n)$ niveles, porque $t$ se divide a la mitad en cada uno. Cada nivel guarda $c_1$, $c_2$, $t$ y la configuración del medio $c_m$, en $O(f(n))$ casillas: en total $O(f(n)^2)$.
- **¿Por qué TQBF es un juego de dos jugadores?**
  Respuesta: Cada $\exists$ es una jugada de quien quiere la fórmula verdadera y cada $\forall$, de quien la quiere falsa. La QBF es verdadera si y solo si el primero tiene una estrategia ganadora.
- **¿Qué demuestran juntos Savitch y la jerarquía de espacio?**
  Respuesta: $\text{NL} \subsetneq \text{PSPACE}$, una de las dos separaciones que demostramos (la otra es $\text{P} \subsetneq \text{EXPTIME}$).
- **¿Por qué la constante $1/3$ de BPP no importa?**
  Respuesta: Porque repetir y votar baja el error como $e^{-k/18}$: cualquier error constante menor que $1/2$ llega a $2^{-p(n)}$ con polinomio de repeticiones.
- **¿Qué pasa con las funciones de un solo sentido si $\text{P} = \text{NP}$?**
  Respuesta: No existen: invertir es un problema de búsqueda en NP y se resuelve bit a bit con un decisor del lenguaje de prefijos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la jerarquía polinomial y qué lugar ocupa entre NP y PSPACE?
   Pista: busca «polynomial hierarchy Stockmeyer sigma_2 pi_2 alternating quantifiers».
2. ¿Por qué el primer jugador gana siempre en Hex, aunque nadie sepa cómo?
   Pista: busca «Hex strategy stealing argument John Nash».
3. ¿Qué es la clase NC de la computación paralela y qué relación tiene con L y con P?
   Pista: busca «NC complexity class parallel P-complete problems».
4. ¿Por qué IP = PSPACE: qué es una prueba interactiva?
   Pista: busca «IP = PSPACE Shamir interactive proofs».

## Para saber más

### Para saber más

- [Complexity Zoo](https://complexityzoo.net/Complexity_Zoo) · el catálogo de las clases de complejidad, con sus inclusiones conocidas, en inglés
- [Teorema de Savitch](https://en.wikipedia.org/wiki/Savitch%27s_theorem) · el enunciado y la demostración, en inglés
- [Teorema de Immerman-Szelepcsényi](https://en.wikipedia.org/wiki/Immerman%E2%80%93Szelepcs%C3%A9nyi_theorem) · \text{NL} = \text{coNL} y la técnica del conteo inductivo, en inglés
- [Computational Complexity: A Modern Approach](https://theory.cs.princeton.edu/complexity/) · el libro de Arora y Barak, con el borrador completo en línea, en inglés
