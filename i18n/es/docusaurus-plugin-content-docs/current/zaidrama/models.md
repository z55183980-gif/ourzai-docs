---
id: models
title: Modelos y capacidades en ZaiDrama
description: "Cómo enruta ZaiDrama los modelos por caso de uso en imagen, vídeo, audio y texto, además de límites de capacidades, modelos sin restricciones opcionales y resolución de problemas."
sidebar_position: 4
update_docs: engine-b
---

# Modelos y capacidades en ZaiDrama {#providers}

Esta página explica cómo selecciona ZaiDrama los modelos según el caso de uso, cómo funcionan los límites de capacidades y cómo resolver incidencias de generación. Para llamar a los modelos de la plataforma directamente desde tu propio código, consulta la [Guía rápida de la API](../api/quickstart.md).

No necesitas claves de API de terceros para crear en ZaiDrama. La plataforma enruta cada llamada según su **caso de uso** y te permite elegir entre los candidatos activos en los ajustes del proyecto y en el panel de generación del lienzo.

## 1. Casos de uso de modelos {#model-usages}

Cada llamada a un modelo pertenece a un caso de uso definido:

| Categoría | Caso de uso | Tareas habituales |
| --- | --- | --- |
| Texto | Simple / Complejo (`text.simple` / `text.complex`) | Análisis de fuentes, notas de producción, redacción por episodio, escritura en el lienzo |
| Texto | Asistente de proyecto y lienzo (`text.project_agent`) | Conversación unificada con Zai y orquestación de herramientas entre proyecto y lienzo |
| Texto | Inspección y revisión multimodal (`text.canvas_view` / `text.vision_review`) | Inspección de nodos de imagen, vídeo y audio o revisión de resultados |
| Texto | Búsqueda web y de imágenes (`text.web_search` / `text.image_search`) | Recopilación de material de referencia en tiempo real |
| Imagen | Texto a imagen (`image.t2i`) | Hojas de personaje, ubicaciones, atrezo y fotogramas iniciales a partir de texto |
| Imagen | Imagen a imagen (`image.i2i`) | Generación guiada por referencias, variantes de vestuario, multiángulo y relleno con máscara (*inpainting*) |
| Vídeo | Vídeo guiado por fotogramas (`video.i2v`) | Vídeo guiado por un fotograma inicial (o fotogramas inicial y final) |
| Vídeo | Vídeo multirreferencia (`video.r2v`) | Vídeo guiado por referencias de personaje, ubicación y atrezo/producto |
| Audio | Narración (`audio.narration`) | Síntesis de voz en off TTS y muestras de voz de personajes |
| Audio | Música / SFX / Foley (`audio.bgm` / `audio.sfx` / `audio.foley`) | Música de fondo, canciones con letra, efectos ambientales y foley de acción |

Con los valores predeterminados activados, la plataforma elige automáticamente un modelo disponible que cumpla las restricciones de la solicitud.

## 2. Dónde puedes elegir modelos {#user-model-selection}

| Ubicación | Opciones configurables |
| --- | --- |
| Ajustes del proyecto → Modelos y parámetros | Modelos predeterminados de imagen, vídeo y narración, resolución, relación de aspecto, voz y velocidad |
| Lienzo creativo → Panel de generación del nodo | Modelo y parámetros específicos para la generación actual de imagen, vídeo o audio |
| Preferencias de generación de la cuenta | Modelos multimedia predeterminados y permisos de ejecución para nuevos proyectos y lienzos |

- Los desplegables muestran únicamente los modelos disponibles actualmente para ese caso de uso.
- Si un modelo elegido deja de estar disponible temporalmente, la interfaz te avisa con claridad para que vuelvas a la ruta predeterminada o selecciones otro candidato.
- Los modelos de chat y de análisis interno de Zai los gestiona la plataforma.

## 3. Límites de capacidades {#capability-boundaries}

Las capacidades se declaran por modelo en lugar de inferirse por proveedor. Los controles que aparecen en el panel de generación reflejan las capacidades exactas de cada modelo:

- **Imagen**: Texto a imagen, imagen a imagen (referencias e *inpainting*), resoluciones compatibles, relaciones de aspecto y fondos transparentes;
- **Vídeo**: Texto a vídeo, fotograma inicial, fotograma final, imágenes multirreferencia (los límites varían según el modelo), vídeo/audio de referencia, duraciones, resoluciones y relaciones de aspecto compatibles;
- **Pista de audio en vídeo**: Algunos modelos permiten activar o desactivar el audio, otros generan audio siempre y otros son mudos;
- **Audio**: Narración TTS (voz y velocidad), BGM, SFX, foley y canciones con letra.

Las solicitudes que superen las capacidades declaradas de un modelo (como pasar un fotograma final a un modelo sin soporte de fotograma final o superar los límites del prompt) fallan de antemano antes de facturarse: nunca se degradan ni se truncan silenciosamente.

## 4. Modelos sin restricciones opcionales y política de contenido {#uncensored-models}

De forma predeterminada se utilizan modelos estándar. Las cuentas verificadas de adultos mayores de 18 años que cumplan los requisitos pueden contactar con el soporte en línea para activar los **Modelos de imagen y vídeo sin restricciones** y elegir después una política por proyecto o por lienzo:

| Política | Etiqueta en la interfaz | Comportamiento |
| --- | --- | --- |
| `off` | Estándar | Solo modelos estándar (predeterminado) |
| `on_demand` | Bajo demanda | Primero modelos estándar; cambia a modelos sin restricciones solo cuando es necesario |
| `prefer_uncensored` | Siempre | Da prioridad a los modelos de imagen y vídeo sin restricciones |

Las generaciones de pago bajo cualquier política siguen mostrando un presupuesto previo y una solicitud de confirmación antes de ejecutarse.

## 5. Créditos y facturación {#credits-and-usage}

Tu saldo disponible y el registro detallado de movimientos están en **Facturación y saldo** dentro del menú de cuenta. Cada generación se factura en USD como `tarifa × uso` con precisión de hasta 0,0001 USD (mínimo 0,0001 USD).

Si tienes saldo bajo o dudas de facturación, anota el nombre del proyecto y la hora exacta y contacta con soporte desde **Ayuda y comentarios** en lugar de reintentar repetidamente.

## 6. Resolución de problemas {#troubleshooting}

### Del lado del usuario {#user-troubleshooting}

- **El modelo no aparece en el desplegable**: No se ofrece para ese caso de uso o no está disponible temporalmente;
- **El modelo seleccionado no está disponible**: Vuelve a la ruta predeterminada de la plataforma o selecciona otro modelo disponible;
- **La generación falló**: Revisa el motivo del fallo en el recibo del chat o en la línea de tiempo de clips y repite únicamente el clip afectado;
- **Espera larga en cola**: Los trabajos se programan de forma asíncrona; evita enviar solicitudes duplicadas;
- **Saldo insuficiente**: Recarga en **Facturación y saldo** o directamente desde la tarjeta de confirmación.
