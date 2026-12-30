---
id: canvas
title: Lienzo creativo
description: "El Lienzo creativo integrado en los proyectos de ZaiDrama: generación de imagen, vídeo, audio y texto basada en nodos, Project Zai unificado, historial de versiones, colaboración en tiempo real y enlaces de solo lectura."
sidebar_position: 3
update_docs: engine-b
---

# Lienzo creativo {#canvas}

El Lienzo creativo es un lienzo infinito basado en nodos integrado en cada proyecto de ZaiDrama. Organiza referencias, genera imágenes, vídeos, audio y texto directamente en los nodos, encadena salidas hacia nodos posteriores o colabora con Zai directamente en el lienzo, tanto si estás explorando estilos visuales, preparando tomas independientes o creando recursos para una producción completa.

## 1. Lienzo y proyectos {#canvas-and-projects}

- **Integrado en cada proyecto**: Cada proyecto se abre con una pestaña **Lienzo** en el banco de trabajo y comparte los mismos archivos fuente, recursos y contexto del proyecto, sin tener que alternar con un lienzo independiente aislado.
- **Hilo de Zai unificado**: El panel de Zai en el lienzo corresponde a la misma conversación y entorno de ejecución de Project Zai, de modo que conserva todo el contexto al cambiar entre el chat, el lienzo y la línea de tiempo.
- **Flujo unificado de vídeo y recursos**: Los nodos de vídeo del lienzo pasan por el mismo flujo de producción de `ClipOrder` que los clips de una serie, y cualquier elemento visual o de audio del lienzo puede guardarse en la biblioteca de recursos global para reutilizarlo en otros proyectos.

## 2. Gestión, importación y exportación {#manage-canvases}

Busca, cambia y organiza todos los lienzos desde tu lista de proyectos. Desde la barra superior del lienzo puedes:

- Importar o exportar paquetes ZIP de lienzos (los ZIP no reconocidos importan igualmente sus archivos multimedia);
- Supervisar el estado de autoguardado («Guardado / Guardando… / No guardado») con detección de conflictos entre ventanas simultáneas;
- Abrir el **Historial de versiones** para previsualizar, nombrar, restaurar o bifurcar instantáneas.

## 3. Nodos y conexiones {#nodes}

La barra de herramientas incluye:

- **Seleccionar / Mano**: Selecciona nodos o desplázate por el lienzo;
- **Añadir nodos**: Nodos de texto, imagen, vídeo y audio, con soporte para agrupación;
- **Subir archivos**: PNG, JPG, WEBP, MP4, WEBM, MP3, WAV (imágenes ≤ 20 MB, vídeos ≤ 200 MB, audio ≤ 30 MB);
- **Usar medios existentes**: Elige entre los medios del proyecto o la biblioteca de recursos global;
- **Preajustes**: Configuraciones de nodos en un clic, como el generador de guiones o las hojas de giro de personaje;
- **Ajustes del lienzo**: Relación de aspecto predeterminada, resolución, estilo de fondo y Limpiar lienzo.

Las conexiones definen entradas de un nodo anterior a otro posterior: conectar un nodo de imagen a un nodo de vídeo lo pasa como fotograma inicial o recurso de referencia. La barra lateral izquierda ofrece las pestañas **Lienzo**, **Biblioteca de recursos** y **Prompts**.

## 4. Generación en nodos {#generate}

Selecciona cualquier nodo para abrir su panel de generación:

| Tipo | Controles y capacidades |
| --- | --- |
| Imagen | Modelo, resolución, cantidad, relación de aspecto («Auto» coincide con la primera imagen de referencia) y estilo |
| Vídeo | Texto a vídeo, fotograma inicial, fotogramas inicial/final y multirreferencia (varias imágenes de referencia, además de vídeo/audio de referencia en los modelos compatibles); usa `@` para asignar funciones a los recursos; ajusta la resolución, la duración y la activación de audio según las capacidades del modelo |
| Audio | Generación unificada para voz en off (TTS), música de fondo (BGM), efectos de sonido (SFX), foley y canciones con letra, con reproducción integrada y vista de letra a pantalla completa en Audio Lightbox |
| Texto | Instrucciones de redacción haciendo referencia a nodos de texto o imagen conectados |

