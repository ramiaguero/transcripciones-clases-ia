# Clase 4: Flujo ordenado de trabajo y GitHub como punto de guardado

- **Fecha:** jueves 10 de septiembre de 2026
- **Contenido:** resumen y transcripción de la exposición
- **Fuente:** notas automáticas de Gemini en Google Meet


---

## Resumen

Clase sobre inteligencia artificial con enfoque en flujos ordenados y control de versiones.

**Introduccion y riesgos iniciales**
Presentacion de la serie sobre inteligencia artificial y exposicion del problema de trabajar sin red de seguridad.

**Circuitos y control de versiones**
Explicacion del uso de GitHub como punto de guardado y establecimiento de niveles de exposicion en entornos.

**Pruebas y produccion final**
Definicion de requisitos de prueba y supervision humana para el despliegue en produccion.

## La clase

### 00:00:04

Pedir que apag el micro. Ahora vamos a arrancar. Voy a prender las luces en realidad primero. Es cosa importante nada. No tengo un setup como para grabar yo. Bueno, vamos a comenzar. Sí. lo mejor que tenemos. Bueno, bueno, chicos, bienvenidos. Mi nombre es Ramiro Cerrato, Agüero Cerrato.

### 00:01:30

Soy ingeniero de datos, ingeniero de OBS. Eh, me dedico principalmente todo lo que es infraestructura y algo que he tomado en los últimos años y sería dos tr años es una pasión por la inteligencia artificial. Eh, todo mi tiempo fuera ya de lo laboral me dedico a eso. Y la idea de esta serie de clases que estamos teniendo es que pueda acercarles un poco a ustedes herramientas, buenas prácticas, un poco tutoriales eh y guías en general para que ustedes puedan desarrollar eh tanto productos eh como apalancarse el inteligencia artificial para

### 00:02:10

gestionar su día a día, sus negocios. Este, tenemos con la clase cuatro. Eh, hoy vamos a conectar algo que hasta ahora habíamos visto bastante por separado. Este, así que pago cámara, nos concentramos en la en la pantalla, chicos. Por un lado tenemos la inteligencia artificial que nos arma las aplicaciones. Por otro lado tenemos GitHub. Sí, GitHub eh es donde guardamos los proyectos y después tenemos, por ejemplo, eh Netlify eh que es donde la aplicación queda publicada y lo usa la gente.

### 00:02:48

No voy a profundizar mucho porque esto ya lo hemos hablado otras clases. El problema es que si nosotros solamente aprendemos a decirle a la inteligencia artificial. Haceme esto y después publicamos lo que salió. Estamos trabajando sin red. Eh, puede andar perfecto o puede tocar algo que ya funcionaba, eh, borrar una configuración, romper el acceso al portal o publicar una clave que nunca eh nunca jamás debemos publicar claves como vimos.

### 00:03:20

No hace falta saber programar para evitar eso, pero sí hace falta entender el orden del trabajo. Nosotros compensamos nuestra falta de experiencia con la de en programación eh trabajando de forma ordenada y responsable. Sí. Este acá, por ejemplo, voy a dejar un un flujo clásico de trabajo. Sí, es lo que acabamos de explicar. Inspeccionamos, hacemos un cambio, lo probamos, lo guardamos y ahí recién lo publicamos.

### 00:03:52

Fíjense que publicar eh está último, pero parece obvio, pero cuando uno trabaja con inteligencia artificial es muy fácil saltearse todo lo del medio porque la ahí hace las cosas rápido y además las explica con mucha seguridad. Entonces, la promesa de hoy es concreta, que ustedes puedan trabajar sobre una aplicación real con cloud, Gémini, Codex, GPT, eh, sin estar rezando para que no rompa lo que ya tenían. Sí, por eso es importante lo que estoy comentando de ser ordenados a la hora de trabajar.

### 00:04:26

Este, vamos a a ver un poco lo que es el circuito completo. Este, perdón, me pasé una diapositiva. Vamos a ir parte por parte. Inspeccionar, sí, la inteligencia artificial. Eh, hay que mirar la idea tiene que mirar qué hay, cómo está organizada la aplicación y cómo se prueba. Sí, no se cambia nada porque lo primero que tenemos que hacer, y reitero el punto uno porque es muy importante, es que la IA analice todo el contexto, la información que leímos nosotros, este, eh, cómo está ya, eh,

### 00:05:08

configurada la aplicación y cómo se prueba. Si de reitero, esto es cuando ya hicimos algo y estamos tratando de hacerle este cambios, agregarle features, es decir, agregarle funciones a nuestra aplicación. Em, lo segundo tras inspeccionar es el cambio, ¿sí? Pero una cosa concreta, eh, no es ponerle mejorame toda mi plataforma, mejorame todo mi portal, mejorame mi checkout, eh, es con cosas puntuales y específicas.

