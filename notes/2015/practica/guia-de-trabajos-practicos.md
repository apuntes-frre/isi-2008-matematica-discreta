# Guía de trabajos prácticos de Matemática Discreta, 2015

> Transcripción íntegra de `TPMD2015.docx` (20 páginas según Word), conservado
> en la carpeta de Matemática Discreta en OneDrive. Las 105 ecuaciones del
> original son objetos de Equation Editor (MathType) con vista previa WMF; se
> transcribieron a LaTeX a partir de los datos del objeto y de su vista previa.
> Los 20 dibujos y gráficos se conservan como imágenes y las dos tablas de
> valores escaneadas del ejercicio 6 del trabajo práctico 2 se transcribieron
> como tablas. Se conservan la numeración, los enunciados y las erratas del
> original; las principales figuran en
> [Notas sobre el original](#notas-sobre-el-original). Los ejercicios no se
> resuelven. [Procedencia y revisión](../../../resources/2015/fuentes.md).

Material relacionado:
[planificación de la cátedra 2015](../teoria/planificacion-de-la-catedra.md).

## Portada

Universidad Tecnológica Nacional

Facultad Regional Resistencia.

Ingeniería en Sistemas de Información.

MATEMÁTICA DISCRETA

GUÍA DE TRABAJOS PRÁCTICOS

Docentes:

- ✓ Prof. Nancy AGUILAR
- ✓ Prof. Graciela Del VALLE
- ✓ Ing. Carolina Ileana VARGAS
- ✓ Ing. Prof. Ana María MONTENEGRO

Año: 2015

El encabezado repetido en las demás páginas dice: «Universidad Tecnológica
Nacional Facultad Regional Resistencia. Carrera: Ingeniería en Sistemas de
Información. Departamento de ISI. Cátedra: Matemática Discreta. Año: 2015.» (con
el emblema de la UTN); no se reproduce.

## Trabajo práctico N° 1: Lógica

### Primera parte

**Ejercicio N° 1:** Dadas las siguientes expresiones:

1. 7 es un número impar y un número primo.
1. ¿Que día es?
1. 32 − 5 es un número impar o un número par.
1. Si el río Paraná provee de agua a todas las quintas linderas entonces la
   producción será excelente.
1. Ella gano la Lotería.
1. Hola!

Se pide:

**a)** Indicar cuales son proposiciones. Justificar la respuesta.

**b)** Para los casos afirmativos, escribir las proposiciones en lenguaje
simbólico.

**Ejercicio N° 2:** Dados las siguientes proposiciones compuestas:

1. $`(p \wedge q) \vee -p`$
1. $`(p \to q) \wedge -(p \wedge -q)`$
1. $`(p \to q) \wedge r`$
1. $`((p \wedge q) \to (t \wedge s)) \wedge -p`$

**a)** Realizar las tablas de verdad e indicar si el resultado es una
tautología, una contingencia o una contradicción.

**b)** Proponer enunciados para las proposiciones simples y traducir las
proposiciones compuestas a lenguaje natural

**Ejercicio N°3:** Indicar en cada caso si los siguientes datos son suficientes
para determinar el valor de verdad de las proposiciones

1. $`p \to (-q \to (p \wedge -r))`$ — datos: $`p`$ es V, $`q`$ es V, $`r`$ es F
1. $`[(p \to q) \wedge (-p)] \to [-r \leftrightarrow (-q)]`$ — datos: $`q`$ es
   F, $`r`$ es V
1. $`(-p \vee q) \to [(-q) \wedge (-s)]`$ — dato: $`(-p \vee q)`$ es F
1. $`(p\,\mathrm{v}\,q) \to q`$ — dato: si $`p \to q`$ es F
1. $`p\,\mathrm{v}\,(p \to q)`$ — dato: si $`p \to q`$ es V

**Ejercicio N°4:** Dadas las siguientes proposiciones compuestas:

1. $`(p \vee q) \wedge -(-p \wedge q)`$
1. $`-(-((p \vee q) \wedge q) \vee -q)`$
1. $`[(-p) \to q] \to (q)`$
1. $`[(-p) \vee (-q)] \vee [(-p) \to (-q)]`$
1. $`[-(p \wedge (-q)) \wedge (p \to r)]`$
1. $`[(p \vee -r) \wedge r] \to (p \vee r)`$

Se pide:

**a)** Simplificar usando las leyes lógicas, justificar cada paso.

**b)** Verificar la equivalencia mediante tablas de verdad.

**c)** Dibujar el circuito lógico de la proposición obtenida en a)

**Ejercicio N°5:** Dados los siguientes circuitos lógicos:

1. ![Circuito de conmutación 1 del ejercicio 5, con los interruptores p, q, -q y q](../../../resources/2015/guia-de-trabajos-practicos/logica-circuito-ejercicio-5-1.png)
1. ![Circuito de conmutación 2 del ejercicio 5, con los interruptores p, q, -q y -p](../../../resources/2015/guia-de-trabajos-practicos/logica-circuito-ejercicio-5-2.png)

Se pide:

**a)** Obtener en forma simbólica el enunciado correspondiente.

**b)** Simplificar dicho enunciado.

### Segunda parte

**Ejercicio N° 6:** Dado los siguientes enunciados

1. x+2 es un número primo.
1. Un byte está formado por ocho bits.
1. x es divisor de y
1. x<sup>2</sup> mayor que 2

Se pide:

**a)** Indicar en que casos corresponde a una proposición o a una función
proposicional

