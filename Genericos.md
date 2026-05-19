# Genéricos

Al programar estamos siempre expuestos a tener Bugs en nuestros programas. Algunos de estos Bugs son mas fáciles de detectar que otros y en general se suele tener la clasificación de los Bugs en las siguientes 2 categorías:

**1. Compile Time Errors:** Son mas fáciles de detectar ya que hacen que la aplicación no compile. Pueden ser arreglados fácilmente.

**1. Run Time Errors:** No son fáciles de detectar y la causa raíz puede estar mas allá del actual problema.

Por eso seria ideal que estos errores de Run Time los pudiéramos tener en la categoría de Compile. Para ello usaremos los **Genéricos** que brindan estabilidad al código.  Habilitan clases e Interfaces u otros tipos para ser parámetros cuando se definen clases, interfaces y métodos:

<img width="470" height="195" alt="image" src="https://github.com/user-attachments/assets/5448c018-f429-4d21-9788-977a57b201c7" />

Adicional se puede reusar el código para diferentes entradas. 

<img width="483" height="166" alt="image" src="https://github.com/user-attachments/assets/76bfe590-35ac-412c-99af-5b00cafbf79d" />

## Beneficios de usar Genericos

Entre los beneficios obtenidos podemos encontrar:

**1. Check fuerte en el tipado o tipo de datos durante el compilation time:** Si el código viola el tipo de dato esperado, se arroja un error en tiempo de compilación. 

**2. Eliminar el Type Casting:** No es una buena practica hacer casting de variables durante el runtime, es mejor usar Genericos.

<img width="459" height="214" alt="image" src="https://github.com/user-attachments/assets/1e2ae76d-0c89-43ed-a3bf-996d1cb9596f" />

Con Genericos:

<img width="472" height="211" alt="image" src="https://github.com/user-attachments/assets/910649fc-d54e-4b2a-96f7-e6d41e27032b" />

**3. Algoritmos Genéricos:** Implementación de métodos y algoritmos que se pueden reusar cuando se quieran.

Código sin Genérico (Genera sobrecarga de métodos lo cual no es buena practica): 

<img width="1200" height="608" alt="image" src="https://github.com/user-attachments/assets/080693f4-ffe1-4267-9534-b1346e49d169" />

## Clase Object

Incluso si usáramos la clase Object, tendríamos que hacer conversiones las cuales no aseguran que no se comentan errores:

Esta clase usa Object como parámetro:

<img width="959" height="376" alt="image" src="https://github.com/user-attachments/assets/2209e0e9-f7ff-4cf3-9f4f-54fc56d1862e" />

Veamos como se tienen que hacer conversiones:

<img width="1099" height="571" alt="image" src="https://github.com/user-attachments/assets/1c24df7e-4b78-401e-8319-c6d58668f18f" />

Pero incluso, al usar la clase **Object** se corre el riesgo de que en el momento de compilation no hay error pero si al estar en runtime:

<img width="1323" height="635" alt="image" src="https://github.com/user-attachments/assets/379665ce-ff5f-4b75-b4cb-eb9bfae0b4bb" />

## Generico

Ahora cambiamos la clase usando la anotación diamante e indicando una letra o nombre del tipo (Ejemplo: T, E, V, Item, etc):

<img width="1004" height="453" alt="image" src="https://github.com/user-attachments/assets/0e42ff03-97d3-4fff-abbe-e97a874c29de" />

Al probar con diferentes tipos de entrada, vemos que no hay necesidad de hacer Casting de los datos:

<img width="1340" height="653" alt="image" src="https://github.com/user-attachments/assets/e6bb5de3-dc04-429d-875d-c3d62f9666fe" />

Y algo interesante es que en tiempo de escritura del código detecta automáticamente error entre el tipo de datos, lo cual ayuda bastante a reducir Bugs en Runtime:

<img width="1220" height="522" alt="image" src="https://github.com/user-attachments/assets/af9b08c1-091c-4262-8fb2-554d6b640aad" />

De esta manera aseguramos el código sin errores en el tipo de datos a manejar.

### Múltiples Genéricos

Es posible usar mas de 1 genérico, para ello los definimos y los separamos por comas. En este ejemplo la clase tiene 2 genericos:

<img width="1425" height="553" alt="image" src="https://github.com/user-attachments/assets/e5327715-9066-44f3-9dfa-b265ae63ab05" />

Luego podemos inicializar la clase pasando los parámetros específicos que queremos que tome los valores genéricos y vemos el resultado:

<img width="1089" height="478" alt="image" src="https://github.com/user-attachments/assets/37e7eacd-9f90-4fac-add4-c1bebf4cf0dc" />

Veremos el resultado al imprimir el método toString():

<img width="410" height="211" alt="image" src="https://github.com/user-attachments/assets/80659dd0-2b31-4199-b47e-017e889b81ae" />

### Metodos Genericos