### 00:05:39

Por ejemplo, agrega una tarjeta para la clase cuatro, eh, usando el mismo diseño de las clases anteriores. Agrégame un video en el módulo tres, acá está el link. ¿Me entienden? pequeños cambios, pequeñas mejoras o correcciones de errores, pero nunca aún hacer todo y no siendo específico. Tercero, sí, probar. Y probar no es preguntarle funciona, porque obviamente les va a decir que sí.

### 00:06:06

Tienen que recordar que la IA al día de hoy de la fecha 10 de del 9 del 26, hoy la IA sigue teniendo la pésima costumbre de querer caerte bien. Sí, esto tienen que entenderlo. Entonces, vos por ahí vas a preguntar algo muy así no más y te va a querer dar la razón o va a perfirar las cosas de esa manera. Probar sí es pedir evidencia que abrió, qué botón apretó, qué usuario pudo entrar, cuál quedó bloqueado, apareció algún error.

### 00:06:34

Sí, tenemos que ser claros. Cuarto, guardar. Acá es donde entra GitHub como punto de regreso, ¿entienden? Si mañana algo sale mal, podemos entender qué cambió y volver a una versión conocida. Básicamente es la función principal de de GitHub, como vimos anteriormente en otras clases. Nos permite mantener versiones, es decir, un estado de nuestra aplicación eh antes de agregarle o quitarle algo.

### 00:07:03

Entonces, si nosotros rompemos algo, podemos volver a la versión anterior y nuestra aplicación sigue funcionando sin problemas. Quinto, publicar. Recién cuando todo lo anterior estuvieron, publicamos, no hay mucho más que explicar. publicas. Lo principal son los otros pasos que te permiten publicar. No se mareen de nuevo, como siempre digo, con términos que no les quede claro feature pon les va a ir quedando con la práctica, no se preocupen.

### 00:07:29

Eh, esto es muy parecido a trabajar con un documento importante. Lo lees, después cambias una parte, revisas el resultado, lo guardas, después lo editas, pero siempre que una versión anterior. Sí. Si vos vas a hacer un currículum, por ejemplo, eh editas el currículum y después lo lo borras o lo perdés y no te queda nada, está hasta las manos tienes que hacerlo de cero.

### 00:07:55

Entonces vas a lo que había quedado guardado y volvés a trabajar sobre lo que ya tenías o usando lo que ya te resultaba. La diferencia es que una aplicación tiene muchas cosas conectadas y es por eso que voy a recalcar siempre que tenemos que trabajar de forma ordenada. No tengan miedo de llevar ideas de organización a la inteligencia artificial. Yo considero de hecho, que eso es brillante. Si usted dice,"M, pero podría trabajar de esta manera. Eh,

### 00:08:24

primero hagamos esto. Eh, me gustaría que guardes un archivo con la información de todo lo que hicimos hoy para llevar una bitácora de las cosas que hacemos a diario. Un ejemplo básico, una buena práctica y lo llevan a cabo. Sí. Bien. Em, antes de seguir, aclaremos GitHub, eh, pero no vamos a convertir esto en introducción en la programación, así que vamos a ir eh en alto nivel.

### 00:08:53

GitHub es eh el lugar donde guardamos el proyecto y su historial, como mencioné antes. No es la aplicación funcionando, tampoco es Nedlify, es más parecido al archivo maestro del proyecto que tiene todos los puntos de guardado. Cuando entramos a un repositorio van a ver eh eh un botón grande que dice code, ¿sí? Code. Y si ahí elegimos https, em, GHub nos da una dirección para copiar.

### 00:09:27

Sí. ¿Qué hacemos con esa dirección? Y esto igual lo estoy diciendo por encima, pero les voy a mandar un PDF con capturas de pantalla para que lo puedan hacer paso a paso. Copian esa dirección y se la dan al arnés que estemos usando. Reitero, arnés es codex, es antigravity, es cloud code, es un una aplicación mediante la cual accedemos al chat desde la computadora, que como explica antes es la manera de trabajar.

### 00:09:53

Nosotros simplemente le damos la dirección a que copiamos de GitHub del repositorio a nuestro agente, a nuestro arnés y ahí plano el repositorio y podemos trabajar sobre eso. Sí. Este, disculpen, acá me quedó colgado esto. Em, cuando yo hablo de clonar, sí, que nos clonamos un repositorio, es que el repositorio siempre va a estar ahí arriba, pero nosotros nos traemos una copia trabajada en la computadora.

### 00:10:24

