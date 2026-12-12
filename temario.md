---
titulo: "Tabla de contenido"
curso: "Teoría de la computación"
url: https://aaramirez.github.io/teoria-de-la-computacion/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/teoria-de-la-computacion/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Lenguajes regulares

La máquina más simple, sin memoria más allá de su estado: qué reconoce, cómo se describe y dónde se acaba.

### 01. Qué es computar: problemas como lenguajes

Alfabetos, cadenas y lenguajes; por qué cada problema de decisión es un lenguaje, y la escalera de máquinas del curso.

- Hilbert y el *Entscheidungsproblem*: ¿hay un método para todo?
- Turing, Church y Kleene en 1936: tres respuestas que coinciden
- Alfabetos, cadenas y operaciones sobre cadenas
- Lenguajes y problemas de decisión: responder sí o no
- Contables y no contables: hay más lenguajes que programas
- La escalera del curso: autómatas finitos, de pila y máquinas de Turing

**Laboratorios**

- Problemas como lenguajes: escribe cadenas y mira cuáles pertenecen a cada lenguaje del curso
- La diagonal de Cantor: intenta listar todos los lenguajes y mira cómo la diagonal construye uno que falta

**La idea clave:** Todo problema de decisión es un conjunto de cadenas: decidirlo es reconocer ese lenguaje.

### 02. Autómatas finitos deterministas

La máquina de estados: definición formal, diseño de autómatas y las operaciones que conservan la regularidad.

- Torniquetes, ascensores y máquinas expendedoras
- La definición formal: (Q, Σ, δ, q₀, F)
- Diseñar un AFD: los binarios divisibles entre tres
- Lenguajes regulares
- La construcción producto: unión e intersección
- El complemento y las propiedades de cierre

**Laboratorios**

- El editor de autómatas: dibuja estados y transiciones, escribe una cadena y mira el recorrido paso a paso
- Retos de diseño: construye el AFD de un lenguaje y el laboratorio te muestra la cadena que lo contradice

**La idea clave:** Un autómata finito solo recuerda en qué estado está: su memoria es el número de estados.

### 03. No determinismo y la construcción de subconjuntos

Autómatas que adivinan, por qué no ganan poder y cuánto cuesta quitarles la adivinanza.

- El AFN: varios caminos a la vez
- Transiciones ε
- La construcción de subconjuntos (Rabin y Scott, 1959), demostrada
- El precio: 2ⁿ estados en el peor caso
- Cierre bajo concatenación y estrella de Kleene
- El no determinismo como idea: reaparece en NP

**Laboratorios**

- El AFN que se clona: mira todos los estados activos a la vez mientras lee la cadena
- De AFN a AFD: aplica la construcción de subconjuntos y mira crecer el autómata para «el n-ésimo símbolo desde el final es 1»

**La idea clave:** Adivinar no da más poder a un autómata finito, pero puede ahorrar exponencialmente estados.

### 04. Expresiones regulares y el teorema de Kleene

Las expresiones regulares describen exactamente lo mismo que los autómatas finitos, y se pasa de una forma a la otra.

- Unión, concatenación y estrella
- El teorema de Kleene: expresiones y autómatas son equivalentes
- La construcción de Thompson: de la expresión al AFN
- Eliminación de estados: del autómata a la expresión
- Las *regex* de los lenguajes de programación: lo que agregan y lo que ya no es regular
- Retroceso catastrófico y ReDoS (la seguridad está en Seguridad informática)
- Los analizadores léxicos se construyen en Compiladores

**Laboratorios**

- Thompson animado: escribe una expresión regular y mira armarse el AFN pieza por pieza
- Retroceso contra autómata: la misma expresión con un motor de retroceso y con uno de autómata, y el tiempo de cada uno

**La idea clave:** Tres descripciones, un solo concepto: AFD, AFN y expresión regular definen los mismos lenguajes.

### 05. Los límites de lo regular: bombeo y Myhill-Nerode

Demostrar que un lenguaje no es regular y encontrar el autómata mínimo que reconoce uno que sí lo es.

- Los paréntesis balanceados: lo que un autómata no puede contar
- El lema de bombeo, demostrado y usado como juego contra un adversario
- El teorema de Myhill-Nerode: clases de equivalencia y estados
- Minimización de autómatas: el algoritmo de Hopcroft
- Propiedades decidibles: vacuidad, finitud y equivalencia

**Laboratorios**

