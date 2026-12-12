---
titulo: "Autómatas finitos deterministas"
curso: "Teoría de la computación"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/02-automatas-finitos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
