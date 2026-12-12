---
titulo: "Tiempo, P y NP"
curso: "Teoría de la computación"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tiempo, P y NP

*Hasta aquí la pregunta era si una máquina puede responder. Ahora importa cuánto tarda. Hay problemas que se resuelven con un buen algoritmo en un instante y otros para los que solo se conoce probar todas las posibilidades, que con cien elementos tardaría más que la edad del universo. Lo curioso es que en muchos de estos últimos, si alguien te da la respuesta, comprobarla es rápido. Ese contraste entre encontrar y verificar define las clases P y NP, y la pregunta de si son la misma sigue abierta desde 1971 con un millón de dólares de premio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html.

El material de Computación está en proceso de curado: puede tener errores.

## Medir el tiempo de una máquina de Turing

Una cerradura de cuatro dígitos se abre probando los 10.000 códigos. Si el amigo que la instaló te susurra el código, abrirla cuesta un intento. Ese contraste entre buscar y comprobar es el hilo de todo el capítulo. Para hablar de él con precisión hace falta primero una regla para medir el trabajo, y la regla es la de siempre: contar pasos de una máquina de Turing, en el peor caso, en función del tamaño de la entrada.

**Definición 11.1** (tiempo de una máquina que decide). Sea $M$ una máquina de Turing que se detiene con toda entrada. Su **tiempo de ejecución** (*running time*) es la función $t_M : \mathbb{N} \to \mathbb{N}$ tal que $t_M(n)$ es el máximo número de pasos que $M$ da con una entrada de largo $n$. Un **paso** es una transición aplicada, incluida la que entra a $q_{\text{acepta}}$ o a $q_{\text{rechaza}}$. Para una función $t$, la clase $\text{TIME}(t(n))$ es el conjunto de los lenguajes decididos por alguna máquina de Turing con $t_M(n) = O(t(n))$.

La notación $O$ y el modelo de cómputo con costos unitarios están en [Algoritmos, capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html); aquí solo la usamos. Veamos la máquina del capítulo 8 que decide $\text{ABC} = \{a^n b^n c^n : n \ge 0\}$. Con $a^n b^n c^n$ da $4n^2 + 3n + 1$ pasos: $\varepsilon$ en 1, $abc$ en 8, $aabbcc$ en 23, $aaabbbccc$ en 46. La cuenta sale de leer la máquina. Cada una de las $n$ rondas marca una $a$, una $b$ y una $c$: ir hasta la $c$ cuesta $2n + 1$ pasos y volver hasta la $X$ más reciente, $2n$; son $4n + 1$ por ronda, y $4n^2 + n$ en total. Después, la comprobación final, que recorre las $Y$ y las $Z$ hasta el blanco, cuesta $2n + 1$. Como la entrada mide $m = 3n$, el tiempo es unos $\tfrac{4}{9}m^2$: la máquina corre en tiempo $O(m^2)$, y $\text{ABC} \in \text{TIME}(n^2)$.

*Diagrama: **Los pasos de la máquina de ABC.** Eje horizontal: $n$, de 0 a 10, y debajo el largo $m = 3n$ de la entrada. Eje vertical: los pasos, de 0 a 450. Los puntos (1, 8), (2, 23), (4, 77), (7, 218) y (10, 431) caen sobre la parábola $4n^2 + 3n + 1$. Un recuadro resume la cuenta: tiempo $O(m^2)$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-1))

Hay una pregunta incómoda: ¿el tiempo depende de qué máquina elegimos? Una máquina con varias cintas hace menos trabajo que una de una sola. Pero la diferencia es pequeña, y se puede acotar.

**Teorema 11.2** (una cinta cuesta un cuadrado). Toda máquina de Turing de $k$ cintas que corre en tiempo $t(n) \ge n$ tiene una equivalente de una sola cinta que corre en tiempo $O(t(n)^2)$.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-multicinta).** Sea $M$ la máquina de $k$ cintas. La de una cinta, $S$, guarda en la suya el contenido de las $k$ cintas una detrás de otra, separadas por $\#$, y marca con un punto sobre un símbolo la posición de cada cabeza. Para dar un paso de $M$, $S$ recorre toda su cinta de izquierda a derecha, lee los $k$ símbolos marcados, y con una segunda pasada actualiza cada cinta y mueve su marca. Si una cabeza llega al borde de su zona, $S$ desplaza hacia la derecha el resto del contenido para abrir un espacio. Después de $t$ pasos de $M$, ninguna cinta tiene más de $t$ celdas usadas, así que la cinta de $S$ mide a lo sumo $k(t+1) + 1 = O(t)$. Cada paso de $M$ se simula con $O(t)$ pasos de $S$, y los $t(n)$ pasos con $O(t(n)^2)$, más $O(n)$ para armar la cinta inicial. $\blacksquare$

∎

Con el mismo argumento, un modelo de memoria de acceso directo (la RAM, *random access machine*, de Algoritmos) se simula con una máquina de Turing con otro costo polinomial. La conclusión práctica es la **tesis de Church-Turing extendida** (*extended Church-Turing thesis*): todos los modelos deterministas razonables se simulan entre sí con un costo polinomial. No es un teorema, porque «razonable» no está definido, y la computación cuántica del capítulo 13 pone la tesis en duda. Por eso la frontera entre lo que se calcula con trabajo razonable y lo que no se dibuja con polinomios: un polinomio sigue siendo un polinomio al pasar de un modelo a otro.

Queda un detalle de oficio. El tamaño de la entrada es el largo de su descripción como cadena. Un grafo se escribe con su matriz o con su lista de adyacencia, y las dos descripciones difieren en un factor polinomial, así que da igual. Los números se escriben en binario: el número $N$ ocupa $\lceil \log_2 (N+1) \rceil$ símbolos, no $N$. Escribirlo en unario lo hace exponencialmente más largo, y un algoritmo que parecía lento se vuelve «rápido» por simple trampa de escritura. En este capítulo, números en binario siempre.

## La clase P: lo que se resuelve en tiempo polinomial