**b)** En los casos que corresponda, convertir la función proposicional en una
proposición verdadera en el dominio de los números reales.

**Ejercicio N° 7:** Si a la función proposicional x+y = x se le anteponen
cuantificadores, se podrán formar con ella proposiciones distintas. Formular las
proposiciones e identificar cuáles de ellas son verdaderas, considerando como
dominio de interpretación al conjunto de los números reales.

**Ejercicio N° 8:** Dado el conjunto $`A = \{1,2,3,4,5\}`$ y las siguientes
proposiciones:

1. $`\exists x \in A \,/\, x + 3 = 10`$
1. $`\forall x \in A : x + 3 \lt 10`$
1. $`\exists x \in A \,/\, x + 3 \lt 5`$
1. $`\forall x \in A : x + 3 \leq 7`$
1. $`\forall x \in A \wedge \forall y \in A : (x \lt y)`$
1. $`\forall x \in A \wedge \forall y \in A : (((x \geq 0) \wedge (y \geq 0)) \to (x \bullet y \geq 0))`$

Se pide:

**a)** Hallar el valor de verdad de los siguientes enunciados.

**b)** Negar las expresiones cuantificadas.

**c)** Distinguir variables libres y ligadas.

**Ejercicio N° 9:** Para cada una de las siguientes proposiciones utilizar las
reglas de inferencia para obtener un argumento válido:

1. Todos los enteros son números racionales. El número real p no es un número
   racional. Por lo tanto …………………………….…………………………………………...(el universo comprende
   los números reales).
1. Todos los bibliotecarios conocen el sistema de clasificación de la Biblioteca
   de la Facultad. Por lo tanto ….………………………………………………………………..(el universo
   comprende la población de la Argentina).
1. Soy inteligente o alegre. No soy inteligente. Si soy inteligente entonces
   aprobaré el parcial. Por lo tanto……………………………………………………….…………………………………………..
1. Si 3x-7= 20 entonces 3x=27.Si 3x=27 entonces x=9. Por lo tanto…………………………………

Se pide:

**a)** ¿Cuáles son las premisas en este argumento?

**b)** ¿Cuál es la conclusión?

**c)** ¿Qué regla de inferencia se aplica para obtener la conclusión?

**Ejercicio N° 10:** Indicar las Reglas de Inferencia para el siguiente
razonamiento:

| Argumento | Razonamiento | Regla de Inferencia |
| -- | -- | -- |
| $`\begin{array}{l} t \to s \\ -t \to r \\ r \to q \\ \hline \therefore -s \to q \end{array}`$ | $`\begin{array}{ll} 1) & t \to s \\ 2) & -s \to -t \\ 3) & -t \to r \\ 4) & -s \to r \\ 5) & r \to q \\ 6) & \therefore -s \to q \end{array}`$ | <!-- vacío --> |

**Ejercicio N° 11:** Demostrar los siguientes argumentos:

1. $`\begin{array}{ll} 1) & p \to q \\ 2) & -q \\ 3) & -p \to -r \\ \hline \therefore & -(-r) \end{array}`$
1. $`\begin{array}{ll} 1) & p \to -q \\ 2) & q \\ \hline \therefore & p \end{array}`$
1. $`\begin{array}{ll} 1) & -p \wedge q \\ 2) & r \to p \\ 3) & -r \to s \\ 4) & s \to t \\ \hline \therefore & t \end{array}`$

## Trabajo práctico de laboratorio N°1: Lógica

**Trabajo Práctico N° 1:**

La resolución de este trabajo práctico se realizará mediante el uso del software
DERIVE 6.1 (versión de prueba) para lo cual deberá bajarlo de Internet e
instalarlo en su computadora.

### Metodología de trabajo

Formar grupo de dos alumnos como máximo. Presentación final del trabajo en el
primer examen parcial de la materia en forma impresa.

Dado que esta actividad se desarrolla mediante autogestión del conocimiento
deberá estudiar previamente el software para luego resolver el trabajo práctico.

Podrá realizar consulta con los docentes durante las clases prácticas.

### Guía de trabajo práctico

**Actividad 1:** Indicar el sitio web de donde descargo el programa.

**Actividad 2:** Proponer tres casos para cada uno de los ejercicios planteados
indicar los pasos realizados para resolverlos.

**Ejercicio 1:** Realizar las tablas de verdad de proposiciones compuestas con
dos, tres y cuatro proposiciones simples.

**Ejercicio N° 2:** Simplificar proposiciones paso a paso y verificar la
equivalencia usando tablas de verdad y la simplificación normal.

**Ejercicio N° 3:** Verificar los resultados obtenidos en el item a) del
ejercicio N° 2 de la Guía de Trabajos Prácticos

**Ejercicio N° 4:** Verificar los resultados obtenidos en el item a) y b) del
ejercicio N°4 de la Guía de Trabajos Prácticos.

## Trabajo práctico N° 2: Álgebra de Boole

**Ejercicio N° 1:** Determinar la salida de cada una de las siguientes
compuertas:

![Dos compuertas lógicas: i) compuerta OR con entradas 1101100101 y 0100110111; ii) compuerta AND con entradas 1000110010 y 1100010100](../../../resources/2015/guia-de-trabajos-practicos/algebra-de-boole-compuertas-ejercicio-1.png)

Rótulos de la imagen: «i)» con las entradas `1101100101` y `0100110111` en una
compuerta OR; «ii)» con las entradas `1000110010` y `1100010100` en una
compuerta AND.

