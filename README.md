# Galería de MarseSan

Galería personal para guardar, organizar y consultar mis dibujos (digitales y tradicionales) desde cualquier dispositivo, sin depender de una red social. Incluye búsqueda, categorías, comentarios de visitantes sin necesidad de registro y un modo administrador para subir y descargar obras.

🔗 [Ver proyecto en vivo](https://danisasantillan.github.io/galeria-de-marsesan/)
📂 [Ver código fuente](https://github.com/DanIsaSantillan/galeria-de-marsesan)

## Capturas

![Vista principal con búsqueda y categorías](Capturas/Captura1.PNG)
![Modal de un dibujo con descripción y comentarios](Capturas/Captura2.PNG)
![Panel de gestión de ilustraciones](Capturas/Captura3.PNG)
![Formulario para subir un nuevo dibujo](Capturas/Captura4.PNG)
![Modal de administrador y descarga](Capturas/Captura5.PNG)

## Por qué existe este proyecto

Los dibujos digitales se pierden al cambiar de dispositivo o borrar la app de dibujo, y los dibujos físicos se pierden junto con el cuaderno o la hoja. Quería un lugar propio, organizado y accesible desde cualquier dispositivo con solo tener el link, sin mezclar las imágenes con las fotos del celular y sin depender de una cuenta en una red social.

## Funcionalidades

**Galería pública:**
- **Categorías:** Digital y Tradicional, más categorías transversales: Bocetos/Conceptos y Comisiones (dibujos encargados por otras personas).
- **Búsqueda** por título o descripción, combinada con el filtro por categoría. En escritorio, los filtros viven en una barra lateral; en celular pasan a un menú superior.
- **Modal de detalle:** al hacer clic en un dibujo se ve completo, con su descripción, la fecha y un enlace opcional a la historia relacionada.
- **Comentarios de visitantes** sin necesidad de crear cuenta, pensados para quien reciba el link y quiera dejar su opinión.
- **Modal de comisiones:** en la categoría de comisiones, un botón explica cómo solicitar una y lleva al contacto por Discord.
- **Instalable como app** en el celular, con ícono propio.

**Modo administrador:**
- Se activa con un triple clic en la imagen de perfil. Muestra el botón de descarga de la imagen original y el acceso al panel de gestión.
- **Panel de gestión:** una segunda página donde se pueden subir, editar o eliminar dibujos. Cada cambio se publica directamente en el repositorio de GitHub, mediante su API y un token de acceso.

## Stack técnico

- HTML, Bootstrap, CSS y JavaScript
- **GitHub** como almacenamiento de imágenes (carpetas por categoría) y **GitHub API** para publicar desde el panel de administrador
- **`dibujos.json`** como base de datos de los metadatos de cada dibujo
- **Firebase Firestore** para los comentarios de visitantes (colección `comentarios`)
- **`manifest.json`** para poder instalar la página como app en el celular

JavaScript lee `dibujos.json`, genera automáticamente las tarjetas al cargar la página, y las ordena o filtra según la categoría y la búsqueda.

## Decisiones técnicas

**GitHub como almacenamiento de imágenes:** las carpetas de dibujos ya existían durante el desarrollo, así que en vez de montar un servicio externo hice que el panel de administrador guardara las imágenes directamente en el repositorio, por categoría. Es una solución simple y sin costo para un proyecto personal. Si el volumen de imágenes crece demasiado, planeo migrar a un servicio de almacenamiento pensado para imágenes.

**`dibujos.json` como base de datos de metadatos:** guarda título, fecha, categoría, descripción y ruta de cada imagen. Las tarjetas se generan a partir de este archivo, así que agregar un dibujo nuevo no requiere tocar el HTML.

**Acceso oculto al modo administrador:** se activa con un triple clic sobre la imagen de perfil. Un contador cuenta los clics dentro de una ventana de un segundo; si pasa más tiempo entre clics, el contador se reinicia y no pasa nada. Así el botón del panel no ensucia la interfaz pública. Es una función de interfaz y no de seguridad.

**Seguridad real en el token de GitHub:** el botón del panel solo aparece en modo administrador, pero la página puede abrirse escribiendo su dirección. Lo que impide que otra persona cambie la galería es que GitHub rechaza cualquier escritura sin un token con permisos sobre el repositorio. El token se guarda solo en el navegador donde lo ingreso.

**Reglas de seguridad para los comentarios:** cualquiera puede leer y crear comentarios sin cuenta, pero las reglas de Firestore validan lo que se crea (solo los campos esperados, con límites de longitud y la fecha puesta por el servidor) y no permiten modificar ni borrar. Para borrar un comentario, lo hago manualmente desde la consola de Firebase.

**Protección contra descargas:** la galería pública bloquea el clic derecho y el arrastre de las imágenes, y solo el modo administrador ofrece el botón de descarga.

**Panel de administrador como página aparte:** su HTML y JavaScript viven en su propia carpeta, separados de la galería pública, para mantener cada parte ordenada.

**Seguridad al mostrar datos:** el título, la descripción y los enlaces de cada dibujo, y también los comentarios, se escapan antes de insertarse en la página, para que ningún texto pueda romper la tarjeta ni ejecutar código.

## Retos que resolví

- **Guardar imágenes en GitHub desde el navegador:** hacer que el JavaScript del panel de administrador publicara los dibujos directamente en el repositorio fue lo más difícil del proyecto, porque implicaba usar la API de GitHub con autenticación por token por primera vez.
- **Token por navegador y con vencimiento:** el token se guarda en el navegador donde lo ingreso, así que en otro navegador o dispositivo hay que volver a ingresarlo, y además caduca con el tiempo. Hay que guardarlo de forma segura o generar uno nuevo cuando haga falta.
- **Lista de dibujos desactualizada:** al revisar el código descubrí un riesgo: el panel leía `dibujos.json` desde la página publicada, que puede tardar unos minutos en actualizarse. Si subía un dibujo y otro enseguida, el segundo guardado podía sobrescribir el primero con una lista incompleta. Lo resolví haciendo que el panel lea el archivo directamente desde el repositorio con la API de GitHub, que siempre está al día.
- **Evitar duplicados si falla un guardado:** si se cortaba la conexión a mitad de un guardado, un segundo intento podía registrar el dibujo dos veces. Ahora el panel guarda una copia de la lista antes de modificarla, y la restaura si el guardado falla.
- **Comentarios con reglas de seguridad:** comprobé que las reglas de Firestore no permitieran modificar ni borrar comentarios, y las reforcé para validar el contenido de cada comentario nuevo.
- **Botón "atrás" en el celular:** al abrir un dibujo y presionar "atrás", la página se cerraba por completo en lugar de cerrar solo el modal. Lo resolví con `history.pushState` y el evento `popstate`, para que el botón "atrás" cierre el modal.
- **Diseño visual:** quería evitar un fondo plano. Acomodé una imagen de fondo para la página y fondos propios para la barra superior y la barra lateral, de forma que se vieran bien juntos tanto en escritorio como en celular.
- **Convertirla en app instalable:** el código que me dio una IA no funcionó al primer intento. Tuve que ajustar el archivo `manifest.json` por prueba y error hasta que apareció el ícono con mi imagen de perfil en el celular.

## Limitaciones conocidas

- La protección contra descargas desalienta el guardado casual, pero no es seguridad real: las imágenes viven en un repositorio público de GitHub, y las capturas de pantalla no se pueden bloquear.
- El panel de administrador está pensado para una sola persona, y el modo administrador es solo de interfaz.
- Cualquiera puede comentar, así que es posible recibir comentarios no deseados. Las reglas limitan su tamaño y forma, y los borro manualmente.
- Al eliminar un dibujo desde el panel, su archivo de imagen sigue en el repositorio y hay que quitarlo a mano.
- Si subo una imagen con el mismo nombre que otra, la sobrescribe sin avisar.
- Si uso el panel en dos dispositivos a la vez, el último en guardar puede pisar los cambios del otro.
- Los cambios hechos desde el panel tardan unos minutos en verse en la página pública, porque GitHub Pages necesita publicarlos.
- El almacenamiento en GitHub tiene límites de tamaño, así que no escala a miles de imágenes.