> **Imagínalo así.** Piensa en el cartero que arma su ruta. Con diez cartas más, la ruta tarda un poco más. Un buen algoritmo se parece a eso: al duplicar la entrada, el trabajo se multiplica por un factor fijo (dos, cuatro, ocho). Un mal algoritmo se parece a probar todas las llaves de un llavero que se duplica cada vez que agregas una puerta: al agregar una puerta, el trabajo se duplica; con cien puertas, no hay universo que alcance.

**Definición 11.3** (la clase P)

$$
\text{P} = \bigcup_{k \ge 1} \text{TIME}(n^k).
$$

Un lenguaje está en **P** (*polynomial time*) si alguna máquina de Turing determinista lo decide en tiempo $O(n^k)$ para algún $k$. La definición tiene tres virtudes. Es robusta: por el teorema anterior no cambia con el modelo. Es cerrada: si encadenas un algoritmo polinomial con otro, o lo llamas un número polinomial de veces, sigue siendo polinomial, porque la suma, el producto y la composición de polinomios son polinomios. Y recoge lo que en la práctica se considera «resolvible»: casi todo algoritmo útil conocido tiene exponente chico, como $n$, $n \log n$, $n^2$ o $n^3$. Es verdad que $n^{100}$ es polinomial y absurdo, pero lo que importa es el abismo entre un polinomio y una exponencial, que verás en el laboratorio de más abajo.

Ya conoces miembros de P. Los lenguajes regulares se deciden en tiempo $n$ con el autómata finito determinista (AFD, *DFA*); los libres de contexto, en $O(n^3)$ con el algoritmo CYK (Cocke-Younger-Kasami) del capítulo 6. Dos ejemplos nuevos, con su demostración. El primero es el problema **CAMINO** (*PATH*): dado un grafo dirigido $G$ y dos nodos $s$ y $t$, ¿hay un camino de $s$ a $t$?

**Teorema 11.4** (CAMINO está en P). El lenguaje $\text{CAMINO}$ de las ternas $\langle G, s, t \rangle$, con $G$ un grafo dirigido que tiene un camino de $s$ a $t$, está en $\text{P}$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-camino).** Usa la búsqueda en anchura ([Algoritmos, capítulo 8](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html)). Se marca $s$. Mientras algún arco $(u, v)$ salga de un nodo marcado $u$ hacia un nodo $v$ sin marcar, se marca $v$. Al final, se acepta si $t$ quedó marcado. Es correcto: si $t$ es alcanzable por un camino $s = u_0, u_1, \ldots, u_r = t$, por inducción en $i$ se marca cada $u_i$; y si $t$ se marca, la cadena de marcas es un camino. Con $n$ nodos, cada vuelta marca uno nuevo o termina, así que hay a lo sumo $n$ vueltas, y cada vuelta revisa a lo sumo $n^2$ pares de nodos. El trabajo total es $O(n^3)$ con la matriz de adyacencia (con lista de adyacencia, $O(n + m)$), polinomial en el tamaño de $G$. $\blacksquare$

∎

El segundo es **PRIMOS-ENTRE-SÍ** (*RELPRIME*): dados $x$ e $y$ en binario, ¿su máximo común divisor es 1? Probar todos los divisores tomaría tiempo exponencial en el número de bits. El algoritmo de Euclides, que calcula $\gcd(x, y)$ reemplazando $(x, y)$ por $(y, x \bmod y)$, es polinomial.

**Teorema 11.5** (Euclides es polinomial). Si $x > y \ge 1$, entonces $x \bmod y < x/2$. En consecuencia, el algoritmo de Euclides termina en a lo sumo $2\log_2 x$ vueltas, y $\text{PRIMOS-ENTRE-SÍ} \in \text{P}$.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-euclides).** Si $y \le x/2$, entonces $x \bmod y < y \le x/2$. Si $y > x/2$, entonces el cociente es 1 y $x \bmod y = x - y < x/2$. Cada vuelta reemplaza $(x, y)$ por $(y, x \bmod y)$, y cada dos vueltas el mayor de los dos números se reduce al menos a la mitad. Por tanto hay a lo sumo $2\log_2 x$ vueltas, lineal en el número de bits de $x$, y cada vuelta es una división de números de ese tamaño, polinomial. $\blacksquare$

∎

Cuidado con una trampa común. El problema de la **suma de subconjuntos** tiene una programación dinámica que corre en $O(n \cdot t)$, donde $t$ es la meta. Parece polinomial, pero $t$ está escrita en binario con $\log_2 t$ bits, así que $t$ puede ser exponencial en el tamaño de la entrada. Es un algoritmo **pseudopolinomial** (*pseudo-polynomial*): polinomial en el valor de los números, no en su largo. El ejercicio 5 lo desarma.

## La clase NP con verificadores: un certificado que se comprueba rápido

Mira el sudoku del periódico. Resolverlo cuesta; comprobar uno ya resuelto, no: miras las nueve filas, las nueve columnas y las nueve cajas, y listo. A la solución que acompaña la respuesta la llamamos **certificado** (*certificate*): una prueba corta de que la respuesta es «sí».

**Definición 11.6** (verificador y NP). Un **verificador** (*verifier*) para un lenguaje $L$ es una máquina de Turing determinista $V$ tal que

$$
w \in L \iff \exists c \; (V \text{ acepta } \langle w, c \rangle),
$$

donde $c$ es el **certificado**. Un verificador es **polinomial** si corre en tiempo polinomial en $|w|$, y entonces basta mirar certificados con $|c| \le |w|^k$ para algún $k$ fijo: uno más largo no se podría ni leer. La clase **NP** (*nondeterministic polynomial time*, tiempo polinomial no determinista) es el conjunto de los lenguajes que tienen un verificador polinomial.

NP no significa «no polinomial»: ya verás por qué. El ejemplo de siempre es **HAMPATH** (ruta hamiltoniana, *Hamiltonian path*): dado un grafo dirigido $G$ y dos nodos $s$ y $t$, ¿hay un camino de $s$ a $t$ que pase por cada nodo exactamente una vez?

