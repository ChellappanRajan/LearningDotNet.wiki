# Introduction to Classes

## What is Classes?

* Class is basic building block of application.

* Class contains fields and method or function.

There are two types of member in c#

* Instance member which we can access it from an Object instance.

`var person = new Person();`
`person.name = "Chellappan";`

* Static: Accessible from class not an Object.

`Console.WriteLine();`

### Why we use static members?

* To represent singleton.

Example: Console.WriteLine


What is constructor?

* Constructor will be called on object initialisation to set inital value.

### Constructor overloading

* Overloading means having method by the same name with different signature.

****What is method signature?****

Signature is what uniquely identifies the method.
That is return type,it's name and it's type of parameter.

# Object Initialiser

It is used to avoid creating multiple constructor
   
# Params Modifier

Params Modifier used to pass multiple params to method 

`class Math{`
  `public void add(params int[] numbers){};`
`}`

`var cal = new Math();`
`cal.add(1,2,3,4,4);`

# The Ref Modifier

To change value type to reference type

# The Out Modifier

out modifier will return value.




