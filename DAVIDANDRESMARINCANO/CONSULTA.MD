### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**

---**1.1** El Call Stack es una estructura interna del motor de JavaScript que se encarga de rastrear qué funciones se están ejecutando en cada momento . Dado que JavaScript es un lenguaje de un solo hilo —es decir, solo puede hacer una cosa a la vez— necesita una forma ordenada de gestionar el flujo de ejecución de las funciones. El Call Stack cumple ese rol: actúa como una lista organizada que siempre sabe qué función está en curso y a cuál debe regresar cuando termine .

Una forma intuitiva de entenderlo es imaginar una pila de platos en una cafetería . Cada vez que llega un plato sucio, se coloca encima de los demás. Cuando es hora de secarlos, el trabajador siempre toma el plato de la cima , nunca uno del medio o de la base. Esto significa que el último plato en entrar es el primero en salir . De la misma manera, cada vez que una función se llama en JavaScript, se “apila” en la cima del Call Stack; cuando termina, se retira de la cima, y ​​el control regresa a la función que quedó justo debajo. Así, el Call Stack garantiza que la ejecución del programa avance de forma ordenada, predecible y sin perder el hilo de lo que estaba haciendo.

**1.2** El error "Tamaño máximo de pila de llamadas excedido" ocurre cuando el Call Stack —esa estructura que JavaScript usa para llevar la cuenta de qué funciones se están ejecutando— se llena por completo y ya no puede aceptar más llamadas. Esto sucede porque JavaScript, al ser un lenguaje de un solo hilo, depende de esta pila para organizar el flujo de ejecución: cada función que se invoca se coloca en la cima, y ​​cuando termina, se retira, permitiendo que la función anterior continúe.

Pero imagina que, en lugar de una pila ordenada de platos en una cafetería, cada vez que intentas secar un plato… ese plato genera otro plato idéntico que se apila inmediatamente encima del que acabas de tomar . No importa cuántos platos seques: por cada uno que quitas, aparece otro nuevo en la cima. La pila crece sin control, alcanza el techo, se vuelve inestable y, finalmente, todo se derrumba .

Eso es exactamente lo que ocurre cuando una función se llama a sí misma una y otra vez sin una condición que la detenga: el Call Stack sigue acumulando instancias de esa función, una encima de otra, hasta que el motor de JavaScript —al detectar que ha alcanzado su límite de memoria asignado para la pila— interrumpe la ejecución y lanza el error "Maximum call stack size overed" .

Este desbordamiento suele ser causado por una recursión infinita, como en este pequeño fragmento de código:

function bucleInfinito() {
  bucleInfinito(); // Se llama a sí misma sin condición de salida
}

bucleInfinito(); // ¡Esto hace que la pila crezca hasta colapsar!

En este caso, nunca termina, así que nunca se desapila. El Call Stack se llena como una torre de platos que nunca deja de crecer… hasta que ya no cabe más.bucleInfinito()

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[ESPACIO PARA TU RESPUESTA 2]**

**2.1** Un callback en JavaScript es una función que se pasa como argumento a otra función, no para ejecutarse de inmediato, sino para ser llamada más tarde, justo cuando algo haya terminado. Imagina que vas a la panadería y pides un pan que aún está en el horno; en lugar de quedarte parado esperando, le dices al panadero: “Cuando esté listo, me avisas”, y te vas a hacer otras cosas. Ese “me avisas” es el callback: una especie de promesa de que, en el momento adecuado, se hará algo. Principalmente, los callbacks se usaban en el contexto asíncrono —es decir, cuando el código necesita manejar tareas que no terminan al instante, como esperar una respuesta de internet, cargar un archivo o programar un retraso— para poder seguir ejecutando el resto del programa sin quedarse atascado, y luego reaccionar en el momento preciso en que la tarea lenta finalmente terminara. Así, el callback actuaba como el puente entre lo que se pide y lo que se hace después, permitiendo que JavaScript, a pesar de solo poder hacer una cosa a la vez, pudiera lidiar con el mundo real, donde muchas cosas toman tiempo.

