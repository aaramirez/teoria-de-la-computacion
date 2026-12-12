---
titulo: "Los límites de lo regular: bombeo y Myhill-Nerode"
curso: "Teoría de la computación"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/05-limites-de-lo-regular.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
