---
name: fiscalapi-diagnostico
description: Diagnostica una respuesta de error de la API de Fiscalapi (CFDI 4.0) y propone la corrección. Distingue una validación de Fiscalapi (400 con propertyName), un rechazo del PAC o del SAT (código como CFDI40147, CRP20101, NOM5 o CP101 en message), un conflicto o rechazo de la llave de idempotencia (409, 422), una llave privada del CSD o de la FIEL guardada sin contraseña (422), un error de credenciales, saldo o límite (401, 403, 429) y un error del servidor (5xx), y lleva a la página de docs.fiscalapi.com con la causa. Úsala cuando una llamada a Fiscalapi falla al timbrar, cancelar o consultar. No la uses para diseñar una factura nueva ni para errores de tu propio código que no vienen de la API.
---

# Diagnóstico de errores de Fiscalapi

Toda respuesta de Fiscalapi es un `ApiResponse` con `succeeded`, `message`, `details`, `data`, `httpStatusCode` y `traceIdentifier`, el identificador de la petición que soporte necesita en un 5xx. El modelo completo está en [ApiResponse](https://docs.fiscalapi.com/api-response.md).

Lee la respuesta completa antes de proponer un cambio. No inventes la causa: la tabla o la sección enlazada es la fuente. Si la respuesta viene de un SDK, el `data` de un error no queda en `data`: .NET, Python y Java lo ponen en `ErrorData`, `error_data` o `getErrorData()`, y Node cambia `message` y `details` (ver la referencia de SDK de la skill `fiscalapi-integracion`).

## 1. Árbol de decisión

1. **¿`data` es una lista de fallas con `propertyName`?** Es una **validación de Fiscalapi**: la solicitud no llegó al PAC y no consume timbre.
   - `propertyName` es la ruta del campo en el request (por ejemplo, `Items[0].ItemTaxes[0].TaxCode`). Corrige ese campo; no te guíes por el texto.
   - Modelo de cada falla: [ValidationFailure](https://docs.fiscalapi.com/api-response.md#validationfailure).
   - Mensajes propios del timbrado: [Mensajes de validación del timbrado](https://docs.fiscalapi.com/errors/mensajes-de-validacion-del-timbrado.md).
   - Decimales, longitudes, claves de catálogo y listas con `null`: [Decimales](https://docs.fiscalapi.com/errors/decimales-de-importes-cantidades-y-tasas.md), [Valores que no caben en la factura](https://docs.fiscalapi.com/errors/valores-que-no-caben-en-la-factura.md), [Claves de catálogo del SAT](https://docs.fiscalapi.com/errors/claves-de-catalogo-del-sat.md) y [Elementos null en listas](https://docs.fiscalapi.com/errors/elementos-null-en-listas.md).
   - Varias reglas del SAT se validan antes de cobrar el timbre y de llegar al PAC, y la mayoría de sus mensajes cita entre paréntesis el código que el PAC respondería. No es un rechazo del PAC: corrige el campo. Son la tasa o cuota de `c_TasaOCuota`, el ISR solo como retención, la retención `Exento` y la base mayor que 0 del concepto (CFDI40174, CFDI40179, CFDI40181, CFDI40184 y CFDI40185); las tasas del documento pagado (CRP20253, CRP20260 y CRP20272); el `taxObjectCode` del documento pagado contra sus `paidInvoiceTaxes` (CRP20245, CRP20246, CRP20247, CRP20278 y CRP20279), y el importe negativo de un impuesto local (CFDI40119).
   - Con `Idempotency-Key`, un 400 de validación no queda guardado: corrige el campo y reintenta con la misma llave.

2. **¿`message` empieza con un código seguido de ` - `?** Es un **rechazo del PAC o del SAT**: no se timbró y no consume timbre. El código es lo que va antes de ` - `; `details` trae el detalle del PAC. Busca la fila del código en su tabla:

   | El código empieza con | Tabla |
   |---|---|
   | `CFDI40` | [Errores CFDI 4.0](https://docs.fiscalapi.com/errors/cfdi-40.md) |
   | `CRP` | [Errores Pagos 2.0](https://docs.fiscalapi.com/errors/pagos-20.md) |
   | `NOM` | [Errores Nómina 1.2](https://docs.fiscalapi.com/errors/nomina-12.md) |
   | `CP` | [Errores Carta Porte 3.1](https://docs.fiscalapi.com/errors/carta-porte-31.md) |
   | `CCE` | [Errores Comercio Exterior 2.0](https://docs.fiscalapi.com/errors/comercio-exterior-20.md) |
   | `CACFDI` (al cancelar) | [Cancelar factura](https://docs.fiscalapi.com/invoices-by-value/cancelar-factura.md) |

   - Si la tabla no tiene el código, la causa es el texto de `message` y `details`.
   - Corrige el dato y vuelve a timbrar: un rechazo es definitivo para esa solicitud. Con `Idempotency-Key`, el rechazo queda guardado: emite la versión corregida con una llave nueva.

3. **¿Es un 5xx?** Es un **error del servidor**: no se resuelve cambiando los datos. Ver [Errores del servidor](https://docs.fiscalapi.com/errors/errores-del-servidor.md).
   - Si trae en `message` un código seguido de ` - `, no es un error del servidor sino un rechazo del PAC o del SAT: aplica el paso 2.
   - Un 500 al timbrar es un **resultado incierto**: el CFDI pudo quedar timbrado. Con `details` `No recibimos a tiempo la confirmación del timbrado...`, Fiscalapi verifica si se timbró. Con `Idempotency-Key`, repite la solicitud con la misma llave: responde 409 durante la verificación y después la factura, o la emite de nuevo si no se timbró ([Resultado por confirmar](https://docs.fiscalapi.com/idempotent-requests/resultado-por-confirmar.md)). Sin llave, o ante otro 500, no emitas de nuevo a ciegas: espera 10 minutos, búscala con [Listar facturas](https://docs.fiscalapi.com/invoices-by-value/listar-facturas.md) y, si no aparece, escribe a soporte con el `traceIdentifier` antes de emitirla con una llave nueva.
   - Un **502 al firmar la Carta Manifiesto** dice que el PAC no firmó (`No pudimos completar la firma de la carta manifiesto con el PAC...`) o no confirmó la firma (`No pudimos confirmar con el PAC si la carta manifiesto quedó firmada...`). Reenvía la misma e.firma en unos minutos: Fiscalapi verifica con el PAC si quedó firmada antes de firmar otra vez. Con `Idempotency-Key`, el 502 queda guardado: reenvía con una llave nueva ([Firmar Carta Manifiesto](https://docs.fiscalapi.com/manifests/firmar-carta-manifiesto.md)).
   - Un **503 con `Retry-After`** (por ejemplo, por alta demanda, aunque no hayas superado tus límites) dice que la operación no se ejecutó y la llave queda libre: espera esos segundos y repite con la misma `Idempotency-Key` ([Respuesta 503](https://docs.fiscalapi.com/rate-limits/respuesta-503.md)).
   - Un **timeout o un error de red** no es un 5xx del API: la respuesta no llegó. Con `Idempotency-Key`, reintenta con la misma llave y el mismo cuerpo; sin llave, trátalo como el 500 de arriba. En Node, un 500 sin `traceIdentifier` es un timeout del cliente. Reglas en la sección 6 de la skill `fiscalapi-integracion`.

4. **¿Otro 4xx?** Lee `details`:
   - **401:** falta o no es válida la API key o el tenant (`Missing required http X-API-KEY.`, `Invalid API KEY`, `Invalid tenant key`). Revisa las variables de entorno y que la API key sea del mismo ambiente que la URL ([Persona autenticada](https://docs.fiscalapi.com/me.md)).
   - **403:** falta un permiso, la suscripción o el saldo (`Saldo insuficiente. Disponible: n, Requerido: m`). Con `Idempotency-Key`, el 403 queda guardado: después de comprar timbres, reintenta con una llave nueva. En una cuenta con Pago por uso, el saldo insuficiente también sale cuando se agota el límite de consumo o cuando una orden vencida suspende los créditos: el owner paga la orden pendiente o compra un paquete ([Consumo mensual](https://docs.fiscalapi.com/monthly-usage.md)).
   - **404:** [Recurso no encontrado](https://docs.fiscalapi.com/errors/recurso-no-encontrado.md).
   - **409:** distingue por `details`:
     - Otra petición con la misma `Idempotency-Key` sigue en proceso: espera los segundos de `Retry-After` y repite con la misma llave y el mismo cuerpo.
     - La solicitud con esa llave no terminó y su resultado está por confirmar (`Estamos verificando si esta operación se completó...`): espera los segundos de `Retry-After` y repite igual. No uses una llave nueva: podrías duplicar la operación. Si continúa después de una hora, deja de repetir y consulta el recurso, porque pasadas 24 horas la misma llave ejecuta la operación otra vez ([Resultado por confirmar](https://docs.fiscalapi.com/idempotent-requests/resultado-por-confirmar.md)).
     - Otra petición modificó el registro entre su lectura y su escritura: vuelve a consultarlo y repite ([Restricciones de los datos y concurrencia](https://docs.fiscalapi.com/errors/errores-del-servidor.md)).
     - El SAT rechazó de forma definitiva una solicitud de descarga masiva (`El SAT no aceptó la solicitud. CodEstatus: <código>. <mensaje>`; el código y el mensaje van en `data`): repetirla igual da el mismo resultado. Corrige la causa; con el código 5005, cambia el rango de fechas. Otros rechazos del SAT y su falta de respuesta responden 502 ([Crear solicitud](https://docs.fiscalapi.com/download-requests/crear-solicitud.md)).
     - Un ticket con la misma serie y folio ya está activo: no lo repitas; el existente va en `data.existingTicketId` ([Crear ticket](https://docs.fiscalapi.com/tickets/crear-ticket.md)).
     - Al firmar la Carta Manifiesto, otra firma con el mismo certificado sigue en curso (`La carta manifiesto de este certificado (.cer) ya se está firmando...`): espera su respuesta. O Fiscalapi todavía verifica con el PAC una firma sin confirmar (`Estamos verificando con el PAC si la carta manifiesto quedó firmada...`): reenvía la firma en unos minutos. Si enviaste `Idempotency-Key`, este 409 queda guardado: reenvía con una llave nueva ([Firmar Carta Manifiesto](https://docs.fiscalapi.com/manifests/firmar-carta-manifiesto.md)).
   - **422:** distingue por `details`:
     - El SAT rechazó una cancelación (`SAT <código>: <descripción>`; `message` es el genérico y el acuse va en `data`): la factura no cambió de estado. Ver [Cancelar factura](https://docs.fiscalapi.com/invoices-by-value/cancelar-factura.md) y [qué hacer ante un rechazo](https://docs.fiscalapi.com/cancel-invoice-tutorial/que-hacer-ante-un-rechazo.md).
     - La `Idempotency-Key` ya se usó con otra petición: el reintento no mandó los mismos bytes (cuerpo, ruta, query o `X-TIME-ZONE`). Si es la misma operación, reenvía el cuerpo original; si es otra operación, usa una llave nueva ([Solicitudes idempotentes](https://docs.fiscalapi.com/idempotent-requests.md)).
     - Un ticket con un total que no cuadra o una fecha de pago futura ([Crear ticket](https://docs.fiscalapi.com/tickets/crear-ticket.md)).
     - Al firmar la Carta Manifiesto, el PAC no reconoce el certificado como una FIEL emitida por el SAT (`El certificado (.cer) no es una FIEL emitida por el SAT.`): revisa que el certificado (.cer) sea la e.firma que el SAT emitió para ese RFC. Si enviaste `Idempotency-Key`, este 422 queda guardado: reenvía con una llave nueva ([Firmar Carta Manifiesto](https://docs.fiscalapi.com/manifests/firmar-carta-manifiesto.md)).
     - La llave privada (.key) guardada no tiene su contraseña (`La llave privada (.key) del CSD del RFC <rfc> no tiene su contraseña guardada...`, o `de la FIEL`): ocurre al timbrar, calcular o cancelar con el CSD guardado del emisor, o al crear una solicitud o una regla de descarga masiva con la FIEL guardada. No llegó al PAC ni al SAT y no consume timbre. Vuelve a cargar el certificado (.cer) y la llave privada (.key) con su contraseña ([Subir certificados](https://docs.fiscalapi.com/tax-files/subir-certificados.md)) y repite; si timbraste con `Idempotency-Key`, este 422 queda guardado, así que usa una llave nueva ([Certificados y llaves privadas](https://docs.fiscalapi.com/errors/certificados-y-llaves-privadas.md)).
     - La persona emisora del ticket no tiene un CSD vigente, también si la llave privada (.key) de su CSD está guardada sin contraseña (`La persona emisora no tiene un CSD vigente (certificado y llave privada): cárgalo para ingerir tickets.`): ocurre al crear un ticket, antes de cobrar el crédito de ticket. Carga el certificado (.cer) y la llave privada (.key) con su contraseña ([Subir certificados](https://docs.fiscalapi.com/tax-files/subir-certificados.md)) y repite; si enviaste `Idempotency-Key`, este 422 queda guardado, así que usa una llave nueva ([Crear ticket](https://docs.fiscalapi.com/tickets/crear-ticket.md)).
   - **429:** se superó un [límite de uso](https://docs.fiscalapi.com/rate-limits.md) de la cuenta y la operación no se ejecutó: espera los segundos de `Retry-After` y repite, con la misma `Idempotency-Key` si la enviaste. `RateLimit-Reason` da el motivo: con `rate`, superaste las solicitudes por minuto, así que baja el ritmo; con `concurrency`, tienes el máximo de solicitudes en curso, así que envía menos a la vez. Todas las API keys de la cuenta comparten los límites: otra API key no los amplía.
   - **400 sin lista de fallas en `data`:** por ejemplo, una restricción de los datos (registro duplicado, relacionado inexistente, dato obligatorio faltante, longitud o formato inválido; tabla en [Restricciones de los datos y concurrencia](https://docs.fiscalapi.com/errors/errores-del-servidor.md)), un `Idempotency-Key` con formato inválido o un certificado ilegible ([Certificados y llaves privadas](https://docs.fiscalapi.com/errors/certificados-y-llaves-privadas.md)). El motivo va en `details`.
   - **413:** el cuerpo excede el tamaño máximo. **425:** el paquete de una descarga masiva todavía no está listo; espera `Retry-After`.

## 2. Cómo responder

- Di de qué tipo es el error (validación, rechazo del PAC, error del servidor, timeout u otro 4xx) y por qué.
- Cita el campo (`propertyName`) o el código, y la fila o sección enlazada que explica la causa.
- Di si se puede reintentar y con qué llave: la misma (timeout, error de red, 409 en proceso, 400 de validación corregido) o una nueva (otra operación, un rechazo del PAC corregido, o tras resolver un 403 o el 422 de la llave sin contraseña).
- Propón el cambio concreto en el código del proyecto.
- Nunca pidas ni escribas una API key de producción: la API key va en variables de entorno.