Una vez finalizada la generación, las acciones flotantes del nodo te permiten continuar con **Generar vídeo**, **Generar imagen**, **Voz en off** o **Continuar siguiente toma**.

Los nodos de imagen y vídeo también incluyen ingeniería inversa de prompts, recorte, división, escalado, relleno con máscara (*inpainting*), generación multiángulo, captura de fotogramas de vídeo (primer fotograma / fotograma actual / último fotograma) y guardado en la biblioteca. El recorte, la división y el escalado se ejecutan localmente sin coste.

Los modelos disponibles dependen del catálogo activo de la plataforma; consulta [Modelos y capacidades](./models.md).

## 5. Zai en el lienzo {#canvas-zai}

El panel flotante de Zai en el lienzo permanece sincronizado con el hilo de tu proyecto:

- **Alcance**: Opera sobre los nodos seleccionados cuando hay una selección activa, o sobre todo el lienzo en caso contrario;
- **Comprensión multimodal**: Inspecciona nodos de imagen, vídeo y audio, así como los documentos del proyecto;
- **Búsqueda web**: Busca información en tiempo real cuando es necesario y cita las referencias;
- **Memo**: Una nota persistente en la parte superior que se lee en cada turno y que podéis editar tanto tú como Zai;
- **Deshacer turno**: Revierte en un solo clic todos los cambios estructurales que Zai haya hecho en el lienzo durante un turno.

### 5.1 Confirmación de generación {#approval}

Cada vez que Zai solicita una generación de pago que requiere aprobación, aparece una tarjeta de confirmación con el coste estimado en USD y los parámetros antes de efectuar el cobro (con un botón directo **Recargar** si el saldo es insuficiente). Gestiona los umbrales en **Ajustes → Permisos de ejecución**:

- **Preguntar siempre**: Requiere confirmación antes de cada acción de pago o sensible.
- **Automático (predeterminado)**: Si el saldo es suficiente, las llamadas pequeñas de imagen/audio de hasta 0,50 USD y los vídeos individuales de hasta 0,10 USD dentro de una ventana móvil de 24 horas se ejecutan automáticamente; los trabajos más grandes, lotes, reintentos, cambios de modelos bloqueados y modelos sin restricciones no aprobados siguen pidiendo confirmación primero.
- **Máxima velocidad**: Ejecuta automáticamente la generación de imagen, vídeo y audio dentro de tu límite de presupuesto móvil personalizado de 24 horas; las acciones que superen el límite o las acciones sensibles siguen pidiendo confirmación.
- Las acciones irreversibles (eliminar nodos, limpiar el lienzo) siempre piden confirmación. Los clics manuales en los botones de generación de los nodos no están sujetos a los niveles de permisos del agente.

## 6. Historial de versiones {#history}

Abre **Historial de versiones** en la barra superior para previsualizar, nombrar o restaurar instantáneas:

- Las instantáneas se guardan automáticamente durante la edición y antes de eliminaciones, restauraciones o cambios de Zai;
- Las instantáneas con nombre se conservan de forma permanente;
- Restaura en el mismo lienzo o guarda como una copia nueva.

## 7. Colaboración, espacios de equipo y uso compartido {#share}

El Lienzo creativo admite tanto la **colaboración multijugador en tiempo real** como los **enlaces públicos de solo lectura** con permisos independientes:

- **Colaboración en directo y comentarios por fotograma**: Varios colaboradores editan nodos y conexiones juntos en tiempo real y dejan comentarios fijados o precisos por fotograma; cada colaborador mantiene un contexto de conversación personal aislado con Zai.
- **Espacios de equipo y carteras compartidas**: Organiza los lienzos del equipo en un Espacio de equipo con una **Cartera compartida de equipo** opcional y asignaciones de gasto por miembro (o paga desde carteras individuales).
- **Invitaciones por rol y de un solo uso**: Genera enlaces de invitación de editor/lector o enlaces de invitación de un solo uso.
- **Enlaces públicos de solo lectura**: Crea un enlace de solo lectura en **Compartir** que no requiere iniciar sesión y puede revocarse en cualquier momento.
