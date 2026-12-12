---
titulo: "Reducciones y el teorema de Rice"
curso: "Teoría de la computación"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/10-reducciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
