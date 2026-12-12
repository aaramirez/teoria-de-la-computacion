---
titulo: "Autómatas de pila y la jerarquía de Chomsky"
curso: "Teoría de la computación"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