**Ejercicio N° 2:** Si A=1100110111; B=0001110110; C=1010110011. Calcular:

1. $`A + B`$
1. $`\overline{B}`$
1. $`A.C`$
1. $`\overline{A} + B.\overline{C} + C`$
1. $`B.(\overline{A + C})`$

**Ejercicio N° 3:** Dados los siguientes circuitos:

1. ![Circuito 1 del ejercicio 3, con entradas A, B y C, compuertas AND y OR e inversores](../../../resources/2015/guia-de-trabajos-practicos/algebra-de-boole-circuito-ejercicio-3-1.png)
1. ![Circuito 2 del ejercicio 3, con entradas A, B y C y compuertas AND, OR y NAND con entradas negadas](../../../resources/2015/guia-de-trabajos-practicos/algebra-de-boole-circuito-ejercicio-3-2.png)

**a)** Determinar la función booleana asociada al mismo.

**b)** Expresar la función booleana hallada en la FND.

**c)** Expresar la función booleana hallada en la FNDC.

**d)** Simplificar la función hallada en el ítem a) b) y c).

**Ejercicio N° 5:** Dadas las siguientes funciones booleanas, definidas para las
3 variables: A, B, C, realizar:

**a)** Expresarlas en FND.

**b)** Expresarlas en FND completa.

**c)** Graficar el circuito digital de la función dada.

**d)** Graficar el circuito digital de la función expresada en la FND.

**e)** Graficar el circuito digital de la función expresada en la FND completa.

```math
F_1 = A\,\overline{(\overline{B}.C)}
```

```math
F_2 = C(\overline{A} + B) + \overline{B}
```

```math
F_3 = \overline{(\overline{A} + B)} + \overline{A}B
```

```math
F_4 = A\overline{B} + AB\overline{C} + \overline{A}B\overline{C}
```

```math
F_5 = \overline{(A + \overline{B})} + \overline{B}C
```

**Ejercicio N° 6:** Obtener la función asociada a cada tabla. ¿En qué forma está
el resultado obtenido?

Primera tabla:

| x | y | z | F [ilegible] |
| -- | -- | -- | -- |
| 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 0 | 0 | 1 |

Segunda tabla:

| x | y | z | F |
| -- | -- | -- | -- |
| 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 0 | 0 | 0 |

**Ejercicio N° 7:** Construir la tabla de valores de las siguientes funciones

**1)** $`f(x,y) = x + \overline{yx} + y`$

**2)** $`f(x,y,z) = xz + (\overline{xz + \overline{y}})`$

**3)** $`f(A,B,C,D) = AB + \overline{B}\,\overline{D} + CD`$

**Ejercicio N° 8:** Dados los siguientes Mapas de Karnaught:

**a)** Completar los mapas, con las variables ABCD, que corresponden a la
función booleana expresada en los mapas.

**b)** Escribir la expresión booleana que define cada mapa.

**c)** Diseñar el circuito combinacional asociado a cada expresión.

Primer mapa (2 × 2):

| **1** | <!-- vacío --> |
| -- | -- |
| **1** | <!-- vacío --> |

Segundo mapa (2 × 4):

| <!-- vacío --> | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |
| -- | -- | -- | -- |
| **1** | **1** | **1** | **1** |

Tercer mapa (4 × 4):

| **1** | **1** | <!-- vacío --> | **1** |
| -- | -- | -- | -- |
| **1** | **1** | <!-- vacío --> | **1** |
| **1** | **1** | <!-- vacío --> | **1** |
| **1** | **1** | <!-- vacío --> | **1** |

Cuarto mapa (4 × 4):

| **1** | **1** | <!-- vacío --> | <!-- vacío --> |
| -- | -- | -- | -- |
| **1** | **1** | <!-- vacío --> | <!-- vacío --> |
| <!-- vacío --> | <!-- vacío --> | **1** | **1** |
| **1** | <!-- vacío --> | <!-- vacío --> | <!-- vacío --> |

**Ejercicio N° 9:** Dadas las siguientes funciones de Boole:

```math
F_1 = A.B.\overline{C} + A.\overline{B}.\overline{C} + \overline{A}.B.\overline{C}
```

```math
F_2 = A.B.C. + A.B.\overline{C} + C
```

```math
F_3 = \overline{A.B}\,(\overline{A + C}.B)
```

```math
F_4 = \overline{A}.B.\overline{C} + \overline{A}.\overline{B}.C + \overline{A}.B.C + A.B.C
```

**a)** Minimizar algebraicamente, justificando cada paso.

**b)** Minimizar utilizando Mapas de Karnaugh.

**c)** Verificar la equivalencia de los enunciados mediante tablas.

**d)** Construir los circuitos digitales de la función dad y de la minimizada.

**Ejercicio N° 10:** Dados los siguientes problemas:

1. Cuatro testigos independientes afirmaron respectivamente que el hombre que
   habían visto alejándose de la escena del crimen era: 1) bajo, de tez clara y
   apuesto, 2) alto, moreno pero no apuesto, 3) apuesto pero ni alto ni moreno,
   4\) bajo, pero ni moreno ni apuesto ¿Qué clase de hombre debe empezar a buscar
   la policía?
1. Diseñar un circuito de 3 entradas (A B C), cuya salida (F) sea = 1, cuando la
   entrada corresponda a un numero multiplo de 2, menor o igual que 10.

Se pide:

**a)** Realizar la tabla de verdad que exprese analíticamente la situación
planteada.

**b)** Realizar el mapa de Karnaugh correspondiente al ítem a).

**c)** Expresar la función booleana más simple que exprese, todas las
situaciones planteadas en el mapa.

**d)** Realizar el circuito asociado a la solución.

**Ejercicio N° 11:** Expresar cada una de las siguientes funciones booleanas
usando solo los operadores suma y complemento. ¿Cómo verificaría la igualdad
entre la expresión original y la hallada por Ud.?

**1)** $`x + \overline{y}z`$

**2)** $`x + \overline{y}(x + \overline{z})`$

**Ejercicio N° 13:** Verificar la siguiente igualdad

```math
(X + \overline{Y}) = \overline{(\overline{X}.Y)}.Z + X.\overline{Z} + \overline{(Y + Z)}
```

## Guía de trabajos prácticos Nº 3: Sistemas de numeración

**Ejercicio N° 1:** Dados los siguientes números en las bases que se indican:

1. $`301_{(4}`$
1. $`52{,}431_{(6}`$
1. $`\mathrm{A412}_{(13}`$
1. $`2034_{(7}`$
1. $`\mathrm{50A{,}8D}_{(16}`$

Se pide:

**a)** Hacer la descomposición polinómica de los mismos. ¿En qué sistema de
numeración está el resultado?

**b)** Hallar el resultado de cada uno de los polinomios.

**Ejercicio N°2:** Dados los siguientes números en el sistema decimal,
convertirlos a las siguientes bases: 2, 7, 8,16 y expresar los resultados en una
tabla.

1. $`205_{(10}`$
1. $`41_{(10}`$
1. $`72{,}213_{(10}`$

**Ejercicio N° 3:** Realizar las conversiones indicadas utilizando la propiedad
del pasaje directo entre bases.

1. $`11001100110_{(2}`$ a base 4.
1. $`11020{,}211_{(3}`$ a base 9.
1. $`825134_{(9}`$ a base 3.
1. $`\mathrm{9F3C{,}7E3}_{(16}`$ a base 2.

**Ejercicio N°4:**

### Parte A

Completar las siguientes tablas:

| en b= 2 | en b= 8 |
| -- | -- |
| 1 1 1 0 0 1 1 1 0 0 | <!-- vacío --> |

| en b= 10 | en b= 5 |
| -- | -- |
| 4 7 0 | <!-- vacío --> |

| en b= 9 | en b=3 |
| -- | -- |
| 6 5 1 4 | <!-- vacío --> |

| en b=4 | en b=10 |
| -- | -- |
| 2 3 1 | <!-- vacío --> |

### Parte B

Pasar los siguientes números a las bases que en cada caso se indican:

1. $`76051{,}22_{(8}`$ a base 5.
1. $`41003{,}14_{(5}`$ a base 8.
1. $`\mathrm{F75C{,}2A}_{(16}`$ a base 4.
1. $`21354{,}01_{(4}`$ a base 16.

**Ejercicio N° 5:** Realizar las siguientes operaciones aritméticas en los
sistemas numéricos indicados y verificar los resultados usando el sistema
decimal.

**1)** Base Dos

```math
1010001_{(2} + 1100111_{(2} =
```

```math
10111_{(2} - 10011_{(2} =
```

```math
101001_{(2} \mathrm{x} 101_{(2} =
```

```math
0110101_{(2} : 11_{(2} =
```

**2)** Base Ocho

```math
6142{,}15_{(8} + 7545{,}75_{(8} =
```

```math
3022_{(8} - 2761_{(8} =
```

```math
4173_{(8} \mathrm{x} 16_{(8} =
```

```math
4017{,}21_{(8} : 21_{(8} =
```

**3)** Base Doce

```math
\mathrm{A0B9{,}1}_{(12} + \mathrm{9183{,}B}_{(12} =
```

```math
\mathrm{2B01}_{(12} - \mathrm{1B98}_{(12} =
```

```math
\mathrm{4A25}_{(12} * 12_{(12} =
```

```math
21891_{(12} : 21_{(12} =
```

**4)** Base Dieciséis

```math
\mathrm{ABC{,}3C}_{(16} + \mathrm{F5{,}D2}_{(16} =
```

```math
\mathrm{23AF}_{(16} - \mathrm{132C}_{(16} =
```

```math
\mathrm{54E{,}1}_{(16} * 18_{(16} =
```

```math
\mathrm{A04E{,}1C}_{(16} / 71_{(16} =
```

**Ejercicio N° 6:** Hallar los complementos a la base (verdadero) y a la base
menos uno (restringido) de los siguientes números:

1. $`1000111010_{(2}`$
1. $`\mathrm{FC019A3}_{(16}`$

**Ejercicio N° 7:** Realizar la siguiente resta por complemento a la base menos
uno y verificar con la resta tradicional.

1. $`5114_{(6} - 2335_{(6} =`$
1. $`\mathrm{A9126}_{(12} - \mathrm{B1835B1}_{(12} =`$

**Ejercicio N° 9:** Realizar la siguiente resta por complemento a la base y
verificar con la resta tradicional.

1. $`6203_{(7} - 1156_{(7} =`$
1. $`\mathrm{9025A}_{(12} - \mathrm{A99A309}_{(12} =`$

## Trabajo práctico NRO. 4: Dígrafos y grafos

**Ejercicio N° 1:**

