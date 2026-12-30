---
id: workflows
title: Flujo de trabajo creativo
description: "Cómo pasa ZaiDrama de una solicitud al montaje final: propuesta creativa, recursos compartidos y ClipOrder unificados, ejecuciones de producción transaccionales, comprobaciones automáticas y puntos de confirmación."
sidebar_position: 2
update_docs: engine-b
---

# Flujo de trabajo creativo {#workflows}

Describe el resultado que buscas como director. Zai te ayuda a convertirlo en una propuesta creativa, recursos compartidos y `ClipOrder`, y luego genera, comprueba y repite selectivamente los clips una vez que apruebas el presupuesto, entregando el vídeo terminado desde una lista de montaje `Cut`. Esta página explica el proceso, las decisiones que requieren tu aprobación y cómo mantener la coherencia del resultado.

## 1. Descripción general {#overview}

```mermaid
flowchart TD
    A["Idea / novela / guion / brief de producto"] --> B["Propuesta creativa (CreativeBrief)"]
    B --> C["Recursos compartidos (personajes y aspectos, ubicaciones, atrezo, audio)"]
    C --> D["ProductionNotes (formato largo según necesidad) y ClipOrder"]
    D --> E["Presupuesto real en USD y confirmación de producción"]
    E --> F["ClipRun transaccional: hojas de recursos → fotogramas inicial/final (si aplica) → vídeos de clips"]
    F --> G["Comprobaciones automáticas y alertas de revisión"]
    G -->|Requiere ajustes| H["Repeticiones dirigidas y cambio de versión"]
    H --> G
    G --> I["Exportación y entrega del montaje Cut"]
```

- Un proyecto tiene una sola conversación con Zai desde la planificación hasta el montaje final. No existen asistentes separados para una «fase creativa» y una «fase de producción».
- Los vídeos independientes, los vídeos del lienzo, los anuncios comerciales y los dramas cortos de varios episodios se ejecutan en el mismo flujo unificado de `ClipOrder`; los artefactos que ya son utilizables no vuelven a generarse.
- Todo el proceso es visible para ti: qué hizo cada paso, cuánto costó y qué produjo queda registrado en la conversación y en el espacio de trabajo.

## 2. De la conversación al proyecto {#conversation-to-project}

Cuando envías tu primer mensaje en la página de inicio (opcionalmente con imágenes y archivos de novela o guion), la plataforma crea el proyecto y abre su página. Crear un proyecto no tiene un coste aparte; chatear con Zai para planificar y generar imágenes, vídeo y audio se descuentan del mismo saldo en USD según el uso real, mientras que analizar el texto fuente y debatir el plan se ejecutan directamente sin tarjetas de confirmación multimedia.

Si proporcionas una novela o un guion, Zai extrae personajes, ubicaciones, atrezo y ritmo de episodios, y señala vacíos o contradicciones evidentes que confundirían al espectador para que decidas si ajustarlos o rodar tal cual está escrito; los retoques menores no bloquean el avance.

Tras importar una novela o un guion, Zai también recomienda un estilo de proyecto acorde con la historia: fotorrealista, drama 3D o drama 2D. Fotorrealista es el predeterminado y puedes cambiarlo en los ajustes del proyecto.

## 3. Fuentes de contenido {#content-sources}

### 3.1 Novela {#source-novel}

Ideal para adaptaciones de novelas, vídeos resumen de novelas web y proyectos que necesitan división de episodios asistida por IA. Los textos fuente largos generan primero `ProductionNotes` estructuradas —identificando personajes y alias, vestuarios, ubicaciones y atrezo clave, presagios y límites entre episodios— almacenadas en caché mediante el SHA-256 de la fuente con soporte para reanudación por bloques.

Recomendaciones:

- No lances la producción de una novela larga entera a la primera; valida antes el estilo con un solo episodio o unos pocos clips;
- Amplía el alcance de producción únicamente después de confirmar las hojas de recursos de los personajes.

