En este apartado se definirán las estructuras de control que se usan en Dart.

## Notación en cascada.
Esto no es propiamente una estructura de control pero es una forma de poder hacer varias operaciones de un objeto a la vez.

> `listaEnteros`

>   `..clear()`

>   `..add(10)`

>   `..addAll([11,22,23,42]);`

## Bloque IF, Else.

if (listaEnteros.length > 5){

  print('Hay mas elementos que 5');

}  else {

  print('No hay mas elementos');

}

## For

for (int i=0; i<=5;i++){

 print(i); 

 // Break: Sale del bucle.

 // continue: vuelve arriba.

}

## While y do-While

while(1==1){

  // Hacer lo que sea.

}


do{


}while(1==1);

## Switch

int opcion = 1;

switch (opcion){

  case 1:

    print("uno");

    break;

  default:

    print("No es ningun valor definido");

    break;

}

