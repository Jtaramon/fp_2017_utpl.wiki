# _**FUNDAMENTOS DE PROGRAMACION**_
***
## _TEMA: CLASE SCANNER_
![](http://www.tuprogramaras.com/wp-content/uploads/2014/04/java.jpg)
### 1. La Clase Scanner esta disponible a partir de Java 5
### 2. Java tiene una clase llamada System.in pero no es tan simple como System.out, la razón es porque System.in lee informacion solo en bytes, y en la mayoria de programas se utilizan (Int, Double, bool) aqui es donde viene la Clase SCANNER que esta diseñada para lleer valor bytes y transformarlos en valores primitivos (String, integrales, bool)
***
## _**FUNCIONAMIENTO DE LA CLASE**_
# 1. Hay que Importar la Clase Scanner:
## `import java.util.Scanner`
***
# 2. Tiene que crear un objeto Scanner y conectarlo con System.in
## `Scanner teclado = new Scanner(System.in);`
***
# 3. UN EJEMPLO:
## `int edad;`
## `Scanner teclado = new Scanner(System.in);`
## `System.out.println(“Que edad tienes”);`
## `edad = teclado.nextInt();`
***
# _**METODOS**_
## nextByte       =  teclado.nextByte
## nextDouble     =  teclado.nextDouble
## nextFloat      =  teclado.nextFloat
## nextInt        =  teclado.nextInt
## nextLine       =  teclado.nextLine
## nextLong       =  teclado.nextLong