### 3.2 Guion terminado {#source-screenplay}

Ideal para proyectos que ya cuentan con diálogos, narración y descripciones de escenas y quieren mantener el manuscrito original lo más fiel posible. Los principios son:

- Mantener diálogos y voz en off lo más literales posible (con verificación opcional de líneas `must_exact`);
- Basar los personajes en el reparto y el guion del autor;
- Los personajes secundarios y extras con diálogo (por ejemplo, «Invitado A»), así como las personas sin nombre que reaparecen en varios clips, se registran como recursos de personaje; las multitudes que solo aparecen una vez sin diálogo se escriben únicamente en el prompt visual y no se inflan como recursos de personaje;
- El foco está en convertir el guion en `ClipOrder` ejecutables, no en reescribir la historia.

### 3.3 Material de producto {#source-product-material}

Ideal para cortos promocionales, demostraciones de producto y vídeos cortos de marca. Prepara:

- Imágenes frontales, laterales, de detalle y en uso del producto;
- Puntos fuertes de venta, público objetivo y afirmaciones que no deben aparecer;
- Requisitos visuales de marca, duración objetivo y plataforma de publicación.

Las imágenes de referencia del producto se guardan como recursos compartidos de tipo `prop` en el proyecto. Establece primero imágenes de referencia estables del producto y genera después clips en distintos escenarios mediante `ClipOrder`.

## 4. Propuesta creativa y ClipOrder unificados {#creative-plan}

Zai organiza tu solicitud en una propuesta creativa, recursos compartidos, `ClipOrder` y listas de montaje `Cut`, y puedes pedir cambios en cualquier momento:

| Capa | Contenido |
| --- | --- |
| Propuesta creativa (`CreativeBrief`) | Intención, objetivos, público, plataforma, duración, tono, material fuente, requisitos de marca, llamada a la acción y restricciones estrictas. Pueden coexistir varias intenciones en lugar de modos excluyentes |
| Recursos compartidos (`ClipAsset`) | Cuatro tipos fijos: `character`, `location`, `prop` (incluidos productos) y `audio`, acompañados de notas opcionales de estilo visual para todo el proyecto |
| Órdenes de clip (`ClipOrder`) | La única fuente de verdad para la generación de vídeo: un `prompt` de línea de tiempo que referencia recursos compartidos con marcadores `@[key]`, una ruta de ejecución `route`, `lines` opcionales y `source_spans` |
| Listas de montaje (`Cut`) | Orden de los clips, recortes y pistas de audio opcionales; las exportaciones de MP4, subtítulos y paquetes editables siempre apuntan a un `cut_id` |

### 4.1 Personajes y aspectos {#characters-and-looks}

Un personaje puede tener uno o más **aspectos**. Los distintos vestuarios de un mismo personaje se registran como recursos `character` independientes vinculados por el mismo `group`:

- La hoja del aspecto principal actúa como ancla de identidad del personaje; los aspectos alternativos comparten el mismo `group` para preservar la coherencia de rostro y complexión;
- Cada `ClipOrder` hace referencia explícita al recurso de aspecto exacto mediante `@[key]` en su prompt para que el vestuario nunca derive;
- Actualizar la hoja del aspecto principal marca como desactualizadas las hojas variantes dependientes y los clips que las referencian mediante hash de contenido, mostrando primero el alcance afectado.

### 4.2 De la fuente al prompt y redacción de formato largo {#segment-grammar}

Los proyectos no tienen un «modo narración», «modo drama» o «modo anuncio» previo. Un mismo episodio o vídeo puede combinar libremente interpretación con diálogo, narración, presentación de producto y clips de montaje:

- **Un único `prompt` de línea de tiempo**: Cada `ClipOrder` contiene un único cuerpo de prompt. Cuando todos los recursos de referencia están listos, el compilador traduce de forma determinista los marcadores `@[key]` a la sintaxis nativa de ranuras del modelo destino, **sin reescritura automática con LLM** y **sin truncado silencioso** (los prompts demasiado largos fallan de antemano durante la compilación o el presupuesto). El prompt fijado en tu tarjeta de confirmación es exactamente el prompt que se envía al modelo de vídeo;
- **`lines` y `source_spans`**: `lines` se usa estrictamente para la exportación de subtítulos, la estimación de duración del habla y la verificación de revisión, y nunca se concatena al prompt del modelo de vídeo. `source_spans` registra desplazamientos de caracteres en el texto fuente para que editar el guion actualice solo los clips afectados conservando los campos que hayas editado manualmente;
- **Redacción por episodio**: Los guiones largos se redactan episodio a episodio directamente a partir del texto fuente completo de cada episodio, pasando por una validación determinista acotada y una única comprobación semántica independiente antes de guardarse.

## 5. Rutas de ejecución de clips {#video-production-routes}

Cada `ClipOrder` deduce automáticamente su ruta `route` (`auto`) a partir de sus ranuras de entrada o fija una explícitamente. Nunca es un interruptor a nivel de proyecto, puede cambiarse en cualquier momento y se pueden mezclar rutas distintas dentro de un mismo episodio.

### 5.1 Guiado por fotogramas inicial/final (`frames`) {#storyboard-image-route}

Genera o utiliza primero un fotograma inicial (y un fotograma final opcional) y guía después al modelo de vídeo a partir de esos fotogramas.

- La composición y la continuidad del fotograma inicial son las más controlables, y revisar el fotograma inicial detecta problemas pronto;
- Ideal para escenas de diálogo, encuadres principales de producto, control del fotograma inicial en planos largos y clips que requieren una puesta en escena precisa.

### 5.2 Guiado por multirreferencia (`references`) {#reference-video-route}

Pasa las imágenes compartidas de `ClipAsset` (hojas de personaje, imágenes de ubicación, fotos de atrezo o producto) directamente a un modelo de vídeo multirreferencia sin necesitar un fotograma inicial de guion gráfico.

- Menos pasos y un anclaje más directo sobre la identidad del personaje o producto;
- La composición es menos controlable que en la generación guiada por fotogramas;
- Depende del soporte multirreferencia del modelo; la cantidad y los tipos de imágenes permitidos varían según el modelo.

Ideal para demostraciones de producto y clips donde la coherencia de identidad es prioritaria y las exigencias de composición son moderadas.

### 5.3 Texto a vídeo (`t2v`) {#text-to-video-route}

Genera el vídeo directamente a partir del `prompt` del clip sin ranuras de imagen; ideal para planos generales atmosféricos, transiciones o escenas sin apariciones fijas de personajes o productos.

## 6. Audio y pulido de Cut {#voice-and-audio}

- **Diálogo**: Las voces las generan directamente los modelos de vídeo con capacidad de audio.
- **Narración**: Elige doblaje de posproducción (predeterminado) o voz en off TTS integrada (con ajustes de modelo, voz y velocidad) en **Ajustes del proyecto**.
- **BGM / SFX / Foley / Canciones**: Genera música de fondo, efectos ambientales, foley de acción y canciones con letra directamente en el chat o en el lienzo.
- **Pulido de `Cut`**: Las listas de montaje `Cut` admiten recortes, transiciones, mezcla de audio multipista (con atenuación automática de voz) y alineación de subtítulos basada en ASR, conservando todo ello en las exportaciones a MP4 y en los paquetes de Jianying.

## 7. Inicio y ejecución de la producción {#production-stages}

### 7.1 Presupuesto real en USD y confirmación de producción {#production-start}

Cuando el plan y los `ClipOrder` están listos, Zai solicita precios en tiempo real y presenta un presupuesto real en USD que detalla el número de clips, la duración de vídeo, las hojas de recursos/fotogramas, el total exacto en USD y el saldo actual. Una vez que lo apruebas, una única transacción de base de datos registra tu autorización, crea un `ClipRun`, encola las tareas con dependencias DAG y reserva el gasto por tarea antes de que la producción avance automáticamente.