Podemos definir métodos genéricos pero para ello, necesitamos expresar la notación diamante con el valor del Genérico y este debe ser igual (letra T en este caso) al momento de pasarse como parámetro:

<img width="1036" height="305" alt="image" src="https://github.com/user-attachments/assets/1d4a4f17-9861-4caf-ae45-3411df784b65" />

Algo a tener en cuenta es que a pesar de que en la firma del método se usa **<T>** no significa que es el tipo de dato que se devuelve, solo se usa para indicar que es un método genérico. No confundir con el tipo de retorno.

Al momento de probarlo vemos que podemos pasar como parámetro diferente tipos de datos:

<img width="1095" height="476" alt="image" src="https://github.com/user-attachments/assets/f32e1d40-d29b-415e-bfa4-ca6132672e1d" />

La salida obtenida es:

<img width="408" height="218" alt="image" src="https://github.com/user-attachments/assets/79c1aafe-9e64-4c51-86f1-7158e13eb4e9" />

Por supuesto también podemos pasar múltiples parámetros y para ello en la anotación Diamante pasamos los diferentes parámetros:

<img width="702" height="370" alt="image" src="https://github.com/user-attachments/assets/c06c9e4b-649e-4442-9631-67194c965629" />

Y al hacer la prueba podemos ver que se pueden pasar múltiples parámetros:

<img width="755" height="685" alt="image" src="https://github.com/user-attachments/assets/c51ab837-8b48-4285-808f-10c723dcfe6b" />

La salida será:

<img width="374" height="309" alt="image" src="https://github.com/user-attachments/assets/df5515b5-604c-42ca-9a97-416f6c0e80ba" />

También podemos configurar el método para que el tipo de retorno sea igual al genérico, lo cual se especifica después de la anotación Diamante:

<img width="757" height="351" alt="image" src="https://github.com/user-attachments/assets/e73e247e-6e12-4377-9956-c42f3e16b4e3" />

Y la salida obtenida es:

<img width="625" height="492" alt="image" src="https://github.com/user-attachments/assets/971e4d08-3218-4b97-9513-a58209f12bec" />

<img width="363" height="205" alt="image" src="https://github.com/user-attachments/assets/1656b47e-60a6-48de-bcf8-237dc38a435a" />

Finalmente, tenemos también la posibilidad de pasar como parámetro un array de genéricos:

<img width="729" height="426" alt="image" src="https://github.com/user-attachments/assets/a1c82ad9-0e5e-451c-8b37-36bcc3fc6378" />

Al hacer el llamado, podemos pasar varios arreglos como parametro:

<img width="708" height="371" alt="image" src="https://github.com/user-attachments/assets/4362ec48-341f-4423-9ccf-53cc77b1f608" />

La salida obtenida es:

<img width="346" height="322" alt="image" src="https://github.com/user-attachments/assets/90bae409-0770-48d7-b347-43ceb4a8bb4e" />

Algo importante a resaltar, es que los Arrays a pasar deben ser Objetos y no tipos primitivos de Java, ya que Java hace conversión al tipo Object para poder hacer uso de los genéricos. Se mirara mas adelante este tema de seguridad del tipo de dato a pasar.

## Parámetros Bounded Type

A veces queremos restringir los tipos de parámetros que queremos pasar en el tipo de Genérico. Por ejemplo, que un método Genérico solo reciba Números, los cuales pueden ser del tipo ***Integer***, ***float*** o ***double***, lo cual seria solo instancias de la clase *Number* o sus subclases. En ese caso es donde se usan parámetros **Bounded Type**. A su vez, los bounded types permitirá invocar métodos definidos en los bounds.

Para usarlo, trabajamos con la palabra extend sin importar si hace referencia a una Interfaz o a una superclase:

<img width="475" height="286" alt="image" src="https://github.com/user-attachments/assets/89dcd6c2-94d4-4a8b-a25d-f647b0a9763b" />

Y algo importante es que podemos definir múltiples Bounds:

<img width="485" height="285" alt="image" src="https://github.com/user-attachments/assets/ea06aab4-186b-4b6d-8570-6ec0bb4b5783" />

En este ejemplo, hemos creado una clase con un método genérico llamado **minimo** que solo acepte los tipos que implementan la interfaz _**Comparable.**_ Al hacerlo, los tipos genéricos que se pasan podrán hacer uso del método **compareTo** de la interfaz ya que la implementan y lo tienen construido:

<img width="735" height="476" alt="image" src="https://github.com/user-attachments/assets/c76b7672-fdd2-455f-a8c9-6ea9af8512c8" />

Si quisiéramos tener una clase que pueda usar ese método genérico, tenemos que hacer que esa clase implemente la interfaz _**Comparable**_ e implementar el método _**compareTo**_como se muestra a continuación: 

<img width="663" height="487" alt="image" src="https://github.com/user-attachments/assets/22397a1e-7b80-46bc-a7f8-c5c7d41eab83" />

