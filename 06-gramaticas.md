---
titulo: "Gramáticas libres de contexto"
curso: "Teoría de la computación"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
