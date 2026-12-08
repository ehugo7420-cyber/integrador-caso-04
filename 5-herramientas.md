# Misión 5. Las herramientas: Llave y Media

Se compararon tres opciones del catálogo: **n8n Cloud**, **Make** y **Google Apps Script**. Zapier se descartó porque su plan gratis solo permite flujos de 2 pasos y este proceso necesita más.

## 1. Matriz de decisión

Calificación del 1 al 5, multiplicada por el peso.

| Criterio | Peso | n8n Cloud | Make | Apps Script |
|---|---|---|---|---|
| Cumple la restricción del caso (IVA solo en refacciones) | 3 | 5 → 15 | 4 → 12 | 5 → 15 |
| Corre en la nube, sin mi computadora encendida | 3 | 5 → 15 | 5 → 15 | 5 → 15 |
| Tiene el disparador que necesito | 3 | 5 → 15 | 3 → 9 | 4 → 12 |
| La sabemos usar o aprender en el tiempo del proyecto | 2 | 4 → 8 | 2 → 4 | 2 → 4 |
| Es gratis o su versión de prueba alcanza | 1 | 3 → 3 | 4 → 4 | 5 → 5 |
| Se puede exportar y guardar en el repositorio | 1 | 5 → 5 | 4 → 4 | 3 → 3 |
| **Propio:** manda el recordatorio a los 3 días sin que nadie intervenga | 2 | 5 → 10 | 3 → 6 | 5 → 10 |
| **Total ponderado** | | **71** | **54** | **64** |

### Por qué ganó n8n Cloud

- **El disparador ya viene hecho.** n8n trae su propio formulario, que cuenta como «formulario ya hecho», así que el mecánico solo manda el folio al terminar. Con Make o Apps Script habría que armar un Google Forms aparte.
- **Ya la hemos usado,** por eso tiene 4 en «la sabemos usar». Make y Apps Script las verían por primera vez.
- **Su punto débil** es que la prueba dura 14 días y 1,000 ejecuciones, por eso se abre cuando el flujo ya está diseñado y se programa la revisión de recordatorios una vez al día.

## 2. Ficha del stack

| Pieza | Tipo | Versión exacta | Qué hace en mi proyecto | Qué otra opción descarté y por qué |
|---|---|---|---|---|
| n8n Cloud | Herramienta sin código | [completar: se lee en la propia herramienta] | Recibe el formulario, calcula la cuenta, genera la nota y manda los correos | Make: no trae formulario y revisa cada 15 min como mínimo |
| Google Sheets | Servicio o API | [completar] | Guarda las órdenes, sus materiales y su estado | Excel en OneDrive: ya usamos cuenta de Google para el correo |
| Gmail | Servicio o API | [completar] | Envía la nota en PDF y el recordatorio al cliente | Telegram: el cliente del taller usa correo y la nota va adjunta |
| Generador de PDF | [completar al construir] | [completar] | Convierte la nota en un archivo PDF con materiales y costos | [completar al construir] |

## 3. Decisiones de diseño

| Decisión | Opciones | Elegimos | Consecuencia |
|---|---|---|---|
| Cómo se entera el sistema de que el trabajo terminó | Formulario de n8n, Google Forms, correo del mecánico | Formulario de n8n | El mecánico solo escribe el folio; depende de que la prueba de n8n siga activa hasta la demo |
| Dónde guardar las órdenes y los materiales | Google Sheets, Excel en OneDrive, CSV en el repositorio | Google Sheets | El encargado la edita sin instalar nada; no sirve si crecen a miles de filas |
| Cómo mandar el recordatorio de los 3 días | Una espera de 3 días por cada orden, o revisar la hoja una vez al día | Revisar la hoja una vez al día | Gasta solo una ejecución diaria, que cabe en las 1,000 de la prueba; el recordatorio puede llegar hasta un día después |

## 4. Reglas de construcción

- Un solo lenguaje por necesidad: no hay código propio, solo nodos de n8n.
- Las versiones quedan fijadas en el export del flujo y coinciden con la ficha.
- La lógica del IVA vive en un solo nodo, no se repite.
- Sin páginas web: el disparador es el formulario de n8n y el resultado llega por correo y PDF.
- Cada cambio en el flujo se exporta (JSON) a `/flujo` y se sube con un commit.
- Las contraseñas y claves van en las credenciales de n8n, nunca en el repositorio.
- Todo lo que está en el repositorio se puede explicar.