- El juego del bombeo: el adversario elige p, tú eliges la cadena, él la parte y tú la bombeas fuera del lenguaje
- Minimización: marca los pares de estados distinguibles y mira fusionarse los equivalentes

**La idea clave:** Un lenguaje es regular si y solo si tiene un número finito de clases de Myhill-Nerode.

## Parte 2 · Lenguajes libres de contexto

Una pila de memoria basta para la estructura anidada de los lenguajes de programación.

### 06. Gramáticas libres de contexto

Reglas que generan lenguajes: derivaciones, árboles sintácticos, ambigüedad, la forma normal de Chomsky y CYK.

- Chomsky (1956) y la gramática de las lenguas
- Reglas, derivaciones y árboles sintácticos
- Ambigüedad: el *else* colgante y la precedencia de operadores
- La forma normal de Chomsky
- El algoritmo CYK: decidir si una cadena pertenece en O(n³)
- BNF y la gramática de un lenguaje real; los analizadores LL y LR están en Compiladores

**Laboratorios**

- El generador de derivaciones: escribe una gramática y mira el árbol de cada cadena, o los dos árboles si es ambigua
- La tabla de CYK que se llena diagonal por diagonal

**La idea clave:** Una gramática libre de contexto describe estructura anidada, y su árbol sintáctico es lo que lee un compilador.

### 07. Autómatas de pila y la jerarquía de Chomsky

Un autómata con una pila reconoce justo los lenguajes libres de contexto; más allá están los sensibles al contexto.

- Un autómata con una pila
- La equivalencia entre autómatas de pila y gramáticas
- Deterministas y no deterministas: aquí sí hay diferencia
- El lema de bombeo para lenguajes libres de contexto: aⁿbⁿcⁿ
- Propiedades de cierre y lo que no se puede decidir
- La jerarquía de Chomsky completa: autómatas linealmente acotados y lenguajes sensibles al contexto

**Laboratorios**

- El autómata de pila animado: mira la pila crecer y vaciarse con los paréntesis balanceados
- La jerarquía de Chomsky interactiva: ubica cada lenguaje del curso en su escalón y mira el contraejemplo del escalón de abajo

**La idea clave:** Agregar una pila permite contar anidamientos; dos pilas ya son una máquina de Turing.

## Parte 3 · Computabilidad

La máquina más poderosa que se conoce, lo que puede calcular y lo que no podrá calcular nunca.

### 08. Máquinas de Turing y la tesis de Church-Turing

Una cinta, un cabezal y una tabla de reglas bastan para cualquier cómputo; la máquina universal es la idea del programa almacenado.

- El modelo de Turing (1936): una persona que calcula con lápiz y papel
- Definición formal y configuraciones
- Programar una máquina de Turing: aⁿbⁿcⁿ
- Variantes equivalentes: varias cintas, no determinismo, cinta infinita a ambos lados
- La máquina universal y el programa almacenado
- Otros modelos equivalentes: el cálculo lambda, las funciones recursivas y los sistemas de reescritura (el cálculo lambda a fondo está en Lenguajes de programación)
- La tesis de Church-Turing y lo que afirma de verdad

**Laboratorios**

- La máquina de Turing animada: escribe la tabla de reglas, carga la cinta y mira el cabezal trabajar
- El castor afanoso: prueba máquinas de 2 y 3 estados y busca la que más unos escribe antes de detenerse
- La máquina universal: carga la descripción de otra máquina en la cinta y mira cómo la simula

**La idea clave:** Una sola máquina, la universal, puede ejecutar a cualquier otra: el programa también es un dato.

### 09. Indecidibilidad y el problema de la parada

Decidible, reconocible y lo que está fuera de ambos: la demostración por diagonalización de que la parada es indecidible.

- Decidir y reconocer: la máquina que siempre responde y la que puede quedarse pensando
- Lenguajes decidibles sobre autómatas y gramáticas
- El problema de la parada es indecidible, demostrado por diagonalización
- Reconocible y co-reconocible: decidible es ambas cosas
- Un lenguaje que no es ni siquiera reconocible
- Lo que esto significa para un programador: no existe el depurador perfecto

**Laboratorios**

- El programa paradójico: construye el programa que contradice a cualquier supuesto detector de parada y mira dónde falla
- ¿Se detiene? Ejecuta la sucesión de Collatz desde números distintos y mira por qué no hay respuesta general a la vista

**La idea clave:** Si un programa pudiera predecir a todos los programas, podría predecirse a sí mismo y contradecirse.