**Teorema 11.7** (HAMPATH está en NP). $\text{HAMPATH} \in \text{NP}$.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-hampath).** El certificado es una lista de nodos $c = (u_1, \ldots, u_n)$, que mide $n$ nombres de nodo, polinomial. El verificador comprueba que $u_1 = s$ y $u_n = t$, que cada nodo del grafo aparece exactamente una vez, y que cada par $(u_i, u_{i+1})$ es un arco. Son $O(n^2)$ comparaciones. Si hay camino hamiltoniano, ese es un certificado que $V$ acepta. Si $V$ acepta algún $c$, ese $c$ es un camino hamiltoniano. $\blacksquare$

∎

La figura lo muestra en Ciudad Ejemplo (cada avenida vale por dos arcos), con la versión del agente viajero en forma de pregunta de sí o no: dado un límite $k$, ¿hay un ciclo que pase por los 8 barrios, sin repetir, con costo total de a lo sumo $k$ km? El certificado es el ciclo C–P–B–R–E–D–V–M–C, y el verificador suma 3 + 6 + 2 + 5 + 3 + 2 + 3 + 2 = 26. Con $k = 26$ la respuesta es sí; con $k = 25$ es no. Como son 5.040 recorridos posibles, la fuerza bruta de la ciudad es instantánea (véase [Algoritmos, capítulo 14](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)). Con 30 barrios, serían $29!$, casi $10^{31}$.

*Diagrama: **Un certificado y su verificador.** A la izquierda, el mapa de Ciudad Ejemplo con sus 14 avenidas y su largo en km; en trazo grueso rosa, el ciclo propuesto, el certificado. A la derecha, el verificador $V(w, c)$ en cuatro pasos: que la lista empiece y termine en el mismo barrio, que cada barrio aparezca una vez, que cada par seguido sea una avenida y que la suma sea a lo sumo $k = 26$. Son unas 25 operaciones, y no dependen de cuántos ciclos posibles hay.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-2))

**Teorema 11.8** (P está dentro de NP). $\text{P} \subseteq \text{NP}$.

**Demostración · [Teorema 11.8](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-p-np).** Si $L \in \text{P}$, decidida por $M$, el verificador $V$ ignora el certificado: con la entrada $\langle w, c \rangle$ corre $M$ sobre $w$ y responde lo que $M$ responda. Corre en tiempo polinomial, y $w \in L$ si y solo si $V$ acepta $\langle w, c \rangle$ para algún (cualquier) $c$. $\blacksquare$

∎

Un verificador no dice cómo encontrar el certificado, solo cómo reconocerlo. Esa es toda la diferencia.

> **Laboratorio interactivo: Encontrar frente a verificar: resuelve un sudoku y luego comprueba una solución dada, con lo que cuesta cada uno**
>
> Elige un sudoku y pulsa «Resolver por fuerza bruta»: el laboratorio prueba dígitos casilla por casilla, retrocede cuando se equivoca y cuenta cada intento. Después pulsa «Comprobar»: verifica la cuadrícula actual con las 27 reglas (9 filas, 9 columnas, 9 cajas) y cuenta las lecturas. Cambia una casilla con un clic y mira qué regla falla. Compara el fácil, el difícil y el adversario, que desborda el tope de intentos.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-lab-1

## NP con máquinas no deterministas: la misma clase

En el capítulo 3 el no determinismo era un autómata que «adivina». Con las máquinas de Turing pasa lo mismo: una **máquina de Turing no determinista** (*nondeterministic Turing machine*, MT no determinista) tiene una función de transición con varias opciones, $\delta : Q \times \Gamma \to \mathcal{P}(Q \times \Gamma \times \{\text{I}, \text{D}\})$, y acepta si **alguna** rama de su computación llega a $q_{\text{acepta}}$. Su tiempo es la profundidad de su rama más larga, y $\text{NTIME}(t(n))$ es la clase de lenguajes decididos por una MT no determinista de ese tiempo, con todas las ramas detenidas.

**Teorema 11.9** (dos definiciones de NP). $\text{NP} = \bigcup_{k \ge 1} \text{NTIME}(n^k)$.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-ntm).** ($\subseteq$) Sea $V$ un verificador de $L$ con certificados de largo a lo sumo $n^k$ y tiempo $n^k$. La MT no determinista $N$, con entrada $w$, escribe en una cinta un certificado: en cada paso elige entre escribir un símbolo del alfabeto o parar, hasta $|w|^k$ símbolos, y luego corre $V$ sobre $\langle w, c \rangle$. Todas las ramas son polinomiales, y una rama acepta si y solo si algún $c$ hace que $V$ acepte: $N$ decide $L$ en tiempo polinomial.

($\supseteq$) Sea $N$ una MT no determinista que decide $L$ en tiempo $n^k$, con a lo sumo $b$ opciones en cada paso. Cada rama de largo a lo sumo $n^k$ queda determinada por la sucesión de sus elecciones, un número entre 1 y $b$ por paso. Esa sucesión es el certificado, de largo $O(n^k)$. El verificador $V$, con $\langle w, c \rangle$, simula $N$ sobre $w$ siguiendo en cada paso la elección que dice $c$, y acepta si la simulación llega a $q_{\text{acepta}}$. Corre en tiempo polinomial, y $w \in L$ si y solo si alguna rama acepta, es decir, si y solo si algún certificado hace que $V$ acepte. $\blacksquare$

∎

Los dos puntos de vista son la misma idea. Con un verificador, la prueba la trae alguien de afuera; con una máquina no determinista, la máquina la adivina; y el certificado es la secuencia de las elecciones acertadas. La figura las junta.

*Diagrama: **Verificador y máquina no determinista.** A la izquierda, el verificador: recibe la instancia $w$ y el certificado $c$, y acepta o rechaza en tiempo polinomial. A la derecha, el árbol de una máquina no determinista que en cada paso elige entre dos transiciones: ocho ramas, de las cuales solo la de las elecciones 1, 0, 1 llega a $q_a$. Esa sucesión de elecciones es el certificado de la izquierda. Abajo, la advertencia: la profundidad es polinomial, pero el número de ramas es exponencial.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-3))