Eh, nos trae la carpeta con los archivos, nos trae eh un historial de cambios y nos trae eh el origen, es decir, la URL básicamente del repositorio. Em, básicamente no tienen que aprenderse ningún comando y todo esto que les dije, la IA lo sabe hacer y lo hace perfecto, simplemente quería mencionarlo. Ahora vamos a hablar sobre cómo la IA trabaja mejor cuando le damos un camino. Sí. Eh, como dije antes, el valor no está en hacer arreglar toda la aplicación, mejorar toda la aplicación, no está en hace cambios, es controlar un orden.

### 00:11:01

Sí, vamos con pueden pensarlo como hábitos. Creo que es es una buena manera de pensarlo. Imagínense que son hábitos a la hora de trabajar con inteligencia artificial. De hecho, voy a guardarme ese título para más adelante. Inspeccionar. Yo no le digo, eh, agregame esta clase nueva y publicala. Sí, ese pedido mezcla entender, modificar, probar y publicar en una sola oración.

### 00:11:29

Y hablamos de que tenemos que ser específicos y trabajar en orden. Si la IA entendió mal el proyecto, nos enteramos cuando ya vemos el proyecto con los cambios y las cosas que no queríamos e no queríamos observar. Sí. Después tenemos el cambio, ¿sí? Em eh le decimos antes de modificar le el RMI, revisar la estructura, decime cómo se ejecuta la aplicación, qué archivos tocaría.

### 00:11:58

Yeah. ¿Cómo probarías el cambio? No cambies nada todavía. ¿Entienden? Eso es último. Es importante. No cambies nada todavía. La inteligencia artificial nos devuelve una lectura del proyecto. Nos puede decir, eh, por ejemplo, la portada está en este archivo, las clases se cargan en este otro, eh el acceso lo controla una función y para probarlo necesito abrir la aplicación localmente.

### 00:12:30

Nosotros eh no tenemos que revisar cada línea de código, tenemos que ver si la aplicación coincide con el producto que conocemos. Si le pedí agregar una clase y me dice que va a cambiar el sistema de autenticación, ya sé que se fue de tema. Sí. Este, si dice que necesito una decisión sobre el título o el enlace del material, eh, me la pregunta antes de inventarla. Este paso cuesta un minuto y o menos y evita una cantidad enorme de arreglos arreglos eh posteriores, digamos.

### 00:13:12

O sea, estar debugueando es la palabra que usamos en el rublo. Este, después viene el alcance. Sí, supongamos que nuestro Classroom, por ejemplo, sí, el objetivo de hoy puede ser agregar la clase cuatro al portal. con Classroom. Me refiero a la al portal que usé en la clase dos para mostrarles un ejemplo, eh, donde simplemente mostraba que vimos la clase uno, un portal de clases clásico que usamos de ejemplo.

### 00:13:45

Supongamos que queremos eh que el objetivo de hoy puede ser agregar la clase cuatro al portal con una tarjeta nueva, un enlace al material y el mismo diseño de las demás clases. Eso eh es claro. Cuando termina yo puedo mirar el aula y responder sí o no. Aparece la clase cuatro, el enlace abre, se ve como las demás tarjetas. Em, ahora, ¿qué queda afuera de este cambio?

### 00:14:12

el login, los permisos, el checkout, la configuración de Nelify y un rediseño completo. O sea, estamos pidiendo algo puntual, ¿no? Porque estas cosas eh no se puedan mejorar, se pueden mejorar en otro cambio, como reitero, es ir de manera granular. Em, el problema de pedir 10 cosas juntas, que si bien podés, es que cuando algo falla no sabes cuál de las 10 cosas eh fue el problema y la empieza a arreglar síntomas, eh hace otro cambio, hace otro eh y terminás en ese lugar horrible donde ya no importa lo que

### 00:14:50

toques, eh, algo se rompe. Disculpen ahí la la las diapositivas. Estaba atrasado. Estamos acá en realidad. Eh, ahí está. Sí, disculpen, tengo automatizada la diapositiva y puede fallar. Este, bueno, entonces recapitulando, un objetivo, límites claros y una forma concreta de verificarlo.

### 00:15:20

Sí, acá nosotros seguimos tomando las decisiones de producto. Eh, la IA decide detalles técnicos reversibles, pero no inventa que quiere decir nuestra clase ni cambia partes críticas porque le pareció mejor. Eso es una muy mala tendencia al día de hoy de la inteligencia artificial. Y es que al vos ser muy general se toman demasiadas libertades. Em, otra cosa muy muy importante, que funcione en tu PC, en tu computador, en tu notebook, no significa que ya está.

### 00:15:55

