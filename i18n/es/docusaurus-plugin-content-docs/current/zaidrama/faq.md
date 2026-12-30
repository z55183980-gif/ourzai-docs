---
id: faq
title: Preguntas frecuentes de ZaiDrama
description: "Preguntas frecuentes sobre cuentas, producción con ClipOrder, repeticiones de toma, Lienzo creativo, audio y exportaciones en ZaiDrama."
sidebar_position: 5
update_docs: engine-b
---

# Preguntas frecuentes de ZaiDrama {#faq}

Respuestas a las preguntas más frecuentes sobre cuentas, producción, Lienzo creativo, audio y exportaciones en ZaiDrama. Si acabas de llegar, empieza por [Primeros pasos](./getting-started.md). Para ver detalles sobre la cuenta unificada y el saldo, consulta [Cuenta, saldo y soporte](../platform/account.md).

## ¿Qué límites conviene conocer antes de usar ZaiDrama? {#capability-boundaries}

- La generación multimedia se enruta a través de modelos gestionados por la plataforma; la velocidad, la disponibilidad y las políticas de contenido dependen del estado activo de cada modelo.
- Zai automatiza la mayor parte del análisis y la redacción, mientras deja en tus manos las decisiones creativas, la aprobación de recursos y las confirmaciones de gasto.
- Los modelos de vídeo varían en límites de imágenes de referencia, compatibilidad con fotograma final, duraciones, pistas de audio y resoluciones.
- Inicia sesión en la web o en las aplicaciones nativas: no necesitas claves de API de terceros.

## Cuentas, inicio de sesión y aplicaciones {#install-deploy-update}

### ¿Cómo empiezo? {#how-to-install}

Haz clic en **Empezar a crear** en la página principal, inicia sesión con tu cuenta unificada y escribe tu objetivo o adjunta una novela, un guion o imágenes de referencia en la página de inicio. Tu primer mensaje crea el proyecto y abre el espacio de trabajo. Crear un proyecto es gratis; el chat y la generación multimedia comparten un único saldo en USD de pago por uso.

Las aplicaciones nativas están disponibles para **macOS (Universal DMG)**, **Windows (64 bits / Microsoft Store)**, **iOS (App Store)** y **Android (APK)**, además de la aplicación web.

### ¿Cómo inicio sesión o restablezco mi contraseña? {#default-login}

- Inicia sesión con correo electrónico/nombre de usuario y contraseña, o mediante OAuth de terceros.
- Usa **¿Olvidaste tu contraseña?** en el cuadro de inicio de sesión para restablecerla mediante un código de verificación por correo.
- Cambia tu contraseña con la sesión iniciada desde **Perfil** en el menú de cuenta.
- Al entrar desde **Creative Studio** en ourzai.com, se reutiliza automáticamente tu sesión activa.

Nunca compartas contraseñas ni códigos de verificación en el chat.

### ¿Cómo veo los dispositivos activos o elimino mi cuenta? {#account-security}

Abre **Perfil → Dispositivos** para revisar y cerrar sesión en dispositivos individuales; la eliminación de la cuenta también se encuentra en **Perfil**.

### ¿Qué hago si una página no carga o falla una solicitud? {#page-request-failure}

Comprueba tu conexión y actualiza la página. Si falla un trabajo concreto, revisa el recibo de error en el chat o en la línea de tiempo de clips. Si el problema persiste, contacta con soporte desde **Ayuda y comentarios** incluyendo la hora exacta y capturas de pantalla.

### ¿Cómo se actualiza la plataforma? ¿Perderé mi trabajo? {#platform-updates}

Los paquetes web y de escritorio se actualizan automáticamente. Los trabajos de vídeo ya enviados se recuperan automáticamente tras los reinicios, y los resultados completados nunca se sobrescriben de forma silenciosa.

### ¿Dónde se guardan los proyectos y cómo puedo hacer copias de seguridad? {#where-is-data}

Los proyectos, recursos y resultados se almacenan en la nube. Descarga todo lo que quieras conservar a largo plazo: exporta un archivo ZIP completo del proyecto desde **Ajustes del proyecto**, o exporta MP4, subtítulos y paquetes editables de proyecto de Jianying desde cualquier `Cut`.

### ¿Qué pasa si se llena mi almacenamiento? {#storage-full}

Abre **Almacenamiento** en el menú de cuenta para revisar el uso por proyecto y utiliza **Limpiar historial** para eliminar versiones antiguas sin usar mientras conservas intactas las versiones seleccionadas actualmente.