Una máquina no determinista no es una computadora real. Es un artificio para definir una clase: para simularla de verdad hay que recorrer todas sus ramas. Eso da la cota más simple que se conoce, con la clase **EXPTIME** (tiempo exponencial, *exponential time*).

**Teorema 11.10** (NP cabe en tiempo exponencial). $\text{NP} \subseteq \text{EXPTIME} = \bigcup_{k \ge 1} \text{TIME}(2^{n^k})$.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-np-exp).** Sea $V$ un verificador de $L \in \text{NP}$ con certificados de largo a lo sumo $n^k$ sobre un alfabeto de $s$ símbolos. La máquina determinista que, con entrada $w$, prueba todos los certificados de largo a lo sumo $|w|^k$ y corre $V$ con cada uno decide $L$. Hay a lo sumo $s^{n^k + 1} = 2^{O(n^k)}$ certificados, y cada uno cuesta un tiempo polinomial: en total, $2^{O(n^k)}$. $\blacksquare$

∎

Así queda la cadena $\text{P} \subseteq \text{NP} \subseteq \text{EXPTIME}$. Se sabe, por el teorema de jerarquía que verás en el capítulo 13, que $\text{P} \neq \text{EXPTIME}$, así que al menos una de las dos inclusiones es estricta. Cuál, nadie lo sabe.

## Ejemplos: ruta hamiltoniana, clique, suma de subconjuntos y el acertijo de la cebra

Un lenguaje de NP se reconoce por su certificado. Esta lista junta los que más aparecerán.

- **HAMPATH.** Instancia: un grafo dirigido, $s$ y $t$. Certificado: la lista de nodos del camino. El verificador comprueba que cada nodo aparece una vez y que cada par seguido es un arco.
- **CLIQUE.** Instancia: un grafo $G$ y un entero $k$. Certificado: $k$ nodos. Se comprueba que los $\binom{k}{2}$ pares están unidos.
- **Suma de subconjuntos** (*SUBSET-SUM*). Instancia: una lista (multiconjunto) de números $x_1, \ldots, x_n$, que pueden repetirse, y una meta $t$. Certificado: los índices elegidos. Se comprueba que suman exactamente $t$.
- **SAT** (*satisfiability*, satisfacibilidad). Instancia: una fórmula en forma normal conjuntiva. Certificado: una valuación. Se comprueba que cada cláusula tiene un literal verdadero.
- **Sudoku y la cebra.** Instancia: las pistas. Certificado: el tablero lleno. Se comprueban las reglas y las pistas.

Una **clique** (*clique*) de un grafo es un conjunto de nodos unidos todos de a dos. En Ciudad Ejemplo, Bellavista, Los Cedros y San Rafael forman una clique de tamaño 3, porque B–E (6 km), B–R (2) y E–R (5) son avenidas. Hay cinco triángulos en total, y ninguna clique de tamaño 4: hay $\binom{8}{4} = 70$ candidatas y ninguna pasa. Verificar $\{B, E, R\}$ cuesta 3 consultas; refutar el 4 por fuerza bruta cuesta 70. En la suma de subconjuntos con $\{4, 11, 16, 21, 27\}$, la meta 25 la cumple $\{4, 21\}$, un certificado que se comprueba con una suma; la meta 26 no tiene ninguno, y para saberlo hay que mirar los 32 subconjuntos.

