---
titulo: "NP-completitud y el teorema de Cook-Levin"
curso: "Teoría de la computación"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# NP-completitud y el teorema de Cook-Levin

*NP es una nube enorme de problemas muy distintos: rutas, horarios, acertijos, fórmulas lógicas. En 1971 Stephen Cook descubrió que no son tan distintos. Hay problemas en NP tan difíciles como todos los demás de la clase a la vez: si uno solo de ellos se resolviera en tiempo polinomial, todos los de NP se resolverían. En este capítulo se demuestra el primero, el de las fórmulas lógicas, escribiendo la ejecución completa de una máquina de Turing como una fórmula; y de ahí se baja por una cadena de reducciones hasta la clique, la cobertura de vértices, la suma de subconjuntos y el ciclo de Hamilton.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html.

El material de Computación está en proceso de curado: puede tener errores.

## Reducciones en tiempo polinomial

> **Imagínalo así.** Necesitas un contrato en un idioma que no hablas. Tienes un traductor rápido y, en otro país, alguien que sabe responder esa pregunta, aunque tarde. Una **reducción** es ese traductor: convierte instancias de un problema $A$ en instancias de otro, $B$, con la misma respuesta. Lo que importa aquí es que el traductor tenga plazo: tiempo polinomial.

En el capítulo 10 vimos las reducciones por mapeo, $A \le_m B$, para transferir indecidibilidad: la función de traducción solo tenía que ser computable. Ahora la pedimos eficiente, porque lo que se transfiere es dificultad en tiempo, la de las clases **P** (*polynomial time*, tiempo polinomial) y **NP** (*nondeterministic polynomial time*, tiempo polinomial no determinista) del capítulo 11.

**Definición 12.1** (reducción polinomial). Una función $f : \Sigma^* \to \Sigma^*$ es **computable en tiempo polinomial** (*polynomial-time computable*) si alguna máquina de Turing determinista, con la entrada $w$, se detiene en un número de pasos polinomial en $|w|$ con $f(w)$ en su cinta. El lenguaje $A$ es **reducible en tiempo polinomial** (*polynomial-time reducible*) al lenguaje $B$, y se escribe $A \le_p B$, si existe una $f$ así tal que

$$
w \in A \iff f(w) \in B \quad \text{para todo } w.
$$

La función $f$ es la **reducción** de $A$ a $B$.

Como una máquina que da $p(n)$ pasos escribe a lo sumo $p(n)$ símbolos, $|f(w)| \le p(|w|)$: la instancia traducida no puede ser más que polinomialmente más grande. La figura muestra la idea con el ejemplo del capítulo: la fórmula del acertijo de Mirador se traduce en un grafo y se le pregunta a un decisor de clique.

*Diagrama: **Una reducción polinomial.** Cuatro cajas de izquierda a derecha, dentro de un marco punteado que es el decisor de $A$: la instancia $x$ de $A$ (la fórmula de Mirador), la reducción $f$, que corre en tiempo polinomial, la instancia $f(x)$ de $B$ (un grafo de 18 nodos y 106 aristas con $k = 6$) y el decisor de $B$ (CLIQUE). Una flecha de regreso lleva el «sí» o el «no» a $x$: es la misma respuesta. Abajo, la cuenta del tiempo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-1))

**Teorema 12.2** (reducir transfiere facilidad). Si $A \le_p B$ y $B \in \text{P}$, entonces $A \in \text{P}$. Si $A \le_p B$ y $B \in \text{NP}$, entonces $A \in \text{NP}$.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-red-p).** Sea $f$ la reducción, calculada en tiempo $p(n)$. Si $B$ es decidido en tiempo $q(m)$, el decisor de $A$ con entrada $w$ calcula $f(w)$, de largo a lo sumo $p(n)$, y corre el decisor de $B$ sobre $f(w)$. Responde lo que este responda, que es correcto porque $w \in A \iff f(w) \in B$. Su tiempo es $p(n) + q(p(n))$, un polinomio. Para NP, si $V$ es un verificador polinomial de $B$, el verificador de $A$ con $\langle w, c \rangle$ calcula $f(w)$ y corre $V$ sobre $\langle f(w), c \rangle$; el certificado de $w$ es el de $f(w)$, de largo polinomial en $|w|$. $\blacksquare$

∎

**Lema 12.3** (la reducción compone). Si $A \le_p B$ y $B \le_p C$, entonces $A \le_p C$.

**Demostración · [Lema 12.3](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-transitiva).** Sean $f$ y $g$ las reducciones, en tiempos $p$ y $q$. La composición $g \circ f$ se calcula con $p(n) + q(p(n))$ pasos, un polinomio, y $w \in A \iff f(w) \in B \iff g(f(w)) \in C$. $\blacksquare$

∎

Un ejemplo de oficio. El **ciclo hamiltoniano** (HAMCICLO, *Hamiltonian cycle*) pregunta si un grafo tiene un ciclo que pasa por cada nodo una vez; el **agente viajero** (*traveling salesman*) pregunta si, con costos en cada par de nodos y un límite $k$, hay un ciclo por todos con costo a lo sumo $k$. Dado $G$ con $n$ nodos, se arma el grafo completo con costo 1 para las avenidas de $G$ y 2 para los demás pares, y $k = n$: un ciclo cuesta $n$ exactamente cuando todos sus pasos son avenidas de $G$. En Ciudad Ejemplo son 28 pares, 14 de costo 1 y 14 de costo 2, y $k = 8$; C–P–B–R–E–D–V–M–C cuesta 8. La reducción es una pasada sobre los pares, $O(n^2)$.

## NP-difícil y NP-completo

La reducción ordena los problemas por dificultad: si $A \le_p B$, $B$ es al menos tan difícil como $A$. Los más difíciles de NP son los que están en la cima de ese orden.

**Definición 12.4** (NP-difícil y NP-completo). Un lenguaje $B$ es **NP-difícil** (*NP-hard*) si todo $A \in \text{NP}$ cumple $A \le_p B$. Es **NP-completo** (*NP-complete*) si, además, $B \in \text{NP}$.

NP-difícil no implica estar en NP: la parada, del capítulo 9, es NP-difícil (el ejercicio 3 lo muestra) y es indecidible. Dos teoremas dicen por qué importan los completos.

**Teorema 12.5** (un completo en P hace P = NP). Si algún problema NP-completo está en P, entonces $\text{P} = \text{NP}$.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-npc-p).** Sea $B$ NP-completo con $B \in \text{P}$. Para cualquier $A \in \text{NP}$ se tiene $A \le_p B$, y por el teorema [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-red-p), $A \in \text{P}$. Entonces $\text{NP} \subseteq \text{P}$; y $\text{P} \subseteq \text{NP}$ ya se sabía. $\blacksquare$

