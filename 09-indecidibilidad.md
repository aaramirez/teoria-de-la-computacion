---
titulo: "Indecidibilidad y el problema de la parada"
curso: "Teoría de la computación"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