## Trabajar con Zai {#setup-and-assistant}

### ¿Necesito configurar credenciales antes de empezar? {#required-credentials}

No. Solo necesitas una cuenta unificada de la plataforma: las capacidades de chat, imagen, vídeo y audio están alojadas por la propia plataforma.

### ¿Cómo le pido a Zai que inicie o continúe la producción? {#start-or-resume-assistant}

Díselo directamente a Zai en el chat del proyecto (por ejemplo, «inicia la producción» o «continúa con los clips restantes»). Zai comprueba el estado actual del proyecto y retoma el trabajo a partir de lo que falta, mostrando tarjetas de preguntas o confirmación cuando hace falta.

### ¿Zai gastará dinero sin preguntar? {#assistant-spending}

No por encima del alcance que hayas aprobado:

- Las ejecuciones de producción y las repeticiones dirigidas muestran primero un presupuesto en USD en tiempo real y solo reservan el gasto cuando lo apruebas;
- Las acciones que superan una autorización aprobada o desencadenan una generación grande o por lotes vuelven a pedir confirmación;
- El análisis de fuentes, la organización de recursos y la redacción inicial de los `ClipOrder` se ejecutan directamente sin tarjetas de confirmación multimedia;
- Sobrescribir trabajo editado manualmente siempre pide confirmación antes.

### ¿Puedo rodar primero solo una parte del proyecto? {#partial-production}

Sí. Pídele a Zai «genera solo las hojas de personaje», «rueda primero el episodio 1» o «rueda solo los dos primeros clips». Los presupuestos y la ejecución se mantienen estrictamente dentro de ese alcance.

### ¿Sabe Zai cuando edito cosas en el banco de trabajo? {#workbench-edits}

Sí. Las ediciones de recursos, los cambios en los `ClipOrder` y los cambios de versión de toma se registran en el estado del proyecto para que Zai trabaje a partir de tus cambios más recientes y pregunte antes de sobrescribir campos modificados manualmente.

### ¿Qué hago si Zai deja de responder o se agota el tiempo de espera? {#assistant-startup-failure}

Actualiza la página: la conexión se reanuda automáticamente sin perder el turno activo. Si el problema persiste, anota la hora y contacta con **Ayuda y comentarios**.

## Modelos y proveedores {#providers-models-api}

### ¿Qué modelos admite ZaiDrama y puedo elegirlos? {#supported-providers}

La plataforma programa los modelos según el caso de uso (texto a imagen, imagen a imagen, vídeo guiado por fotogramas y multirreferencia, narración, BGM, SFX/foley, etc.). Puedes elegir entre los candidatos activos en **Ajustes del proyecto** y en el panel del nodo del lienzo; el modelo de chat de Zai lo gestiona la plataforma. Consulta [Modelos y capacidades](./models.md).

### ¿Puedo conectar mis propios proveedores de modelos? {#custom-provider-setup}

No. ZaiDrama aloja el enrutamiento de modelos de forma centralizada y no admite proveedores personalizados.

- Para llamar a los modelos de la plataforma desde tu propio código, crea una clave de API en la consola de desarrollo (`https://api.ourzai.com/v1`); consulta la [Guía rápida de la API](../api/quickstart.md).
- Los tokens de acceso personal (`zdr-...`) creados en **Ajustes → Tokens de acceso** sirven para que herramientas externas o clientes MCP se conecten al propio ZaiDrama.

### ¿Qué debo hacer si falla una generación? {#auth-rate-limit-timeout}

Revisa el motivo del fallo en el recibo del chat o en la línea de tiempo de clips. Los errores transitorios de los servicios externos se reintentan automáticamente; si un clip sigue fallando, realiza una repetición dirigida de ese clip en lugar de volver a enviar todo el lote.

## Flujo de trabajo y producción {#project-workflow-and-tasks}

### ¿Necesito elegir primero un modo de narración, drama o anuncio? {#choose-mode-and-route}

No. Todo el trabajo de vídeo y series utiliza `ClipOrder` unificados, donde cada clip deduce o declara su ruta de ejecución (`frames`, `references` o `t2v`) y pueden mezclarse libremente dentro de un mismo episodio. Consulta [Flujo de trabajo creativo](./workflows.md).

### ¿Qué formatos de archivo fuente se admiten? {#supported-source-formats}