∎

**Teorema 12.6** (cómo se demuestra que algo es NP-completo). Si $B$ es NP-completo, $C \in \text{NP}$ y $B \le_p C$, entonces $C$ es NP-completo.

**Demostración · [Teorema 12.6](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-npc-cadena).** Sea $A \in \text{NP}$. Como $B$ es NP-difícil, $A \le_p B$; y como $B \le_p C$, el lema [Lema 12.3](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-transitiva) da $A \le_p C$. Con $C \in \text{NP}$ por hipótesis, $C$ es NP-completo. $\blacksquare$

∎

Esos dos resultados son el método de todo el capítulo: para mostrar que un problema es difícil, se reduce a él uno que ya se sabe difícil. Falta el primero, sin el cual la cadena no empieza.

## El teorema de Cook-Levin, demostrado: una computación entera escrita como fórmula

Las fórmulas del problema **SAT** (*satisfiability*, satisfacibilidad) son conjunciones de cláusulas, cada cláusula una disyunción de literales: lo que Lógica simbólica llama [forma normal conjuntiva](https://aaramirez.github.io/logica-simbolica/09-sat.html) (aquí escrita completa, para no confundirla con la forma normal de Chomsky de gramáticas). SAT es el conjunto de las fórmulas de ese tipo que tienen una valuación que las hace verdaderas.

**Teorema 12.7** (Cook-Levin (1971 y 1973)). SAT es NP-completo.

Stephen Cook lo publicó en 1971, en «The complexity of theorem-proving procedures», y Leonid Levin llegó por su cuenta a un resultado equivalente, publicado en 1973. La idea es sencilla. Una computación es una película de configuraciones (la cinta, el estado y la cabeza en cada cuadro), y cada cuadro sale del anterior por reglas **locales**: en un paso, la cabeza solo cambia lo que tiene debajo, su estado y su posición. Escritas como cláusulas, «existe una película que acepta» se vuelve «existe una valuación que cumple las cláusulas».

**Demostración · [Teorema 12.7](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-cook-levin).** **SAT está en NP.** El certificado es una valuación; el verificador revisa que cada cláusula tenga un literal verdadero, en tiempo lineal.

**SAT es NP-difícil.** Sea $A \in \text{NP}$. Por el teorema [Teorema 11.9](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html.html#c11-ntm) hay una máquina no determinista $N$ que decide $A$ en tiempo $t = n^k$, con alfabeto de cinta $\Gamma$, estados $Q$ y, para cada par $(q, a)$, un conjunto finito $\delta(q, a)$ de opciones $(r, b, d)$. Si un par no tiene opciones, se manda a $q_{\text{rechaza}}$ como en el capítulo 8. Podemos suponer $t \ge n$, y que la cinta usada cabe en las posiciones $1, \ldots, t + 1$ (en $t$ pasos la cabeza avanza a lo sumo $t$ celdas), y que si la cabeza está en la celda 1 e intenta ir a la izquierda, se queda. Dada una entrada $w = w_1 \cdots w_n$, vamos a construir una fórmula $\varphi_w$ tal que $w \in A \iff \varphi_w$ es satisfacible.

*Las variables.* Una por cada hecho posible del tablero, con $i \in \{0, \ldots, t\}$ (el tiempo) y $j \in \{1, \ldots, t + 1\}$ (la celda):

- $C_{i,j,a}$, para cada $a \in \Gamma$: «en el instante $i$, la celda $j$ contiene $a$»;
- $H_{i,j}$: «en el instante $i$, la cabeza está en la celda $j$»;
- $E_{i,q}$, para cada $q \in Q$: «en el instante $i$, el estado es $q$».

Son $(t+1)^2|\Gamma| + (t+1)^2 + (t+1)|Q| = O(t^2)$ variables.

*Las cláusulas.* Seis familias.

1. **Una sola cosa por casilla.** Para cada $(i, j)$: $\bigvee_a C_{i,j,a}$ y $\neg C_{i,j,a} \vee \neg C_{i,j,b}$ para $a \ne b$. Lo mismo para la cabeza ($\bigvee_j H_{i,j}$ y pares de posiciones distintas) y para el estado, en cada $i$.
2. **El inicio.** $E_{0,q_0}$, $H_{0,1}$, $C_{0,j,w_j}$ para $j \le n$ y $C_{0,j,\sqcup}$ para $j > n$: cláusulas de un solo literal.
3. **Lejos de la cabeza, todo se copia.** Para cada $i < t$, $j$ y $a$: $\neg C_{i,j,a} \vee H_{i,j} \vee C_{i+1,j,a}$.
4. **Las reglas de $N$.** Para cada $i < t$, $j$, estado $q$ que no sea de parada y símbolo $a$, con $\delta(q, a) = \{(r_1, b_1, d_1), \ldots, (r_m, b_m, d_m)\}$:

$$
\neg H_{i,j} \vee \neg E_{i,q} \vee \neg C_{i,j,a} \vee \bigvee_{l=1}^{m} \bigl( E_{i+1,r_l} \wedge C_{i+1,j,b_l} \wedge H_{i+1,j+d_l} \bigr),
$$

con $d_l = +1$ para D y $-1$ para I (la celda 0 se lee como 1). Para ponerla en cláusulas se distribuye la disyunción sobre las conjunciones, lo que da $3^m$ cláusulas de $m + 3$ literales, una constante porque $m$ depende solo de $N$. (Con una máquina determinista, $m = 1$ y salen 3 cláusulas.) Si $j + d_l$ sale del tablero, esa combinación se prohíbe: nunca ocurre en $t$ pasos. 5. **Las paradas se congelan.** Para $q_h \in \{q_{\text{acepta}}, q_{\text{rechaza}}\}$: $\neg E_{i,q_h} \vee E_{i+1,q_h}$, $\neg E_{i,q_h} \vee \neg H_{i,j} \vee H_{i+1,j}$ y $\neg E_{i,q_h} \vee \neg H_{i,j} \vee \neg C_{i,j,a} \vee C_{i+1,j,a}$. 6. **Acepta.** $E_{t,q_{\text{acepta}}}$.

Sea $\varphi_w$ la conjunción de todas. La familia 1 tiene $O(t^3)$ cláusulas (los pares de posiciones de la cabeza en cada instante) y las demás, $O(t^2)$; todas son de largo constante salvo las $t + 1$ de la forma $\bigvee_j H_{i,j}$, de largo $O(t)$. Así $\varphi_w$ tiene tamaño $O(t^3) = O(n^{3k})$, y se escribe con unos pocos ciclos anidados sobre $i$, $j$, $a$, $q$: tiempo polinomial en $n$.

*Si $w \in A$, $\varphi_w$ es satisfacible.* Hay una rama de $N$ que acepta en a lo sumo $t$ pasos; sean $c_0, c_1, \ldots, c_t$ sus configuraciones, repitiendo la última si paró antes. Se da a cada variable el valor que dice la configuración correspondiente. La familia 1 se cumple porque cada configuración tiene un solo estado, una sola cabeza y un símbolo por celda; la 2, porque $c_0$ es inicial; la 3, porque un paso solo cambia la celda de la cabeza; la 4, porque el paso de la rama es una de las opciones $(r_l, b_l, d_l)$ de $\delta$; la 5, por construcción de la repetición; la 6, porque la rama acepta.

*Si $\varphi_w$ es satisfacible, $w \in A$.* Sea $v$ una valuación que la cumple. Por la familia 1, cada fila $i$ describe una única configuración $c_i$. Por la 2, $c_0$ es la configuración inicial con $w$. Para pasar de $c_i$ a $c_{i+1}$: si $c_i$ está en un estado de parada, la familia 5 dice que $c_{i+1} = c_i$; si no, sean $q$, $j$ y $a$ el estado, la cabeza y el símbolo de $c_i$. Para toda celda $j' \ne j$, $H_{i,j'}$ es falsa y la familia 3 copia su símbolo. Para $j$, la cláusula de la familia 4 con esos $(q, a)$ tiene los tres primeros literales falsos, así que su disyunción final es verdadera: para algún $l$, la fila $i+1$ tiene estado $r_l$, símbolo $b_l$ en la celda $j$ y cabeza en $j + d_l$. Es decir, $c_{i+1}$ es un sucesor de $c_i$ según $\delta$. Entonces $c_0, \ldots, c_t$ es una computación de $N$ sobre $w$ y, por la familia 6, $c_t$ está en $q_{\text{acepta}}$. Luego $N$ acepta $w$.

Así, $w \mapsto \varphi_w$ es una reducción polinomial de $A$ a SAT. $\blacksquare$

∎

El no determinismo entra en la familia 4, como el «para algún $l$», y por eso SAT, que pregunta «¿existe una valuación?», es el lenguaje natural de NP. La figura dibuja el tablero de una máquina diminuta.

*Diagrama: **El tablero de Cook-Levin.** Cinco filas (el tiempo, $i = 0, \ldots, 4$) por cinco columnas (las celdas) de la máquina «par», que acepta si hay una cantidad impar de unos, con la entrada 111: la cabeza, en rosa, recorre las celdas y deja una $X$ en cada 1; el estado alterna entre $q_0$ y $q_1$ y la última fila queda en $q_a$. Un cuadro de tres celdas de la fila 1 decide la celda de abajo en la fila 2: lo que hay en el cuadro y la regla de la máquina fijan la casilla. A la derecha, las 145 variables y las 1.041 cláusulas por familia.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-2))