**2.2** El Callback Hell —también conocido como "Pyramid of Doom" (pirámide de la perdición)— es un patrón problemático que surge cuando se encadenan múltiples operaciones asíncronas usando callbacks anidados. Cada nueva operación depende del resultado de la anterior, lo que obliga a meter una función dentro de otra, y esa dentro de otra más, creando una estructura en forma de pirámide que se va inclinando cada vez más hacia la derecha.

Ejemplo de código que ilustra el Callback Hell:

obtenerUsuario(id, function(usuario) {
  obtenerPerfil(usuario, function(perfil) {
    obtenerConfiguracion(perfil, function(config) {
      aplicarTema(config.tema, function(resultado) {
        guardarPreferencias(resultado, function(confirmacion) {
          console.log("¡Todo listo!", confirmacion);
        });
      });
    });
  });
});


¿Por qué es problemático?

Esta estructura es difícil de leer, entender y mantener por varias razones:

*1* Poca legibilidad: El código se vuelve visualmente caótico. A simple vista, no es fácil distinguir cuántas operaciones hay, en qué orden ocurren o dónde termina cada una.

*2* Dificultad para depurar: Si algo falla en el quinto nivel, rastrear el error requiere navegar capa por capa, como desenredar cables enredados.

*3* Complicado de modificar: Añadir, quitar o reordenar una operación implica tocar múltiples niveles de anidación, lo que aumenta el riesgo de introducir errores.

*4* Manejo deficiente de errores: Cada callback necesita su propia lógica de error, y si no se manejan todos, un fallo en cualquier paso puede pasar desapercibido o romper todo el flujo sin control.

En esencia, el Callback Hell convierte lo que debería ser una secuencia lógica de pasos en un laberinto de funciones, dificultando la evolución del código a medida que el proyecto crece. Por eso, con el tiempo, la comunidad de JavaScript adoptó alternativas más limpias, como las Promesas y la sintaxis async/await, que permiten escribir código asíncrono de forma secuencial, clara y mantenible.

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**

**3.1** Una API es como el menú de un restaurante: tú, como cliente, no entras a la cocina ni necesitas saber cómo se prepara la comida; simplemente eliges lo que quieres del menú, se lo pides al mesero, y él te trae el plato listo. De la misma forma, una API permite que un programa (como una app del clima en tu celular) le “pida” información o servicios a otro sistema (como un servidor meteorológico) sin tener que conocer cómo funciona internamente. La API define qué se puede pedir, cómo hacerlo y qué respuesta esperar, actuando como un intermediario confiable que hace posible que dos mundos distintos se comuniquen y trabajen juntos de forma ordenada, rápida y sin complicaciones.

**3.2** Una API REST (o API RESTful) es un tipo de interfaz que permite a aplicaciones comunicarse entre sí siguiendo un conjunto de principios basados en el funcionamiento de la web. Se construye sobre el protocolo HTTP y usa sus métodos (como GET, POST, PUT y DELETE) para representar acciones sobre recursos —por ejemplo, obtener un usuario, crear un post, actualizar un perfil o eliminar un comentario—. Sus características principales son: ser stateless (cada solicitud del cliente al servidor debe contener toda la información necesaria, sin depender de lo que haya ocurrido antes), tener recursos identificados por URLs únicas (como /usuarios/123), usar los códigos de estado HTTP para indicar el resultado (por ejemplo, 200 para éxito, 404 si no se encuentra algo, 500 para errores del servidor), y devolver datos generalmente en formato JSON. Además, una API REST ideal es uniforme, cacheable y sin acoplamiento fuerte, lo que la hace simple, escalable y fácil de integrar desde cualquier plataforma.

**3.3** Un endpoint es una dirección específica dentro de una API a la que puedes hacer una solicitud para obtener o enviar información. Piensa en la API como una gran casa, y cada endpoint es una habitación distinta: la cocina, el salón, el dormitorio… Cada una tiene un propósito único y contiene algo diferente.

En el contexto de la API de Rick and Morty, la URL
https://rickandmortyapi.com/api/character/2
tiene como endpoint la parte que viene después del dominio y define exactamente qué recurso estás solicitando. En este caso, el endpoint es:

/api/character/2

Este endpoint indica que estás pidiendo el personaje con ID número 2 de la base de datos de la API. Al hacer una solicitud a esta dirección, esperarías recibir información específica sobre ese personaje, como su nombre ("Morty Smith"), estado ("Alive"), especie ("Human"), género, imagen, ubicación actual, episodios en los que aparece, y otros datos estructurados en formato JSON.

En resumen: el endpoint es la “puerta precisa” que te lleva directamente al dato que necesitas dentro de la API.

**3.4** Una herramienta como Postman o Thunder Client (la extensión de VS Code) sirve principalmente para probar y explorar APIs de forma sencilla y visual, sin necesidad de escribir código completo en una aplicación. Su función principal en el desarrollo de software es permitir a los programadores enviar solicitudes HTTP personalizadas (como GET, POST, PUT o DELETE) a endpoints de una API, ver la respuesta del servidor en tiempo real (generalmente en formato JSON), y depurar o validar el comportamiento de la API antes de integrarla en una aplicación real.

Estas herramientas facilitan tareas como:

- Verificar que un endpoint devuelve los datos correctos,
- Probar cómo responde la API ante errores o datos inválidos,
- Enviar encabezados (headers) o cuerpos (bodies) personalizados (por ejemplo, al crear un nuevo usuario),
- Guardar y organizar colecciones de solicitudes para reutilizarlas,
- Simular el flujo completo de una funcionalidad (como inicio de sesión, creación de recursos, etc.).

En esencia, Postman y Thunder Client actúan como un “laboratorio de pruebas” para APIs: permiten interactuar con servicios web de forma rápida, segura y controlada, acelerando el desarrollo y reduciendo errores al integrar APIs en aplicaciones frontend o backend.

**3.5** Códigos 100–199: Información
Propósito general: Indican que la solicitud ha sido recibida y el proceso continúa. Son respuestas provisionales que preparan al cliente para lo que viene.
¿Qué indican?: Que el servidor ha recibido parte de la solicitud y todo va bien hasta ahora, pero aún no ha terminado de procesarla.
Ejemplo:

100 Continue: El servidor ha recibido los encabezados de la solicitud y el cliente puede continuar enviando el cuerpo de la petición.

Códigos 200–299: Éxito
Propósito general: Significan que la solicitud del cliente se completó correctamente.
¿Qué indican?: Que el servidor entendió la solicitud y la procesó sin problemas.
Ejemplo:

200 OK: La solicitud tuvo éxito. Es el código más común; por ejemplo, cuando se obtiene correctamente un recurso (como un personaje de la API de Rick and Morty).

Códigos 300–399: Redirección
Propósito general: Indican que el cliente debe tomar una acción adicional para completar la solicitud, generalmente acceder a una URL diferente.
¿Qué indican?: Que el recurso solicitado ha cambiado de ubicación o existe en múltiples versiones.
Ejemplo:

301 Moved Permanently: El recurso ha sido movido de forma permanente a una nueva URL. El cliente debe usar la nueva dirección en el futuro.

Códigos 400–499: Error del cliente
Propósito general: Señalan que la solicitud del cliente tiene un error o no puede ser procesada.
¿Qué indican?: Que el problema está del lado del cliente: URL mal escrita, permisos insuficientes, datos inválidos, etc.
Ejemplo:

404 Not Found: El servidor no pudo encontrar el recurso solicitado (por ejemplo, un endpoint que no existe).

Códigos 500–599: Error del servidor
Propósito general: Indican que el servidor encontró un error interno y no pudo completar la solicitud, a pesar de que la solicitud del cliente era válida.
¿Qué indican?: Que el problema está en el lado del servidor: falla en la base de datos, código roto, sobrecarga, etc.
Ejemplo:

500 Internal Server Error: Error genérico del servidor. Algo salió mal en el backend, pero el servidor no puede dar más detalles por seguridad o porque no los tiene.


### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**

