---
titulo: "Máquinas de Turing y la tesis de Church-Turing"
curso: "Teoría de la computación"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