Sí, quiero separar tres lugares porque suelen mezclarse. Sí. Eh, local, sí van a escuchar mucho decir local. Es la copia que corre en nuestra computadora. Ahí la IA puede hacer cambios, abrir la aplicación y probarla. La web pública no se toca. Preview, sí. Eh, es una publicación de prueba. Sí. Preview, staging, testeo.

### 00:16:24

Eh, Nelify, por ejemplo, nos puede dar la UR, una URL separada para ver eh el cambio funcionando como sitio real, pero sin reemplazar todavía la versión que usan eh nuestros alumnos o nuestros clientes. Y producción. Em, sería la la dirección pública, la la lo que vos escribís acá arriba en el navegador que te lleva directamente al portal, es lo que ya está circulando. Acuérdense, producción, ¿sí?

### 00:16:52

Porque lo vamos a usar mucho. Salir a producción es el término. Producción es lo que nuestros usuarios, clientes, alumnos están en contacto desde su navegador. Sí, es la versión productiva de nuestra aplicación. Entonces, eh si la IA abre la aplicación local y dice,"Listo, funciona." No significa que ya esté publicada. Y si crea una preview tampoco significa que cambió producción.

### 00:17:16

Sí, son etapas distintas. Eh, esto es buenísimo igual porque nos permite, por ejemplo, revisar sin apuro. Podemos abrir la preview desde el celular, probar el login, mandársela a alguien, algún amigo, alguien que algún socio o algún conocido como para que la pruebe y recién ahí después decidimos si la convertimos en una versión pública. No son tres configuraciones que tengan que memorizar, son tres niveles de exposición.

### 00:17:44

Sí, piensa en lo local y después tenés preview. test, desarrollo, etcétera. Y después tenés producción. Sí, es muy normal que puedan trabajar con local y producción al más al principio, porque tampoco es tan drástico. Si bien yo le explico las mejores prácticas, en algunos lados podemos soltar un poquito la la dureza con la que estamos definiendo las etapas de trabajo.

### 00:18:13

En este caso, por ejemplo, preview se la pueden saltear si están trabajando sobre algo relativamente sencillo. Con que vean que el cambio funciona en su local, eh, y es algo básico, no es necesario llevarlo una versión intermedia. Todo esto lo vamos a profundizar y vamos a hacer ejemplos en un momento, pero es importante que se anoten los principios. Ahora, un comit, ¿qué es un comit?

### 00:18:43

Un commit es un punto de guardado. Sí. Otra palabra que es importante que revisemos, que memoricemos de esas que le digo que tomen nota, bueno, noten lo que es un comit porque es del día a día, es poco, de hora a hora, de minuto a minuto van a estar trabajando con commits. Eh, un comit es un punto de guardado. Sí, hablamos de que hay versiones en el repositorio.

### 00:19:10

Bueno, un comit es un punto guardado. Dice, ¿qué cambió? ¿Cuándo? ¿Y por qué cambió? Si algo sale mal, no dependemos de hacer memoria. Tenemos los commits, ¿sí? Acá o bueno, discúlpenme que un poco cortado, pero acá, por ejemplo, podemos ver un repositorio. Sí. Y acá, ¿qué tenemos?

### 00:19:26

En el historial de commits, ¿sí? Hay una opción que dice commits. Podemos ver en, por ejemplo, en el prompt que les armé yo para que usen en el repositorio, así que pueden ir y verlo. Hay dos commits donde yo hice el el la primera publicación y después le hice un ajuste y si yo abro el commit puedo ver exactamente qué es lo que modifiqué. Sí. Y puedo volver a un commit.

### 00:19:50

Sí. Si yo hice un cambio, no me gustó, es un commit. Entonces, ¿qué puedo hacer? Volver al commit anterior a ese. Voy a usar mucho la palabra commit. Reitero de nuevo, no quiero ser pesado, pero es importante que memoricen. Es un punto de guardado. Sí, es entre cambio y cambio. Siempre hay un comit.

### 00:20:08

Cada vez que nosotros subimos un cambio, ¿sí? a a GitHub en nuestro local o en la página se hace un comit nuevo. Eh, después de hacer el cambio y probarlo, creamos, reitero, un punto de guardado. Acá ven que el repositorio, como dije, tiene dos cambios guardados. Cada uno tiene un mensaje, ¿sí? que se lo agregas vos cuando lo subís.

### 00:20:27

En realidad la guía lo va a hacer, así que ni se preocupen. Eh, y un identificadora con hash. Eh, eso es para él lo va a trabajar la pero bueno, para que entiendan qué es este numerito. Es como un identificador único que tiene cada com se usa para ciertas tareas que algún día podemos llegar a ver. Un buen mensaje sería, por ejemplo, en el ejemplo que hablamos antes de agregar una clase a nuestra plataforma educativa.

### 00:20:50