Ya luego podríamos llamar al método genérico y hacer las pruebas con los diferentes tipos sobre los cuales podemos trabajar:

<img width="833" height="475" alt="image" src="https://github.com/user-attachments/assets/e6a9b5cf-53d9-435c-8ab6-614bcf815727" />

El resultado seria:

<img width="246" height="191" alt="image" src="https://github.com/user-attachments/assets/a6884fe6-40ba-4077-a60c-5c35dd611b33" />

### Type Inference

Es la habilidad que tiene el compilador de deducir automáticamente el tipo de parámetros genéricos sin que el programador los especifique explícitamente. El compilador analiza el contexto viendo los argumentos pasados, el tipo de retorno esperado y las asignaciones para saber cual es el tipo de genérico correcto. Esto evita que escribir **<T>** o **<String>** en cada llamada.

En el siguiente ejemplo definimos el siguienete metodo usamos genericos

<img width="460" height="213" alt="image" src="https://github.com/user-attachments/assets/74733186-d874-4777-bfdb-0a7f9bc2c138" />

Una posible asignación es **Serializable** ya que al usar argumentos como **String** y **ArrayList**, ambas clases implementan esa interfaz así que podría ser el tipo de retorno y el tipo de argumento igual:

<img width="489" height="100" alt="image" src="https://github.com/user-attachments/assets/353ad820-a41c-4f52-8a75-e637c351d1a9" />

De igual manera, permite que en Java cuando asignamos a un lado el genérico en los ArrayList, sin tener que volverlo a definir en el diamante **<>**:

<img width="440" height="193" alt="image" src="https://github.com/user-attachments/assets/be7e5294-dc55-4403-8b32-d2da7c8116be" />

## Wildcards

Antes de hablar de Wildcards, debemos recordar uno de los principios fundamentales de la Programación Orientada a Objetos y es la **Herencia**.

En la Herencia, decimos que una clase es un subtipo de otra si están relacionadas mediante la palabra **extends** o **implements**. Tenemos los siguientes ejemplos:

<img width="448" height="152" alt="image" src="https://github.com/user-attachments/assets/4ef38985-7ac6-4420-b6d7-5eddf32856fb" />

Por ejemplo, la clase **Integer** extends a **Number**, por lo que Integer seria un subtype y Number seria un supertype. 

Sin embargo, en los genéricos esta relación no se respeta. Por ejemplo, podemos definir un ArrayList que tenga como objetos un Integer, pero eso no quiere decir que podamos pasar Numbers en esa lista:

<img width="578" height="252" alt="image" src="https://github.com/user-attachments/assets/8dc5519c-f71f-454e-b7c0-080da9c03881" />

Es por esta razón que requerimos de **Wildcards**.

Una posible solución seria usar la clase Object como se muestra a continuación para tenerla como Supertype:

<img width="541" height="304" alt="image" src="https://github.com/user-attachments/assets/8c1c2191-fb1c-4bd5-bd9c-8223181e42ff" />

Sin embargo, esto nos daría el problema de que no podríamos insertar nada a la Collection ya que no sabemos el Type del dato que se agregaria.

Aquí vemos un ejemplo de que si definimos un List de Objects, al usar Integers el compilador no lo va a reconocer a pesar de que la clase Integer extiende de Object:

<img width="554" height="506" alt="image" src="https://github.com/user-attachments/assets/bb053bb6-06ad-47cd-b4cd-25b976976427" />

Para evitar eso, cambiamos **Object** por el simbolo **?** 

<img width="799" height="623" alt="image" src="https://github.com/user-attachments/assets/9a27a64f-7ea2-4451-a4e2-18656b6a3b45" />

Sin embargo, en este caso funciona porque estamos usando la clase **Object** y el método **toString()** que esta en todas las clases, pero si tiene un método especifico fallaría la compilación. Para eso debemos restringir el comodín **?** como veremos a continuación. 

### Upper Bounded Wildcard

Se usa para indicar que queremos trabajar con los subtypes de una clase:

<img width="636" height="217" alt="image" src="https://github.com/user-attachments/assets/dc95be5f-f8c7-4e21-bc1b-bccb26716b3b" />

El único inconveniente, es que como puede ser cualquier subtype, en el momento que queramos agregar algo va a ser difícil para el compilador cual de los elementos subtypes debe ir, por lo que se restringe el agregar un elemento:

<img width="754" height="283" alt="image" src="https://github.com/user-attachments/assets/4fbbd860-932c-4bc4-9783-109b64546f33" />

Por ende, solo podríamos usar esta configuración para leer ítems:

<img width="631" height="330" alt="image" src="https://github.com/user-attachments/assets/040649c0-8a38-43b1-b706-91458e51a991" />

En caso de querer agregar algo, se recomienda mejor trabajar con **Bounded Types**. 
