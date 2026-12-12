---
titulo: "Complejidad en espacio y el mapa de las clases"
curso: "Teoría de la computación"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