Agrégame la clase cuatro. Sí. Entonces, el comit, ¿sí? Una vez lo probemos en local funciona, lo subimos a nuestro repositorio, sería un tercer comit que diría eh agregamos la clase cuatro al aula. ¿Si? Entonces todos esos cambios que involucraban la modificación quedan registrados en un punto de guardado en un comit. E antes de crearlo sí le pedimos a la tres cosas siempre que revise el estado del proyecto, que nos resuma las diferencias y que nos diga qué pruebas ejecutó.

### 00:21:24

Sí, obviamente te va a decir pruebas que va a ir a lo fino a código y ahí vos le decís que no entendés código que te explique en alto nivel. Eh, y aprovecho para explicar alto nivel y bajo nivel. Alto nivel es como de la manera en la que nosotros, por ejemplo, tenemos las clases, yo no voy y explico líneas de código, eso es bajo nivel. Eh, siempre que la IA se le estemos pidiendo explicaciones y nos dé eh muchas referencias en código, le aclaramos que quiere que queremos que nos lo explique en alto nivel.

### 00:21:53

Sí, que no tenemos experiencia en codear. Este, le pedimos tres cosas, vuelvo atrás, antes de hacer el comit, le pedimos tres cosas, que revise el estado del proyecto, que resuma las diferencias y que diga qué pruebas ejecutó. Porque un comita, guardar todo lo que encuentres. Sí, porque, ¿qué pasa? Cuando sea un comit, todo lo que cambió en nuestros archivos locales, en nuestra en nuestro código, eh se puede llegar a subir en en una manqueada, como le decimos nosotros, se te escapa y se te sube todo y eso ensucia y hace más difícil entender el código.

### 00:22:30

Después nosotros solo subimos los cambios que hacemos y de nuevo, para que estén tranquilos, reitero, no hace falta prenderse comandos, ustedes pueden decirle,"Mostrame qué cambió. Si está limpio y las pruebas pasan, hace un comit. Sí, nosotros tenemos que indicar a la inteligencia artificial cuándo hacer un comit. Sí, voy a tratar de de de sintetizarlo con alguna analogía.

### 00:22:58

Nosotros pedimos, por ejemplo, y volvemos a al ejemplo de agregar la cuarta clase a nuestra plataforma. Nosotros le pedimos la IA, quiero agregar la cuarta clase a la plataforma. la IA y le pones haceme los cambios localmente y ejecutar las pruebas correspondientes. La IA va a hacer todo eso en tu local y te va a decir,"Está todo bien." Y ahí repasamos donde nosotros le pedimos las tres cosas que mencioné

### 00:23:20

anteriormente. Este, mostrarme que cambió, está limpio y si las pruebas pasan. Em, entonces una vez que nuestro local está bien, le decimos a la,"Okay, hace un comit con los cambios." Subí o tambén puede decirle,"Subí los cambios a GitHub, eh, pero yo quiero que les quede la palabra commit porque es importante. Subime los cambios, haceme un comit." Sí,

### 00:23:43

ahí eh es recién cuando nuestros cambios alcanzan el repositorio y eventualmente eh los subimos a producción. Ahora vamos a hablar e un poquito de las pruebas mínimas. Sí, que cuando decimos probar, hacer test, ¿de qué estamos hablando? Es lo mismo con todo. Estamos tratando de intentar demostrar qué falla. Sí, este, porque que sea eh bella nuestra página no quiere decir que que funcione, no quiere decir que esté protegido, que los botones funcionen, no quiere decir que está todo bien.

### 00:24:22

Sí. Entonces, esta en esta parte voy a ser un poquito hincapié. Eh, en nuestro caso tenemos contenido protegido, ¿sí? Porque queremos proteger nuestro producto. Entonces, hay que probar el camino positivo y los caminos negativos. Primero, un usuario autorizado puede entrar y usar el contenido. Bien, perfecto. Segundo, un usuario no autorizado queda fuera, pero ojo, puede estar correctamente identificado con Google, como le expliqué anteriormente, y aún así no tener permiso, porque si recordamos lo que vimos en clases anteriores, no es lo mismo identidad y no es lo mismo acceso.

### 00:25:05

Una cosa es registrarse y otra cosa es que la cuenta que está registrada tenga acceso. Tercero, pegar la URL del portal no evita el control. Sí. Si yo copio la dirección de una clase protegida y se la mando a otra persona, esa persona no debería recibir el contenido por conocer el enlace. Es como yo pago, me registro y cuando tengo la página a la que entro con el contenido, la copio, se la paso un amigo y la tiene también.

### 00:25:33