**4.1** Una Promesa (Promise) en JavaScript es un objeto que representa la eventual finalización (o fallo) de una operación asíncrona y su valor resultante. Piensa en una promesa como una especie de “sobre sellado” que contiene un resultado que aún no está listo, pero que llegará en el futuro: o bien con la información esperada, o bien con un motivo por el que no se pudo obtener.

Toda Promesa pasa por tres estados posibles, y solo puede transitar en una dirección: de pendiente a resuelta o rechazada, nunca al revés.

- pending (pendiente):
Este es el estado inicial de toda promesa, justo después de crearse. Significa que la operación asíncrona aún no ha terminado, ni con éxito ni con error. El “sobre” sigue sellado, y estamos esperando a que algo suceda.

- fulfilled (cumplida o resuelta):
Este estado indica que la operación asíncrona se completó con éxito. El “sobre” se abre y revela el valor esperado (por ejemplo, los datos de un usuario, una lista de personajes, etc.). En este momento, se ejecutan las funciones asociadas con .then() para manejar ese resultado.

- rejected (rechazada):
Este estado ocurre cuando la operación asíncrona falla por algún motivo (por ejemplo, no hay conexión a internet, el servidor responde con un error, o los datos son inválidos). En lugar del resultado esperado, la promesa contiene un objeto de error que explica qué salió mal. En este caso, se ejecutan las funciones asociadas con .catch() para manejar el problema.

Una vez que una promesa pasa de pending a fulfilled o rejected, su estado ya no cambia nunca más: es inmutable. Esta característica garantiza que el resultado de una operación asíncrona sea predecible y que no se puedan generar efectos secundarios inesperados. Las promesas surgieron para resolver los problemas del Callback Hell y ofrecer una forma más clara, legible y encadenable de trabajar con código asíncrono.

**4.2** Las Promesas resuelven el problema del "Callback Hell" al permitir que las operaciones asíncronas se encadenen de forma secuencial y plana, en lugar de anidarse una dentro de otra. En lugar de meter una función dentro de otra dentro de otra (creando la famosa “pirámide de la perdición”), las promesas usan una sintaxis lineal con métodos como .then(), .catch() y .finally(), lo que hace el código más legible, modular y fácil de mantener.

El método .then() se usa para definir qué hacer cuando una promesa se cumple (fulfilled). Puedes encadenar varios .then() uno tras otro, y cada uno recibe el resultado del anterior, lo que permite transformar o procesar datos paso a paso sin anidamiento. Además, si desde un .then() devuelves otra promesa, el siguiente .then() esperará a que esa nueva promesa se resuelva, manteniendo el flujo ordenado.

El método .catch() captura cualquier error que ocurra en cualquier parte de la cadena de promesas: ya sea que la promesa original sea rechazada (rejected) o que se lance un error dentro de un .then(). Esto centraliza el manejo de errores en un solo lugar, en lugar de tener que manejar errores en cada callback individual, como ocurría antes.

Por último, .finally() se ejecuta siempre, sin importar si la promesa se cumplió o fue rechazada. Es ideal para tareas de limpieza, como ocultar un indicador de carga o cerrar una conexión, porque se ejecuta al final del flujo, independientemente del resultado.

En conjunto, estos métodos transforman lo que antes era una pirámide caótica de callbacks en una secuencia clara y horizontal de pasos, donde el éxito, el error y la limpieza se manejan de forma estructurada, predecible y sin repetición innecesaria. Así, las promesas no solo evitan el Callback Hell, sino que también hacen que el código asíncrono se parezca más al código sincrónico en su lógica y legibilidad.

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**

**5.1** Las palabras clave async y await son una sintaxis moderna en JavaScript que permite escribir código asíncrono como si fuera sincrónico, haciendo que sea más fácil de leer, escribir y mantener.

La palabra async se coloca antes de una función y automáticamente la convierte en una función asíncrona, lo que significa que siempre devuelve una Promesa. Dentro de esa función, la palabra await se usa delante de una operación que devuelve una Promesa (como una llamada a una API), y pausa la ejecución de la función hasta que esa Promesa se resuelva o se rechace. Una vez resuelta, await devuelve directamente el valor resultante (sin necesidad de usar .then()).