> **Laboratorio interactivo: El tablero de Cook-Levin: una máquina pequeña, su tabla de configuraciones y las cláusulas que la describen**
>
> Elige la entrada de la máquina «par» (tres cifras, cada una 0, 1 o «?» si la dejas libre) y mira el tablero fila por fila. Pulsa una familia de cláusulas para ver cuáles son, cuántas hay y qué casillas tocan; pulsa una casilla para ver las cláusulas que la fijan. Con la entrada completa, si la máquina acepta, la valuación que sale de correr la máquina cumple las 1.041 cláusulas. Con «?», «Buscar certificado» prueba las posibilidades y te dice cuáles hacen aceptar.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-lab-1

## De SAT a 3-SAT

Con cláusulas largas, el trabajo posterior se complica. Se pueden acotar sin perder nada: **3-SAT** es SAT restringido a fórmulas donde cada cláusula tiene exactamente tres literales (se permite repetir un literal).

**Teorema 12.8** (3-SAT es NP-completo). $\text{SAT} \le_p \text{3-SAT}$, y por tanto 3-SAT es NP-completo.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-3sat).** 3-SAT está en NP, como caso particular de SAT. Dada una fórmula $\varphi$, se reemplaza cada cláusula $C = (l_1 \vee \cdots \vee l_k)$ así:

- $k = 1$: $(l_1 \vee l_1 \vee l_1)$. $k = 2$: $(l_1 \vee l_2 \vee l_2)$. $k = 3$: queda igual. Son equivalentes.
- $k \ge 4$: con variables nuevas $y_1, \ldots, y_{k-3}$, las $k - 2$ cláusulas

$$
(l_1 \vee l_2 \vee y_1),\ (\neg y_1 \vee l_3 \vee y_2),\ \ldots,\ (\neg y_{k-4} \vee l_{k-2} \vee y_{k-3}),\ (\neg y_{k-3} \vee l_{k-1} \vee l_k).
$$

Veamos que $C$ es satisfacible si y solo si las nuevas cláusulas, $C'$, lo son. ($\Rightarrow$) Sea $l_i$ verdadero en una valuación que cumple $C$. Se da $y_j = $ V si $j \le i - 2$ y F si no. Cada cláusula $j$ de $C'$ se cumple: si contiene a $l_i$, por $l_i$; si no y $j \le i - 2$, por $y_j$; si no y $j \ge i$, por $\neg y_{j-1}$, que es verdadera porque $j - 1 \ge i - 1$. ($\Leftarrow$) Si todas las $l_i$ fueran falsas, la primera cláusula obliga a $y_1$, la segunda a $y_2$, y así hasta $y_{k-3}$; la última cláusula queda con sus tres literales falsos: contradicción. Entonces alguna $l_i$ es verdadera, y $C$ se cumple. Como las variables nuevas de cada cláusula son distintas, $\varphi$ es satisfacible si y solo si la fórmula nueva lo es. El tamaño crece de $k$ literales a $3(k-2)$: lineal. $\blacksquare$

∎

*Diagrama: **De SAT a 3-SAT.** Arriba, una cláusula de cinco literales $l_1 \ldots l_5$. Debajo, las tres cláusulas en que se parte, unidas por las variables nuevas $y_1$ y $y_2$: $(l_1 \vee l_2 \vee y_1)$, $(\neg y_1 \vee l_3 \vee y_2)$ y $(\neg y_2 \vee l_4 \vee l_5)$. Una explicación de $y_j$: «la literal verdadera está más a la derecha». Abajo, la regla para cláusulas cortas: se repite una literal, así $\{a\}$ da $(a \vee a \vee a)$ y $\{\neg a, \neg b\}$ da $(\neg a \vee \neg b \vee \neg a)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-3))

