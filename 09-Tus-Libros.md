# Resolución de ejercicio `Tus Libros`

Se resuelve el ejercicio mediante **Test Driven Development(TDD)**, siguiendo los pasos:

1. Escribir un test
	- El más sencillo que se nos ocurra. Ciclo de iteración rápido y feedback inmediato.
	- Debe fallar al ejecutarlo.
2. Lograr que todos los tests pasen
	- Implementación más simple posible.
	- No abarcar de más.
3. ¿Se puede mejorar? 
	- Refactorizar: cambiar el diseño sin alterar el comportamiento. Los tests deben seguir pasando.

También se quito código repetido y se tuvo en cuenta el utilizar polimorfismo.

## Iteración 1:

En esta primera iteración se comienza modelando el dominio del problema, basándonos en la metáfora de un supermercado. Lo primero que hacemos al llegar al supermercado es tomar un carrito e ir agregando al mismo los ítems que queremos comprar. Por lo tanto, se modela esta parte del problema reemplazando al supermercado por una librería online donde se agregan a un carrito los libros deseados representados por códigos ISBN. Se tienen en cuenta las diferentes restricciones y casos borde que puede tener esta parte del problema, como por ejemplo, considerar que no podemos agregar un libro que no se encuentre en el catálogo de la editorial en cuestión, que la cantidad de copias seleccionadas no puede ser menor a uno, etc.