Hay dos «sí» muy conocidos de este capítulo. El **sudoku** de $9 \times 9$ está en NP por la razón de arriba: el tablero lleno es el certificado y se comprueba con 27 lecturas de 9 casillas. Algoritmos, capítulo 14, lo resuelve con [retroceso](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html), y Lógica simbólica, capítulo 9, [lo codifica como fórmula SAT](https://aaramirez.github.io/logica-simbolica/09-sat.html) con 729 variables; ahí también está el **acertijo de la cebra**, con cinco casas, cinco atributos y 14 pistas, resuelto en milisegundos. Ampliado a tableros o casas de tamaño $n$, cualquiera de los dos tiene un verificador polinomial y pertenece a NP.

### Práctica (en la terminal): Encontrar frente a verificar en Ciudad Ejemplo

Vas a escribir tres verificadores (ciclo de Hamilton, clique y suma de subconjuntos), tres buscadores por fuerza bruta y comparar cuántas candidatas prueba cada buscador con lo que cuesta verificar una. Usa la carpeta `teoria` y el entorno virtual del capítulo 8; no instala nada.

```
# Windows (PowerShell)
cd $HOME\teoria
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/teoria
source .venv/bin/activate
```

1. Guarda este programa como `c11_verificar.py`:

```
"""Encontrar frente a verificar: tres problemas de NP en Ciudad Ejemplo.

Uso: python c11_verificar.py [n_barrios]     (por defecto 9; el recorrido por fuerza bruta crece como (n-1)!)
"""
import sys
import time
from math import factorial
from itertools import combinations, permutations

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

# La ciudad: avenida -> km (el grafo G de Ciudad Ejemplo)
AVENIDAS = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4, ("P", "B"): 6, ("M", "V"): 3,
            ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3, ("R", "E"): 5, ("R", "B"): 2, ("E", "B"): 6, ("M", "R"): 7}
KM = {}
for (u, v), w in AVENIDAS.items():
    KM[u, v] = KM[v, u] = w
BARRIOS = sorted({b for par in AVENIDAS for b in par})

# ---------- los tres verificadores (tiempo polinomial) ----------
def verifica_ciclo(c, k):
    """c: lista de barrios que empieza y termina igual. ¿Es un ciclo de Hamilton de costo <= k?"""
    if len(c) != len(BARRIOS) + 1 or c[0] != c[-1] or set(c) != set(BARRIOS):
        return False
    if any((a, b) not in KM for a, b in zip(c, c[1:])):
        return False
    return sum(KM[a, b] for a, b in zip(c, c[1:])) <= k

def verifica_clique(s, k):
    """s: conjunto de barrios. ¿Son k barrios todos unidos de a dos por una avenida?"""
    return len(set(s)) == k and all((a, b) in KM for a, b in combinations(sorted(set(s)), 2))

def verifica_suma(numeros, t, indices):
    """indices: posiciones elegidas. ¿Suman exactamente t?"""
    return len(set(indices)) == len(indices) and sum(numeros[i] for i in indices) == t

# ---------- los tres buscadores (fuerza bruta) ----------
def busca_ciclo(k):
    probados = 0
    for p in permutations(BARRIOS[1:]):
        probados += 1
        c = [BARRIOS[0], *p, BARRIOS[0]]
        if verifica_ciclo(c, k):
            return c, probados
    return None, probados

def busca_clique(k):
    probados = 0
    for s in combinations(BARRIOS, k):
        probados += 1
        if verifica_clique(s, k):
            return s, probados
    return None, probados

def busca_suma(numeros, t):
    probados = 0
    for r in range(len(numeros) + 1):
        for ind in combinations(range(len(numeros)), r):
            probados += 1
            if verifica_suma(numeros, t, ind):
                return [numeros[i] for i in ind], probados
    return None, probados

print("1. Verificar un certificado dado")
print("   ciclo C-P-B-R-E-D-V-M-C con k = 26:", verifica_ciclo(list("CPBREDVMC"), 26))
print("   el mismo con k = 25:             ", verifica_ciclo(list("CPBREDVMC"), 25))
print("   clique {B, E, R}, k = 3:          ", verifica_clique("BER", 3))
print("   suma: [4, 11, 16, 21, 27], t = 25, posiciones 0 y 3:", verifica_suma([4, 11, 16, 21, 27], 25, [0, 3]))

print("\n2. Encontrar el certificado (cuántas candidatas se probaron)")
for k in (26, 25):
    c, n = busca_ciclo(k)
    print(f"   ciclo con costo <= {k}: {'-'.join(c) if c else 'no hay'}  ({n} candidatas de {5040})")
for k in (3, 4):
    s, n = busca_clique(k)
    print(f"   clique de {k}: {''.join(s) if s else 'no hay'}  ({n} candidatos)")
for t in (25, 26):
    s, n = busca_suma([4, 11, 16, 21, 27], t)
    print(f"   suma {t}: {s if s is not None else 'no hay'}  ({n} subconjuntos de 32)")

print("\n3. La brecha crece: ciclo de Hamilton en n barrios con avenidas entre todos (costo = |i - j|)")
tope = int(sys.argv[1]) if len(sys.argv) > 1 else 9
for n in range(5, tope + 1):
    costo = lambda c: sum(abs(a - b) for a, b in zip(c, c[1:]))
    t0 = time.perf_counter()
    mejor = min(costo([0, *p, 0]) for p in permutations(range(1, n)))
    t_busca = time.perf_counter() - t0
    c = [0, *range(1, n), 0]
    t0 = time.perf_counter()
    for _ in range(1000):
        costo(c)
    t_verif = (time.perf_counter() - t0) / 1000
    print(f"   n = {n:2d}: {factorial(n - 1):>8d} recorridos, "
          f"buscar {t_busca * 1000:9.1f} ms, verificar uno {t_verif * 1e6:5.1f} µs")
```

2. Corre `python c11_verificar.py`.
3. Corre `python c11_verificar.py 10` y compara el último renglón con el de $n = 9$.
4. Cambia en el programa la meta del ciclo de 26 a 27 y a 25.

**Qué observar:** los tres verificadores responden al instante, con unas decenas de operaciones. Los buscadores no: el ciclo con costo a lo sumo 26 aparece después de unos 3.000 de 5.040 recorridos y, con 25, tiene que mirar los 5.040 para decir que no existe; la clique de 4 obliga a mirar las 70 candidatas; y la suma 26, los 32 subconjuntos. En la tercera parte, el número de recorridos se multiplica por $n - 1$ en cada fila (24, 120, 720, 5.040, 40.320, 362.880) y el tiempo de buscar crece casi igual, mientras que verificar un recorrido tarda unos microsegundos, casi sin cambio. Los tiempos dependen de la máquina; las cuentas de recorridos, no.

> **Un caso real.** Un operador FTTH de la región planifica la ruta de una cuadrilla que debe pasar por todos los barrios de una ciudad una sola vez. Revisar una ruta propuesta es trabajo de un minuto en una hoja de cálculo: se suman los kilómetros y se mira que no falte ni sobre ningún barrio. Encontrar la mejor entre las rutas posibles con 20 barrios implicaría mirar unos $10^{17}$ recorridos. La planificación real no los recorre: usa una heurística que entrega una buena ruta, no necesariamente la mejor, y el verificador sirve para comparar rutas entre sí. Es el patrón de casi todo problema de NP en la práctica.

## P frente a NP: por qué importa y qué pasaría si fueran iguales

Todo lo que se resuelve en tiempo polinomial se verifica en tiempo polinomial: $\text{P} \subseteq \text{NP}$. La pregunta es la inversa: ¿todo lo que se verifica rápido se puede resolver rápido? Es la pregunta **P frente a NP** (*P versus NP*), y se formuló con claridad en 1971, en el artículo de Stephen Cook sobre la teoría de la complejidad de demostrar teoremas. Leonid Levin la planteó de forma independiente en la Unión Soviética en esos años. Antes, en 1956, Kurt Gödel le había preguntado en una carta a John von Neumann si la búsqueda de demostraciones de longitud $n$ en lógica se podía hacer en tiempo lineal o cuadrático en $n$: una pregunta muy cercana, cuya respuesta afirmativa implicaría $\text{P} = \text{NP}$. En 2000, el Instituto Clay la incluyó entre los siete problemas del milenio, con un millón de dólares para quien la resuelva.

¿Por qué importa tanto? Imagina que $\text{P} = \text{NP}$ con un algoritmo de exponente razonable. Todo problema cuya solución se pueda reconocer se podría también encontrar: el horario óptimo, la ruta más corta de visita, el plegamiento de una proteína de energía mínima, la demostración de un teorema siempre que exista una de longitud acotada. Y por la otra cara: la criptografía de clave pública, cuya seguridad descansa en que ciertos problemas son fáciles de verificar y difíciles de resolver, se vendría abajo en su mayor parte (el capítulo 13 vuelve sobre esto). Casi todos los investigadores piensan que $\text{P} \ne \text{NP}$: en la encuesta de William Gasarch de 2019, 109 de 124 respuestas (88 %) fueron por esa opción. Pero nadie tiene una demostración.

Dos precisiones que se olvidan. La primera: $\text{P} = \text{NP}$ no garantiza algoritmos útiles. Una demostración podría dar un algoritmo de tiempo $n^{1000}$, o no dar ninguno, solo probar que existe. La segunda: aun si $\text{P} \ne \text{NP}$, no se sabe qué problemas concretos están fuera de P. Un resultado de Richard Ladner de 1975 dice que, si $\text{P} \ne \text{NP}$, entre P y los problemas más difíciles de NP hay problemas de dificultad intermedia. Candidatos famosos: factorizar enteros y decidir si dos grafos son isomorfos, que László Babai llevó en 2015 a tiempo casi polinomial. Y las técnicas conocidas para atacar la pregunta (relativización, pruebas naturales, algebrización) se sabe que no bastan por sí solas.

> **Laboratorio interactivo: Crecimiento polinomial y exponencial: mueve $n$ y mira cuándo $2^n$ deja atrás a $n^3$**
>
> Mueve el deslizador de $n$ y mira $n^2$, $n^3$, $2^n$ y $n!$ como pasos y como tiempo a $10^9$ operaciones por segundo. Busca el primer $n$ a partir del cual $2^n$ supera a $n^3$, y comprueba que desde ahí no vuelve atrás. Después cambia la velocidad de la máquina, de $10^9$ a $10^{12}$ operaciones por segundo, y mira cuánto crece el tamaño que se resuelve en una hora: mucho con $n^3$, casi nada con $2^n$.
>
> Se usa en la página: https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-lab-2

Una moraleja de ese laboratorio: una computadora mil veces más rápida resuelve, en una hora, un $n$ unas 10 veces mayor si el algoritmo es cúbico, pero solo unas 10 posiciones más (de 41 a 51) si es de tipo $2^n$. Esperar a que el hardware mejore no cura la exponencial.

*Diagrama: **Polinomio frente a exponencial.** Escala logarítmica, con $n$ de 1 a 60. Las curvas de $n^2$ (azul) y de $n^3$ (morado) se aplanan; $2^n$ (rosa) es una recta que sube sin freno. Se cruzan con $n^3$ en $n = 10$, donde $2^{10} = 1.024$ pasa a $10^3 = 1.000$. Tres líneas punteadas marcan lo que cabe en un segundo, un día y un año a $10^9$ operaciones por segundo: $2^{60}$ pasa del año; $60^3$ queda muy por debajo del segundo.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-4))