Con esta regla, las seis cláusulas de Mirador quedan en 3-SAT con literales repetidas, como $\{a\} \mapsto (a \vee a \vee a)$. Contrasta con 2-SAT, de cláusulas de a lo sumo dos literales, que se decide en tiempo polinomial ([Lógica simbólica](https://aaramirez.github.io/logica-simbolica/09-sat.html), ejercicio 3): el salto de dos a tres literales es el salto de P (si $\text{P} \neq \text{NP}$) a NP-completo.

## La cadena de Karp (1972): clique, cobertura de vértices, ciclo hamiltoniano y suma de subconjuntos

Un año después de Cook, Richard Karp, en «Reducibility among combinatorial problems», mostró que 21 problemas clásicos son NP-completos, cada uno por reducción desde otro. Aquí van cuatro, con su demostración, siguiendo la cadena de la figura.

*Diagrama: **La cadena de reducciones.** De izquierda a derecha: NP se reduce a SAT (Cook-Levin), SAT a 3-SAT (cláusulas de tres), 3-SAT a CLIQUE y a suma de subconjuntos. CLIQUE se reduce a COBERTURA pasando al grafo complemento, y COBERTURA a HAMCICLO con piezas de doce nodos por arista. Cada flecha es una reducción $A \le_p B$; todos los problemas del dibujo están en NP, así que son NP-completos.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-5))

### De 3-SAT a clique

Una **clique** (*clique*) de $G$ es un conjunto de nodos unidos todos de a dos. CLIQUE pregunta si $G$ tiene una de tamaño $k$.

**Teorema 12.9** (3-SAT se reduce a CLIQUE). $\text{3-SAT} \le_p \text{CLIQUE}$. En consecuencia, CLIQUE es NP-completo.

**Demostración · [Teorema 12.9](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-3sat-clique).** CLIQUE está en NP (capítulo 11). Sea $\varphi$ con $k$ cláusulas de tres literales. El grafo $G$ tiene un nodo por cada literal de cada cláusula (incluidos los repetidos): $3k$ nodos, en $k$ grupos de tres. Se une cada par de nodos de **grupos distintos**, salvo si son literales contrarias ($x$ y $\neg x$). La instancia es $\langle G, k \rangle$, que se construye en tiempo $O(k^2)$.

($\Rightarrow$) Si $v$ cumple $\varphi$, se toma en cada cláusula un nodo cuyo literal sea verdadero bajo $v$. Son $k$ nodos de grupos distintos; dos de ellos no pueden ser contrarios, porque ambos son verdaderos; luego están unidos, y forman una clique de tamaño $k$. ($\Leftarrow$) Una clique de tamaño $k$ no puede tener dos nodos del mismo grupo (no hay aristas dentro de un grupo), así que tiene exactamente uno por grupo; sus literales no incluyen contrarias, así que se les puede dar valor verdadero a todos a la vez; las demás variables, se dan cualquier valor. Cada cláusula tiene un literal verdadero. $\blacksquare$

∎

Con Mirador, el grafo tiene 18 nodos, $\binom{18}{2} - 18 = 135$ pares de grupos distintos, de los que 29 son literales contrarias: quedan 106 aristas, y $k = 6$. El único modelo, $a = \text{V}$, $b = \text{F}$, $c = \text{V}$, da cliques como la de la figura: $a$ en la cláusula 1, $\neg b$ en la 2 y la 3, $a$ en la 4, $\neg b$ en la 5 y $c$ en la 6. Hay 12 cliques de tamaño 6, porque algunos literales verdaderos se repiten, y todas leen el mismo modelo.

*Diagrama: **3-SAT a CLIQUE con Mirador.** Seis grupos de tres nodos, uno por cláusula, rotulados con sus literales. Se unen todos los pares de grupos distintos menos las literales contrarias: 106 aristas. En rosa, una clique de seis nodos, un literal por grupo: $a$, $\neg b$, $\neg b$, $a$, $\neg b$, $c$, que se lee $a = \text{V}$, $b = \text{F}$, $c = \text{V}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-4))

> **Laboratorio interactivo: Reducción en vivo: de una fórmula a un grafo y de vuelta, o de un grafo de la ciudad a su cobertura**
>
> En el modo «Fórmula», escribe o cambia las cláusulas (Mirador viene cargada), mira el grafo que se arma, y pulsa «Buscar clique» para resolver el problema de clique y leer de ahí el modelo de la fórmula. En el modo «Ciudad», pulsa barrios del mapa para elegir un conjunto y mira si es una clique, un conjunto independiente (*independent set*) o una cobertura de vértices, y cómo cada uno corresponde al complemento.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-lab-2

### De clique a cobertura de vértices

Una **cobertura de vértices** (*vertex cover*) de $G$ es un conjunto de nodos que toca todas las aristas. COBERTURA pregunta si hay una de tamaño a lo sumo $k$. Un **conjunto independiente** es el opuesto de una clique: nodos sin ninguna arista entre ellos.

**Teorema 12.10** (CLIQUE se reduce a COBERTURA). Sea $\overline{G}$ el grafo complemento de $G$ (los mismos nodos; unidos exactamente los pares que no lo están en $G$). $G$ tiene una clique de tamaño $k$ si y solo si $\overline{G}$ tiene una cobertura de vértices de tamaño $n - k$. Por tanto $\text{CLIQUE} \le_p \text{COBERTURA}$ y COBERTURA es NP-completo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-clique-cob).** COBERTURA está en NP: el certificado es el conjunto, y se comprueba arista por arista. Sea $S \subseteq V$ con $|S| = k$. $S$ es una clique de $G$ $\iff$ todo par de $S$ es arista de $G$ $\iff$ ningún par de $S$ es arista de $\overline{G}$ $\iff$ toda arista de $\overline{G}$ tiene algún extremo fuera de $S$ $\iff$ $V \setminus S$ toca toda arista de $\overline{G}$, es decir, es una cobertura de tamaño $n - k$. El complemento se arma con una pasada sobre los pares: $O(n^2)$. $\blacksquare$

∎

La demostración trae un resultado más: $S$ es independiente en un grafo si y solo si $V \setminus S$ es una cobertura de ese mismo grafo. En Ciudad Ejemplo, la cobertura mínima es $\{B, C, D, M, R\}$, de tamaño 5, y su resto $\{E, P, V\}$ es un conjunto independiente de tamaño 3, el máximo. Y la clique $\{B, E, R\}$ de $G$ da, en el complemento, la cobertura $\{C, D, M, P, V\}$.

### De 3-SAT a suma de subconjuntos

Las cifras hacen el trabajo de las cláusulas. La instancia de **suma de subconjuntos** es una lista (multiconjunto) de números, que pueden repetirse, y una meta $t$, escritos en decimal.

