# Array.prototype.map()

`Array.prototype.map` es un método para manipular los elementos de un arreglo y retornar un nuevo arreglo modificado.

## Introducción

El método `map()` es uno de los más útiles en **JavaScript**, y nos permite iterar sobre un arreglo y aplicar una función a cada elemento del mismo. El resultado de esta función se almacena en un nuevo arreglo, que es devuelto por el método.

## Sintaxis

```javascript
array.map((elemento, index, arreglo) => {
  // Código que modifica el elemento
  return nuevoElemento;
});
```

`array` es el arreglo que queremos manipular, `elemento` es el valor del elemento actual, `index` es el índice del elemento en el arreglo, y `arreglo` es el arreglo original. La función que se pasa como argumento al método `map()` es ejecutada en cada elemento del arreglo, y el valor que retorna es almacenado en un nuevo arreglo que es devuelto por el método.

```javascript
const numeros = [1, 2, 3, 4, 5];
const dobles = numeros.map((numero) => {
  return numero * 2;
});
console.log(dobles);
// Output: [2, 4, 6, 8, 10]
```

Utilizamos el método `map()` para crear un nuevo arreglo `dobles` a partir del arreglo original `numeros`. La función que pasamos como argumento al método `map()` multiplica cada número del arreglo original por 2, y el resultado se almacena en el nuevo arreglo `dobles`.

```javascript
const nombres = ["Juan", "Pedro", "María", "Ana"];
const nombresMayusculas = nombres.map((nombre) => {
  return nombre.toUpperCase();
});
console.log(nombresMayusculas);
// Output: ["JUAN", "PEDRO", "MARÍA", "ANA"]
```

Utilizamos el método `map()` para crear un nuevo arreglo `nombresMayusculas` a partir del arreglo original `nombres`. La función que pasamos como argumento al método `map()` convierte cada nombre del arreglo original a mayúsculas, y el resultado se almacena en el nuevo arreglo `nombresMayusculas`.
Conclusión