Sea G = (V,A, ϕ) donde V = {1, 2, 3, 4}, A = {a, b, c, d} y ϕ está dada por

| x | a | b | c | d | e |
| -- | -- | -- | -- | -- | -- |
| ϕ(x) | {1, 2} | {2, 1} | {2, 3} | \{3} | {4, 3} |

Se pide:

**a)** Obtener el grafo a partir de la función φ.

**b)** Grado de los vértices. Verificar las propiedades de los grados.

**c)** Cadena Sencilla. Ciclo sencillo y elemental.

**d)** Matriz de Adyacencia. Indicar las propiedades de la matriz de Adyacencia.

**e)** Matriz de Incidencia. Indicar las propiedades de la Matriz de Incidencia.

**f)** Subgrafo respecto del vértice 4.

**Ejercicio N° 2:** Dado el siguiente grafo:

![Dígrafo G1 del ejercicio 2, con cinco vértices y arcos orientados](../../../resources/2015/guia-de-trabajos-practicos/grafos-ejercicio-2.png)

Rótulo del dibujo: $`\overrightarrow{G}_1`$

Se pide:

**a)** Conjunto de vértices. Conjunto de arcos. Grado de los vértices. Verificar
las propiedades de los grados.

**b)** Un camino sencillo. Un circuito sencillo elemental. Un circuito sencillo
no elemental.

**c)** Camino elemental de menor longitud de $`v_1\ a\ v_5`$.

**d)** Matriz de adyacencia de vértices.

**e)** Matriz de incidencia de vértices.

**f)** Hallar dos subgrafos distintos.

**g)** Hallar el subgrafo restante respecto de $`v_4`$.

**Ejercicio N° 3:** A partir de las siguientes matrices y grafos, realizar:

**a)** Análisis de conexidad fuerte. Identificar en el grafo, y por medio de la
matriz de conexión, cuantas y quienes son las componentes fuertemente conexas.

**b)** Análisis de conexidad simple. Identificar en el grafo, y por medio de la
matriz de conexión, cuantas y quienes son las componentes conexas.

$`\overline{G}_1 =`$

| <!-- vacío --> | a | b | c | d |
| -- | -- | -- | -- | -- |
| A | 0 | 1 | 0 | 1 |
| B | 0 | 0 | 0 | 1 |
| C | 0 | 1 | 1 | 1 |
| D | 1 | 0 | 1 | 0 |

$`\overline{G}_2 =`$

| <!-- vacío --> | a1 | a2 | a3 | a4 | a5 | a6 | a7 | a8 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| a | 1 | -1 | 1 | 0 | 0 | 0 | 0 | 0 |
| b | -1 | 1 | 0 | 0 | 0 | -1 | 1 | 0 |
| c | 0 | 0 | -1 | 1 | -1 | 0 | 0 | 0 |
| d | 0 | 0 | 0 | 0 | 0 | 0 | -1 | -1 |
| e | 0 | 0 | 0 | -1 | 1 | 1 | 0 | 1 |

**Ejercicio N° 4:** Dada la siguiente red informática

![Red informática: grafo no orientado con los vértices Vilelas, Villa Ängela, Barranqueras, Saenz Peña, Castelli, Fontana y Charata](../../../resources/2015/guia-de-trabajos-practicos/grafos-red-informatica.png)

Se pide:

**a)** ¿Qué representan los vértices y las aristas?

**b)** Indicar de qué manera se realiza la transmisión de datos.

**c)** ¿Es posible que todos los puntos estén conectados?

**Ejercicio N° 5:** Dado el siguiente grafo orientado:

![Grafo orientado del ejercicio 5, con los vértices 1, 2, 3 y 4](../../../resources/2015/guia-de-trabajos-practicos/grafos-ejercicio-5.png)

**a)** Escribir su matriz M de adyacencia de vértices.

**b)** Calcular $`M^{2},\,M^{3},\,M^{4}`$

**c)** ¿Qué significa cada $`a_{ij} \neq o`$ en las matrices calculadas en b) ?

**d)** ¿A que es igual $`M^{4}`$? ¿Qué significa?

**e)** ¿Cómo es $`M^{5}`$ y cada $`M^{i}`$ con **i >= 5**?

**Ejercicio N°6:** Dada la siguiente red de carreteras.

![Red de carreteras: grafo orientado con los vértices Vilelas, Villa Ängela, Barranqueras, Saenz Peña, Castelli, Fontana y Charata](../../../resources/2015/guia-de-trabajos-practicos/grafos-red-de-carreteras.png)

Se pide:

**a)** ¿Qué representan los vértices y los arcos?

**b)** Indicar de qué manera se realiza la comunicación entre las localidades.

**c)** ¿Es posible que todas las localidades estén conectadas?

**d)** ¿Existen localidades que no están conectados en ambos sentidos? En caso
afirmativo modificar el grafo para cumplir con esta condición?

**e)** ¿Qué trayectoria deben seguir las personas que parten de Barranqueras a
Charata?

**f)** ¿Cuántos caminos existen entre Fontana-Charata y entre Sáenz Peña y
Vilelas?

**Ejercicio N° 7:** Dados los grafos:

Rótulos de los dibujos: $`\overrightarrow{G_1}`$, $`\overrightarrow{G_2}`$ y
$`\overrightarrow{G}_3`$.

![Grafo orientado con los vértices 1, 2, 3 y 4 (dibujo a la izquierda en la fila del original)](../../../resources/2015/guia-de-trabajos-practicos/grafos-ejercicio-7-dibujo-izquierdo.png)

