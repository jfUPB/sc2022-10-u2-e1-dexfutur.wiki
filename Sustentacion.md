Sustentacion Sistemas computacionales


Para la función _getArray_ se declaran 3 variables temporales (size1 / i / temp).

Primero se usa la función  _scanf_ para leer un dato de tipo entero (“%d”) que se almacena en la dirección de _size1_, después ya con el _size1_ se usa la función _calloc_ para reservar los espacios de memoria del arreglo que se asignaran a la variable pdata del _struct array_, Y otravez se vuelve a usar el _size1_ para mandarlo a la variable _size_ del array.

Teniendo definido el tamaño del _array_, se usa un _ciclo for_ que recorrera arreglo, en un ciclo donde se usara de nuevo el _scanf_ que leerá cada entero que se almacene en _temp_ y despues mandandolo a _pdata_, recorriendo cada posición del array..
Con esto se tendría listo la función _getArray_ que se usaría con los comandos para adicionar el arreglo 1 y 2.



Para la función _arrayCommon_
Contando con dos arreglos (arrIn1 / arrIn2), iniciaremos usando un ciclo for (i), para el primer arreglo, el cual se repetirá cuantas veces haya sido el tamaño del arreglo, y se usara otro ciclo for (x) que volverá a recorrer el arreglo a excepción de la posición actual del primer ciclo for, aquí se usará un _if_ que comparara las posiciones actuales de pdata en _x_ e _i_ y si estas coinciden se asignara a la posición (x) de pdata un -1, **así los elementos repetidos del arreglo ** quedarán como -1. Esto mismo se volvera  a realizar pero para el segundo arreglo.

Ahora volveremos a usar los dos ciclos for, pero el primer ciclo será para el arreglo 1 y el segundo ciclo para el arreglo 2, pero esta vez el segundo si podra recorrer la posicion actual del primero, aqui se usara un _if_ que comparara la posicion actual del arreglo 1 con la posición actual de arreglo 2, y si estas coinciden (e ignorando coincidencias con los elementos como -1), entonces se usaran las variables que se declararon al inicio de la función (cont / arrTemp), que almacenaran las coincidencias mandadas por _pdata_ mientras se recorren los dos arreglos.

Ahora con el tercer arreglo (arr0ut), contando con _cont_ (el cual almacena la cantidad coincidencias de los arreglos) se vuelve a usar la funcion _calloc_ para reservar los espacios de memoria en el _pdata_ de _arr0ut_, despues se usaria otravez _cont_ para mandarlo a la variable _size_ de _arr0ut_.
Finalizariamos usando otro ciclo for que recorreria el tercer arreglo, y mandaria a pdata de _arr0ut_ cada coincidencia almacenada en _arrtemp_, Con esto tendriamos **el tercer arreglo con la cantidad y el tamaño de los elementos comunes de los primeros arreglos**

