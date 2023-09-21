# BITACORA DE CLASE
## **Organización y diseño de computadoras**
### Sesión 1: 
***
<br>Profesor: Ismael Jiménez <br>
Rubrica:
> > > > > > Examen     30                     
> > > > > > Tareas       30  
>> > > > >  Participación                       10  
> > > > > >  Proyecto                              30  
 > > > > > >Total                                   100

### Sesión 2:
***  

**¿Qué es Hardware?**
Es la parte física-tangible de una computadora, son todos aquellos elementos del sistema operativo que pueden ser tocados. El hardware incluye los componentes físicos internos (disco duro, placa madre) y periféricos.<br>  

**¿Qué es Software?**
Son los componentes intangibles que forman parte de los dispositivos y que permiten su funcionamiento, también son los programas que dan instrucciones a una computadora para que realice tareas específicas.
### Partes de una computadora     
**Listado de clase:** 
* Adaptador Usb   
* Microfono   
* Touchpad   
* Refrigeracion  
* Xirt  
* Liquida  
* Nic  
* Tarjeta de audio  
* VMR  
* Pad termico  
* Pantalla   _Salida por default_  
* Teclado   _Entrada por default_      
* Bocinas  
 * Procesador  
* Mouse  
* Memoria Ram: Memoria de acceso aleatorio, Almacena información y es volátil  
* Gabinete  
* Tarjeta Grafica   
* Motherboard 
* fuente de poder    
* BUSES_controla datos_ : Conductores eléctricos que se utilizan para intercambiar información, datos y ordenes, generalmete es utilizado por la ALU,RAM o los registros.Hay dos tipo:_Buses de Control_ ,y _Buses de datos_  
* ALU: unidad aritmética lógica, se hacen operaciones 
* Registros: acareo y dirección   

**¿Que es un dispositivo periférico?**     

Es todo aquel dispositivo que se conecta a la computadora, generalmente usando puertos USB.  

**Worksation**
Es una Pc cuyo objetivo es ejecutar aplicaciones especiales para distintas actividades como arquitectura, ingeniería, análisis financiero, investigación, desarrollo y salud, y que necesitan de grandes capacidades de recursos informáticos.De igual manera hace referencia a cualquier equipo informático particularmente desarrollado con el fin de ser usado por una sola persona por vez, lo que significa que toda la capacidad de procesamiento está disponible para el operador.  


**¿Qué es un servidor?**  
Es un aparato informático que almacena, distribuye y suministra información. Los servidores funcionan basándose en el modelo “cliente-servidor”. El cliente puede ser tanto un ordenador como una aplicación que requiere información del servidor para funcionar,pueden ser físicos o virtuales.  
En el caso del físico, se trata de un [hardware], es una máquina (en forma de torre o enracable) integrada a una red de nodos . Por otra parte, los servidores de virtuales (VPS, Virtual Private Server) son softwares que proporcionan servicios a otros programas (clientes).  

Los servicios que prestan los servidores son requeridos continuamente y, por tanto, la mayoría de los servidores nunca se apagan. Si un servidor dejara de funcionar, eso puede causar muchos problemas a los usuarios. Por tanto, los servidores suelen estar programados para ser tolerantes a fallos.   

 **RASPBERRY PI**   

