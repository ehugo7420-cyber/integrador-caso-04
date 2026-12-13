# Misión 7. Calidad: Llave y Media

## 1. Indicadores

**Nota sobre la medición:** el tiempo se cronometró con el celular **una sola vez por método**, con una sola persona, y no es un promedio. Los totales y los avisos sí se revisaron en las 5 órdenes de prueba (T-101 a T-105).

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
|---|---|---|---|
| Tiempo por operación (de «terminado» a nota enviada) | 20 min 50 s (1 orden medida) | 15.55 s (1 orden medida) | Cronómetro del celular, desde que se empieza hasta que llega el correo |
| Errores en la nota (cálculo o IVA mal aplicado) | 0 de 5 | 0 de 5 | Se comparó cada total contra el cálculo correcto |
| Propio: clientes que recibieron aviso el mismo día | 5 de 5 | 5 de 5 | Se revisó que cada correo llegara el mismo día de la prueba |

Con esa medición, el ahorro por operación es de unos 20 minutos 34 segundos (de 20 min 50 s a 15.55 s).

## 2. Tabla de pruebas

Datos base: las órdenes **T-101 a T-105** tienen estos totales correctos (IVA del 16% solo en refacciones): T-101 $1,254, T-102 $1,660, T-103 $2,288, T-104 $1,470 y T-105 $3,010.

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| P1 | RF1 | Folio enviado en el formulario | El proceso arranca en menos de 1 min | Arrancó de inmediato | Sí |
| P2 | RF2 | Orden con 4 líneas | Lee las 4 líneas | Leyó las 4 líneas | Sí |
| P3 | RF3 | T-101 a T-105 | Los 5 totales coinciden con el cálculo correcto | Los 5 totales coincidieron | Sí |
| P4 | RF4 | Una orden | PDF con folio, cliente, líneas, subtotal, IVA y total, sin `undefined` ni corchetes | PDF correcto | Sí |
| P5 | RF5 | 5 órdenes de prueba | Llegan 5 correos con el PDF | Llegaron los 5 con el PDF adjunto | Sí |
| P6 | RF6 | Orden avisada hace 3 días o más, y una reciente | Recordatorio solo para la primera | Se envió el recordatorio cuando pasaron 3 días | Sí |
| P7 | RF7 | Una orden después de enviar la nota | Estado «Avisado» en la hoja | La hoja cambió a «Avisado» con la fecha | Sí |
| P8 | RF8 | El mismo folio enviado dos veces | Un solo correo | Solo salió un correo y quedó el registro de duplicado | Sí |
| P9 | RNF1 | Computadora apagada | El recordatorio se envía a la hora programada | **Pendiente:** se comprueba a las 9:00 del día siguiente con la laptop apagada | [pendiente] |
| P10 | RNF2 | Orden de prueba | La nota llega en menos de 2 min | La orden medida tardó 15.55 s | Sí |
| P11 | RNF3 | Búsqueda de claves en el repositorio | No aparece ninguna clave | No se encontró ninguna | Sí |
| P12 | Datos con error | Folio que no existe | No se envía nada y se registra el error | Quedó el error en `Registro` y no salió correo | Sí |
| P13 | Datos con error | Orden sin correo del cliente | No se envía y se registra el error | Quedó el error en `Registro` y no salió correo | Sí |

## 3. Revisión de código

Se revisó el flujo exportado en `/flujo` contra las reglas de construcción de `5-herramientas.md`.

| Regla | ¿Se cumple? | Hallazgo y corrección |
|---|---|---|
| Un lenguaje por necesidad | Sí | Solo nodos de n8n y expresiones |
| Versiones fijadas y coinciden con la ficha | [completar] | [completar] |
| La lógica del IVA no está repetida | Sí | Vive en un solo nodo, «Calcular cuenta» |
| Sin páginas web ni interfaz propia | Sí | El disparador es el formulario de n8n |
| El export del flujo está actualizado en `/flujo` | Sí | `flujo-1.json` y `flujo-2.json` subidos; se vuelven a exportar si hay cambios |
| Claves solo en las credenciales de n8n | Sí | P11: no hay claves en el repositorio |
| Nada en el repositorio que no se pueda explicar | [completar] | [completar] |

### Problemas encontrados durante la construcción y cómo se corrigieron

- **Texto mal escrito en la hoja** (`referencia` en lugar de `refaccion`, `Termindado` en lugar de `Terminado`): el IVA salía en 0 o la orden se marcaba como duplicada. Se corrigió el texto en la hoja.
- **Nombres de campos mal escritos en los nodos** (un nombre con el valor adentro, `líneas` con acento en lugar de `lineas`): se corrigieron los nombres para que coincidan con la plantilla.
- **Números enviados a Google Docs:** el servicio solo acepta texto, así que los montos se convierten con `toFixed(2)`.
- **Marca con espacio oculto** (`[REFACCIONES]` con un tabulador al final): no se reemplazaba en la nota. Se quitó el tabulador.
- **Observación:** el camino «ya avisada» atiende cualquier estado distinto de `Terminado`, no solo los duplicados.
