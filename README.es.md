# Paquete de pruebas

**Un constructor de paquetes de pruebas de trabajos para oficios y equipos de servicios, local ante todo, sin cuenta, sin suscripción: paquetes escritos en español, inglés y francés, interfaz en 76 idiomas.**

**Herramienta en línea:** https://oviainc.github.io/proof-pack/

![Flujo de trabajo: registrar el trabajo, lista de control y referencias de fotos, paquete firmado a la salida](assets/workflow.svg)

![Vista previa de la herramienta: una página de paquete estilizada con sus líneas de control y su línea de conformidad](assets/preview.svg)

## Lo que construimos

Construimos esta herramienta para el vacío que todo oficio y todo equipo de servicios conoce bien: el trabajo está bien hecho, y meses después alguien pregunta qué se hizo exactamente, qué día, y si el cliente aceptó que estaba terminado. La memoria responde mal. Un paquete construido mientras se hace el trabajo responde en una página.

Con esta herramienta, podemos:

- Abrir con una **empresa ficticia de demostración**, Verano Studio, cuyos trabajos de demostración en inglés, francés y español llevan un aviso claramente indicado, para que las listas de control, las referencias de fotos, las notas y la conformidad ya tengan con qué trabajar; un clic borra la demostración para siempre y empieza de vacío
- Abrir un **registro de trabajo** para cada trabajo: nombre del cliente, título del trabajo, fecha del trabajo, una línea de dirección o lugar, un estado, y el idioma en el que se imprimirá el paquete
- Trabajar una **lista de control con fechas** en cada trabajo: cada elemento lleva un texto y una marca de hecho o no, marcar un elemento inscribe la fecha en que se comprobó, y desmarcarlo borra esa fecha, de modo que la lista muestra cuándo se terminó realmente cada paso, y no cuándo se escribió la lista
- Guardar **referencias de fotos** en el trabajo: un nombre de archivo y una nota breve por foto, de modo que el paquete apunte a la imagen exacta que prueba el paso
- Añadir **notas con fecha** a medida que avanza el trabajo: lo que se encontró, lo que cambió, lo que pidió el cliente, cada nota con su propia fecha
- Registrar la **conformidad del cliente** en el propio trabajo: el nombre del cliente y la fecha, recogidos cuando el cliente da su conformidad, e impresos como línea de cierre del paquete
- Registrar el **resultado de la conformidad** en el mismo registro: aceptado, aceptado con observaciones, o no aceptado, impreso en el paquete junto a la firma, para que un paquete firmado diga lo que el cliente aceptó de verdad, y no solo que firmó
- Guardar las **observaciones** en el trabajo: cada punto que el cliente acepta solo con una corrección aún por venir, una línea cada uno con la fecha antes de la cual debe levantarse, y un sello de levantada con su propia fecha cuando la corrección está hecha, impresas en el paquete entre las notas y la conformidad
- Leer las **observaciones abiertas por fecha de levantamiento** en una vista Observaciones por fecha de levantamiento: cada observación aún abierta agrupada como vencida, a levantar en los próximos 7 días, a levantar más tarde, o sin fecha de levantamiento, cada grupo con su parte de todas las observaciones abiertas, leída desde las fechas de levantamiento ya anotadas en el registro, para que la corrección ya vencida sea un número en la página, y no una sorpresa en una discusión posterior
- Leer los **trabajos por cliente** en una vista Trabajos por cliente: cada cliente agrupado con su número de trabajos y su parte de todos los trabajos, cuántos de sus paquetes están firmados, y cuántas observaciones siguen abiertas para él, leído desde el nombre del cliente ya anotado en cada trabajo, para que el cliente que aún espera una firma o una corrección sea un número en la página, y no un recuerdo; un trabajo sin cliente anotado figura en su propio grupo, nunca descartado en silencio
- Leer los **trabajos por estado** en una vista Trabajos por estado: cada trabajo agrupado como abierto, en curso, o completado, en ese orden de trabajo, cada grupo con su número de trabajos y su parte de todos los trabajos, cuántos de sus paquetes están firmados, y cuántas observaciones siguen abiertas en él, leído desde el estado ya anotado en cada trabajo, para que el estado del registro sea un número en la página, y no un recorrido por la lista de trabajos; un trabajo sin estado, o con un estado que el registro no reconoce, se lee como abierto, nunca descartado en silencio
- Leer los **paquetes por conformidad** de un vistazo: cada trabajo repartido entre aceptado, aceptado con observaciones, no aceptado, firmado sin resultado registrado, y aún sin firmar, con las observaciones aún abiertas contadas junto a las levantadas, para que los trabajos que aún esperan una firma o una corrección sigan visibles
- Leer la **completitud de un vistazo** en cada trabajo: elementos terminados y porcentaje, fotos en el registro, número de notas, y firmado o no, de modo que un paquete al que le falta su prueba se ve antes de salir
- **Imprimir un paquete limpio** por trabajo desde el navegador: nombre y contacto del negocio, cliente, trabajo, fecha y lugar, la lista de control con sus fechas, las referencias de fotos con sus notas, las notas con fecha, las observaciones con sus fechas de levantamiento previsto y de levantada, y la línea de conformidad con su resultado, todo en el idioma elegido en el registro del trabajo
- Guardar el **perfil del negocio** una sola vez, nombre y contacto, y verlo encabezar cada paquete
- Exportar o importar una **copia de seguridad JSON** de todo: el perfil del negocio y cada trabajo con su lista de control, sus referencias de fotos, sus notas, sus observaciones y su conformidad