No, esa otra persona tiene que crearse un usuario, pagar, tener identidad y acceso. Cuarto, eh no hay secretos expuestos. Sí, como vimos antes, una API Key, que es, por ejemplo, una clave especial para brindar X servicio o conectarse con x aplicación, como por ejemplo que tu portal tenga un chat eh que esté empoderado por chat GPT, Gémin lo que sea. Chat GPT, Géminio, el proveedor que uses, te va a dar una clave, tanto una clave de esa, una contraseña, un token privado, no pueden estar escritos dentro del código.

### 00:26:08

Sí, dentro del HTML. Eh, ¿por qué? Porque el HTML que recibe el navegador eh es lo que el usuario ve en su navegador. Sí, el código. Sí. Si bien nuestro repositorio puede ser privado y lo podemos tener guardado, nosotros cuando inspeccionamos una página podemos ver el código HTML. Quinto, eh, el cambio nuevo funciona y lo anterior no se rompió.

### 00:26:38

agregamos la clase cuatro, pero también siguen abriendo la clase uno, la clase dos y la clase tres. El login, es decir, eh iniciar sesión sigue funcionando. El usuario que no tiene permiso sigue bloqueado. ¿Entienden? Cuando nosotros hacemos un cambio, tenemos que validar que todo lo que habíamos hecho, que ya funcionaba perfecto, nuestra página siga funcionando. Entonces, esta serie de pruebas que se realizan cuando ya estamos trabajando sobre algo creado, es importante que realicemos las pruebas para validar que lo que hicimos antes se mantenga funcionando igual o mejor e porque si estamos mejorando algo hay que ver que que de hecho haya funcionado.

### 00:27:22

Pero si yo agrego la clase cuatro, me remito a mi ejemplo, tengo que ver que la clase tres, la clase dos y la clase uno sigan funcionando perfecto. Okay. Este, entonces el quinto paso es el cambio no funciona y lo anterior no se rompió. Eh, esto último se llama prueba de regresión. Sí, todo tiene terminología en inglés, pero voy a ir tratando de de usar ambas.

### 00:27:48

Eh, el nombre es lo de menos. La idea es simple, no alcanza con que aparezca lo nuevo, lo viejo tiene que seguir funcionando. Y esto es una de las cosas más importantes de la clase de hoy, porque todos ustedes van a sacar una un producto, un portal que sea un plataforma educativa, puede ser eh con tutoriales, con instrucción, puede ser el producto que sea y si el producto es exitoso, que les deseo que así sea, van a querer en algún momento quizás agregarle algo, eh, y ahí es donde entra en acción todo lo que estamos viendo.

### 00:28:25

Gidhub, que mantiene el registro de los cambios y estas buenas prácticas a la hora de controlar que nuestras mejoras funcionen, tanto las mejoras o la o las eh features que agreguemos como lo que ya existía antes. Eso es fundamental. No podemos permitir que un arreglo o algo nuevo eh nos rompa otra cosa antes. Esto se prevé fácilmente, ¿no? Por eso probamos en local y validamos que todo siga funcionando como corresponde.

### 00:28:57

Eh, ¿hay algo más? Nunca. Y si bien es algo por pasé cosas sueltas que repito hasta elasgo, por más que la clase no sé específicamente de eso, pero lo voy a repetir en todas las clases algunas cosas. Nunca pongan datos reales de tarjetas, contraseñas o claves en un prompt para que la apruebe. ¿Okay? Eh, para prueba usamos usuario de prueba, pago simulado.

### 00:29:23

Sí. que por ejemplo, si están trabajando más adelante, están armando un checkout propio y lo están trabajando con Mercadopago, bueno, Mercadopago tiene funciones para que nosotros proveemos con pagos simulados. Eso lo vamos a ver cuando trabajemos con proveedores de pago en detalle, ¿no? Pero lo que quiero decir es que siempre en el mundo del desarrollo de de crear aplicaciones para lo que sea, siempre están disponibles las herramientas necesarias para que probemos sin datos reales.

### 00:29:53

Sí. Este, lo secreto siempre queda fuera del código y siempre queda fuera de laers conversación. Okay. Si la inteligencia artificial nos dice,"Todo funciona, pero no puede mostrar qué probó, eso no es evidencia, es una opinión generada. Esa es la premisa de lo que vimos hasta ahora. Bien, este, vamos a hablar de producción, ¿sí? un poquito, como había explicado anteriormente, producción sí es la última estación de todo nuestro desarrollo.

### 00:30:31

Eh, voy a hacer un poco hincapición el cambio local, ¿sí? Agrégame la clase cuatro, eh, pruebas, buscamos ver si lo podemos romper como un usuario. Sí, en realidad eso lo hace la IA, pero la IA busca busca eh encontrarle la vuelta para ver qué está roto, si es que hay algo. Sí. Después tenemos el preview, ¿sí? Que de nuevo reitero es opcional, es una buena práctica e pero es básicamente una URL temporal que no es la productiva y podemos pasársela a algún conocido para que la pruebe si gustamos, un amigo, una pareja, lo que sea.