Puedes empezar solo con una parte del trabajo, por ejemplo «rueda primero el episodio 1», «rueda solo los dos primeros clips» o «genera primero solo las hojas de recursos». El presupuesto cubre únicamente ese alcance y, al terminar, puedes pedirle a Zai que continúe con el resto.

### 7.2 Ejecuciones de producción, clips y Cut {#batches-and-episodes}

- Una **ejecución de producción (`ClipRun`)** es la unidad de ejecución y control: cada inicio aprobado crea un `ClipRun` cuyas hojas y fotogramas previos se orquestan mediante una cola DAG. Puedes pausar, reanudar o cancelar en cualquier momento: reanudar continúa las tareas restantes sin cobrarlas dos veces y cancelar detiene únicamente las tareas no enviadas liberando sus reservas de gasto.
- Una **orden de clip (`ClipOrder`)** es la unidad mínima de producción y repetición.
- Un **montaje (`Cut`)** es la unidad de ensamblaje y entrega: los episodios o vídeos completos se ordenan en un `Cut`. La exportación de MP4, subtítulos y paquetes editables siempre apunta a un `cut_id`; si falta algún clip, la plataforma enumera explícitamente los clips ausentes y pide confirmación en lugar de omitir segmentos en silencio.

En el espacio de trabajo puedes seguir el progreso en el guion (incluida la comparación con el texto fuente), los recursos y la línea de tiempo de clips, cambiar versiones de toma y exportar los vídeos de cada episodio.

## 8. Estado de los artefactos {#artifact-currency}

La plataforma determina la vigencia de los artefactos estrictamente a partir de los **hashes de requisitos (`spec_hash`)** y los **hashes de contenido de materiales (`materials`, incluidos los resúmenes SHA-256 de las imágenes de referencia y los fotogramas finales previos; nunca las fechas de modificación de archivos)**:

- **Listo (actual)**: Coherente con la especificación actual del clip, los materiales de referencia y la toma seleccionada;
- **Desactualizado**: El artefacto aún se puede previsualizar y exportar, pero los prompts o recursos de referencia relacionados cambiaron desde que se generó;
- **Faltante**: Todavía no existe ningún artefacto utilizable y hace falta generarlo;
- **Bloqueado**: Fallaron las comprobaciones automáticas o un bloqueo sin resolver impide su uso; la plataforma no lo tratará como faltante ni pagará automáticamente para regenerarlo.

Iniciar la producción completa únicamente los elementos faltantes de forma predeterminada; los resultados actuales y desactualizados se conservan. Tras editar prompts, hojas de personaje o el guion, la interfaz marca los clips desactualizados afectados; para actualizar un clip, pídele a Zai en la conversación que lo repita: la plataforma nunca cobra repeticiones automáticamente. Ningún resultado con un fallo de comprobación de nivel `Blocker` se trata como utilizable.

## 9. Comprobaciones automáticas y repeticiones dirigidas {#checks-and-repair}

Cada vez que se guarda un artefacto multimedia, la plataforma ejecuta comprobaciones objetivas sin modelo. Cada veredicto es **superado**, **fallido** u **omitido** (por ejemplo, cuando no se declara una imagen de anclaje); un resultado omitido nunca se hace pasar por superado:

| Comprobación | Nivel | Descripción |
| --- | --- | --- |
| Integridad multimedia | Blocker | Las pistas del contenedor o la duración no coinciden con la solicitud |
| Fotogramas negros | Blocker | Los fotogramas completamente negros representan una proporción demasiado alta |
| Anclaje del fotograma inicial | Blocker | El primer fotograma del vídeo no guarda relación esencial con el fotograma inicial entregado al proveedor |
| Silencio | Warning | La mayor parte del audio está en silencio |

Solo un fallo definitivo de nivel Blocker hace que un artefacto no sea utilizable. La revisión visual asíncrona se ejecuta por separado como alertas no intrusivas sin consumir ranuras de vídeo ni activar repeticiones de pago automáticas.

