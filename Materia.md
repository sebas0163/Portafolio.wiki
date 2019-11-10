26/07/19
# Paradigmas
Paradigma: es una forma de interpretar las teorías o metodologías con respecto a un tema en específico de índole científico. En el aspecto informático se define como la forma de solución de problemas mediante el desarrollo de software.
1.	Es un estilo fundamental de programación.
2.	Es una forma de construir estructuras y el ementos de los programas
3.	Es la forma en la que un lenguaje ve al mundo.
Tipo de paradigmas:
*	Funcional: usa funciones, Scheme, F#, Lisp
*	Orientado a objetos: Java, c++, c#, Smalltalk
*	Lógico: reglas, prolog
***
# Paradigma Orientado a Objetos
Un objeto se describe por sus atributos y comportamiento. Para poder usar este paradigma se debe identificar el objeto, los atributos y sus relaciones.
* Atributo: es algo que se le puede asignar un valor.
El paradigma orientado a objetos permite analizar, modelar y crear mediante objetos.
Características de este paradigma:
* Abstracción: es una representación no exacta de la realidad, es la capacidad de los humanos de representar las cosas de la realidad. Se enfoca en las características necesarias y sirve para quitar complejidad. Es la representación de como se va a modelar un objeto.
* Encapsulamiento: oculta información para que solo sea accedida por la misma clase.
* Clases: es un molde, permite definir atributos y el comportamiento. Es la idea de como va a ser un objeto cuando se cree.
* Método: mecanismo para interactuar con los atributos
* Instancia: proceso por el cual se crean objetos o instancias a través de una clase. El cambio en una instancias no cambia a otras.
* Herencia: comparte métodos y atributos de una clase padre a una clase hija.
* Polimorfismo: permite tratar de forma similar a objetos distintos.
* Sobreescritura: tomar un método de la clase padre y modificarla.
* Sobrecarga: dentro de una misma clase se crean métodos con nombre iguales, pero que difieren en parámetros.
* Modularidad: agrupamiento de clases o abstracciones.
***
# Diagramas de clases
* Análisis: es entender el problema e investigarlo.
* Diseñar: modelar la solución del problema.
* UML: lenguaje de modelación de objetos. Se utiliza en todo el ciclo de vida del software.
### ¿Por qué modelamos software?
* Comunicar: comunicar la estructura y el comportamiento deseado que se quiera construir.
* Visualizar y controlar: dar seguimiento a la arquitectura.
* Entender: es entender el por qué se ejecuta y a lo que se le va a dar solución.
* Gestionar riesgos: es tomar las medidas necesarias ante posibles situaciones que pueden salir mal (se pueden delegar o aceptar).
***
# UML
* Diagramas de clases: vista estática, describe la solución a un problema, incluye todas las operaciones que se implementan sobre los datos.
* Modelo de Dominio: no se definen las clases, incluyo objetos que forman parte del problema y no de la solución.
## Relaciones entre clases
Existen:
* Asociación ________
* Dependencia ------>
*Generalización (Herencia) ____________|>
* Uso ------> <>
## Asociación
![](https://github.com/sebas0163/Portafolio/blob/master/diagrama%20asociaci%C3%B3n%20.png)
* Relación Binaria: relación entre dos clases distintas.
* Asociación Reflexiva: relación con la misma clase.
* Agregación: relación débil, en donde si el contenedor deja de existir, lo contenido todavía existe.
* Composición: relación fuerte, en donde si el contenedor deja de existir, lo contenido también.
![](https://github.com/sebas0163/Portafolio/blob/master/diagrama%20comp%20agre.png)
> Herramientas para generar diagramas de clase son: Microsoft Visio, Lucio Chart, IBM Racional software, DIA.
***
# Diseño Orientado a Objetos
Para elaborar un buen diseño, debe de ser eficaz, eficiente y seguir buenas prácticas. Se puede decir que un proyecto se inicia en la fase de análisis.
Pasos para desarrollar un proyecto:
### Modelado Conceptual
* Se desarrolla un diagrama de alto nivel.
### Fase de Análisis 
Investigación del detalle de la primera fase
* Historias de Usuario: ¿Quién necesita? ¿Qué necesita? ¿para qué necesita?
* Prototipo: modelo muy básico de como se ve el producto.
### Fase de Diseño
Se desarrolla con la información recolectada.
* Identificar las Clases: no todas las clases se visualizan desde el comienzo  y deben de tener solo una responsabilidad.
* Identificar Asociaciones: toda clase debe de estar relacionada.
* Identificar Atributos y Métodos: descripción de los atributos (sustantivos) y métodos (verbos). 
***
# Patrones de Diseño 
* Patrón: es una tendencia regular y constante, se puede notar que se repite.
El patrón de diseño se ajusta al código y a sus problemas. En POO se consideran como una solución general a un problema común, como deberían de comunicarse las clase ante una solución.
## Categorías
* Alcance: (hacia qué está orientada) clase u objeto. En las clases se encargan del proceso de creación de objetos y en objetos los modifican ya creados en tiempo real.
* Propósito: puede ser creacional, estructural o de comportamiento. 
1. Creacional: funciona para la creación de objetos
2. Estructural: composición de clases y objetos.
3. Comportamiento: trabaja con la comunicación de los objetos.
## Algunos Patrones
* Singleton: (tipo creacional) limita la instanciación de una clase. Se usa cuando se desea que la clase tenga un unico punto de acceso. si la instancia ya existe, la devuelve y sino la crea.
* Abstract Factory:  (tipo creacional) es una interfaz para la creación de familias de objetos relacionados o dependientes de la creación de clases concretas. Se utiliza cuando un sistema usa varias familias de productos que se relacionan.
Ejemplo: la orden de crear un botón, se puede crear en windows o en linux.
* Façade: (tipo estructural) es la unificación de interfaces en un sistema complejo. Simplifica la interacción entre los sistemas. Se aplica cuando hay mucha dependencia y se busca desacoplar las clases.
> Acoplar: aumenta la dependencia entre módulos. /
> Cohesión: todas las clases de un modulo son muy dependientes.
* Adapter: (tipo estructural) convierte una interfaz que es incompatible para una clase, para que sea compatible.
* Observer: (tipo comportamiento) establece una dependencia uno a muchos, se tiene un observado y si este cambia se le notifica a todos los que observan a este objeto. Su ventaja es que desacopla al observado de los observadores y permite una comunicación masiva. Desventajas es que si el oservado no notifica que hay un cambio, los observadores no se enteran.

## Patrones de Arquitectura
Una arquitectura es una tecnología que se usa para dar solución a un problema.
> Primero se define la arquitectura y después el diseño.
### MVC (Model View Controller)
* Controlador: recibe las solicitudes de los usuarios a través de las vistas y luego decide que hacer con cada una de ellas.
* Modelo: es donde se almacenan los datos (base de datos).
* Vistas: es la interfaz con la que interacciona el usuario.
***
# Estructuras de datos lineales
* ADT: abstract data type (tipo de dato no exacto), es un conjunto de objetos que tiene un conjunto de operaciones.
## Características 
* Algunos ejemplos de estos datos son los arboles, grafos, colas, listas.
* Se implementan en clases, porque ocultan los detalles de la implementación (encapsulamiento).
* Implementación mediante llamda a objetos.
* No se puede llamar al método que aplica la función, sino al método principal que puede acceder al auxiliar.
* Los ADTs son una interfaz y se crean a partir de datos y sus operaciones se realizan mediante llamadas a métodos. Cuando se crean los ADTs no se deben de poner detalles de su implementación.
## Arreglos
Son estructuras de tamaño limitado.
se pueden acceder de las siguientes formas:
`int [] a;
 int a[];
 int a[] = new int [10];
 int b [] = {5,4,2,1};`

Los arreglos se acceden por indices a[5] y para modificar a[6] = 3.

### Limitaciones
* Cambiar el tamaño de un arreglo es caro, el doble de memoria.
* Mantener un arreglo ordenado es complicado, mueve todo el espacio.

## Matrices 
Es un arreglo de arreglos, es decir es un arreglo bidimencional. Se representa de modo `int [][] = new int [5] [4]` donde 5 son las filas y 4 las columnas.

## Listas enlazadas
Estructura lineal, donde cada nodo es un objeto enlazado y no tienen que estar secuencialmente en memoria. Se considera dinámica porque su tamaño puede variar.

Un nodo tiene información de lo que almacena y guarda un espacio para señalar a donde apunta. El nodo final apunta a null.

Código de la clase Nodo
`

    public class Nodo {
      private Object dato;
      private Nodo next;

      public Nodo(Object dato) {
          this.dato = dato;
          this.next = null;
      }
   }


`

Código de la clase lista

`

    public class Lista {
        private Nodo head;
        private int largo;

        public Lista() {
            this.head =null;
            this.largo = 0;
        }
    }
`

Insertar un valor a la lista
//insertar imagen.

`

    public void add(T dato){
        if(head == null){
            this.head = new Nodo(dato);
            largo ++;
        }else{
            Nodo temp = this.head;
            while(temp.getNext() != null){
                temp = temp.getNext();
            }
            temp.setNext(new Nodo(dato));
            largo ++;
        }
    } 

`
## Lista doblemente enlazada
* Tiene un previus y un next.
* Permite recorrer la lista en dos sentidos.
* Aumenta el espacio en memoria (guarda varios datos).

## Lista Circular 
* No tiene final, ya que este apunta al head.
* Se usa en aplicaciones que necesita recorrer la lista en un bucle.

## Pilas 
* Estructura que permite acceder al último elemento en ser agregado y guarda un grupo de elementos.
* Funciona con LIFO (Last in, last out), se usa en procesadores y compiladores.
* Las pilas en compiladores se utilizan para el procesamiento de expresiones.
* Sus tres operaciones básicas son: agregar al tope (push), extraer el último (pop) y consultar el último (peek).

## Queues (Colas)
* Similar a la pila pero trabaja con FIFO (First in, first out).
* Se utiliza en sistemas operativos.
* Sus tres operaciones básicas son: Enqueue (push), Dequeue (Pop) y Peek.
* Las colas con prioridad su encolar es distinto, ya que los elementos tienen una llave (prioridad).
***
# Algoritmos 
Es un conjunto de instrucciones precisas y finitas que al ejecutarse dan solución a un problema. No es ambiguo y es efectivo.

Factores que afectan al algoritmo:
* Lenguaje
// pedir a Erick

El algoritmo se evalúa en tiempo y espacio. Existen dos modelos, el empírico (Simulacional y analítico) y el beachmark (compara en el mismo ambiente).

* Simulacional: se maneja como casos de prueba y se tabulan. (Es imposible un caso de prueba para cada flujo)
* Analítico: modela tiempo y espacio, tomando en consideración todo los escenarios (Modela matemático).
Generalmente se evaluan en tiempo (ciclos de reloj).
* Ciclo de reloj: cuantas instrucciones elementales del algoritmo se ejecutan en un tiempo dado. Como operaciones elementales se toma en cuentan las aritméticas, asignaciones de variables o acceso a a posiciones de corrimiento, (and,or,jump) ----> es un tiempo T.

## Algoritmos de Ordenamiento.

### Selection Sort
* Se hace un swap al comparar 
* La complejidad del algoritmo (Big O) es de n^2.
* Se basa en la operación de comparación.

### Bubble Sort
* Hace swap hasta mandar el dato utilizado hasta el final.
* Se puede establecer una condición de parada, en donde no encuentre swaps corte la iteración.
* Complejidad n^2.
### Insert Sort
* Hace swaps inmediatos.
* Funciona mejor con una parte ya ordenada.
* Complejidad n^2.
### Shell Sort
* Bueno para datos de tamaño medio.
* Se calcula un N que es la mitad de la lista y se compara el primero con la mitad de la lista y avanza n+1 y pasa la segundo. Sigue así hasta que n es igual al largo de la lista.
* Va reduciendo la N.
* Si la N es igual 1, compara como el bubble sort.

### Merge Sort
* Divide la lista entre 2 hasta que queden todos los elementos individuales.
* Procede a un sistema de unión por el método gana o pierde.
* Complejidad nlog^2(n)
* Es bueno para datos extensos.

### Radix Sort
* Descompone los elementos en dígitos atómicos.
* Complejidad de nlog^2(n)
* Gasta el doble de memoria que el quick sort.

### Quick Sort
* Es el más usado.
* Define un pibote y pasa de un lado del pibote al otro.
* Complejidad nlog^2(n)

## Algoritmos de Búsqueda
### Búsqueda Binaria
Trabaja sobre una estructura ya ordenada. Se dedica a ir dividiendo la lista hasta encontrar el dato que se busca. Se trabaja con la mitad en la que se encuentra el dato. Complejidad log(n).

### Búsqueda por interpoblación
Su complejidad es de n. Busca mejorar el cálculo del middle. Es la misma lógica que el anterior, con la diferencia de del calculo de middle = low+((numbre-array[low])*(high - low))/ array[high]-array[low].

### Hash Serch
Es una función que dentro suyo mapea un conjunto grande de datos en uno más reducido. Es rápido y convierte un llave en un indice. Un indice puede llevar varias llaves (Bucket).

Funciones que permiten buscar los datos:
* Aritmética modular: se escoge un número primo y lo aplico al módulo, el número primo define la cantidad de buckets.
* Midsquare Method: toma la llave, la eleva al cuadrado y del resultado toma los dígitos del centro y ese es el bucket.
* Truncation: solo toma parte de la llave y con la combinación del los dígitos es el bucket.
* PROBLEMA: colisiones, dos llaves asociadas a un mismo indice. Se debe de usar todos los buckets.
***
# Estructuras de Datos Jerárquicas
Es una estructura fundamental de almacenamiento, combina los arreglos y las listas, para mantener una búsqueda rápida (acceso indexado) y permite agregar y eliminar posiciones. Posee nodos conectados por aristas y cada nodo almacena un dato y una o más referencias.

Tipos
* Binarios, Heap, AVL,Splay,B,B+,B*, expresión y N-arios.
## Árbol
Tiene 1 o más hijos. Solo tiene una ruta. Cada árbol se divide en niveles y posee sub-árboles. Generalmente se utilizan en sistemas de archivos.

Facilita la búsqueda, generalmente en arboles B. Se utiliza en algoritmos de compresión y también en compiladores.
* Recorrer el árbol: es viajar de un nodo a otro, para decir estos se deben de visitar todos los nodos del árbol.
* Raíz: solo existe una raíz en el tope.
* Nodos Hermanos: tienen el mismo padre, un nodo hoja no tiene hijos y el largo es la cantidad de aristas en la ruta.
* Profundidad de un nodo: el largo de una ruta única de la raíz al nodo.
* Altura de un nodo: la ruta más larga del nodo al nodo hoja que esté más abajo.
* Nodo visitado: se operó sobre ese nodo.

## Árbol Binario de Búsqueda
Cada nodo tiene 2 hijos o menos. Se considera árbol binario de búsqueda únicamente si el hijo izquierdo es menor que el padre y el nodo derecho es mayor que el padre. Se dice que el árbol está desbalanceado cuando un nodo hoja está 2 niveles más abajo que el otro. 

Este tipo de árboles se puede manejar con arreglos o con memoria dinámica (Listas).

### Operaciones
* Contiene: mediante llamadas recursivas verifica si el árbol contiene el dato.
* Insertar: verifica que el dato no exista en el árbol, si es así, lo inserta en la posición libre de esa ruta.
* Delete: si es un nodo hoja, solo se remueve. Si es un nodo con 1 hijo, el abuelo toma al hijo y finalmente si es un nodo con 2 hijos, el nodo menor pasa a ser el padre del mayor.
## Arbol AVL
Su nombre proviene de Adelson, Velskii y Landis. Este es un árbol binario, con la condición que solo puede haber un nivel de diferencia. La profundidad + 1 es la altura; un árbol vacío su altura es 0.

![](https://github.com/sebas0163/Portafolio/blob/master/AVL.png)

Un árbol AVL balanceado perfecto es aquel que tiene todo los nodos hojas en el mismo nivel. El factor de balanceo es la altura del sub-árbol derecho - la del sub-árbol izquierdo. El factor de balanceo se calcula de abajo hacia arriba. Si a la hora de insertar un nodo se incumple que el factor de balanceo es de (-1,0,1), se realiza una rotación. A la hora de insertar, se hace al igual que el árbol binario, solo que se re-calcula la ruta y el factor.


* Factores de Balance:
![](https://s3.amazonaws.com/hr-challenge-images/0/1436854305-b167cc766c-AVL_Tree_Rebalancing.svg.png)

## Árbol Splay
Consiste en la implementación de un árbol binario de búsqueda, es más eficiente ya que toma la ventaja de localidad.
Se trata de extender el árbol hacia arriba.
Mueve el nodo con el que se está trabajando hacia la raíz. No tiene balance ni altura.

* Rotación Zig: consiste en la rotación simple del AVL (left-left), solo para nodos que no son raíz.
* Rotación Zag: consiste en la rotación simple del AVL (right-right), solo para nodos que no son raíz.

## Árbol Heap
Se implementa con colas de prioridad. Para implementar colas de prioridad, se usa el heap por su rápida inserción (Olog(N)).

Posee las siguientes condiciones:
* Debe ser completo: está correctamente lleno.
* Es implementado como array.
* Satisface la condición del Heap: los nodos llabes, que estén debajo del nodo tiene que ser menor que él.

![](https://github.com/sebas0163/Portafolio/blob/master/heap.png)

El padre se calcula de la forma (k-1)/2 donde k es la posición del nodo. El derecho (K*2)+2 y el izquierdo (k*2)+1. Los máximos y los mínimos van a ser los más prioritarios. No posee find, por solo se tiene que atender la raíz. 

### Operaciones
* Remover: asigna a la raíz el último nodo y posterior hace swap contra el hijo mayor hasta que se acomode.
* Insertar: lo inserta en la última posición disponible del árbol y pregunta si el es menor que el padre. y si es así no hace swap.

## Árbol N-ario.
Posee n hijos y para acceder a estos se va al nodo más a la izquierda y se accede a los hermanos derechos del nodo.
## Árbol B
Son árboles que se encuentran en memoria externa o en el disco duro. Se pierde rendimiento, hay un costo relacionado a la latencia. Son de orden m, donde me es la cantidad de ramificaciones que puede tener una página.

Una página es un nodo, y cada página puede tener un máximo de m-1 llaves y un mínimo de m/2 de llaves, excepto la raíz.
Un árbol B está,perfectamente balanceado. Reduce el acceso al disco duro, evitando que el árbol sea tan profundo.
### Inserción 
![](https://sites.google.com/site/tutoriasarboles/_/rsrc/1319047905720/arboles-b-y-b/insercion1.gif)

### Variaciones del Árbol B
* B+: los elementos se guardan en los nodos hojas, los otros nodos sirven para llegar a estos y todos los nodos hojas poseen una referencia a su hermano derecho.

* b*: Tiene n hijos, tiene (2m-1)/3 nodos (menos la raíz). La raíz tiene al menos 2 y a lo sumo 2((2m-2)/3)+1 hijos. Un nodo que no es hoja puede tener k hijos.

## Árbol de Expresión
Son árboles binarios donde cada expresión es un conjunto de llaves, palabras claves u operadores. Las hojas son operandos y los demás son operadores. Cada sub-árbol es una sub expresión, donde su raíz es el operador. Se utiliza en compiladores y se lee de izquierda a derecha. Si su hijo derecho es operador, abre paréntesis.

### Ejemplo  
![](http://www.neptalium.com/blog/wp-content/uploads/2010/07/arbol_binario.png)

***
# Grafos 
Un grafo tiene aplicaciones en el campo de química, física, geografía entre otros...

Los grafos están compuestos por vértices y aristas. Se denota de la siguiente manera {V,A}. Existen los grafos dirigidos y no dirigidos. Cada arista se le puede asignar un peso.
![](http://decsai.ugr.es/~jfv/ed1/tedi/cdrom/icons/grafo6.gif)

Dos nodos adyacentes son nodos que se puede conectar directamente. El grado de un vértice es la cantidad de aristas que este posee, en el caso de un grafo dirigido tiene dos grados, uno de input y otro de output. Una ruta "P" son todos los nodos visitados para ir de un nodo A a un nodo B. Una ruta simple es aquella en donde todos los nodos son diferentes.

* Ciclo: es que se sale de un vértice y se regresa a este, pasando por vértices distintos.
* DAG: un grafo dirigido que no tiene ciclos.
* Grafo conectado: tiene al menos una ruta para ir de un vértice a otro, tanto directa como indirectamente.
* Grafo Fuertemente conectado: es un grafo conectado, que además es dirigido.

Un grafo se puede implementar usando listas de adyacencia o matrices de adyacencia (si el grafo es denso).
En la matriz de adyacencia se coloca un 1 si hay conexión o un 0 si no lo hay. Como se muestra a continuación.

* En el caso de ser un grafo con pesos se coloca en la matriz el peso.

En la lista de adyacencia, se tiene un raferencia al vertice con el que se asocia, por ejemplo:

* Visitar un vértice: es realizar una operación en él.
* Recorrer: visitar todos los vértices del grafo.
El recorrido de un grafo se puede usar con los siguientes algoritmos:
* Breadth First: contiene una cola con los elementos marcados (FIFO). Se establece donde inicia.
vídeo de ayuda: https://www.youtube.com/watch?v=QRq6p9s8NVg
* Depth First: utiliza LIFO. Se añade a la pila los nodos adyacentes.
Vídeo de ayuda : https://www.youtube.com/watch?v=iaBEKo5sM7w

## Algoritmo de Dijkstra 
Ruta más corta entre dos vértices (con pesos). Se va seleccionado la mejor solución.
Ejemplo: https://www.youtube.com/watch?v=fgdCNuGPJnw

## Algoritmo de Floyd 
Usa programación dinámica de un vértice a cualquiera. La diagonal siempre es 0

Se establece una matriz D nxn donde cada D(i,j) es la ruta mínima de un vertice i a uno j.

## Algoritmo de Warshall
Es similar a Floyd. Si hya conexión entre vértices se coloca un 1 y si no un 1. Calcula si hay ruta o no.

Ejemplo de floyd y warshall: https://www.youtube.com/watch?v=h-nmexY9gtA

## Arboles de expansión mínima
Cualquier ruta (v,w) hay ruta (w,v).. Es un subconjunto del grafo que tiene todos los vértices y tiene el menor valor de expansión mínima de su arista, no tiene ciclos y está conectado.

Si el grafo tiene n vértices, tiene n-1 arista. Existe un ruta para cada par de vértices. Si se agrega una arista, se crea automáticamente un ciclo y si se logra que todos los vértices aparezcan en el árbol, se tiene una grafo conectado.

### Algoritmo de Prim
El árbol se va armando en distintas etapa, busca que la suma de las aristas sea la menor. El árbol crece de forma sucesiva. Agrega los vértices de menor costo de las opciones.

### Algoritmo de Kruscal
Ordena las aristas de menor a mayor y las agrega, si al agregarla hace un ciclo las rechaza. Va creando varios árboles.
Si se une un vértice de un mismo árbol, no se permite.