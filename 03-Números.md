# Resolución de ejercicio de **números**

En este ejercicio implementamos las operaciones aritméticas de la suma, resta, multiplicación y división para su correcto funcionamiento entre enteros y fracciones. Para ello, decidimos utilizar el polimorfismo para así lograr deshacernos de los ifs y finalmente, hacer pasar todos los tests de forma exitosa.
Con respecto al uso del polimorfismo, nos dimos cuenta que sabíamos a qué clase (`Entero` o `Fraccion`) pertenecía `self`, pero no a qué clase pertenecía el número que se le deseaba sumar, restar, multiplicar o dividir. Por lo tanto, creamos métodos en ambas clases para resolver nuestro problema.

### Ejemplo de la suma:
*Implementación con ifs en la clase `Entero`*

```smalltalk
+ anAdder 
    
    (anAdder isKindOf: Entero) ifTrue: [^Entero with: value + anAdder integerValue].
    (anAdder isKindOf: Fraccion ) ifTrue: [
        |numerator denominator|
        numerator := self * anAdder denominator + anAdder numerator.
        denominator := anAdder denominator.
        ^Fraccion with: numerator over: denominator .
    ].

    self error: 'anAdder es de tipo no soportado.'
```

*Luego de aplicar polimorfismo:*
```smalltalk
+ anAdder 
	
	^anAdder addingFromEntero: self.
```
*Y los mensajes polimórficos son los siguientes:*

- *En la clase `Entero`*
```smalltak
addingFromEntero: anEnteroAugend

	^self class with: anEnteroAugend integerValue + self integerValue.
```
- *En la clase `Fraccion`:*
```smalltalk
addingFromEntero: anEnteroAugend

	| newNumerator newDenominator |
	newNumerator := anEnteroAugend * self denominator + self numerator.
	newDenominator := self denominator.
	^Fraccion with: newNumerator over: newDenominator.
```

### Técnica utilizada para quitar los ifs:
1. Crear una jerarquía de clases con una clase por cada condición del if.
2. Mover el cuerpo del if de cada condición a cada abstracción del paso 1) utilizando un mensaje polimórfico.
3. Nombrar el mensaje polimórfico.
4. Nombrar las abstracciones del paso 1).
5. Reemplazar el if por el envío del mensaje polimórfico.