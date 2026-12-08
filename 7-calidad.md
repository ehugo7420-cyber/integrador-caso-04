# Misión 7. Calidad: Llave y Media

> Los espacios marcados `[medir]` y `[completar]` se llenan con resultados reales. No se rellenan antes de hacer la prueba.

## 1. Indicadores

Se hace el proceso a mano con 5 registros mientras otra persona lo cronometra, y después se cronometra el proceso automatizado con los mismos 5.

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
|---|---|---|---|
| Tiempo por operación (de «terminado» a nota enviada) | [medir] min | [medir] min | Cronómetro, promedio de 5 órdenes |
| Errores en la nota (cálculo o IVA mal aplicado) | [medir] de 5 | [medir] de 5 | Se comparó cada total contra el cálculo correcto |
| Propio: clientes que recibieron aviso el mismo día | [medir] de 5 | [medir] de 5 | Se revisó la fecha del correo contra la fecha de «terminado» |

## 2. Tabla de pruebas

Datos base: la orden **T-001** tiene 3 refacciones (filtro $200, aceite $400, bujías $400, suma $1,000) y 1 mano de obra ($500).

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| P1 | RF1 | Folio T-001 enviado en el formulario | El proceso arranca y queda registrado en menos de 1 min | [completar] | [completar] |
| P2 | RF2 | Orden T-001 | Lee las 4 líneas | [completar] | [completar] |
| P3 | RF3 | Orden T-001 | Total $1,660 (1,000 × 1.16 + 500) | [completar] | [completar] |
| P4 | RF4 | Orden T-001 | PDF con folio, cliente, 4 líneas, subtotal $1,500, IVA $160 y total $1,660 | [completar] | [completar] |
| P5 | RF5 | 5 órdenes de prueba | Llegan 5 correos con el PDF adjunto | [completar] | [completar] |
| P6 | RF6 | Una orden avisada hace 3 días sin recoger, y otra ya recogida | Recordatorio solo para la primera | [completar] | [completar] |
| P7 | RF7 | Orden T-001 después de enviar la nota | Estado «Avisado» en la hoja | [completar] | [completar] |
| P8 | RF8 | Folio T-001 enviado dos veces | El cliente recibe un solo correo | [completar] | [completar] |
| P9 | RNF1 | Computadora apagada | El recordatorio se envía a la hora programada | [completar] | [completar] |
| P10 | RNF2 | 10 pruebas seguidas | Ninguna nota tarda más de 2 min | [completar] | [completar] |
| P11 | RNF3 | Búsqueda de claves en todo el repositorio | No aparece ninguna clave ni contraseña | [completar] | [completar] |
| P12 | Datos con error | Folio que no existe | No se envía nada y se registra el error | [completar] | [completar] |
| P13 | Datos con error | Orden sin correo del cliente | No se envía y se registra el error | [completar] | [completar] |

## 3. Revisión de código

Se revisa el flujo exportado en `/flujo` contra las reglas de construcción de `5-herramientas.md`.

| Regla | ¿Se cumple? | Hallazgo y corrección |
|---|---|---|
| Un lenguaje por necesidad | [completar] | [completar] |
| Versiones fijadas y coinciden con la ficha | [completar] | [completar] |
| La lógica del IVA no está repetida | [completar] | [completar] |
| Sin páginas web ni interfaz propia | [completar] | [completar] |
| El export del flujo está actualizado en `/flujo` | [completar] | [completar] |
| Claves solo en las credenciales de n8n | [completar] | [completar] |
| Nada en el repositorio que no se pueda explicar | [completar] | [completar] |