Este enfoque viene a mejorar la legibilidad y la estructura del código en comparación con el uso encadenado de .then() y .catch(). Aunque las Promesas ya resolvieron el Callback Hell, encadenar múltiples .then() aún puede volverse difícil de seguir, especialmente al mezclar lógica condicional, bucles o manejo de errores. Con async/await, el flujo del código se vuelve secuencial y lineal, como en el código sincrónico tradicional, lo que reduce la complejidad cognitiva.

Además, el manejo de errores se simplifica: en lugar de usar .catch(), puedes usar un bloque try...catch estándar, el mismo que se usa en código sincrónico. Esto unifica la forma en que se manejan los errores en todo el lenguaje, evitando tener que recordar dos sistemas distintos (uno para código normal y otro para código asíncrono).

En resumen, async/await no resuelve un problema nuevo, sino que refina la experiencia de trabajar con Promesas, eliminando el ruido sintáctico de los encadenamientos y permitiendo que el código asíncrono se lea de forma natural, paso a paso, como si nada estuviera esperando en segundo plano.

**5.2** Decir que async/await es “azúcar sintáctico” sobre las Promesas significa que, en el fondo, no es algo nuevo ni diferente: sigue usando exactamente las mismas Promesas que ya existían en JavaScript. Lo único que hace async/await es envolver esa lógica en una forma más dulce, más fácil de leer y escribir —como si le pusieras azúcar a un medicamento para que sepa mejor, aunque el medicamento siga siendo el mismo.

Imagina que tienes que armar un mueble. Con las Promesas y .then(), es como seguir instrucciones escritas en una sola oración larga y enredada:

“Atornilla la pata, luego, cuando termines, coloca la tabla, y cuando eso esté listo, aprieta los tornillos laterales…” 

Con async/await, es como tener las mismas instrucciones, pero ahora escritas paso a paso, en orden, como en una receta normal:

Atornilla la pata.
Coloca la tabla.
Aprieta los tornillos laterales.
El resultado final es el mismo mueble (o en código, el mismo comportamiento asíncrono), pero el proceso se siente más natural y menos confuso.

Por eso se dice que es “azúcar sintáctico”: no cambia cómo funciona JavaScript por dentro, pero hace que escribir y entender código asíncrono sea mucho más cómodo, usando una estructura que ya conoces (como try...catch y un flujo secuencial), en lugar de encadenar funciones con .then() y .catch().


**5.3**  *Profe no puedo observar el punto 4.3 del taller por ende voy a realizar un ejemplo  con lo investigado, si se necesita realizar algun cambio quedo atento y lo realizaré de ser necesario*

El ejemplo simula una llamada a una API (como la de Rick and Morty) para obtener un personaje.

Ejemplo con Promesas (.then() / .catch())

fetch('https://rickandmortyapi.com/api/character/1')
  .then(response => {
    if (!response.ok) {
      throw new Error('Error en la red');
    }
    return response.json();
  })
  .then(data => {
    console.log('Personaje encontrado:', data.name);
  })
  .catch(error => {
    console.error('No se pudo cargar el personaje:', error.message);
  });


  Mismo ejemplo reescrito con async/await y try...catch

  async function obtenerPersonaje() {
  try {
    const response = await fetch('https://rickandmortyapi.com/api/character/1');
    if (!response.ok) {
      throw new Error('Error en la red');
    }
    const data = await response.json();
    console.log('Personaje encontrado:', data.name);
  } catch (error) {
    console.error('No se pudo cargar el personaje:', error.message);
  }
}

obtenerPersonaje();

 ¿Qué cambia?

Legibilidad: El código con async/await se lee de forma secuencial, como si fuera sincrónico.

Manejo de errores: En lugar de un .catch() al final, usamos un bloque try...catch estándar, familiar para cualquier programador.

Flujo lógico: Las operaciones ocurren en orden, sin encadenamientos, lo que facilita depurar, añadir condiciones o bucles si fuera necesario.

