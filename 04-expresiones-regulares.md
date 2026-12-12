---
titulo: "Expresiones regulares y el teorema de Kleene"
curso: "Teoría de la computación"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