### 10. Reducciones y el teorema de Rice

Transformar un problema en otro para heredar su indecidibilidad, y por qué casi toda pregunta sobre lo que hace un programa es indecidible.

- Reducir: si pudiera resolver B, resolvería A
- Reducciones por mapeo
- El teorema de Rice, demostrado
- El problema de correspondencia de Post: dominós indecidibles
- La validez en lógica de primer orden es indecidible (la lógica está en Lógica simbólica)
- Ecuaciones diofánticas: el décimo problema de Hilbert y el teorema de Matiyasevich
- La complejidad de Kolmogorov y su incomputabilidad (la información está en Teoría de la información)

**Laboratorios**

- El tablero de reducciones: arrastra flechas entre problemas y mira cómo se propaga la indecidibilidad
- Los dominós de Post: busca una secuencia que haga coincidir arriba y abajo en casos que tienen solución y en uno que no

**La idea clave:** Para mostrar que un problema es difícil, se reduce a él uno que ya se sabe difícil.

## Parte 4 · Complejidad

No basta con que se pueda calcular: importa con cuánto tiempo y cuánto espacio.

### 11. Tiempo, P y NP

Las clases de complejidad en tiempo, la diferencia entre encontrar y verificar, y la pregunta del millón de dólares.

- Medir el tiempo de una máquina de Turing (la notación O está en Algoritmos)
- La clase P: lo que se resuelve en tiempo polinomial
- La clase NP con verificadores: un certificado que se comprueba rápido
- NP con máquinas no deterministas: la misma clase
- Ejemplos: ruta hamiltoniana, clique, suma de subconjuntos y el acertijo de la cebra
- P frente a NP: por qué importa y qué pasaría si fueran iguales
- coNP y la asimetría entre probar sí y probar no

**Laboratorios**

- Encontrar frente a verificar: resuelve un sudoku grande y luego comprueba una solución dada, con el tiempo de cada uno
- Crecimiento polinomial y exponencial: mueve n y mira cuándo 2ⁿ deja atrás a n³

**La idea clave:** NP es lo que se verifica rápido; P es lo que se resuelve rápido; nadie sabe si son lo mismo.

### 12. NP-completitud y el teorema de Cook-Levin

Reducciones polinomiales, la demostración completa de que SAT es NP-completo y la cadena de problemas que la siguen.

- Reducciones en tiempo polinomial
- NP-difícil y NP-completo
- El teorema de Cook-Levin, demostrado: una computación entera escrita como fórmula
- De SAT a 3-SAT
- La cadena de Karp (1972): clique, cobertura de vértices, ciclo hamiltoniano y suma de subconjuntos
- NP-completo en la práctica: horarios, rutas, empaquetado y videojuegos
- Qué hacer frente a un NP-difícil: solucionadores SAT (en Lógica simbólica), aproximación (en Algoritmos avanzados) y heurísticas

**Laboratorios**

- El tablero de Cook-Levin: una máquina de Turing pequeña, su tabla de configuraciones y las cláusulas que la describen
- Reducción en vivo: dibuja un grafo, conviértelo en una instancia de 3-SAT o de clique y resuelve una para obtener la otra

**La idea clave:** Si un solo problema NP-completo se resuelve en tiempo polinomial, se resuelven todos.

### 13. Complejidad en espacio y el mapa de las clases

PSPACE, el teorema de Savitch, L y NL, los teoremas de jerarquía y las clases del azar y lo cuántico.

- Medir el espacio: la memoria que se reutiliza
- PSPACE y el teorema de Savitch: el no determinismo cuesta poco en espacio
- TQBF y los juegos: PSPACE-completo
- L y NL: la alcanzabilidad en un grafo
- Los teoremas de jerarquía: más tiempo permite resolver más
- Azar y cuántica: BPP y BQP (los algoritmos cuánticos están en Computación cuántica)
- Funciones de un solo sentido: la complejidad como base de la criptografía (en Criptografía)

**Laboratorios**

- El juego de fórmulas cuantificadas: tú y la máquina se turnan para fijar variables y mira por qué es un juego PSPACE
- El mapa de las clases: explora L ⊆ NL ⊆ P ⊆ NP ⊆ PSPACE ⊆ EXPTIME con un problema de ejemplo en cada una y lo que se sabe de cada inclusión

**La idea clave:** El espacio se reutiliza y el tiempo no: por eso las clases de espacio se comportan distinto.