### 00:31:07

Una vez tenemos todas estas pruebas, ¿sí? Eh, con los que estemos conformes, definimos si está o no aprobado. Y es ahí donde vamos a a pasar a producción. Sí, recordamos que es producción. Producción es el ambiente con el cual está en contacto nuestro cliente, nuestros alumnos. ¿Sí? Y bueno, hablamos eh de ir para atrás y que en inglés se dice rollback, es que podemos volver a un comito anterior donde todo funcionaba bien por si incluso después de nuestras pruebas notamos que algo que no tuvimos en cuenta eh quedó roto.

### 00:31:47

Bien. Este, reiteramos la secuencia segura, cambio local, pruebas, preview, revisión y producción. Okay. Este, vamos a hablar, por ejemplo, entre la preview producción, ¿sí? Recuerden, preview es una URL temporal, ¿sí? No es la que ve el cliente, es una que generamos para hacer pruebas. Em, entre la prueba y producción está esto que acá marco como una decisión, no es una decisión de la inteligencia artificial.

### 00:32:20

Podemos siempre pedirle opinión, pero nosotros mantenemos las decisiones porque la IA puede preparar la publicación y mostrarnos evidencia, pero nosotros decidimos si esa versión está probada para la gente. Sí, es importante. Es importante que con el potencial que nos da la inteligencia artificial no nos dejemos llevar por el barco y perdamos el timón, eh, porque si no no somos realmente conscientes ni estamos haciendo a conciencia lo que queremos publicar.

### 00:32:49

Si bien en instancias creativas a la hora de elegir el portal, el producto, podemos dialogar con la guía, a pedirle que no haga preguntas. Cuando estamos trabajando, pedimos que nos muestren, ¿sí?, todo lo que estuvimos viendo hoy y ahí nosotros decidimos esto, esto va, esto no va, esto lo subimos y hacemos un roll, más para atrás. Este, en general ese es el la serie de estaciones del desarrollo con las que vamos a estar trabajando nosotros.

### 00:33:18

Este, la clase hoy es muy pesada, así que no la voy a hacer muy larga, chicos. Eh, entonces, ¿qué cambió respecto a las primeras clases? La IA sigue haciendo el trabajo técnico. Nosotros nos no nos pusimos a programar como antes, como se hacía antes de la IA, pero dejamos de pedir resultados sueltos y empezamos a darle un proceso. Sí, yo les mostré mucho en las primeras clases como tomá el programa esto, tomen, jueguen, generen contenido.

### 00:33:49

Sí, pero ahora empezamos a a a aplicar un proceso, ¿sí? Porque el valor humano en esta y dejo un poco de de información, cómo lo ve el mundo, de hecho y cómo funciona. Eh, mucha gente preocupada porque la te va a sacar el trabajo, la esto, la otro. Nosotros tenemos una cualidad muy importante, ¿sí? que es una una cualidad, ¿no?, una habilidad muy importante que tenemos que cultivar y es saber trabajar con la IA.

### 00:34:19

Nosotros, como ya explicé antes, tenemos que darle un proceso porque la inteligencia artificial cuando le pedís algo, con la cantidad de información que tiene, con la cantidad de información con la que está entrenada, eh, hace de todo, ¿sí? Pero no hace exactamente lo que vos querés si vos no implementass un proceso, si no haces preguntas, si no estás constantemente preguntando vos mismo, eh, ¿y por qué este cambio?

### 00:34:46

Eh, ¿cómo funciona esto? Eh, nosotros tenemos que saber pilotearlo, no importa que año tras año, bueno, ya mes tras mes, semana tras semana, se vuelva más potente. Es como nosotros tenemos que mantener est habilidad de pilotear, de timonar, de timonear la inteligencia artificial y la forma más práctica de hacerlo es manteniendo procesos como los que estamos viendo el día de hoy. puede ser un poco aburrido, eh, pero es importantísimo que que quede eh un sistema de trabajo fijo que ustedes usan.

### 00:35:18

Además, eso le va a permitir que a medida que eh eh surjan nuevas herramientas, eh nuevas nuevos modelos de inteligencia artificial, eh al nosotros trabajar con nuestros procesos nos es fácil ver cómo un modelo nuevo funciona mejor que el otro. Por ejemplo, ahora salió Chat GPT6. Sí. Y si vos hacías las cosas eh al vuelo, sin proceso, sin nada, quizás no te des cuenta eh cómo mejoró en cuanto a la versión anterior que era la 5.6.

### 00:35:49