![Grafo orientado con los vértices 1, 2, 3 y 4 (dibujo a la derecha en la fila del original)](../../../resources/2015/guia-de-trabajos-practicos/grafos-ejercicio-7-dibujo-derecho.png)

**a)** Analizar los grafos y determinar si existen recorridos Eulerianos y
Hamiltonianos. Ejemplificar.

**b)** Hacer la suma y el producto común, y la suma y el producto booleano.
Utilizar las matrices de adyacencias, para verificar las operaciones efectuadas.

**c)** $`\overrightarrow{G_2} + \overrightarrow{G_3};`$
$`\overrightarrow{G_2} \oplus \overrightarrow{G_3};`$

**d)** $`\overrightarrow{G_1} \bullet \overrightarrow{G_2}`$ ;
$`\overrightarrow{G_1} \circ \overrightarrow{G_2}`$

**e)** Construir un grafo que presente un camino euleriano.

**f)** Construir un grafo que presente un circuito hamiltoniano.

**g)** Construir un grafo que presente un camino euleriano y hamiltoniano.

**Ejercicio N° 8:** Dados los siguientes grafos indicar cuales son árboles
libres y cuales árboles orientados. Justificar la respuesta.

**a)**
![Grafo a) del ejercicio 8, sin orientación](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-8-a.png)

**b)**
![Grafo b) del ejercicio 8, sin orientación](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-8-b.png)

**c)**
![Grafo c) del ejercicio 8, sin orientación](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-8-c.png)

**d)**
![Grafo d) del ejercicio 8, orientado](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-8-d.png)

**e)**
![Grafo e) del ejercicio 8, orientado](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-8-e.png)

**f)**
![Grafo f) del ejercicio 8, orientado](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-8-f.png)

**Ejercicio N° 9:** Dado el siguiente grafo indicar:

![Árbol con raíz 1 y vértices numerados del 1 al 11](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-9.png)

**a)** Raíz, vértices pendientes (hojas).

**b)** El padre de 11y los hijos de 4.

**c)** Los hermanos de 10.

**d)** El nivel de 5.

**e)** ¿Qué vértices tienen nivel 4?

**Ejercicio N° 10:** Dado el siguiente grafo:

![Grafo con los vértices a, b, c, d, e, f, g y h](../../../resources/2015/guia-de-trabajos-practicos/grafos-ejercicio-10.png)

**a)** Calcular el número cíclico de $`\delta\,(G)`$

**b)** Determinar, si es posible, dos árboles maximales distintos. Explicar el
procedimiento empleado.

**c)** Determinar tres árboles no maximales distintos.

**Ejercicio N° 11:** Representar por medio de un árbol ordenado y rotulado las
siguientes expresiones:

**a)** $`(a^{2} + 4)*(b*c)`$

**b)** $`\displaystyle\frac{(a-b)*(c-d)}{a*(f+g)}`$

**c)** $`\displaystyle\frac{[(a*x+b)*(x-y)]^{2}}{b*y}`$

**Ejercicio N° 12:** Obtener la expresión de los siguientes árboles ordenados y
rotulados:

![Dos árboles ordenados y rotulados, i. y ii., con operadores en los nodos internos y letras o números en las hojas](../../../resources/2015/guia-de-trabajos-practicos/arboles-ejercicio-12.png)

**Ejercicio N° 13:** Dadas las siguientes relaciones definidas en el conjunto
$`A = \{1,\ 2,\ 3\}`$

```math
R_1 = \{(1,1)\ (1,2)\ (2,1)\ (2,2)\ (3,3)\}
```

```math
R_2 = \{(1,1)\ (1,2)\ (2,1)\ (1,3)\ (3,1)\}
```

```math
R_3 = \{(1,1)\ (1,2)\ (1,3)\ (2,1)\ (2,2)\ (2,3)\ (3,1)\ (3,2)\ (3,3)\}
```

```math
R_4 = \{(1,2)\ (2,2)\ (2,3)\}
```

Analizar las propiedades que verifican y clasificarlas.

**Ejercicio N° 14:** Dadas las relaciones definidas en
$`A = \{1,\ 2,\ 3,\ 4,\ 5\}`$

**a)** $`R_1 = \{(1,2)\ (1,3)\ (1,5)\ (2,3)\ (3,4)\ (4,2)\ (4,5)\}`$

**b)** $`R_2 = \{(1,1)\ (1,4)\ (2,2)\ (2,5)\ (3,1)\ (3,2)\ (4,3)\ (5,2)\}`$

**c)** Escribir las matrices y hacer los grafos de las relaciones.

**d)** Calcular $`R_1 \cup R_2\ ;\ R_1 \cap R_2\ ;\ R_1 \circ R_2`$.

**e)** Hacer la suma y el producto booleano de los grafos.

**f)** ¿Qué relaciones hay entre las operaciones realizadas en b) y c)?

**g)** Analizar las propiedades que verifica y clasificarlas

**h)** Hallar el cierre reflexivo, el cierre transitivo y el cierre reflexivo y
transitivo de las relaciones.

## Trabajo práctico de laboratorio N°2 : Grafos

La resolución de este trabajo práctico se realizará mediante el uso del software
ALGRAF3 para lo cual deberá bajarlo de Internet e instalarlo en su computadora.
El programa esta disponible en
<http://www.dma.fi.upm.es/gregorio/grafos/ALGRAF.html>

### Metodología de trabajo

