# Nexo: mesa de ayuda SAP FI con agentes de IA

Proyecto integrador del curso de automatización con IA, construido en n8n.
**Autora:** Estela Martinez

Nexo atiende consultas de usuarios contables sobre errores en SAP FI. Recibe un correo, busca el caso en una base de incidencias conocidas, recuerda las consultas anteriores de esa persona, actualiza el CRM y deja la respuesta en borrador para que alguien la revise antes de enviarla.

## Estado del proyecto

Este repositorio contiene la entrega del módulo 4. Los módulos anteriores están en [`proyecto-integrador-n8n`](https://github.com/estemartinez87-cell/proyecto-integrador-n8n).

| Módulo | Qué suma | Archivos |
|---|---|---|
| M1 | Agente base con una herramienta | [`checkpoint1_estela_martinez.json`](https://github.com/estemartinez87-cell/proyecto-integrador-n8n/blob/main/checkpoint1_estela_martinez.json) |
| M2 | Manager y dos Workers | [Informe](https://github.com/estemartinez87-cell/proyecto-integrador-n8n/blob/main/preentrega_modulo2_martinez_estela.pdf), [`Worker 1`](worker1_modulo2_martinez_estela.json), [`Worker 2`](worker2_modulo2_martinez_estela.json) |
| M3 | Memoria persistente y resumen automático | [Informe](https://github.com/estemartinez87-cell/proyecto-integrador-n8n/blob/main/PreEntrega_Modulo3_EstelaMartinez.pdf) |
| **M4** | **CRM, correo y canal del equipo** | [`checkpoint4_estela_martinez.json`](checkpoint4_estela_martinez.json) |

---

# Módulo 4: integraciones

## Conexiones activas

Las tres herramientas se conectan mediante OAuth2.

| Rol | Herramienta | Credencial en n8n |
|---|---|---|
| CRM | Zoho CRM | Zoho account 3 |
| Casilla de correo | Gmail | Gmail account 2 |
| Canal del equipo | Slack | Slack account 3 |

![Sección Credentials de n8n con Zoho, Gmail y Slack conectados](modulo4_credenciales.png)

## Recorrido

```mermaid
flowchart TD
    A[Gmail Trigger] --> B{"① ¿Es auto-reply?"}
    B -- Sí --> X[Descartar]
    B -- No --> C[Memoria en Airtable]
    C --> D[Agente y Workers]
    D --> E["④ Limpiar payload"]
    E --> F["② Look up en Zoho CRM"]
    F -- Existe --> G[Actualizar contacto]
    F -- No existe --> H[Crear contacto]
    F -- Zoho no responde --> I
    G --> I["③ Create Draft en Gmail"]
    H --> I
    I --> J[Aviso en Slack]
```

![Recorrido completo de un correo, con los nodos ejecutados en verde](modulo4_recorrido_completo.png)

## Los cuatro controles

| Control | Nodo | Qué evita |
|---|---|---|
| ① IF anti auto-reply | `¿Es auto-reply?` | El bucle infinito de respuestas automáticas |
| ② Look up antes de crear | `Look up - Contactos Zoho` | Contactos duplicados (error 409) |
| ③ Create Draft | `Create Draft - Aprobación humana` | Enviar un correo sin revisión humana |
| ④ Set de limpieza | `Limpiar payload` y `¿Email válido?` | Datos mal formados (error 400) |

### ① Filtro anti auto-reply

Es el primer nodo después del disparador. Descarta el correo si se cumple alguna de estas condiciones:

- El asunto contiene expresiones como *Auto-reply*, *Out of office*, *Undeliverable* o *Respuesta automática*.
- El remitente es una casilla genérica, como `no-reply@`, `mailer-daemon@` o `postmaster@`.
- Los encabezados indican un envío automático.

Prueba con el asunto `Auto-reply: NEXO`: el flujo se detiene sin consultar al modelo, al CRM ni a Gmail.

![El correo automático termina en el nodo Descartar](modulo4_filtro_auto_reply.png)

### ② Búsqueda antes de crear

El flujo busca el correo del remitente entre los contactos de Zoho. Si existe, actualiza su descripción. Si no existe, lo crea. Si Zoho no responde, **no crea nada** y lo informa en Slack, porque sin una búsqueda confiable podría generar un duplicado.

### ③ Aprobación humana

La única operación de salida de Gmail es *Create Draft*. La respuesta queda como borrador en el mismo hilo hasta que una persona la revise y la envíe.

![Borrador generado con la solución de la incidencia INC-001](modulo4_borrador_gmail.png)

### ④ Limpieza de datos

Antes del CRM y del borrador, un nodo Set conserva solo los campos necesarios: remitente, asunto, texto de la respuesta, estado del caso e identificador del hilo. Después se verifica que el correo tenga un formato válido. El aviso de Slack usa otro nodo Set, sin el cuerpo del mensaje ni archivos adjuntos.

## Mínimo privilegio

| Herramienta | Lee | Escribe |
|---|---|---|
| Gmail | Solo correos no leídos con `NEXO` en el asunto, de a uno por vez | Solo borradores |
| Zoho CRM | Correo, nombre y apellido de los contactos | La descripción, o los datos básicos de un contacto nuevo. No elimina |
| Slack | Nada | Mensajes en el canal `log-agente` |

Estos límites se aplican en la configuración de cada nodo. Los permisos OAuth2 que solicita n8n para cada servicio son más amplios y están predefinidos por la plataforma.

## Pruebas realizadas

| Correo | Resultado |
|---|---|
| Error F5 201 al contabilizar en FB60 | Contacto actualizado y borrador con los pasos de INC-001 |
| Mensaje sin texto, solo con la firma del teléfono | Clasificado como dudoso y derivado a un supervisor |
| `Auto-reply: NEXO` | Descartado, sin borrador |

## Cómo importarlo

**Requisitos:** n8n y cuentas de Anthropic, Google, Zoho CRM, Slack y Airtable.

1. Importar los dos Workers y después `checkpoint4_estela_martinez.json`.
2. En los nodos `Ejecutar Worker 1` y `Ejecutar Worker 2`, elegir cada Worker de la lista.
3. Seleccionar las credenciales propias en cada nodo.
4. En Airtable, crear una tabla con las columnas `Session_ID`, `Nombre del usuario`, `Fecha de actualización`, `Resumen consolidado`, `Estado del caso` y `Datos clave`, y elegirla en los cuatro nodos de Airtable.
5. En Google Sheets, crear una planilla con la pestaña `Incidencias` y elegirla en el Worker 1. Las columnas son `id_incidencia`, `categoria`, `transaccion`, `codigo_error`, `sintoma`, `causa`, `solucion`, `estado` y `responsable`.
6. Enviar un correo con `NEXO` en el asunto y ejecutar el flujo desde Gmail Trigger.

## Seguridad

- Los archivos exportados no incluyen claves ni contraseñas.
- Las incidencias y los contactos ficticios son datos de ejemplo, sin información de clientes.
- Las imágenes fueron recortadas para no mostrar direcciones de correo personales.