- Documentos: `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (≤ 50 MB cada uno, máximo 5 por mensaje);
- Imágenes: PNG, JPG, WebP (≤ 5 MB cada una, máximo 5 por mensaje);
- El texto largo pegado se contrae en una tarjeta de fuente y se guarda como archivo fuente del proyecto.

Los PDF escaneados necesitan pasar primero por OCR; los archivos `.doc` heredados deben convertirse a `.docx`.

### ¿Dónde puedo seguir el progreso de la producción? {#production-progress}

Sigue en tiempo real los clips en cola, en ejecución, listos y fallidos desde los recibos del chat y la línea de tiempo de clips del banco de trabajo.

### ¿Por qué se ha detenido la producción? {#stage-blocked}

Causas habituales:

- Hay una tarjeta de confirmación de presupuesto o una tarjeta de pregunta esperando encima del cuadro de chat;
- Un clip ha fallado una comprobación `Blocker` o una validación de especificaciones y requiere ajustes;
- Ha terminado el alcance de ejecución aprobado y Zai espera a que inicies el siguiente grupo de clips.

### ¿Cómo pauso, reanudo o cancelo una ejecución? {#task-states}

Pídele a Zai en el chat que pause, reanude o cancele. Reanudar continúa las tareas inacabadas sin cobrarlas dos veces; cancelar detiene solo las tareas no enviadas y libera sus reservas manteniendo los resultados ya finalizados.

### ¿Cómo repito solo un clip? {#reshoot-segment}

Indícale a Zai qué clip quieres cambiar y cómo, o haz clic en **Rehacer** en ese clip. Tras confirmar el presupuesto, solo se regenera ese clip como una nueva versión de toma.

### ¿Cómo evito que se reemplace una versión que me gusta? {#pin-version}

Selecciona la toma preferida en el selector de versiones. Las versiones seleccionadas están protegidas por un número de secuencia monótono para que los trabajos antiguos aún en curso nunca sobrescriban tu elección, y las tomas anteriores siguen disponibles.

## Visuales, vídeo y audio {#visuals-video-audio}

### ¿Cómo mejoro la coherencia de los personajes? {#character-consistency}

Confirma la hoja de personaje principal antes de lanzar los clips de vídeo y reutiliza recursos entre proyectos mediante la biblioteca de recursos global. Al actualizar una hoja, los clips afectados se marcan como desactualizados mediante hash de contenido sin sobrescribirse silenciosamente.

### ¿Cómo gestiono los cambios de vestuario de un personaje? {#character-looks}

Registra cada vestuario como un recurso de personaje independiente bajo el mismo `group` que el aspecto principal, y haz referencia explícita a su `@[key]` en el prompt del `ClipOrder` para mantener la identidad facial coherente entre distintos vestuarios.

### ¿Cómo mantengo la continuidad visual entre clips contiguos? {#shot-continuity}

Reutiliza recursos compartidos de personaje, ubicación y atrezo con iluminación y vestuario coherentes; para transiciones fluidas, pasa el fotograma final del clip anterior como fotograma inicial del siguiente clip.

### ¿Cómo funcionan los fotogramas inicial y final? {#first-and-last-frame}

Tanto los `ClipOrder` (ruta `frames`) como los nodos de vídeo del Lienzo creativo admiten fotograma inicial y fotograma final opcional siempre que el modelo seleccionado admita entrada de fotograma final.

### ¿Por qué han aparecido personas en una hoja de ubicación? {#people-in-scene-images}

Los modelos de imagen a veces ignoran las instrucciones de «sin personas». Regenera el recurso de ubicación o usa la herramienta de edición con máscara del lienzo para eliminar las figuras no deseadas.

### ¿Qué funciones de audio y voz en off se admiten? {#voice-over-support}

- **Diálogo**: Generado directamente por los modelos de vídeo con capacidad de audio.
- **Narración**: Elige doblaje de posproducción o voz en off TTS integrada (con controles de voz y velocidad) en **Ajustes del proyecto**.
- **BGM / SFX / Foley / Canciones**: Genera música de fondo, efectos de sonido, foley y canciones con letra directamente en el chat o en el lienzo, y mézclalos con atenuación automática (*auto-ducking*) en la línea de tiempo multipista de `Cut`.

### ¿Puedo personalizar los subtítulos y su alineación? {#subtitle-style}

Sí. Configura la fuente, el tamaño, el color y la posición en **Ajustes del proyecto → Estilo de subtítulos**, con alineación temporal de subtítulos basada en ASR incluida en las exportaciones a MP4 y Jianying.

## Lienzo creativo {#creative-canvas}

### ¿Cómo se relaciona el Lienzo creativo con los proyectos? {#canvas-vs-project}

El Lienzo creativo está integrado directamente en la pestaña **Lienzo** de cada proyecto y comparte los mismos archivos fuente, recursos y conversación unificada con Zai. Úsalo para iterar libremente con imagen/vídeo/audio, colaborar o avanzar directamente hacia un montaje final. Consulta [Lienzo creativo](./canvas.md).

### ¿Zai en el lienzo gasta dinero automáticamente? {#canvas-approval}

Siempre respeta el modo configurado en **Ajustes → Permisos de ejecución**:

- **Preguntar siempre**: Pide confirmación antes de cada generación de pago o acción sensible;
- **Automático (predeterminado)**: Si el saldo es suficiente, ejecuta automáticamente llamadas pequeñas de imagen/audio de hasta 0,50 USD y vídeos individuales de hasta 0,10 USD en una ventana móvil de 24 horas, y pregunta antes de trabajos más grandes o por lotes;
- **Máxima velocidad**: Se ejecuta automáticamente dentro de tu límite de presupuesto personalizado de 24 horas.

Las acciones irreversibles (eliminar nodos, limpiar el lienzo) siempre piden confirmación; los clics manuales en los botones de generación de los nodos no están sujetos a los niveles de permisos del agente.

### ¿Puedo compartir o hacer una copia de seguridad de un lienzo? {#canvas-share-export}

- Admite colaboración multijugador en directo, comentarios por fotograma, Carteras compartidas de equipo y enlaces de invitación por rol o de un solo uso;
- **Compartir** crea un enlace público de solo lectura revocable que no requiere iniciar sesión;
- Exporta/importa archivos ZIP del lienzo y restaura instantáneas con nombre desde **Historial de versiones**.

## Facturación, datos y exportaciones {#cost-data-export}

### ¿Dónde puedo consultar mi saldo y mis gastos? {#view-and-control-cost}

Abre **Facturación y saldo** desde el menú de cuenta en la esquina inferior izquierda de cualquier página para ver el saldo disponible, el gasto reservado, los cargos detallados y las opciones de recarga. Las recompensas diarias y por referidos están en **Recompensas**.

### ¿Qué puedo exportar? {#project-zip-vs-full-backup}

- **MP4 final**: Exporta un episodio o un vídeo completo desde cualquier `Cut` (con audio multipista, transiciones y subtítulos);
- **Paquete de proyecto de Jianying**: Paquete editable que contiene clips de vídeo, audio multipista y subtítulos alineados;
- **Archivo del proyecto (ZIP)**: Exporta el proyecto completo (recursos, lienzo y archivos fuente) desde **Ajustes del proyecto**;
- **Medios individuales**: Descarga directamente los archivos originales de imagen, vídeo y audio.

### ¿Qué pasa si faltan clips al exportar un Cut? {#project-export-missing-clips}

La exportación de `Cut` nunca descarta clips en silencio: enumera explícitamente cada clip que falta para que puedas generarlos primero o confirmar de forma explícita que quieres exportar solo los clips completados.

### ¿Hay aplicaciones nativas de escritorio y móvil? {#mobile-app-support}

Sí. Además de la web, ZaiDrama ofrece aplicaciones nativas para **macOS (Universal DMG)**, **Windows (64 bits / Microsoft Store)**, **iOS (App Store)** y **Android (APK)**.

### ¿Puedo usar comercialmente las obras exportadas? ¿ZaiDrama es de código abierto? {#commercial-use}

Los derechos de uso de las obras que crees y exportes lícitamente en ZaiDrama se rigen por los Términos del servicio de la plataforma. La plataforma ZaiDrama en sí es software propietario de código cerrado. Para consultas empresariales, contacta con soporte desde **Ayuda y comentarios**, o intégrate mediante [MCP](./mcp.md) y la [API para desarrolladores](../api/quickstart.md).

## Buenas prácticas de calidad y coste {#quality-and-cost-best-practices}

1. Valida primero el estilo en unos pocos clips o hojas de recursos antes de pasar a la producción masiva de vídeo.
2. Registra las variantes de vestuario de los personajes bajo el mismo `group` y haz referencia a ellas mediante `@[key]`.
3. Pasa solo los recursos necesarios para cada clip para no diluir las restricciones visuales.
4. Usa repeticiones dirigidas para ajustar un solo clip en lugar de volver a ejecutar todo un episodio.
5. Revisa **Facturación y saldo** y los presupuestos previos para mantenerte dentro de tu presupuesto.