## coNP y la asimetría entre probar sí y probar no

Todos los verificadores de arriba prueban un «sí». Para un «no» no hay nada parecido. ¿Cuál es el certificado de que un grafo **no** tiene un ciclo de Hamilton, o de que una fórmula **no** tiene modelo? Para una fórmula insatisfacible, Lógica simbólica [muestra demostraciones de resolución](https://aaramirez.github.io/logica-simbolica/09-sat.html), pero pueden ser enormes. La clase de los problemas en que lo que se verifica rápido es el «no» tiene su nombre.

**Definición 11.11** (la clase coNP). Para un lenguaje $L$, su complemento es $\overline{L} = \Sigma^* \setminus L$. La clase **coNP** es $\{L : \overline{L} \in \text{NP}\}$. Dicho con verificadores: $L \in \text{coNP}$ si hay un verificador polinomial $V$ con $w \notin L \iff \exists c \;(V \text{ acepta } \langle w, c \rangle)$. Es decir, cada instancia de «no» tiene un certificado corto.

Ejemplos: UNSAT (*unsatisfiable*, fórmulas sin modelo) y TAUT (*tautology*, fórmulas siempre verdaderas) están en coNP, porque su complemento está en NP: un modelo, un contraejemplo, es un certificado corto. $\text{P} \subseteq \text{NP} \cap \text{coNP}$, porque P se cierra bajo el complemento (basta cambiar las respuestas de la máquina). No se sabe si $\text{NP} = \text{coNP}$; casi todos creen que no. Hay una relación sencilla con la pregunta anterior.

**Teorema 11.12** (P = NP arrastra a coNP). Si $\text{P} = \text{NP}$, entonces $\text{NP} = \text{coNP}$.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#c11-p-conp).** Sea $L \in \text{coNP}$. Entonces $\overline{L} \in \text{NP} = \text{P}$. Como P se cierra bajo el complemento, $L = \overline{\overline{L}} \in \text{P} = \text{NP}$. Así, $\text{coNP} \subseteq \text{NP}$. Recíprocamente, si $L \in \text{NP} = \text{P}$, entonces $\overline{L} \in \text{P} = \text{NP}$, y por definición $L \in \text{coNP}$. $\blacksquare$

∎

El caso de los números primos cuenta bien la historia. Decidir si $N$ es **compuesto** está en NP: el certificado es un divisor propio. Así que **PRIMOS** está en coNP. En 1975, Vaughan Pratt mostró que también está en NP, con un certificado corto de primalidad: PRIMOS $\in \text{NP} \cap \text{coNP}$, y por eso no parecía ser NP-difícil. En 2002, Manindra Agrawal, Neeraj Kayal y Nitin Saxena demostraron que PRIMOS está en P. Con la factorización, en cambio, no se sabe: su versión de decisión («¿$N$ tiene un divisor $d$ con $1 < d < k$?») está en $\text{NP} \cap \text{coNP}$, y nadie conoce un algoritmo polinomial.

*Diagrama: **El mapa hasta aquí.** La clase EXPTIME contiene a NP y a coNP, que se solapan. En la intersección está P, con CAMINO, el máximo común divisor y los primos. En NP están SAT, CLIQUE, HAMPATH, la suma de subconjuntos, el sudoku y la cebra; en coNP, UNSAT y las tautologías. La factorización, como pregunta de sí o no, vive en $\text{NP} \cap \text{coNP}$. Abajo, las tres preguntas abiertas: $\text{P} = \text{NP}$, $\text{NP} = \text{coNP}$ y $\text{P} = \text{NP} \cap \text{coNP}$.* ([ver el diagrama](https://aaramirez.github.io/teoria-de-la-computacion/11-p-y-np.html#11-diagrama-5))

> **En la práctica.** **Verificar es la parte que se automatiza.** Los solucionadores SAT modernos (programas que deciden satisfacibilidad), como Kissat o CaDiCaL, escriben en formato DRAT (*deletion resolution asymmetric tautology*) una demostración de cada «no» que responden, y un verificador independiente y pequeño la comprueba: es el patrón de coNP hecho producto. Del lado de los primos, las bibliotecas de criptografía generan los primos de las claves con la prueba probabilista de Miller-Rabin, porque es mucho más rápida que el algoritmo de Agrawal, Kayal y Saxena (AKS), aunque este demuestre que el problema está en P. Y las pruebas sucintas (*SNARK*, *succinct non-interactive argument of knowledge*) que usan algunas cadenas de bloques se apoyan en que comprobar una prueba cuesta mucho menos que producirla.

## Ejercicios

**Ejercicio 11.1** ★☆☆. La máquina de ABC da $4n^2 + 3n + 1$ pasos con $a^n b^n c^n$. ¿Cuántos pasos da con $n = 8$? ¿Y cuántas veces más que con $n = 4$? ¿Qué sugiere eso sobre el exponente?

**Pista.** Sustituye en la fórmula. Para la comparación, divide los dos resultados.

**Solución.** Con $n = 8$: $4 \cdot 64 + 24 + 1 = 281$ pasos. Con $n = 4$ son 77 pasos. La razón es $281/77 \approx 3{,}65$, cerca de 4: al duplicar $n$ (y con él el largo de la entrada), el trabajo se multiplica por casi cuatro. Es lo que corresponde a un tiempo cuadrático, $2^2 = 4$.

**Ejercicio 11.2** ★☆☆. ¿Es C–M–P–B–R–E–D–V–C un certificado válido para el agente viajero de Ciudad Ejemplo con $k = 28$? ¿Y con $k = 27$? Escribe qué comprueba el verificador y cuántas avenidas consulta.

**Pista.** Mira los pares seguidos y busca cada avenida en la tabla del capítulo.

**Solución.** Los pares seguidos son C–M (2 km), M–P (4), P–B (6), B–R (2), R–E (5), E–D (3), D–V (2) y V–C (4): las 8 son avenidas, y los 8 barrios aparecen una vez. La suma es $2 + 4 + 6 + 2 + 5 + 3 + 2 + 4 = 28$. Es un certificado válido con $k = 28$ y no con $k = 27$. El verificador consulta 8 avenidas y hace 8 sumas, más la comprobación de que no se repite ni falta ningún barrio.

**Ejercicio 11.3** ★★☆. Demuestra que NP es cerrada bajo la unión y bajo la intersección: si $L_1, L_2 \in \text{NP}$, entonces $L_1 \cup L_2$ y $L_1 \cap L_2$ están en NP. Escribe el certificado en cada caso.

**Pista.** Para la intersección, el certificado es un par. Para la unión, además de un certificado, hay que decir de cuál de los dos lenguajes es.

**Solución.** Sean $V_1$ y $V_2$ verificadores polinomiales de $L_1$ y $L_2$. Intersección: el certificado es el par $\langle c_1, c_2 \rangle$, y $V$ acepta $\langle w, \langle c_1, c_2 \rangle \rangle$ si $V_1$ acepta $\langle w, c_1 \rangle$ y $V_2$ acepta $\langle w, c_2 \rangle$. El largo es la suma de los dos y el tiempo, la suma de los dos. Unión: el certificado es $\langle i, c \rangle$ con $i \in \{1, 2\}$, y $V$ corre $V_i$ sobre $\langle w, c \rangle$. En ambos casos, $w$ está en el lenguaje si y solo si algún certificado hace que $V$ acepte, y el tiempo sigue siendo polinomial.

**Ejercicio 11.4** ★★☆. Demuestra por inducción que $2^n > n^3$ para todo $n \ge 10$. ¿Por qué falla con $n = 9$?

**Pista.** En el paso inductivo, compara $(1 + 1/n)^3$ con 2 usando $n \ge 10$.

**Solución.** Base: $2^{10} = 1.024 > 1.000 = 10^3$. Paso: sea $n \ge 10$ con $2^n > n^3$. Entonces $2^{n+1} = 2 \cdot 2^n > 2n^3$. Basta ver que $2n^3 \ge (n+1)^3$, es decir, $(1 + 1/n)^3 \le 2$. Con $n \ge 10$, $(1 + 1/n)^3 \le (1{,}1)^3 = 1{,}331 < 2$. Por tanto $2^{n+1} > (n+1)^3$. Con $n = 9$: $2^9 = 512 < 729 = 9^3$, así que la base no se cumple, y el cruce está justo en $n = 10$.

**Ejercicio 11.5** ★★★. La programación dinámica de la suma de subconjuntos corre en tiempo $O(n \cdot t)$, con la meta $t$ escrita en binario. Explica por qué eso no demuestra que $\text{SUBSET-SUM} \in \text{P}$. Da una familia de instancias, de largo $L$ creciente, donde la tabla tenga al menos $2^{L/11}$ celdas.

**Pista.** ¿Cuántos símbolos ocupa $t$ en la entrada? Fija $n = 10$ y deja crecer el número de bits de cada número.

**Solución.** El tamaño de la entrada es el largo de su escritura: $n$ números de a lo sumo $b$ bits y una meta $t$ de $\log_2 t$ bits. Un tiempo polinomial tendría que ser polinomial en ese largo, no en el valor de $t$. Una familia: $n = 10$ números de $b$ bits cada uno y una meta $t$ de $b$ bits, con $t \ge 2^{b-1}$. La entrada mide $L = 11b$ símbolos, y el algoritmo llena una tabla de $n \cdot t \ge 5 \cdot 2^{b}$ celdas, que es más de $2^{L/11}$: exponencial en $L$. Para la meta en unario, en cambio, el algoritmo sí es polinomial en el largo, y por eso se llama pseudopolinomial: el truco de cambiar el sistema de numeración cambia la clase de un algoritmo, pero no la del problema.

**Ejercicio 11.6** ★★★. Sea $\text{PRIMOS}$ el conjunto de los primos y $\text{COMPUESTOS}$ el conjunto de los $N \ge 2$ que no son primos, con $N$ en binario. Demuestra que $\text{COMPUESTOS} \in \text{NP}$ y concluye que $\text{PRIMOS} \in \text{coNP}$, sin el teorema de AKS.

**Pista.** El certificado de que $N$ es compuesto es un divisor.

**Solución.** Un número $N \ge 2$ es compuesto si tiene un divisor $d$ con $1 < d < N$. El certificado es $d$, que ocupa a lo sumo tantos bits como $N$; el verificador divide $N$ entre $d$ en tiempo polinomial en el número de bits y acepta si el resto es 0 y $1 < d < N$. Entonces $\text{COMPUESTOS} \in \text{NP}$. El complemento de COMPUESTOS (dentro de los $N \ge 2$) es PRIMOS, así que $\text{PRIMOS} \in \text{coNP}$.

## La idea clave

El tiempo de una máquina de Turing se cuenta en pasos, en el peor caso y en función del largo de la entrada, y las clases se definen con polinomios porque un polinomio sigue siendo polinomio al cambiar de modelo. P es lo que se resuelve en tiempo polinomial. NP es lo que se verifica en tiempo polinomial: tiene un certificado corto que un verificador comprueba, o, lo mismo, lo decide una máquina no determinista que adivina el certificado. Se sabe que $\text{P} \subseteq \text{NP} \subseteq \text{EXPTIME}$, y que el contraste entre buscar y comprobar aparece en problemas tan distintos como el sudoku, la clique, la suma de subconjuntos y el ciclo de Hamilton en Ciudad Ejemplo. coNP es la clase simétrica, donde se verifica el «no». Y la pregunta de si buscar es en el fondo más difícil que comprobar sigue abierta. NP es lo que se verifica rápido; P es lo que se resuelve rápido; nadie sabe si son lo mismo.

## Pruébate

### Pruébate

- **¿Cuántos pasos da la máquina de ABC con $aabbcc$ y cómo crece con $n$?**
  Respuesta: 23 pasos. Con $a^n b^n c^n$ da $4n^2 + 3n + 1$, así que crece como el cuadrado de $n$ y de la longitud de la entrada: tiempo $O(n^2)$.
- **¿Por qué se usan polinomios y no una constante para definir P?**
  Respuesta: Porque un polinomio sigue siendo polinomio al pasar de un modelo de cómputo a otro (una cinta cuesta un cuadrado), y la suma, el producto y la composición de polinomios son polinomios. Una constante exacta dependería de la máquina.
- **¿Qué es un certificado y por qué debe ser corto?**
  Respuesta: Una prueba de que la respuesta es «sí» que un verificador comprueba en tiempo polinomial. Debe medir a lo sumo un polinomio en el largo de la entrada; uno más largo no se podría ni leer en tiempo polinomial.
- **¿Por qué NP no significa «no polinomial»?**
  Respuesta: Significa tiempo polinomial no determinista: se decide en tiempo polinomial con una máquina que adivina. P está dentro de NP, así que NP incluye problemas fáciles.
- **¿Por qué $\text{NP} \subseteq \text{EXPTIME}$?**
  Respuesta: Se prueban todos los certificados de largo polinomial, que son $2^{O(n^k)}$, y cada uno se verifica en tiempo polinomial.
- **¿Cuál es la relación entre $\text{P} = \text{NP}$ y $\text{NP} = \text{coNP}$?**
  Respuesta: Si $\text{P} = \text{NP}$, entonces $\text{NP} = \text{coNP}$, porque P se cierra bajo el complemento. La inversa no se sabe.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la hipótesis del tiempo exponencial (ETH, *exponential time hypothesis*) y qué afirma sobre 3-SAT?
   Pista: busca «exponential time hypothesis Impagliazzo Paturi».
2. ¿Qué dice el teorema de Baker, Gill y Solovay y por qué las demostraciones que «relativizan» no pueden resolver P frente a NP?
   Pista: busca «relativization oracle P NP Baker Gill Solovay».
3. ¿Cómo demostraron Agrawal, Kayal y Saxena que PRIMOS está en P?
   Pista: busca «PRIMES is in P AKS 2002».
4. ¿Qué es la clase BPP (*bounded-error probabilistic polynomial time*) de los algoritmos aleatorios y qué lugar ocupa entre P y NP, como en la prueba de Miller-Rabin?
   Pista: busca «BPP complexity class Miller-Rabin».
5. ¿Qué son las «pruebas naturales» de Razborov y Rudich y por qué frenan las demostraciones de que P es distinto de NP?
   Pista: busca «natural proofs barrier Razborov Rudich».

## Para saber más

### Para saber más

- [El problema P frente a NP (Instituto Clay)](https://www.claymath.org/millennium/p-vs-np/) · la descripción oficial del problema del milenio, en inglés
- [P ?= NP, de Scott Aaronson](https://www.scottaaronson.com/papers/pnp.pdf) · un panorama muy legible de por qué la pregunta es tan difícil, en inglés
- [Clases de complejidad P y NP](https://es.wikipedia.org/wiki/Clases_de_complejidad_P_y_NP) · el artículo en castellano, con ejemplos y la historia
- [The Third P =? NP Poll, de William Gasarch](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/pollpaper3.pdf) · la encuesta de 2019 a investigadores sobre la respuesta, en inglés
- [Complexity Zoo](https://complexityzoo.net/Complexity_Zoo) · el catálogo de las clases de complejidad, en inglés