Formar grupo de dos alumnos como máximo. Presentación final del trabajo en el
segundo examen parcial de la materia en forma impresa.

Dado que esta actividad se desarrolla mediante autogestión del conocimiento
deberá estudiar previamente el software para luego resolver el trabajo práctico.

Podrá realizar consulta con los docentes durante las clases prácticas.

### Guía de trabajo práctico

Proponer ejercicios para los ejercicios planteados e indicar los pasos
realizados para resolverlos.

**Ejercicio 1:** Graficar un grafo completo no orientado para los siguientes
casos:

**a)** 5 vértices

**b)** 6 vértices

**c)** 4 vértives

¿Qué características tienen los grafos completos? ¿Qué es un grafo simple?

**Ejercicio 2:** Graficar los siguientes tipos de grafos no orientados:

**a)** Grafo nulo de 5 vértices

**b)** Grafo bipartito completo

Definir grafo nulo y grafo bipartito completo.

**Ejercicio N° 3:** Construir un grafo no orientado con su correspondiente
matriz de adyacencia y de incidencia.

**Ejercicio N° 4:** Construir un grafo orientado con su correspondiente matriz
de adyacencia y de incidencia.

**Ejercicio N° 5:** Analizar la conectividad de los grafos de los ejercicios 3 y
4\.

## Guía de trabajos prácticos NRO 5: Estructuras algebraicas finitas

**Ejercicio N° 1:** Analizar las siguientes propiedades en los conjuntos que en
cada caso se indican y determinar:

**a)** Sin son binarias internas.

**b)** Sin asociativas.

**c)** Si existe elemento neutro.

**d)** Si existe elemento simétrico.

**e)** Si son conmutativas.

**f)** La estructura algebraica correspondiente.

**Conjuntos:**

1. En Q a\*b = b/a

1. En Z a\*b = a + b + a.b

1. El conjunto $`D_{50} = \{1,\ 2,\ 5,10,\ 25,50\}`$ de los divisores de 50 con
   las operaciones:

   $`a + b = \mathrm{m.c.m.}(a,b)`$

   $`a.b = \mathrm{m.c.d.}(a,b)`$

1. La tabla está definida en el conjunto A={a,b,c,d},

| + | a | b | c | d |
| -- | -- | -- | -- | -- |
| a | a | b | c | d |
| b | b | c | d | a |
| c | c | d | a | b |
| d | d | a | b | c |

**Ejercicio N°2:** Verificar que el conjunto $`A = \{a,b\}`$ es un anillo con
las operaciones de suma y multiplicación definidas por las siguientes tablas:

1\.

| + | a | b |
| -- | -- | -- |
| a | a | b |
| b | b | a |

| \* | a | b |
| -- | -- | -- |
| a | a | b |
| b | a | b |

2\.

| + | 0 | 1 | 2 | 3 |
| -- | -- | -- | -- | -- |
| 0 | 0 | 1 | 2 | 3 |
| 1 | 1 | 0 | 3 | 2 |
| 2 | 2 | 3 | 0 | 1 |
| 3 | 3 | 2 | 1 | 0 |

| \* | 0 | 1 | 2 | 3 |
| -- | -- | -- | -- | -- |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 2 | 3 |
| 2 | 0 | 0 | 0 | 0 |
| 3 | 0 | 1 | 2 | 3 |

## Guía de trabajos prácticos complementaria: Estructuras algebraicas finitas

**Ejercicio N° 1:** Analizar las siguientes operaciones en los conjuntos que en
cada caso se indican y determinar:

**a)** Sin son binarias internas.

**b)** Sin asociativas.

**c)** Si existe elemento neutro.

**d)** Si existe elemento simétrico.

**e)** Si son conmutativas.

**f)** La estructura algebraica correspondiente.

**Conjuntos:**

1. En N a\*b = c ( c = max. (a,b))
1. En R a\*b = a-b

**Ejercicio N° 2:** Decir para que operaciones son cerrados los siguientes
subconjuntos de Z:

**a)**
$`A = \{\ldots,\ -4,\ -2,0,\ 2,\ 4,\ \ldots\} = \{x \,/\, \in Z \wedge x\ \text{es par}\}`$

i. a\*b = a+b

ii. a\*b = a.b

iii. a\*b = a-b

iv. a\*b = a / b con b distinto de cero.

**b)**
$`A = \{\ldots,\ -3,\ -1,1,\ 3,\ 5,\ \ldots\} = \{x \,/\, \in Z \wedge x\ \text{es impar}\}`$

v. a\*b = a+b

vi. a\*b = a.b

vii. a\*b = a-b

**Ejercicio N° 3:** Verificar si los siguientes conjuntos tienen estructura de
cuerpo.

**1)** $`(R, +, \bullet)`$

**2)** $`(Q, \oplus, \bullet)`$

## Guía de trabajos prácticos NRO 6: Teoría de números

**Ejercicio N° 1:** Indicar si 17 divide a los siguientes números:

**a)** 68

**b)** 84

**c)** 357

**d)** 1001

**Ejercicio N° 2:** Determinar si los siguientes números enteros son primos:

**a)** 19

**a)** 27

**b)** 93

**c)** 101

**d)** 107

**e)** 113

**Ejercicio N° 3:** Completar la tabla:

| Dividendo | Divisor | Cociente | Resto |
| -- | -- | -- | -- |
| 19 | 7 | <!-- vacío --> | <!-- vacío --> |
| -111 | 11 | <!-- vacío --> | <!-- vacío --> |
| 0 | 19 | <!-- vacío --> | <!-- vacío --> |
| -1 | 3 | <!-- vacío --> | <!-- vacío --> |
| 4 | 1 | <!-- vacío --> | <!-- vacío --> |
| 777 | 21 | <!-- vacío --> | <!-- vacío --> |
| -123 | 19 | <!-- vacío --> | <!-- vacío --> |
| 1.234.567 | 1001 | <!-- vacío --> | <!-- vacío --> |

**Ejercicio N° 4:** Obtener la descomposición polinómica en factores primos de
cada uno de los siguientes enteros:

1. 88
1. 1001
1. 39
1. 143
1. 101

**Ejercicio N° 5:** Indicar los enteros positivos menores que 12 que son primos
relativos con 12.

**Ejercicio N° 6:** Determinar si los enteros de cada uno de los conjuntos que
siguen son primos relativos dos a dos:

1. 21, 34, 55.
1. 25, 41, 49, 64.
1. 11, 15, 19.
1. 7, 8, 9, 11.

**Ejercicio N° 7:** Sea m un entero positivo. Demostrar que:
$`a \equiv b\ (\mathrm{mod}\ m)\quad \text{si}\quad a\ \mathrm{mod}\ m \equiv b\ \mathrm{mod}\ m.`$

**Ejercicio N° 8:** Sea m un entero positivo. Demostrar que:
$`a\ \mathrm{mod}\ m \equiv b\ \mathrm{mod}\ m\quad \text{si}\quad a \equiv b\ (\mathrm{mod}\ m)`$

**Ejercicio N° 9:** Indicar cuál es el número máximo común divisor de cada uno
de enteros pares de enteros:

1. $`2^{2} \bullet 3^{3} \bullet 5^{5}`$ ; $`2^{5} \bullet 3^{3} \bullet 5^{2}`$
1. $`2 \bullet 3 \bullet 5 \bullet 7 \bullet 11 \bullet 13`$ ;
   $`2^{11} \bullet 3^{9} \bullet 11 \bullet 11^{14}`$
1. 0 ; 5
1. $`23^{31}`$ ; $`23^{17}`$
1. 1.111 ; 0

**Ejercicio N° 10:** Indicar cuál es el mínimo común múltiplo de cada pareja de
enteros del ejercicio anterior.

**Ejercicio N° 11:** Calcular el mcd (1000; 625) y el mcm (1000; 625).m.
Comprobar que mcd (1000; 625) ●mcm (1000; 625)=1000●625.

**Ejercicio N° 12:** Evaluar las siguientes expresiones:

1. -17 mod 2.
1. -101 mod 13.
1. 144 mod 7.
1. 13 mod 3.
1. 155 mod 19.
1. -97 mod 11.

**Ejercicio N° 13:** Enumerar cinco enteros que sean congruentes con 4 mod 12.

**Ejercicio N° 14:** Decidir si cada uno de estos enteros es o no congruente con
5 mod 17.

1. 80
1. 103
1. -29
1. -122

## Notas sobre el original

Se conservan sin corregir las siguientes erratas o rarezas (verificadas contra
el texto y los objetos de ecuación del documento):

- Numeración que salta: el trabajo práctico 2 pasa del ejercicio 3 al 5 y del 11
  al 13; la guía del trabajo práctico 3, del ejercicio 7 al 9.
- Los títulos de las guías varían: «TRABAJO PRÁCTICO N° 1», «N° 2», «GUIA DE
  TRABAJOS PRACTICOS Nº 3», «NRO. 4», «NRO 5» y «NRO 6»; la guía complementaria
  no lleva número.
- Ejercicio N° 3 del trabajo práctico 1, ítems 4 y 5: la disyunción está escrita
  con la letra «v», no con el símbolo ∨ de los demás ítems.
- Ejercicio N° 8 del trabajo práctico 1, ítem 4: el signo ≤ está compuesto con
  un subrayado bajo «\<»; se transcribió como `\leq`.
- Los números con base de la guía del trabajo práctico 3 se escriben con
  espacios entre las cifras («3 0 1») y con la base como «(4», **sin paréntesis
  de cierre**; se transcribieron sin los espacios y con la base `_{(4}`.
- Ejercicio N° 1 del trabajo práctico 4: el conjunto de arcos es
  `A = {a, b, c, d}`, pero la tabla de ϕ incluye un quinto arco, `e`. El
  enunciado escribe ϕ y φ para la misma función.
- Ejercicio N° 5 del trabajo práctico 4: la condición «con i >= 5» se escribe
  con los signos `>=` en negrita, y en `a_ij ≠ o` el original usa la letra «o»,
  no el cero.
- Ejercicio N° 7 del trabajo práctico 4: hay tres rótulos (G₁, G₂, G₃) y solo
  dos dibujos; en el rótulo de G₃ la flecha cubre solo la letra.
- Ejercicio N° 9 del trabajo práctico 4: «El padre de 11y los hijos de 4» (sin
  espacio).
- Ejercicio N° 2 de la guía del trabajo práctico 6: la numeración sale «a), a),
  b), c), d), e)» (la lista se reinicia en el segundo ítem). El ejercicio 11
  conserva el «.m.» sobrante y los símbolos «●».
- Errores de tipeo conservados: «Sin son binarias internas», «Sin asociativas»,
  «4 vértives», «Mapas de Karnaught», «función dad», «cuantas y quienes».
