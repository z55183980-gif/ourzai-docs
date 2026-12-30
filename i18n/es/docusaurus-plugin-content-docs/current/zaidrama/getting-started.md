---
id: getting-started
title: Primeros pasos con ZaiDrama
description: "Pasa de un prompt o un guion a un vídeo exportado en ZaiDrama: propuesta creativa, recursos compartidos, ClipOrder, presupuestos previos, repeticiones dirigidas y exportación de Cut."
sidebar_position: 1
update_docs: engine-a
---

# Primeros pasos con ZaiDrama {#getting-started}

Esta guía te acompaña en la creación de tu primer vídeo en ZaiDrama (<https://zaidrama.com>): partiendo de un prompt, imágenes de referencia o una novela/guion, dando forma al plan con Zai, aprobando un presupuesto real en USD y exportando un MP4 terminado o un paquete editable de proyecto de Jianying. Inicia sesión en la web o en las aplicaciones nativas: no necesitas claves de API de terceros.

## Qué vas a construir {#what-you-will-build}

1. Inicia sesión con tu cuenta unificada de la plataforma;
2. Empieza un proyecto a partir de un prompt, imágenes de referencia o un archivo de novela/guion;
3. Organiza una propuesta creativa, recursos compartidos y `ClipOrder` con Zai, o crea directamente en el lienzo integrado del proyecto;
4. Revisa un presupuesto en USD en tiempo real e inicia la producción;
5. Sigue el progreso, compara versiones de tomas y lanza repeticiones dirigidas;
6. Exporta archivos MP4, subtítulos o paquetes editables de Jianying desde una lista de montaje `Cut`.

## Tiempo y coste {#time-and-cost}

- Chatear con Zai y generar imágenes, vídeos y audio consumen del mismo saldo en USD de pago por uso (crear un proyecto es gratis). La planificación y el análisis de fuentes se ejecutan directamente; la generación multimedia de pago muestra un presupuesto previo antes de cobrar.
- El tiempo de generación depende del número de clips, los modelos elegidos y la carga de la cola.
- Consulta el saldo disponible, el gasto reservado y los cargos detallados en **Facturación y saldo** dentro del menú de cuenta.
- En tu primera prueba, empieza en pequeño (por ejemplo, «rueda los dos primeros clips» o «genera primero las hojas de personaje») antes de escalar.

## 1. Regístrate e inicia sesión {#create-account}

### 1.1 Inicia sesión o crea una cuenta {#sign-in}

Haz clic en **Empezar a crear** o en **Iniciar sesión / Registrarse** en la página principal:

- **Iniciar sesión**: Usa correo electrónico/nombre de usuario y contraseña, o OAuth de terceros.
- **Registrarse**: Verifica tu correo en la página de creación de cuenta (la contraseña debe tener al menos 6 caracteres con letras y números).
- **Contraseña olvidada**: Restablécela con un código de verificación por correo desde el cuadro de inicio de sesión.
- **Desde ourzai.com**: Haz clic en **Creative Studio** para entrar directamente si ya tienes la sesión iniciada.

ZaiDrama comparte una única cuenta con la plataforma ZAI. Consulta [Cuenta, saldo y soporte](../platform/account.md).

### 1.2 Menú de cuenta {#account-services}

El menú de cuenta en la esquina inferior izquierda de la barra lateral te ofrece:

| Entrada | Propósito |
| --- | --- |
| Facturación y saldo | Consulta el saldo disponible en USD, el gasto reservado, el historial de transacciones y recarga |
| Recompensas | Recompensas por inicio de sesión diario y referidos |
| Tema claro / oscuro | Cambia la apariencia |
| Idioma | Cambia el idioma de la interfaz (8 idiomas integrados) |
| Ajustes | Perfil, gestión de almacenamiento, preferencias generales y actualizaciones de escritorio, permisos de ejecución, tokens de acceso personal (para MCP) y guía de inicio |

Puedes recargar desde el menú de cuenta en cualquier página, o directamente desde una tarjeta de confirmación con saldo bajo. Si necesitas ayuda, utiliza **Ayuda y comentarios** para contactar con soporte.

## 2. Empieza desde la página de inicio {#start-conversation}

### 2.1 Describe lo que quieres {#creative-intent}

Escribe tu objetivo directamente en el cuadro de entrada de la página de inicio o elige un inicio rápido:

- Una idea para una historia o un brief comercial;
- Un fragmento de novela, un guion, un esquema o detalles de un producto;
- Preferencias de estilo, duración, relación de aspecto, público o audio.

### 2.2 Adjunta material fuente {#source-intake}

Adjunta archivos mediante el botón de adjuntar, arrastrando y soltando o pegando:

- **Imágenes**: PNG, JPG, WebP (hasta 5 MB cada una, máximo 5 por mensaje) para referencias de personajes, ubicaciones o productos.
- **Archivos de novela / guion**: `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (hasta 50 MB cada uno, máximo 5 por mensaje), que se guardan como archivos fuente del proyecto.
- **Textos largos pegados**: Pegar texto largo (~800+ caracteres o 16+ líneas) lo contrae en una tarjeta de texto fuente; haz clic en **Editar en línea** si prefieres editarlo como mensaje normal.

Un solo mensaje admite hasta 20 000 caracteres; adjunta los manuscritos más largos como archivos. Los PDF escaneados requieren OCR primero y los archivos `.doc` heredados deben convertirse a `.docx`.

### 2.3 El primer mensaje crea el proyecto {#create-project}

Al enviar tu primer mensaje se crea el proyecto inmediatamente y se abre el espacio de trabajo del proyecto. Una única conversación continua con Zai acompaña al proyecto desde la planificación hasta la exportación, y Zai le pone nombre automáticamente en cuanto lee tus materiales.

## 3. Dentro del espacio de trabajo del proyecto {#project-workspace}

La página del proyecto tiene dos paneles coordinados:

- **Izquierda: conversación con Zai** — da indicaciones, responde tarjetas de pregunta, aprueba presupuestos y solicita repeticiones. Cada acción y recibo queda registrado en este hilo.
- **Derecha: banco de trabajo** — redimensionable y plegable, con acceso directo al lienzo integrado del proyecto, archivos fuente, recursos compartidos, línea de tiempo de clips, ajustes del proyecto, además de documentos y diseños interactivos creados por Zai.

## 4. Da forma al plan con Zai {#confirm-project}

### 4.1 Revisión de fuentes y tarjetas de pregunta {#script-review}

Cuando adjuntas una novela o un guion, Zai identifica personajes, vestuarios, ubicaciones, atrezo y ritmo de episodios, y señala vacíos de continuidad o contradicciones evidentes. Siempre que una decisión creativa necesite tu criterio, aparece una tarjeta de pregunta encima del cuadro de chat: haz clic en una opción, pulsa una tecla numérica o escribe tu propia respuesta.

### 4.2 Propuesta creativa, recursos compartidos y ClipOrder {#choose-content-mode}

Zai estructura tu proyecto en cuatro capas editables:

- **Propuesta creativa (`CreativeBrief`)**: Intención, público, plataforma, duración, tono y restricciones;
- **Recursos compartidos (`ClipAsset`)**: Personajes (con varios vestuarios vinculados mediante `group`), ubicaciones, atrezo y audio de referencia;
- **Órdenes de clip (`ClipOrder`)**: Un prompt de línea de tiempo por clip que hace referencia a los recursos mediante `@[key]`, una ruta de ejecución (`frames`, `references` o `t2v`), líneas opcionales de diálogo/narración y rangos del texto fuente;
- **Listas de montaje (`Cut`)**: Orden de los clips, recortes, pistas de audio y destinos de exportación.

Elige el estilo visual (por ejemplo, fotorrealista, drama 3D o drama 2D) y la relación de aspecto en **Ajustes del proyecto**. Analizar el texto fuente, organizar recursos y redactar los `ClipOrder` iniciales se ejecutan directamente; la generación de pago o sobrescribir trabajo editado manualmente siempre pide confirmación. Consulta [Flujo de trabajo creativo](./workflows.md).

### 4.3 Presupuesto en tiempo real y confirmación de producción {#proposal-gate}

Cuando los `ClipOrder` están listos, una tarjeta de confirmación muestra el presupuesto en USD en tiempo real: cantidad de clips, segundos de vídeo, hojas de recursos/fotogramas, total exacto y saldo restante. Al aprobarla, se inicia un `ClipRun` transaccional en la cola de dependencias.

Puedes acotar cualquier ejecución de forma selectiva («genera solo las hojas de personaje», «rueda primero el episodio 1» o «solo los dos primeros clips»). Enviar un nuevo mensaje mientras hay una tarjeta de confirmación abierta anula la tarjeta anterior y vuelve a calcular el presupuesto.

## 5. Revisa fuentes, recursos y ClipOrder {#review-script-assets}

### 5.1 Comparación con la fuente {#script-documents}

Inspecciona los manuscritos subidos junto a los `ClipOrder` redactados (mostrando la cobertura de la fuente y las líneas sin adaptar), sube archivos fuente adicionales o edita directamente las especificaciones de cada clip. Tus campos editados manualmente están protegidos frente a sobrescrituras silenciosas.

### 5.2 Recursos compartidos y aspectos {#asset-review}

Los recursos se organizan en personajes, ubicaciones, atrezo y audio, y pueden reutilizarse entre proyectos mediante la biblioteca de recursos global:

- **Personajes y aspectos**: La hoja del aspecto principal fija la identidad, mientras que los vestuarios alternativos comparten el mismo `group` para mantener la coherencia facial;
- **Desactualización por hash de contenido**: Actualizar una hoja o un prompt marca como desactualizados solo los clips afectados, sin sobrescribirlos en silencio ni cobrar repeticiones automáticamente.

## 6. Sigue la producción y lanza repeticiones dirigidas {#run-production}

### 6.1 Progreso en la línea de tiempo {#production-gates}

La línea de tiempo de clips y los recibos del chat muestran en tiempo real los estados en cola, en ejecución, listo y fallido de cada clip.

### 6.2 Pausar, reanudar y cancelar {#task-status}

Indícale a Zai en el chat que pause, reanude o cancele un `ClipRun` activo. Reanudar continúa las tareas inacabadas sin cobrarlas dos veces; cancelar detiene solo las tareas aún no enviadas y libera sus reservas. Los trabajos de vídeo enviados se recuperan automáticamente entre actualizaciones de la plataforma.

### 6.3 Repeticiones dirigidas y versiones de toma {#rerun-and-versions}

Pídele a Zai que ajuste cualquier clip o haz clic en **Rehacer**. Tras confirmar el presupuesto, solo ese clip se regenera como una nueva versión de toma, y puedes comparar o cambiar entre versiones en cualquier momento en la línea de tiempo.

Cada artefacto multimedia generado pasa comprobaciones objetivas automáticas (integridad del contenedor, fotogramas negros, silencio, anclaje del fotograma inicial); los defectos bloqueantes se marcan con claridad en lugar de tratarse como resultados utilizables.

## 7. Pulido y exportación {#preview-and-export}

En la vista `Cut`, puedes:

- Previsualizar el episodio o vídeo completo con audio multipista (diálogo, narración, BGM, SFX/foley), transiciones y subtítulos;
- Ajustar recortes, transiciones, mezcla de audio (con atenuación automática) y estilo/alineación de subtítulos;
- **Exportar MP4**: Renderiza el `Cut` a MP4; si faltan clips, se enumeran explícitamente para tu confirmación en lugar de omitirse en silencio;
- **Exportar paquete de Jianying**: Descarga un paquete editable de proyecto con vídeo, audio multipista y subtítulos;
- **Exportar archivo del proyecto**: Descarga un ZIP completo del proyecto (recursos, lienzo y archivos fuente) desde **Ajustes del proyecto** como copia de seguridad.

## 8. Modelos y ajustes {#provider-boundary}

Selecciona entre los modelos de imagen, vídeo y audio disponibles en la plataforma desde **Ajustes del proyecto** y el panel de generación del lienzo, junto con la resolución, relación de aspecto, voz de narración y estilo de subtítulos. El modelo de chat de Zai lo gestiona la plataforma. Consulta [Modelos y capacidades](./models.md).

Si falla un trabajo o tienes una duda de facturación, revisa el recibo de fallo en el chat o contacta con soporte desde **Ayuda y comentarios**.

## 9. Próximos pasos {#next-steps}

- Lee [Flujo de trabajo creativo](./workflows.md) para conocer las rutas de `ClipOrder`, las comprobaciones y los puntos de confirmación;
- Lee [Lienzo creativo](./canvas.md) para la creación multimodal basada en nodos y la colaboración en tiempo real;
- Lee [Modelos y capacidades](./models.md) para conocer los casos de uso y las políticas de modelos sin restricciones;
- Lee [MCP para Claude Code y Codex](./mcp.md) para controlar ZaiDrama desde agentes de programación con IA;
- Consulta las [Preguntas frecuentes](./faq.md) para resolver problemas y obtener respuestas rápidas.