Para ajustar cualquier clip que no te convenza, dile a Zai qué clip y qué cambiar, o lanza una repetición dirigida (**Rehacer**). Cada repetición muestra primero un presupuesto y un resumen explícitos y produce una nueva versión de toma que puedes comparar y alternar en la línea de tiempo de clips. Tu versión seleccionada está protegida por un contador de secuencia monótono para que las tareas antiguas aún en curso nunca sobrescriban tu elección.

## 10. Puntos de confirmación {#review-gates}

Por defecto, Zai avanza de forma automática y se detiene para pedirte confirmación solo en dos tipos de situaciones:

| Situación | Ejemplos |
| --- | --- |
| Gastar dinero o consumir recursos de forma irreversible | Presupuestos de producción, presupuestos de repeticiones dirigidas, pasos que superan una autorización aprobada, cancelar una producción |
| Sobrescribir trabajo que ya has realizado | Sobrescribir un archivo fuente existente, reescribir una propuesta o un ClipOrder que editaste manualmente, reemplazar un estilo visual o una definición de recurso existente |

Acciones como analizar el texto fuente, organizar recursos compartidos, redactar los `ClipOrder` iniciales y actualizar el título y la sinopsis se ejecutan directamente, y Zai te avisa al terminar. La confirmación aparece en el mismo lugar, encima del cuadro de chat, y cualquier confirmación que implique un gasto muestra siempre el importe exacto en USD; si envías un mensaje nuevo mientras hay una tarjeta de confirmación visible, la tarjeta anterior queda anulada y Zai vuelve a empezar con la nueva solicitud.

## 11. Prácticas de coherencia {#consistency-practices}

### Personajes {#consistency-characters}

- Mantén fijas las descripciones de edad, peinado, complexión y vestimenta principal;
- Da rasgos claramente diferenciables a los distintos personajes principales;
- Cuando la historia requiera un cambio de vestuario, registra un recurso de aspecto variante bajo el mismo `group` y haz referencia explícita a su `@[key]` en el prompt del `ClipOrder` en lugar de describir cambios de ropa improvisados.

### Escenas {#consistency-scenes}

- Crea recursos `location` compartidos para las escenas importantes, fijando la distribución espacial y el mobiliario principal;
- Dentro de un mismo tramo de la historia, evita cambios frecuentes e innecesarios de iluminación y momento del día.

### Atrezo y productos {#consistency-props}

- Crea recursos `prop` compartidos para los objetos clave de la historia;
- Para productos, prioriza fotos reales desde varios ángulos;
- No dejes que el modelo rellene por su cuenta textos, logotipos o estructuras importantes;
- Cuando notes desviaciones en los detalles, lanza una repetición dirigida sobre el clip afectado en lugar de intentar disimularlo en clips posteriores.

## 12. Mantener el retrabajo bajo control {#cost-control-practices}

- Rueda primero unos pocos clips para validar el estilo y amplía después el alcance;
- Genera primero las hojas de recursos (`images_only`) para confirmar el aspecto de personajes y ubicaciones antes de iniciar la producción masiva de vídeo;
- Si un solo clip tiene un problema, repite únicamente ese clip en lugar de reiniciar todo el episodio;
- Selecciona cuanto antes tu versión de toma preferida en la línea de tiempo para evitar ambigüedades al exportar.

## 13. Definición de terminado {#definition-of-done}

Un episodio o vídeo corto se considera terminado solo cuando cumple al menos las siguientes condiciones:

- La propuesta creativa, la comparación con la fuente y los `ClipOrder` están confirmados;
- Las hojas de recursos y aspectos de los personajes principales están confirmados;
- Ningún clip tiene un fallo de comprobación de nivel Blocker;
- Los personajes y productos no muestran desviaciones evidentes de identidad y los clips enlazan entre sí con naturalidad;
- La narración y los subtítulos se han revisado;
- El vídeo final exportado desde el `Cut` se reproduce y descarga con normalidad.
