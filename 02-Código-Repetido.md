# Resolución de ejercicio de código repetido

Se quitó código repetido del modelo de `CustomerBook` y de los tests pertenecientes a la clase `CustomerBookTest`.

### Tests
- Con respecto al **test01** y **test02**, encontramos la siguiente estructura repetida:
```smalltalk
millisecondsBeforeRunning := Time millisecondClockValue * millisecond.
	customerBook customerAction: customerName.
	millisecondsAfterRunning := Time millisecondClockValue * millisecond.
	
	self assert: (millisecondsAfterRunning-millisecondsBeforeRunning) < (referenceTimeInMilliseconds * millisecond)
```
y decidimos crear un método que pudieran utilizar ambos tests de manera conjunta.


- En cuanto al **test03** y **test04**, encontramos que ambos realizaban la misma operacion (`on: do:`), pero con demasiados parámetros distintos (la acción de remover o agregar a un cliente, el nombre del cliente a ser agregado o removido, la excepción a evaluar, y lo que se espera que ocurra de acuerdo a dicha excepción). Por lo tanto, cuando intentamos juntar todo en un metodo compacto, nos pareció que quedaba menos entendible que antes y decidimos dejarlo en su estado original.

- Con respecto al **test05** y **test06**, encontramos la siguiente estructura repetida:
```smalltalk
    self assert:  numberOfActiveCustomersExpected equals: customerBook numberOfActiveCustomers.
    self assert:  numberOfSuspendedCustomersExpected  equals: customerBook numberOfSuspendedCustomers.
    self assert:  numberOfTotalCustomersExpected  equals: customerBook numberOfCustomers.
    self assert/deny: (customerBook includesCustomerNamed: paulMcCartney).
```
y decidimos crear un método que pudieran utilizar ambos tests de manera conjunta.

- En el **test07** y **test08** nuevamente pudimos identificar una estructura en común:
```smalltalk
[ customerBook suspendCustomerNamed: suspendedCustomerName.
    self fail ]
        on: CantSuspend 
        do: [ :anError | 
            self assert: customerBook numberOfCustomers = 1.
            self assert: (customerBook includesCustomerNamed: johnLennon) ]
```
y decidimos crear un método que pudieran utilizar ambos tests de manera conjunta.


### Modelo de CustomerBook:

- Modificamos el método `addCustomerNamed:` utilizando el método `includesCustomerNamed:` que ya estaba implementado.

*Antes:*
```smalltalk
addCustomerNamed: aName

	aName isEmpty ifTrue: [ self signalCustomerNameCannotBeEmpty ].
	((active includes: aName) or: [suspended includes: aName]) ifTrue: [ self signalCustomerAlreadyExists ].
	
	active add: aName
```

*Después:*
```smalltalk
addCustomerNamed: aName

        aName isEmpty ifTrue: [ self signalCustomerNameCannotBeEmpty ].
	(self includesCustomerNamed: aName) ifTrue: [ self signalCustomerAlreadyExists ].

	active add: aName.
```

- Modificamos el método `removeCustomerNamed:` sabiendo que existía el método `includes` para una colección, y de esta forma pudimos reemplazar el código que se encontraba repetido dos veces.

*Antes:*
```smalltalk
removeCustomerNamed: aName 
 
	1 to: active size do: 
	[ :index |
		aName = (active at: index)
			ifTrue: [
				active removeAt: index.
				^ aName 
			] 
	].

	1 to: suspended size do: 	
	[ :index |
		aName = (suspended at: index)
			ifTrue: [
				suspended removeAt: index.
				^ aName 
			] 
	].
	
	^ NotFound signal.
```

*Después:*
```smalltalk
removeCustomerNamed: aName 
	
	(active includes: aName) ifTrue: [active remove: aName. ^aName].
	
	(suspended includes: aName) ifTrue: [suspended remove: aName. ^aName].
	
 
	^ NotFound signal.
```
- Modificamos el método `numberOfCustomers` utilizando los métodos `numberOfActiveCustomers` y `numberOfSuspendedCustomers` ya implementados.

*Antes:*
```smalltalk
numberOfCustomers
	
	^active size + suspended size
```
*Después:*
```smalltalk
numberOfCustomers
	
	^self numberOfActiveCustomers + self numberOfSuspendedCustomers.
```