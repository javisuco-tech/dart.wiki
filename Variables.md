## En este apartado se hace una descripción de los tipos de variables y constantes que se pueden crear en Dart.
* Variables con tipo.
* Variables indefinidas (undefined).
* Variables dinámicas (dynamic).
* Constantes
* Variables finales

### Variables con tipo.
La definición de variables en Dart es muy parecido a la creación en cualquier otro lenguaje, es decir, definimos el tipo de variable, después definimos el nombre de la variable y es importante siempre inicializar con un valor.

**Tipos de datos básicos:**

**int**    - valores enteros.

**double** - valores reales.

**num**    - Puede contener tanto valores enteros como decimales.
bool       - Valores booleanos

**!Nunca se puede definir una variable sin asignarle valor!.**

_int numero; -- Mal_

_int numero = 25 -- Bien._

### Variables indefinidas (undefined).
Son variables a las cuales no se les asigna ningún tipo, el tipo de la variable será definido según sea el dato en la primera asignación que se produzca.

Se definen utilizando la palabra reservada var acompañada del nombre de la variable y su inicialización.

**Ejemplo:**

_var variableIndefinida = 'hola';_

Según el ejemplo, se ha creado una variable del tipo string, pero si intentamos asignarle un valor que no sea string dará error el compilador.

_variableIndefinida = 5; (Esto produce un error)._

(En el ejemplo anterior se podría haber creado incialmente la variable de cualquier otro tipo).

### Variables dinámicas (dynamic).
Son variables a las cuales si pueden recibir cualquier valor al contrario de los tipos de variables anteriores.

_dynamic variableDinamica = 5;_

_print(variableDinamica);_

_variableDinamica = 'hola don pepito';_

_print(variableDinamica);_

En el ejemplo anterior, vemos como una variable dinámica se le ha asignado un valor numérico y luego se ha escrito una cadena.

### Constantes.
Las constantes se definen de la siguiente forma:

_const String constante = 'valor';_

Evidentemente, una constante no puede cambiar su valor.

### Variables finales.
Las varialbes finales son aquellas que no permiten cambiar su valor pero si se quiere cambiar se puede volver a definir.

_final String nombre = 'Pepe';_

No se puede cambiar el nombre con 

_nombre = 'Juan'; _

sino que es necesario volver a redefinirla 

_final String nombre = 'Juan';_



