# Misión 3. Requisitos: Llave y Media

La restricción del caso (hay refacciones con IVA y mano de obra sin IVA) aparece como el requisito **RF3**.

## Requisitos funcionales

| ID | Requisito | Se cumple si… | Prioridad |
|---|---|---|---|
| RF1 | Cuando el mecánico marca una orden como «Terminado», el sistema arranca el proceso con el folio de esa orden | Al enviar el formulario con un folio válido, el proceso se ejecuta y queda registrado en menos de 1 minuto | Debe |
| RF2 | El sistema lee los materiales y la mano de obra registrados en esa orden | Con una orden de 3 refacciones y 1 concepto de mano de obra, el sistema lee las 4 líneas | Debe |
| RF3 | El sistema calcula la cuenta aplicando IVA solo a las refacciones, y no a la mano de obra | Con refacciones por $1,000 y mano de obra por $500, el total es $1,660 (1,000 × 1.16 + 500) | Debe |
| RF4 | El sistema genera la nota en PDF con los materiales y costos utilizados | El PDF trae folio, cliente, lista de materiales, subtotal, IVA y total, y los números coinciden con los de RF3 | Debe |
| RF5 | El sistema envía la nota en PDF al cliente | Con 5 órdenes de prueba, los 5 correos llegan al cliente con el PDF adjunto | Debe |
| RF6 | Si pasan 3 días y el cliente no ha recogido su auto, el sistema le manda un recordatorio de que debe pasar y pagar el adeudo | Con una orden avisada hace 3 días y sin recoger, se envía el recordatorio, y con una orden ya recogida no se envía | Debe |
| RF7 | El sistema registra el estado de cada orden (Terminado, Avisado, Recordado, Recogido) | Después de enviar la nota, el estado de la orden en la hoja cambia a «Avisado» | Debería |
| RF8 | El sistema evita mandar dos notas por la misma orden | Si se marca «Terminado» dos veces el mismo folio, el cliente recibe un solo correo | Debería |

## Requisitos no funcionales

| ID | Requisito | Se cumple si… | Prioridad |
|---|---|---|---|
| RNF1 | El proceso corre en la nube, sin depender de una computadora del taller encendida | Con la laptop apagada, el recordatorio de los 3 días se envía a la hora programada | Debe |
| RNF2 | El cliente recibe su nota poco después de que el mecánico marca «Terminado» | En 10 pruebas, ninguna nota tarda más de 2 minutos en llegar | Debería |
| RNF3 | Las claves y credenciales no se guardan en el repositorio | Al buscar en todos los archivos del repositorio no aparece ninguna contraseña ni clave | Debe |