**Teorema 12.11** (3-SAT se reduce a la suma de subconjuntos). $\text{3-SAT} \le_p \text{SUBSET-SUM}$, así que la suma de subconjuntos es NP-completa.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-3sat-suma).** Está en NP (capítulo 11). Sea $\varphi$ con variables $x_1, \ldots, x_n$ y cláusulas $c_1, \ldots, c_k$. Los números tienen $n + k$ cifras: una columna por variable y una por cláusula. Se crean:

- por cada variable $x_i$, dos números $y_i$ y $z_i$ con un 1 en la columna de $x_i$; además, $y_i$ tiene un 1 en la columna de cada cláusula que contiene a $x_i$, y $z_i$, en la de cada cláusula que contiene a $\neg x_i$;
- por cada cláusula $c_j$, dos números de holgura iguales, $g_j$ y $h_j$, con un 1 solo en la columna de $c_j$.

La meta tiene un 1 en cada columna de variable y un 3 en cada columna de cláusula. Son $2(n + k)$ números de $n + k$ cifras: tamaño polinomial. Ninguna columna suma más de 5 (a lo sumo tres literales y dos holguras), así que al sumar no hay acarreo y una suma es la meta si y solo si cada columna coincide.

($\Rightarrow$) Dada $v$ que cumple $\varphi$, se toma $y_i$ si $v(x_i)$ es verdadero y $z_i$ si no. Cada columna de variable suma 1. En la columna de $c_j$ suman $s \in \{1, 2, 3\}$ (los literales verdaderos de $c_j$), y se agregan $3 - s$ holguras. ($\Leftarrow$) Si un subconjunto suma la meta, cada columna de variable obliga a elegir exactamente uno de $y_i$ y $z_i$, lo que define una valuación. En la columna de $c_j$ las holguras aportan a lo sumo 2 y la meta pide 3: algún número elegido aporta un 1 que viene de un literal, y ese literal es verdadero en la valuación. $\blacksquare$

∎

Con Mirador hay 18 números de 9 cifras y la meta es $111333333$. Los números $y_a = 100100100$, $z_b = 010011010$ y $y_c = 001000001$ suman $111111111$, y las holguras $g_1, h_1, \ldots, g_6, h_6$ completan $111333333$: la solución $a = \text{V}, b = \text{F}, c = \text{V}$ en otro idioma.

*Diagrama: **La tabla de la reducción con Mirador.** Una fila por número, una columna por cifra: $a$, $b$, $c$ (variables) y $c_1$ a $c_6$ (cláusulas). Arriba los $y_i$ y $z_i$; luego las holguras $g_j = h_j$, con un solo 1; abajo la meta $111333333$. Resaltadas, $y_a$, $z_b$ e $y_c$, que suman $111111111$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-7))

### De cobertura de vértices a ciclo hamiltoniano

El último eslabón es el más ingenioso: hay que fabricar, con aristas, un grafo donde elegir una cobertura sea lo mismo que decidir un recorrido.

**Teorema 12.12** (COBERTURA se reduce a HAMCICLO). $\text{COBERTURA} \le_p \text{HAMCICLO}$ (con $k \le n$), así que HAMCICLO es NP-completo.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-cob-ham).** HAMCICLO está en NP, como HAMPATH. Dados $G = (V, E)$ y $k \le |V|$, se construye $H$ así. Por cada arista $e = \{u, v\}$ se pone una **pieza** de 12 nodos: $(u, e, 1), \ldots, (u, e, 6)$ unidos en camino, $(v, e, 1), \ldots, (v, e, 6)$ unidos en camino, y cuatro aristas cruzadas: $(u,e,3)$–$(v,e,1)$, $(v,e,3)$–$(u,e,1)$, $(u,e,6)$–$(v,e,4)$ y $(v,e,6)$–$(u,e,4)$. Para cada nodo $u$ de $G$ se ordenan sus aristas incidentes $e_1, \ldots, e_d$ y se encadenan sus piezas con las aristas $(u, e_j, 6)$–$(u, e_{j+1}, 1)$: la **cadena de $u$**. Por último, $k$ nodos selectores $a_1, \ldots, a_k$, cada uno unido a $(u, e_1, 1)$ y a $(u, e_d, 6)$, los dos extremos de la cadena, para todo $u$. $H$ tiene $12|E| + k$ nodos: tamaño polinomial.

*Lema de la pieza.* En un ciclo de Hamilton de $H$, cada pieza se recorre de una de tres maneras: (a) un camino de $(u,e,1)$ a $(u,e,6)$ que pasa por los doce nodos; (b) uno de $(v,e,1)$ a $(v,e,6)$ por los doce; (c) dos caminos, uno por todo el lado $u$ y otro por todo el lado $v$. Solo las cuatro esquinas tienen vecinos fuera de la pieza, así que el ciclo entra y sale por ellas; los nodos 2 y 5 de cada lado tienen grado 2, así que el ciclo usa sus dos aristas; y una revisión de casos, que es el ejercicio 4, deja solo esas tres.

($\Rightarrow$) Sea $C$ una cobertura con $|C| \le k$, completada con nodos cualesquiera hasta tener exactamente $k$ nodos $u_1, \ldots, u_k$. El ciclo sale de $a_1$, recorre la cadena de $u_1$ y llega a $a_2$, recorre la cadena de $u_2$, y así hasta volver a $a_1$ desde la cadena de $u_k$. Dentro de la cadena de $u$, cada pieza de una arista $\{u, v\}$ se recorre completa, por los doce nodos, si $v \notin C$ (caso a), y solo por el lado $u$ si $v \in C$ (caso c; el lado $v$ lo recorre la cadena de $v$). Como $C$ es cobertura, toda pieza queda cubierta por alguna de sus dos cadenas. ($\Leftarrow$) Por el lema, si una pieza se recorre por el lado $u$ (casos a y c), sus esquinas $u_1$ y $u_6$ usan sus aristas externas, que llevan a la pieza vecina de la cadena de $u$ o a un selector. Así, la cadena de $u$ se recorre entera de un selector a otro, o no se usa. Los selectores se alternan con cadenas, así que se recorren exactamente $k$ cadenas: $k$ nodos de $G$, el conjunto $C$. Cada pieza se recorre de las maneras (a), (b) o (c), y en cada una, algún lado se recorre dentro de la cadena de su dueño: toda arista $\{u, v\}$ tiene $u \in C$ o $v \in C$. $C$ es una cobertura de tamaño $k$. $\blacksquare$

∎

