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

## Iteración 2

Ya podemos agregar cosas al carrito, ahora viene la segunda parte de toda compra: el checkout! La idea es modelar por completo esta problemática, pensando los distintos escenarios posibles. En el medio van a tener que interactuar con el Merchant Processor. Recuerden la idea que vimos de usar un objeto simulador, una especie de doble de riesgo, que va a ser controlado por nosotros en los tests, para que este Merchant Processor de mentira nos responda lo que queremos, y así poder seguir testeando nuestro modelo, sin tener que hablar con servicio externo real. No se olviden que el supermercado debe registrar las ventas realizadas, ni tampoco se olviden resolver el tema de la expiración de la tarjeta, ni los casos de falla donde el MP no pudo procesar el pago.

Como siempre, se pide resolver el ejercicio mediante TDD, aplicando todo lo visto hasta el momento en la materia.

## Iteración 3

El objetivo de esta iteración es desarrollar la cara interna de la interfaz de entrada de nuestro sistema. La idea es modelar y testear las funcionalidades equivalentes a las interfaces REST presentadas en la consigna (crear carrito, agregar, etc). Ojo con no romper encapsulamiento al hacer TDD: deben usar los mismos mensajes de la interfaz para poder asertar sobre el comportamiento de la misma. NO deben desarrollar la cara externa (es decir, los pedidos HTTP y sus respuestas), sólo la cara interna.

Para la autenticación, pueden pensarlo como un objeto que responde si las credenciales son válidas. No es necesario implementar ningun mecanismo real de autenticación (en la aplicación final, se reemplazaría este objeto por un sistema robusto de autenticación).

Como siempre, se pide resolver el ejercicio mediante TDD, aplicando todo lo visto hasta el momento en la materia.

## Iteración 4

Esta última etapa se trata de desarrollar la cara externa de la interfaz, para que sea una API Rest completamente funcional. La interfaz externa del Merchant Processor no la vamos a desarrollar, por lo que pueden usar algun objeto como el simulador que hicieron para testear. Idem para el sistema de autenticación. El objetivo final es que se pueda usar la API por completo desde el navegador o algún otro cliente web.

Para Cuis, pueden usar el paquete WebClient, para implementar el servidor (lo deben instalar cargando el paquete desde la carpeta Packages). En Python, pueden optar por Flask o algúna librería que conozcan que resuelva este tema.

Dado que no entra en el conograma de la materia, esta iteración es OPCIONAL para quien quiera practicar. No se evaluará ni suma puntos extra, pero podemos darles feedback o responder consultas si tienen.