Pero manteniendo los procesos, reitero, los procesos, es como nosotros eh tenemos control sobre nuestro nuestro trabajo. Imagínense que Ustedes manejan un auto. Sí, la la es un auto que cada vez más rápido, cada vez dola mejor, cada vez frena mejor, pero vos al manejarlo y al ser consciente lo que haces, eh saber pilotearlo, cuando probes un auto diferente, vas a poder diferenciar y sacarle el máximo provecho, porque si no nos quedamos trabajando como cuando está chatt cu años en el pasado.

### 00:36:22

Y la idea es que ustedes vayan viendo como sus procesos, que es esto que vimos el día de hoy, son mejorados por la inteligencia artificial y cómo cada nuevo modelo, cada nueva herramienta, cada nuevo arnés nos brinda nuevas posibilidades. Entonces, vamos a cerrar repasando los pasos. Inspeccionar, ¿sí? Después acotar el cambio, probar el sí o no, crear un punto de regreso y publicar con evidencia.

### 00:36:52

Este este circuito sirve para agregar una clase, cambiar un precio, corregir una página, eh ampliar una aplicación que ya está completa. Lo que cambia es la cantidad de pruebas. El orden siempre va a ser el mismo. Sí, depende de lo que estamos haciendo, vamos a hacer más o menos pruebas. Si querés cambiar el color del título, no vas a hacer muchas pruebas, va a ver que el color haya cambiado, pero a ver que siempre vamos a remitiendo a lo mismo.

### 00:37:13

No importa lo que cambiemos, vemos que las funciones básicas siguen funcionando. Eso lo hace la I automáticamente, pero es importante siempre pedirlo. Obviamente igual cuando todo esto es más que nada al principio, porque una vez que vos eh armaste tu e tu manera de trabajar con la IA sí lo sí lo retiene y seguís y sigue trabajando de esa forma. De hecho, se me acaba de ocurrir, les voy a armar, sí, un archivo que ustedes van a darle a su modelo de inteligencia artificial que va a incluir todas estas buenas prácticas.

### 00:37:43

Entonces, todo lo que expliqué hoy, si bien tienen que entenderlo y saber cómo funciona, les va a quedar automatizado en su modelo. Así que eso si les pareció muy pensado, una buena noticia. Sin embargo, eso no significa que puedan dejar que el auto se maneje en automático. Yo les voy a dar eh ese archivo de texto, ¿sí? eh eh por un repositorio para que ustedes puedan trabajar de forma fácil y aplicar todo esto que hoy vimos sin tener que memorizar, haber entendido todo.

### 00:38:08

Pero como siempre, no tenemos que ser pasajeros de nuestro vehículo, muchachos. Tenemos que siempre mantenernos con nuestros procesos, mejorarlos, agregar cosas a nuestros procesos, seguro, pero siempre tenemos que estar en control. Este circuito sirve para todo, como ya vimos. Y y bueno, es fácil pasar el archivo para que la lo respete, pero aún así, como ya saben, la a veces alucina.

### 00:38:32

Si en un momento notan que algo no está no te está dando las pruebas, que como se la está dando antes, decís,"Ey, no me diste las pruebas." Porque no si lo dejamos como pasajero y en un momento no nos da las pruebas y subimos un cambio que se rompe, ¿qué pasa? ¿Quién nos salva? Entonces, por eso es importante que mantengamos y respetemos los procesos.

### 00:38:52

Em, reitero, como siempre, la idea no es que ustedes se conviertan en programadores. La idea es que puedan dirigir un proyecto técnico eh sin depender de de la suerte o de que qué también de casualidad les salga eh el pedido que le hicieron a la reitero, si mañana la es 10 veces más potente, este criterio sigue funcionando y eso es fundamental porque el día de mañana en en qué difícil que es calcular esto, pero de acá 4 meses, cinco, va a ser irreconocible el trabajo con inteligencia artificial.

### 00:39:28

a lo que es el día de hoy. Si ustedes aprenden a trabajar y se esfuerzan y mantienen estos procesos, los pulen, yo les garantizo que lo potenciados que van a estar todos en los próximos meses van a poder hacer cualquier cosa. Cualquier cosa en cu 5 se meses como mucho. Van a ser van a poder hacer cualquier cosa. Sin embargo, las bases son las bases.

### 00:39:52

Sí. Para manejar el auto se suben, se bajan cambios, se frena, se dobla. Sí. Y eso va a ser siempre igual, pero el auto ser mejor, dolar, cada ser más fácil, frenar, cada va a ser cada vez se va a frenar más fácil, va a acelerar más rápido, pero nosotros siempre vamos a saber manejar. Sí, eso es lo que tiene que quedar claro. Sí, Abraham, somos del futuro.