*Diagrama: **La pieza de una arista.** Arriba a la izquierda, la pieza sola: dos filas de seis nodos y cuatro aristas cruzadas, con las esquinas $u_1$, $u_6$, $v_1$ y $v_6$ en azul. Las otras tres figuras son las tres maneras de recorrerla con un ciclo de Hamilton, en rosa: un camino de $u_1$ a $u_6$ por los doce nodos (solo $u$ está en la cobertura), uno de $v_1$ a $v_6$ (solo $v$) y dos caminos, uno por lado ($u$ y $v$ están en la cobertura).* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#12-diagrama-6))

Con esto quedan demostrados los cuatro. HAMPATH, la ruta hamiltoniana del capítulo 11, también es NP-completa; Sipser la demuestra desde 3-SAT con una cadena de rombos.

### Práctica (en la terminal): Una reducción en Python: de Mirador a 3-SAT, clique y suma de subconjuntos

Vas a construir el grafo de la reducción de 3-SAT a clique con Mirador, resolver la clique con `networkx` y leer de ahí el modelo, y a armar los números de la reducción a la suma de subconjuntos. Usa la carpeta `teoria` y su entorno virtual del capítulo 8.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1
pip install networkx python-sat

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
pip install networkx python-sat
```

1. Guarda este programa como `c12_reduccion.py`:

```
"""Mirador, de 3-SAT a clique y a suma de subconjuntos, con comprobaciones.

Uso: python c12_reduccion.py
"""
import sys
from itertools import combinations

import networkx as nx
from pysat.solvers import Solver

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# Mirador: 1, 2, 3 = a, b, c, con a, b, c = «Alma/Benito/Celia es caballero»; un entero negativo es la negación
MIRADOR = [[1], [-1, -2, -3], [-1, -2], [1, 2], [-2, -3], [2, 3]]
N_VARS = 3
NOMBRE = {1: "a", 2: "b", 3: "c"}
lit = lambda x: ("¬" if x < 0 else "") + NOMBRE[abs(x)]

def a_3sat(clausulas):
    """Repite literales hasta tener exactamente 3 por cláusula (el método de Sipser)."""
    return [(c * 3)[:3] for c in clausulas]

def a_clique(clausulas3):
    """Un nodo por literal de cada cláusula; aristas entre grupos distintos, salvo literales contrarias."""
    nodos = [(i, p, l) for i, c in enumerate(clausulas3) for p, l in enumerate(c)]
    G = nx.Graph()
    G.add_nodes_from(nodos)
    G.add_edges_from((u, v) for u, v in combinations(nodos, 2) if u[0] != v[0] and u[2] != -v[2])
    return G, len(clausulas3)

def a_suma(clausulas, n_vars):
    """Los números y la meta de la reducción a suma de subconjuntos."""
    k = len(clausulas)

    def numero(col_var, clausulas_con):
        d = [0] * (n_vars + k)
        if col_var is not None:
            d[col_var] = 1
        for j in clausulas_con:
            d[n_vars + j] = 1
        return "".join(map(str, d))

    nums = {}
    for i in range(1, n_vars + 1):
        nums[f"y{NOMBRE[i]}"] = numero(i - 1, [j for j, c in enumerate(clausulas) if i in c])
        nums[f"z{NOMBRE[i]}"] = numero(i - 1, [j for j, c in enumerate(clausulas) if -i in c])
    for j in range(k):
        nums[f"g{j + 1}"] = nums[f"h{j + 1}"] = numero(None, [j])
    return nums, "1" * n_vars + "3" * k

c3 = a_3sat(MIRADOR)
print("La fórmula en 3-SAT:", " ".join("(" + " ∨ ".join(lit(x) for x in c) + ")" for c in c3))

G, k = a_clique(c3)
print(f"\nGrafo de la reducción: {G.number_of_nodes()} nodos, {G.number_of_edges()} aristas, k = {k}")
cliques = [c for c in nx.find_cliques(G) if len(c) == k]
print(f"Cliques de tamaño {k}: {len(cliques)}")
with Solver(name="cadical195", bootstrap_with=MIRADOR) as s:       # el mismo problema, directo en SAT
    if not s.solve():
        print("Un solucionador SAT dice: insatisfacible, y el grafo no tiene ninguna clique de tamaño k.")
        sys.exit()
    print("Modelo de un solucionador SAT:    ", ", ".join(f"{NOMBRE[abs(l)]} = {'V' if l > 0 else 'F'}" for l in s.get_model()))
modelo = {abs(l): l > 0 for _, _, l in cliques[0]}
print("Modelo leído de la primera clique:", ", ".join(f"{NOMBRE[v]} = {'V' if modelo[v] else 'F'}" for v in sorted(modelo)))

nums, meta = a_suma(MIRADOR, N_VARS)
print(f"\nSuma de subconjuntos: {len(nums)} números de {len(meta)} cifras, meta {meta}")
for nombre, valor in nums.items():
    print(f"  {nombre:3s} {valor}")
elegidos = [f"{'y' if modelo[i] else 'z'}{NOMBRE[i]}" for i in range(1, N_VARS + 1)]
suma = sum(int(nums[e]) for e in elegidos)
print("Con el modelo elijo", elegidos, "y suman", f"{suma:0{len(meta)}d}")
for j in range(1, len(MIRADOR) + 1):
    falta = 3 - int(f"{suma:0{len(meta)}d}"[N_VARS + j - 1])
    elegidos += [f"g{j}", f"h{j}"][:falta]
