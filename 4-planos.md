# Misión 4. Los planos: Llave y Media

## 1. Diagrama de casos de uso

Los actores son el **mecánico** y el **cliente** (personas), y el **temporizador**, la **hoja de cálculo** y el **servicio de correo** (sistemas externos).

```mermaid
flowchart LR
    M([Mecánico])
    C([Cliente])
    T([Temporizador de 3 días])
    H[(Hoja de cálculo)]
    CO[[Servicio de correo]]

    subgraph Sistema[Sistema del taller Llave y Media]
        CU1(CU1. Marcar orden como terminada)
        CU2(CU2. Calcular la cuenta)
        CU3(CU3. Generar nota en PDF)
        CU4(CU4. Enviar nota al cliente)
        CU5(CU5. Registrar estado de la orden)
        CU6(CU6. Recordar al cliente a los 3 días)
    end

    M --> CU1
    CU1 -.->|incluye| CU2
    CU1 -.->|incluye| CU3
    CU1 -.->|incluye| CU4
    CU1 -.->|incluye| CU5
    T --> CU6
    CU2 --- H
    CU5 --- H
    CU4 --- CO
    CU6 --- CO
    CU4 --> C
    CU6 --> C
```

## 2. Diagrama de clases

```mermaid
classDiagram
    class Cliente {
        +String nombre
        +String correo
    }
    class Orden {
        +String folio
        +Date fechaTerminado
        +String estado
        +marcarTerminada()
        +yaFueAvisada() Boolean
        +cambiarEstado(nuevoEstado)
    }
    class LineaOrden {
        +String descripcion
        +String tipo
        +int cantidad
        +float precioUnitario
        +calcularImporte() float
    }
    class Nota {
        +String folio
        +float subtotal
        +float iva
        +float total
        +calcularCuenta()
        +generarPDF()
    }
    class Notificacion {
        +String tipo
        +Date fechaEnvio
        +enviarNota()
        +enviarRecordatorio()
    }

    Cliente "1" --> "*" Orden : trae
    Orden "1" *-- "1..*" LineaOrden : contiene
    Orden "1" --> "1" Nota : genera
    Orden "1" --> "*" Notificacion : dispara
    Notificacion "*" --> "1" Cliente : se envía a
```

El campo `tipo` de `LineaOrden` vale «refacción» o «mano de obra». De ahí sale la regla del caso: el IVA solo se calcula sobre las líneas de tipo refacción.

## 3. Pasos del flujo (los que se usan en la trazabilidad)

1. Recibir el aviso «Terminado» con el folio de la orden
2. Verificar que la orden no se haya avisado antes
3. Leer materiales y mano de obra de la orden
4. Calcular la cuenta (IVA solo en refacciones)
5. Generar la nota en PDF
6. Enviar la nota al cliente
7. Registrar el estado «Avisado»
8. Esperar 3 días y revisar si el cliente ya recogió
9. Enviar el recordatorio si no ha recogido

## 4. Tabla de trazabilidad

| Requisito | Caso de uso | Clase | Paso del flujo |
|---|---|---|---|
| RF1 | CU1. Marcar orden como terminada | Orden | 1. Recibir el aviso «Terminado» |
| RF2 | CU2. Calcular la cuenta | LineaOrden | 3. Leer materiales y mano de obra |
| RF3 | CU2. Calcular la cuenta | Nota, LineaOrden | 4. Calcular la cuenta |
| RF4 | CU3. Generar nota en PDF | Nota | 5. Generar la nota en PDF |
| RF5 | CU4. Enviar nota al cliente | Notificacion, Cliente | 6. Enviar la nota al cliente |
| RF6 | CU6. Recordar al cliente a los 3 días | Notificacion, Orden, Cliente | 8. Esperar 3 días / 9. Enviar el recordatorio |
| RF7 | CU5. Registrar estado de la orden | Orden | 7. Registrar el estado «Avisado» |
| RF8 | CU1. Marcar orden como terminada | Orden | 2. Verificar que no se haya avisado antes |
| RNF1 | CU6. Recordar al cliente a los 3 días | Orden | 8. Esperar 3 días (corre en la nube) |
| RNF2 | CU4. Enviar nota al cliente | Notificacion | 1 a 6 (de «Terminado» al correo) |
| RNF3 | CU4. Enviar nota al cliente | Notificacion | 6. Enviar la nota (las claves no van en el repositorio) |

**Comprobación:** todos los requisitos (RF1 a RF8 y RNF1 a RNF3) aparecen en la tabla con un caso de uso, y las cinco clases (Cliente, Orden, LineaOrden, Nota y Notificacion) aparecen al menos una vez.