> > > ![Raspberry Pi](https://cdn.computerhoy.com/sites/navi.axelspringer.es/public/media/image/2014/01/28413-que-es-raspberry-pi.jpg?tf=550x)

La Raspberry Pi es una computadora de bajo costo y con un tamaño compacto, del porte de una tarjeta de crédito, puede ser conectada a un monitor de computador o un TV, y usarse con un mouse y teclado estándar. Es capaz de hacer la mayoría de las tareas típicas de un computador de escritorio, desde navegar en internet, reproducir videos en alta resolución, manipular documentos de ofimática, hasta reproducir juegos.
  
**SNIFFECAT**    

> > > > ![](https://hackster.imgix.net/uploads/attachments/1333075/tienda-catsniffer-02_jpg_copy_QfQb25xsle.jpg?uto=compress%2Cformat&w=740&h=555&fit=max)  

CatSniffer es una placa multiprotocolo y multibanda original diseñada para olfatear y comunicarse con dispositivos IoT (Internet de las cosas). Fue diseñado como una memoria USB altamente portátil que integra la nueva generación de chips TI CC1352, Semtech SX1262 y Microchip SAMD21E17.

Esta placa es una herramienta de auditoría para investigadores de seguridad que analizan la seguridad de IoT. La placa se puede utilizar con diferentes tipos de software, incluidos rastreadores de terceros como  SmartRF Packet Sniffer, Sniffle o incluso puede escribir su propio firmware para sus necesidades de piratería.

**HUNTERCAT**   

 > > > > ![](https://netxing.files.wordpress.com/2019/07/sin-ticc81tulo-6-de-13-e1564719454646.jpg?w=816)
        
**¿Que es una compuradora?**

  
### Sesión 3:
***  
**Sistema numérico binario**  
El código binario es lenguaje de computadora básico que se usa para representar de información que utiliza solo dos símbolos: 0 y 1. Estos dos dígitos se llaman bits, donde todo se reduce a decisiones simples: encendido (1) o apagado (0), sí o no. Cada valor en el código binario representa un estado de encendido o apagado en un circuito electrónico, lo que permite a las computadoras procesar y almacenar información de manera eficiente. Es el lenguaje fundamental que las computadoras utilizan para realizar todas sus operaciones.   


> > > > > > ![](https://i.postimg.cc/9fkmhZMm/binario.jpg)        


**Sistema numérico Decimal**   
se refiere a la forma en que se representan y manipulan los números en base 10, similar al sistema que usamos en nuestra vida cotidiana. En este sistema, los números se expresan usando los dígitos del 0 al 9.

 **Conversion binario decimal**


Ejemplo,binario "10101"   
1. Asigna un valor a cada dígito binario empezando desde la derecha y aumentando de uno en uno. El dígito más a la derecha tiene un valor de 2^0, el siguiente 2^1, luego 2^2, y así sucesivamente.

2. Multiplica cada dígito binario por el valor correspondiente de acuerdo a su posición y suma estos resultados.  

 
           1 * 2^0 + 0 * 2^1 + 1 * 2^2 + 0 * 2^3 + 1 * 2^4

3. Realiza las operaciones matemáticas:

                
                     1 * 1 + 0 * 2 + 1 * 4 + 0 * 8 + 1 * 16

4. Suma los resultados:

                         1 + 0 + 4 + 0 + 16 = 21   

**Conversion decimal a Binario**  

Convertir un número decimal a binario es un proceso que implica dividir el número decimal por 2 repetidamente y registrar los residuos hasta que obtengas el número binario deseado. 
Decimal a convertir = 21

1. Divide el número decimal por 2. En este caso, 21 dividido por 2 es igual a 10 con un residuo de 1. Escribe el residuo a la derecha.

             21 ÷ 2 = 10 con un residuo de 1

2. Vuelve a dividir el cociente anterior (10) por 2. Ahora, 10 dividido por 2 es igual a 5 con un residuo de 0. Escribe el residuo a la derecha, debajo del primer residuo.
 
               10 ÷ 2 = 5 con un residuo de 0

3. Continúa dividiendo el cociente anterior (5) por 2. 5 dividido por 2 es igual a 2 con un residuo de 1. Escribe este residuo debajo de los otros.

               5 ÷ 2 = 2 con un residuo de 1

4. Vuelve a dividir el cociente (2) por 2. Ahora, 2 dividido por 2 es igual a 1 con un residuo de 0. Escribe este residuo a la derecha.

               2 ÷ 2 = 1 con un residuo de 0

5. Continúa dividiendo el cociente (1) por 2. 1 dividido por 2 es igual a 0 con un residuo de 1. Escribe este residuo debajo de los demás.

               1 ÷ 2 = 0 con un residuo de 1

6. Continúa dividiendo hasta que llegues a un cociente de 0. En este punto, el cociente es 0, por lo que no puedes dividir más.

7. Escribe los residuos en orden inverso. Para obtener el número binario, escribe los residuos en orden inverso, desde el último residuo que calculaste hasta el primero.

                         1, 0, 1, 0, 1.


**¿Que es una palabra en el CPU?**  
"palabra" se refiere a un grupo de bits que el CPU procesa como una sola unidad en una operación. La longitud de una palabra en un CPU es un factor importante en la arquitectura de la computadora y puede variar de una computadora a otra.

La longitud de la palabra se mide en bits y generalmente es un múltiplo de 8, como 8 bit, 16 bits, 32 bits o 64 bits... La elección de la longitud de la palabra afecta la capacidad de procesamiento y el rendimiento de la CPU, así como la cantidad de datos que puede manejar en una sola operación.  }

**¿Que delimita el tamaño de una palabra?**  
El tamaño de palabra se refiere al número máximo de bits que una CPU puede procesar a la vez. Una palabra es una pieza de datos de tamaño fijo dictada por la arquitectura del hardware del procesador; arreglado en el sentido de que es el tamaño máximo que el procesador siempre usa, pero variable en el sentido de que los tamaños de palabra varían entre las arquitecturas del procesador, especialmente debido a la generación y el estado de la tecnología.   

### Sesión 4:
***  
### Introduccion rapida a Python3  
**Caracteristicas**  
* _Legibilidad y Simplicidad:_  Utiliza una indentación consistente en lugar de llaves o paréntesis para definir bloques de código, lo que lo hace especialmente legible.

* _Lenguaje Versátil_: Python es un lenguaje versátil que se utiliza en una amplia variedad de aplicaciones, desde desarrollo web hasta análisis de datos, inteligencia artificial, automatización y más.

* _Interpretado:_ Significa que no necesita ser compilado antes de ejecutarse. 


* _Amplia Biblioteca Estándar:_ Python incluye una amplia biblioteca estándar que proporciona módulos y funciones predefinidas para realizar muchas tareas comunes, lo que acelera el desarrollo de aplicaciones.

* _Multiplataforma:_ Python es compatible con una variedad de sistemas operativos, lo que lo hace portátil y accesible en múltiples plataformas.

* _Orientado a Objetos:_ Significa que se centra en la creación de objetos que encapsulan datos y funciones relacionadas.

* _Aprendizaje Asequible:_ Python es una excelente opción para principiantes en la programación debido a su sintaxis clara y su enfoque en la legibilidad del código.
**Variables en Phyton**

**Asignación de valores en Python **  
**Características**   

_int_: Almacenan números enteros.     
_float_: Almacenan números con decimales.  
_str_: Almacenan texto.    
_bool_: Almacenan valores de verdad (verdadero o falso).
_list_: Almacenan secuencias ordenadas de elementos, que pueden ser de diferentes tipos.
 
**Declaración de Variables**  
 En Python, no es necesario declarar explícitamente el tipo de una variable. Puedes crear una variable simplemente asignándole un valor.  

  **Control de flujo**  
El control de flujo en Python se refiere a cómo se ejecutan las instrucciones en un programa en función de ciertas condiciones y cómo se toman decisiones en el flujo del programa. Python ofrece varias estructuras de control de flujo que permiten tomar decisiones, repetir acciones y ejecutar diferentes partes de código según condiciones específicas.  _if,for,while,break_
**Manejo de datos**  
El manejo de datos en Python es fundamental para cualquier programa. Python proporciona una variedad de estructuras de datos y herramientas para trabajar con datos, manipularlos, almacenarlos y procesarlos.
 **Funciones**  
Las funciones en Python son bloques de código reutilizable que se utilizan para realizar una tarea específica. Las funciones son una parte fundamental de la programación en Python y se utilizan para modularizar y organizar el código, lo que facilita el mantenimiento y la reutilización del mismo.  

**Interpretados**: En los lenguajes interpretados, el código fuente se ejecuta línea por línea por un programa llamado "intérprete". El intérprete traduce y ejecuta el código fuente en tiempo real, sin crear un archivo ejecutable independiente. Ejemplos:Python, JavaScript, Ruby, PHP.  

**Copilados**:  En los lenguajes compilados, el código fuente escrito por el programador se traduce por completo a código máquina o a un código intermedio por un programa llamado "compilador". Este proceso se llama "compilación". El resultado es un archivo binario ejecutable que se puede ejecutar en una computadora sin necesidad de tener el código fuente original.  Ejemplos: C, C++, Rust, Fortran.    
### Sesión 6:
***  
### Conversores  

**CONVERSOR DECIMAL-BINARIO ASIGNANDO VALORES**

      decimal = 100  
      binario = "" 
      cociente = decimal  


    While cociente != 1:  

      residuo = cociente % 2    


      cociente = cociente // 2   
 

      binario = binario + str(residuo)  

    
       binario = binario + str(cociente)  

       binario = binario[::-1]    

         print (binario)  


**CONVERSOR DECIMAL-BINARIO ASIGNANDO VALORES**
        
         decimal=int(input())
          binario=""
         cociente= decimal 
          while cociente !=1:
  
    residuo= cociente  %2
    cociente = cociente //2
    binario =binario+ str (residuo)

      binario = binario + str(cociente)
      binario=binario[::-1]
      print (binario)

 
 **CONVERSOR BUNARIO-DECIMAL CON VALORES ASIGNADOS

     binario = "1100100"
     decimal = 0
     base = 1

    for bit in binario[::-1]:
        if bit == '1':
           decimal += base
             base *= 2
 
    print(decimal)


**Tablas de verdad**: Una tabla de verdad es una representación tabular que muestra todas las posibles combinaciones de valores de entrada y sus correspondientes resultados para una función lógica o un circuito lógico. Las tablas de verdad son herramientas fundamentales en la lógica booleana y se utilizan para visualizar y comprender el comportamiento de las funciones lógicas y los circuitos digitales.  

**Circuito integrado**  Es un dispositivo electrónico que contiene una gran cantidad de componentes electrónicos, como transistores, resistencias, condensadores y diodos, integrados en un solo sustrato de silicio o material semiconductor. Estos componentes están conectados de manera intrincada y diseñados para realizar una o varias funciones específicas, como amplificación de señales, procesamiento de datos, almacenamiento de información, o control de circuitos.  

**Algebra boleeana** El álgebra booleana es una rama de la matemática y la lógica que se centra en el estudio y manipulación de expresiones y operaciones que involucran valores booleanos, es decir, valores binarios que pueden tomar solo dos estados: verdadero (True) o falso (False). Fue desarrollada por el matemático y lógico británico George Boole en el siglo XIX y tiene aplicaciones fundamentales en la electrónica digital, la teoría de circuitos, la informática y la lógica en general.

**Representación de datos**    
Consiste en organizar y estructurar datos que e hayan recopilado con la finalidad de convertirlos en información, de manera que esta pueda ser utilizada para alcanzar determinado objetivo.    

### Sesión 7:
***  
**Operadores lógicos**
Los operadores lógicos son elementos clave en el álgebra booleana y se utilizan para realizar operaciones lógicas en valores booleanos (verdadero o falso). Estos operadores se utilizan en la programación, la electrónica digital y la lógica en general para tomar decisiones y evaluar condiciones. Los operadores lógicos más comunes son:   
_AND_: Representado como "&&" en muchos lenguajes de programación. Devuelve verdadero (True) si ambos operandos son verdaderos; de lo contrario, devuelve falso..

_OR _: Representado como "||" en muchos lenguajes de programación. Devuelve verdadero si al menos uno de los operandos es verdadero; devuelve falso solo si ambos operandos son falsos.  

_NOT_: Representado como "!" en muchos lenguajes de programación. Invierte el valor de su operando. Si el operando es verdadero, devuelve falso; si el operando es falso, devuelve verdadero.