total = sum(int(nums[e]) for e in elegidos)
print("Con las holguras:", total, "==", int(meta), total == int(meta))
```

2. Corre `python c12_reduccion.py`.
3. Agrega la cláusula `[-1]` al final de `MIRADOR` («Alma no es caballero», que contradice su dicho) y vuelve a correr.
4. Deja `MIRADOR = [[-1, -2], [1, 2], [-2, -3], [2, 3]]`, que es el acertijo sin el dicho de Alma, y corre de nuevo.

**Qué observar:** Mirador queda en seis cláusulas de tres literales; el grafo tiene 18 nodos y 106 aristas con $k = 6$, y 12 cliques de tamaño 6, todas con la lectura $a = \text{V}$, $b = \text{F}$, $c = \text{V}$, igual que el solucionador SAT. La suma de subconjuntos tiene 18 números de 9 cifras y la meta $111333333$, y elegir $y_a$, $z_b$, $y_c$ más las holguras la alcanza. Con $\{\neg a\}$ de más, el grafo tiene 21 nodos y 145 aristas, $k = 7$ y ninguna clique de tamaño 7, y el solucionador responde insatisfacible. Sin el dicho de Alma, el grafo baja a 12 nodos y 40 aristas, con $k = 4$.

## NP-completo en la práctica: horarios, rutas, empaquetado y videojuegos

Con la cadena en la mano, los problemas NP-completos aparecen por todas partes; Garey y Johnson reunieron unos trescientos en 1979. Algunos:

- **Horarios.** Asignar clases a franjas y salas sin choques es NP-completo (Even, Itai y Shamir, 1976): variables $x_{m,h}$ y cláusulas de choque.
- **Rutas.** El agente viajero y su generalización, las rutas de vehículos, son NP-difíciles. Conectar solo algunos barrios con fibra, pudiendo pasar por otros, es el **árbol de Steiner**; conectarlos todos es el árbol generador mínimo (19 km en Ciudad Ejemplo), que está en P.
- **Empaquetado.** Cargar objetos en el menor número de cajas (*bin packing*) es NP-difícil.
- **Coloreo.** Asignar frecuencias a antenas vecinas sin choques es colorear un grafo; saber si bastan 3 colores ya es NP-completo.
- **Juegos.** El sudoku de $n^2 \times n^2$ es NP-completo (Yato y Seta, 2003), como el buscaminas (Kaye, 2000); son NP-difíciles el Tetris (Demaine y otros, 2003) y Super Mario Bros. (Aloupis y otros, 2012).

NP-completo no quiere decir «imposible»: quiere decir que no se conoce un algoritmo polinomial para **todas** las instancias. Las instancias reales casi siempre tienen una estructura que se aprovecha.

> **En la práctica.** **Dónde se esconde cada reducción.** Los solucionadores de restricciones y de teorías (OR-Tools, la biblioteca de optimización de Google, y Z3, de Microsoft) y las competencias de SAT trabajan con codificaciones: se traduce el problema (horarios, dependencias de paquetes, verificación de chips) a SAT y se deja el resto a un solucionador CDCL (*conflict-driven clause learning*, aprendizaje de cláusulas guiado por conflictos). Y el agente viajero tiene solucionadores exactos, como Concorde (véase [Algoritmos, capítulo 14](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)), que en 2006 resolvió una instancia de 85.900 ciudades, tomada de un diseño de chips: con estructura, lo «imposible» se vuelve rutina.

## Qué hacer frente a un NP-difícil

Saber que un problema es NP-completo orienta, no rinde. Hay cuatro caminos.

1. **Un solucionador.** Se codifica el problema como SAT (o como programación entera o restricciones) y un solucionador de tipo CDCL, con las codificaciones de sudokus, horarios y la cebra de [Lógica simbólica, capítulo 9](https://aaramirez.github.io/logica-simbolica/09-sat.html), suele terminar con las instancias reales.
2. **Aproximar con garantía.** Para la cobertura de vértices: mientras quede una arista sin cubrir, se toman sus dos extremos. Esas aristas no comparten nodos y toda cobertura necesita un extremo de cada una, así que el resultado mide a lo sumo el doble del óptimo. Para el agente viajero con la desigualdad triangular, el algoritmo de Christofides (1976) da un ciclo a lo sumo 1,5 veces más largo que el mejor. Esa teoría está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).
3. **Heurísticas.** Sin garantía, pero buenas: el vecino más cercano y la búsqueda local para el agente viajero ([Algoritmos, capítulo 14](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)).
4. **La estructura de la entrada.** Muchas variantes están en P: 2-SAT, las cláusulas de Horn, la cobertura con $k$ fijo.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Escribe en 3-SAT la cláusula $(x_1 \vee \neg x_2 \vee x_3 \vee \neg x_4 \vee x_5)$ y la cláusula $\{\neg a\}$. ¿Cuántas cláusulas y variables nuevas salen?

**Pista.** Con $k = 5$ hay $k - 2$ cláusulas y $k - 3$ variables nuevas. Con una sola literal, se repite.

**Solución.** $(x_1 \vee \neg x_2 \vee y_1)$, $(\neg y_1 \vee x_3 \vee y_2)$, $(\neg y_2 \vee \neg x_4 \vee x_5)$: 3 cláusulas y 2 variables nuevas. La otra: $(\neg a \vee \neg a \vee \neg a)$, sin variables nuevas.

**Ejercicio 12.2** ★★☆. Demuestra que $\le_p$ es **reflexiva** y **transitiva**, y que si $A \le_p B$ entonces $\overline{A} \le_p \overline{B}$. ¿Es simétrica?

**Pista.** Para el complemento, usa la misma función $f$. Para la simetría, mira SAT y un lenguaje trivial de P.

**Solución.** Reflexiva: la función identidad. Transitiva: el lema [Lema 12.3](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-transitiva). Complemento: $w \in A \iff f(w) \in B$ equivale a $w \notin A \iff f(w) \notin B$, es decir, $w \in \overline{A} \iff f(w) \in \overline{B}$: la misma $f$ sirve. No es simétrica: $\emptyset \le_p \text{SAT}$ (se manda toda cadena a la fórmula insatisfacible $x \wedge \neg x$), pero si $\text{SAT} \le_p \emptyset$ entonces SAT sería vacío, y no lo es.

**Ejercicio 12.3** ★★☆. Demuestra que $\text{PARADA}_{\text{MT}}$ es NP-difícil pero no está en NP. Para lo primero, reduce SAT a la parada.

**Pista.** Dada $\varphi$, escribe un programa que pruebe todas las valuaciones y se detenga solo si encuentra una que cumpla $\varphi$. Para lo segundo, recuerda el capítulo 9.

**Solución.** Dada $\varphi$, se construye la máquina $M_\varphi$ que prueba, una por una, las $2^n$ valuaciones y se detiene si alguna cumple $\varphi$, y si ninguna, entra en un ciclo infinito. La máquina se escribe en tiempo polinomial en $|\varphi|$ (es un programa fijo con $\varphi$ pegada). Entonces $\varphi \in \text{SAT} \iff \langle M_\varphi, \varepsilon \rangle \in \text{PARADA}_{\text{MT}}$. Como SAT es NP-difícil, la parada también lo es (por transitividad). Pero la parada es indecidible (capítulo 9), mientras que todo lenguaje de NP es decidible (por el teorema [Teorema 11.10](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html.html#c11-np-exp)); luego la parada no está en NP.

**Ejercicio 12.4** ★★★. Completa la demostración del lema de la pieza. Escribe $u_i$ por $(u,e,i)$ y $v_i$ por $(v,e,i)$. Prueba que un ciclo de Hamilton usa las aristas $u_1u_2$, $u_2u_3$, $u_4u_5$, $u_5u_6$ y las equivalentes de $v$; y que, según use $u_3u_4$ o $u_3v_1$, la pieza se recorre de una de las tres maneras (a), (b) o (c).

**Pista.** Los nodos $u_2$, $u_5$, $v_2$ y $v_5$ tienen grado 2. Cada extremo de un tramo $u_1u_2u_3$ necesita exactamente una arista más; las únicas aristas hacia afuera salen de $u_1$, $u_6$, $v_1$ y $v_6$. Analiza qué usa $u_3$.

**Solución.** Los nodos $u_2$, $u_5$, $v_2$ y $v_5$ no tienen vecinos fuera de su lado, y el ciclo da dos aristas a cada nodo: usa $u_1u_2$, $u_2u_3$, $u_4u_5$, $u_5u_6$ y las de $v$. Cada extremo de esos tramos recibe exactamente una arista más: $u_3$ elige entre $u_4$ y $v_1$; $u_1$, entre $v_3$ y el exterior; $v_3$, entre $u_1$ y $v_4$; y así los demás. *Caso $u_3u_4$:* $u_4$ queda completo, así que $v_1$ y $v_6$ salen hacia afuera. Si $u_1v_3$, forzosamente $v_4u_6$, y el camino es $v_1 v_2 v_3 u_1 u_2 u_3 u_4 u_5 u_6 v_4 v_5 v_6$ (patrón b). Si $u_1$ sale, $v_3$ solo puede ir a $v_4$ y $u_6$ sale: dos caminos, uno por lado (patrón c). *Caso $u_3v_1$:* $u_4$ solo puede unirse con $v_6$. Si además $u_1v_3$, se cierra el ciclo $u_1u_2u_3v_1v_2v_3$ de seis nodos, imposible. Entonces $u_1$ sale, $v_3$ va a $v_4$, $u_6$ sale, y el camino es $u_1 u_2 u_3 v_1 v_2 v_3 v_4 v_5 v_6 u_4 u_5 u_6$ (patrón a).

**Ejercicio 12.5** ★★★. Demuestra que si algún problema NP-completo está en coNP, entonces $\text{NP} = \text{coNP}$.

**Pista.** Si $A$ es NP-completo y $A \in \text{coNP}$, entonces $\overline{A} \in \text{NP}$. Usa el ejercicio 2 para llevar cualquier $L \in \text{NP}$ a $\overline{A}$.

**Solución.** Sea $A$ NP-completo con $A \in \text{coNP}$, es decir, $\overline{A} \in \text{NP}$. Sea $L \in \text{NP}$: $L \le_p A$, y por el ejercicio 2, $\overline{L} \le_p \overline{A}$. Como $\overline{A} \in \text{NP}$, el teorema [Teorema 12.2](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html#c12-red-p) da $\overline{L} \in \text{NP}$, es decir, $L \in \text{coNP}$. Así, $\text{NP} \subseteq \text{coNP}$. Para la inclusión inversa, si $L \in \text{coNP}$, entonces $\overline{L} \in \text{NP} \subseteq \text{coNP}$, es decir, $L \in \text{NP}$. Entonces $\text{NP} = \text{coNP}$.

## La idea clave

Una reducción polinomial traduce un problema en otro sin cambiar la respuesta, y por eso transfiere facilidad hacia atrás y dificultad hacia adelante. Un problema NP-completo está en NP y recibe una reducción de todos los demás de la clase; si uno solo tuviera un algoritmo polinomial, todos lo tendrían. El teorema de Cook-Levin muestra que existe el primero: toda computación polinomial de una máquina no determinista cabe en un tablero de $t \times t$ casillas cuyas reglas locales son cláusulas, y SAT pregunta si esas cláusulas se pueden cumplir. De SAT se baja a 3-SAT partiendo cláusulas, y de ahí a la clique, la cobertura de vértices, la suma de subconjuntos y el ciclo hamiltoniano, y a los horarios, las rutas y los juegos. Frente a ellos se usa un solucionador, una aproximación, una heurística o la estructura de la entrada. Si un solo problema NP-completo se resuelve en tiempo polinomial, se resuelven todos.

## Pruébate

### Pruébate

- **¿Qué significa $A \le_p B$ y qué se transfiere con ella?**
  Respuesta: Hay una $f$ computable en tiempo polinomial con $w \in A \iff f(w) \in B$. Si $B$ es fácil, $A$ también; si $A$ es difícil, $B$ también.
- **¿Cuál es la diferencia entre NP-difícil y NP-completo?**
  Respuesta: Los dos exigen que todo problema de NP se reduzca a él, pero el NP-completo además está en NP. La parada es NP-difícil y no está en NP.
- **¿Qué hay que demostrar para probar que $C$ es NP-completo?**
  Respuesta: Que $C \in \text{NP}$ y que algún NP-completo conocido se reduce a $C$ en tiempo polinomial.
- **¿Cuál es la idea de Cook-Levin?**
  Respuesta: Escribir la computación aceptadora como un tablero tiempo por cinta y expresar con cláusulas locales que cada fila es una configuración, que la primera es la inicial, que cada paso respeta las reglas y que la última acepta.
- **¿Por qué una cláusula larga se parte con variables nuevas?**
  Respuesta: Porque $(l_1 \vee l_2 \vee y) \wedge (\neg y \vee l_3 \vee l_4)$ es satisfacible exactamente cuando lo es $(l_1 \vee l_2 \vee l_3 \vee l_4)$: $y$ dice de qué lado está la literal verdadera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es CIRCUIT-SAT (satisfacibilidad de circuitos) y cómo se demuestra su NP-completitud, la forma de Cook-Levin que usan muchos libros?
   Pista: busca «circuit satisfiability NP-complete Cook-Levin».
2. ¿Qué es un problema fuertemente NP-completo (*strongly NP-complete*) y por qué la suma de subconjuntos no lo es?
   Pista: busca «strongly NP-complete pseudo-polynomial».
3. ¿Cómo se demuestra que 3-COLOREO es NP-completo a partir de 3-SAT?
   Pista: busca «3-coloring NP-complete reduction from 3-SAT gadget».
4. ¿Qué dice el teorema PCP (*probabilistically checkable proofs*) sobre cuánto se puede aproximar un problema NP-difícil?
   Pista: busca «PCP theorem hardness of approximation».

## Para saber más

### Para saber más

- [The Complexity of Theorem-Proving Procedures](https://www.cs.toronto.edu/~sacook/homepage/1971.pdf) · el artículo de Stephen Cook de 1971, en inglés
- [Los 21 problemas NP-completos de Karp](https://en.wikipedia.org/wiki/Karp%27s_21_NP-complete_problems) · la lista del artículo de 1972 y cómo se reducen entre sí, en inglés
- [Lista de problemas NP-completos](https://en.wikipedia.org/wiki/List_of_NP-complete_problems) · un catálogo con la clasificación por áreas, en inglés
- [Teorema de Cook-Levin](https://es.wikipedia.org/wiki/Teorema_de_Cook) · el artículo en castellano
- [Tetris is Hard, Even to Approximate](https://arxiv.org/abs/cs/0210020) · el artículo sobre Tetris, en inglés