## Para quién lo construimos

Oficios, instaladores, equipos de reparación y mantenimiento, equipos de limpieza, paisajistas y pequeños equipos de servicios que necesitan mostrar lo que se hizo en un trabajo y lograr que el cliente lo firme, en especial los equipos que trabajan con clientes en más de un idioma y están cansados de tener las pruebas repartidas entre carretes de fotos, hilos de mensajes y memoria.

## Idiomas, como debe ser

La interfaz lleva el conjunto completo de idiomas de OVIA: un **selector de 76 idiomas**, el inglés como fuente, los textos de interfaz en francés y español redactados a mano, y los otros 73 idiomas pasando por el mismo flujo de traducción que el sitio de OVIA. Cada trabajo lleva también **su propio idioma de paquete**: un cliente que recibe documentos en francés recibe un paquete en francés, aunque el equipo trabaje en inglés a diario. La interfaz y el texto del paquete, en cada uno de esos tres idiomas, están escritos en ese idioma, y no pasados por una traducción automática palabra por palabra.

## Cómo crece la ventaja

- **Sus registros se acumulan aquí.** Cada trabajo cerrado con un paquete firmado hace que la próxima disputa, la próxima pregunta de garantía o la próxima visita sea más fácil de responder. Ese historial estructurado que crece es un costo de cambio que ningún carrete de fotos puede igualar.
- **La profundidad de idiomas es el nicho.** Las herramientas globales suelen añadir idiomas como una fina capa de traducción. Escribimos el recorrido completo y el paquete impreso, en español, inglés y francés desde el principio, y la interfaz lleva 76 idiomas.
- **La conformidad vive en el registro.** Una línea de firma recogida al final del trabajo, en el mismo registro que la lista de control y las notas, une la prueba con el acuerdo. Las aplicaciones separadas nunca hacen ese enlace.
- **Las fechas de levantamiento se releen, no se recuerdan.** Las observaciones abiertas se agrupan según la fecha de levantamiento escrita en cada una, para que lo ya vencido y lo que vence esta semana se vea de un vistazo, en los mismos tres idiomas, antes de que el cliente tenga que pedirlo.
- **Los clientes se releen, no se recuerdan.** Los trabajos se agrupan según el cliente escrito en cada uno, con sus paquetes firmados y sus observaciones abiertas junto al conteo, para que quién sigue esperando, y qué, se vea de un vistazo, en los mismos tres idiomas, antes de que empiece el próximo trabajo para ese cliente.
- **El estado se relee, no se busca.** Los trabajos se agrupan según el estado escrito en cada uno, en el orden en que el trabajo lo atraviesa, con sus paquetes firmados y sus observaciones abiertas junto al conteo, para que lo que sigue abierto, lo que está en curso, y lo que está completado se vea de un vistazo, en los mismos tres idiomas, antes de que se reserve el próximo trabajo.
- **Una observación lleva sus fechas.** Cada observación queda en el trabajo con la fecha antes de la cual debe levantarse y la fecha en que se levantó, para que un paquete aceptado con observaciones diga exactamente lo que aún se debe y para cuándo, en lugar de dejarlo a una discusión posterior.
- **La completitud se ve antes de imprimir.** Un paquete que muestra sus propios huecos, un elemento sin marcar, una conformidad ausente, se termina en el sitio en lugar de discutirse después.
- **Se inserta en el ritmo de cierre del trabajo.** Abrir el registro, marcar la lista y hacer firmar el paquete no son tareas aisladas; son el ritmo de terminar un trabajo. Una herramienta que cabe en ese ritmo se queda.
- **Los clientes lo ven.** Cada paquete que firma un cliente vino de aquí, las contrapartes descubren la herramienta a través de los propios documentos.

## Local ante todo y privado

No hay cuenta ni servidor. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa. Nada se envía a ningún sitio. Exporte una copia de seguridad con regularidad e impórtela en otro dispositivo cuando lo necesite.

Las referencias de fotos son nombres de archivo y notas, solamente. Las fotos en sí nunca entran en la herramienta, nunca salen del dispositivo y nunca se suben a ningún sitio: quedan en el dispositivo o el almacenamiento del usuario, y el paquete simplemente las nombra para que la imagen correcta se encuentre en segundos.

## Cómo se usa

Abra la herramienta, añada el nombre y el contacto del negocio una sola vez, abra el primer registro de trabajo, trabaje la lista de control mientras se hace el trabajo, e imprima el paquete para que lo firme el cliente. Ningún paso de registro se interpone.

## La versión gestionada: Prove It on Paper

Paquete de pruebas es la puerta de entrada gratuita de **Prove It on Paper**, el sistema de OVIA para las pruebas de trabajos explotado como servicio gestionado. La herramienta muestra el ritmo a mano: registrar, comprobar, referenciar, anotar, firmar. Prove It on Paper es la mejora que hace girar ese mismo ritmo para el negocio, registros abiertos cuando se reservan los trabajos, listas de control y referencias de fotos reunidas mientras se hace el trabajo, y un paquete firmado archivado por cada trabajo, listo cuando un cliente, una aseguradora o una disputa pregunta qué se hizo y cuándo. La herramienta gratuita sigue siendo completa y local en cualquier caso; el sistema gestionado está simplemente ahí cuando el volumen de trabajos supera el tiempo disponible para construir paquetes a mano.

## Licencia

MIT, ver `LICENSE`.
