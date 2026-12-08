# Misión 6. Prueba de funcionamiento: Llave y Media

Herramienta: **n8n Cloud** (ver `5-herramientas.md`). El flujo exportado vive en la carpeta `/flujo`.

El proceso tiene dos flujos: uno que arranca cuando el mecánico marca el trabajo como terminado, y otro que corre una vez al día para los recordatorios.

## Flujo 1. Trabajo terminado

**Disparador:** el mecánico envía el formulario de n8n con el folio de la orden.

```mermaid
flowchart TD
    A([Formulario de n8n: folio de la orden]) --> B[1. Buscar la orden en Google Sheets]
    B --> C{¿Existe el folio?}
    C -- No --> X1[Registrar error: folio no encontrado]
    C -- Sí --> D{¿Ya se avisó antes?}
    D -- Sí --> X2[Registrar: orden duplicada, no se envía nada]
    D -- No --> E[2. Leer materiales y mano de obra]
    E --> F{¿El cliente tiene correo y hay líneas?}
    F -- No --> X3[Registrar error: datos incompletos]
    F -- Sí --> G[3. Calcular la cuenta: IVA 16% solo en refacciones]
    G --> H[4. Generar la nota en PDF]
    H --> I[5. Enviar la nota por correo al cliente]
    I --> J[6. Actualizar estado a Avisado y guardar fecha]
    J --> K[(Reporte final: fila en la hoja Registro)]
    X1 --> K
    X2 --> K
    X3 --> K
```

## Flujo 2. Recordatorio a los 3 días

**Disparador:** una vez al día, a una hora fija.

```mermaid
flowchart TD
    A([Horario: una vez al día]) --> B[1. Leer las órdenes con estado Avisado]
    B --> C{¿Pasaron 3 días o más sin recoger?}
    C -- No --> K[(Reporte final: fila en la hoja Registro)]
    C -- Sí --> D[2. Enviar recordatorio por correo]
    D --> E[3. Actualizar estado a Recordado]
    E --> K
```

## Reglas del cálculo

- Las **refacciones** llevan IVA del 16%.
- La **mano de obra** no lleva IVA.
- Total = (suma de refacciones × 1.16) + suma de mano de obra.

## Datos con errores que se van a probar

| Caso | Qué pasa | Resultado esperado |
|---|---|---|
| Folio que no existe | El mecánico escribe un folio inválido | No se envía nada y se registra el error |
| Orden ya avisada | Se envía dos veces el mismo folio | Solo sale un correo |
| Cliente sin correo | La orden no tiene correo registrado | No se envía y se registra el error |
| Orden sin materiales | No hay líneas registradas | No se envía y se registra el error |

## Archivo de versiones

Al terminar de construir, el archivo `flujo/versiones.md` lista las versiones de cada pieza, igual que la ficha de `5-herramientas.md`.

## Video

Video de 2 minutos: [pendiente, se agrega la liga al terminar]
