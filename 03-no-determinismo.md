---
titulo: "No determinismo y la construcción de subconjuntos"
curso: "Teoría de la computación"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
