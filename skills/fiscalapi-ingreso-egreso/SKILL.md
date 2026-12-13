---
name: fiscalapi-ingreso-egreso
description: Timbra con Fiscalapi CFDI/Factura de ingreso, CFDI/Factura de egreso (nota de crédito) y CFDI/Factura global sin rechazos del SAT. Decide régimen fiscal y uso CFDI del receptor, objeto de impuesto e impuestos del concepto, método y forma de pago, la relación de la nota de crédito y la información global de público en general, y busca las claves del SAT con la API de catálogos. Úsala cuando vayas a emitir o corregir una factura de ingreso, egreso o global. No la uses para el complemento de pago (usa `fiscalapi-pagos`) ni para un error que ya devolvió la API (usa `fiscalapi-diagnostico`).
---

# CFDI/Factura de ingreso, CFDI/Factura de egreso (nota de crédito) y CFDI/Factura global

Las tres se emiten con `POST /api/v4/invoices`; cambian `typeCode`, el receptor, `relatedInvoices` y `globalInformation`. Antes de escribir el cuerpo, lee la sección del caso (por valores; cambia `invoices-by-value` por `invoices-by-reference` si usas referencias):

| Caso | Sección |
|---|---|
| Factura de ingreso | [Crear factura ingreso](https://docs.fiscalapi.com/invoices-by-value/crear-factura-ingreso.md) |
| Nota de crédito (egreso) | [Crear nota de crédito](https://docs.fiscalapi.com/invoices-by-value/crear-nota-de-credito.md) |
| Factura global (público en general) | [Crear factura global](https://docs.fiscalapi.com/invoices-by-value/crear-factura-global.md) y [Aspectos clave de la factura global](https://docs.fiscalapi.com/global-invoice-info/aspectos-clave-de-la-factura-global.md) |
| Todos los campos | [Modelo factura](https://docs.fiscalapi.com/invoices-by-value/modelo-factura.md) |

El ambiente, la API key y el SDK están en la skill `fiscalapi-integracion`.

## 1. Claves del SAT: búscalas, no las inventes

Cada `...Code` es una clave de un catálogo del SAT ([equivalencias](https://docs.fiscalapi.com/catalogs/catalogos-de-facturacion.md)). Con la API de pruebas:

- Buscar por descripción (mínimo 4 caracteres): `GET /api/v4/catalogs/{catalogo}/{texto}` ([Buscar en un catálogo](https://docs.fiscalapi.com/catalogs/buscar-en-un-catalogo.md)).
- Confirmar una clave: `GET /api/v4/catalogs/{catalogo}/key/{clave}` ([Obtener registro](https://docs.fiscalapi.com/catalogs/obtener-registro-por-id.md)); 404 si no existe.
- El nombre del catálogo distingue mayúsculas: `SatProductCodes` (producto o servicio), `SatUnitMeasurements` (unidad), `SatTaxRegimes`, `SatCfdiUses`, `SatPaymentForms`, `SatPaymentMethods`, `SatTaxObjects`, `SatPeriodicities`, `SatMonths`, `SatRelationshipTypes`.

Una clave que no existe responde 400 en su campo antes de llegar al PAC ([Claves de catálogo del SAT](https://docs.fiscalapi.com/errors/claves-de-catalogo-del-sat.md)).

## 2. Receptor: régimen fiscal y uso CFDI

1. El tipo de persona sale del RFC: 12 caracteres es persona moral, 13 es física.
2. `recipient.taxRegimeCode` debe aplicar a ese tipo de persona ([regímenes](https://docs.fiscalapi.com/catalogs-info/cfdi-40/regimenes-fiscales.md)): 601 solo moral; 612 y 616 solo física; 626 ambas. Si no, CFDI40158.
3. `recipient.cfdiUseCode` debe aplicar al tipo de persona y admitir el régimen del receptor ([usos de CFDI](https://docs.fiscalapi.com/catalogs-info/cfdi-40/usos-de-cfdi.md)). Si no, CFDI40161. G01 y G03 no admiten 616 ni 605; S01 y CP01 admiten cualquier régimen.
4. `recipient.zipCode` es el código postal del domicilio fiscal del receptor, 5 dígitos, el de su constancia.

Fiscalapi valida 2 y 3 antes del PAC y responde 400 en `Recipient.TaxRegimeCode` o `Recipient.CfdiUseCode` ([Mensajes de validación del timbrado](https://docs.fiscalapi.com/errors/mensajes-de-validacion-del-timbrado.md)). Pide los datos fiscales al receptor; no los deduzcas.

## 3. Conceptos e impuestos

- `itemCode` es la clave de producto o servicio (8 caracteres) y `unitOfMeasurementCode` la de unidad; búscalas en el catálogo. Por valores, `itemSku` es obligatorio.
- `taxObjectCode` ([objeto de impuesto](https://docs.fiscalapi.com/catalogs-info/cfdi-40/objeto-imp.md)):
  - `02` (sí objeto de impuesto) exige al menos un impuesto en `itemTaxes`; sin él, la API responde 400 antes de llegar al PAC.
  - `01`, `03`, `04` y `05` no desglosan impuestos: deja `itemTaxes` vacío (CFDI40172).
  - `07` exige IEPS (`003`) y no admite IVA.
  - `06` y `08`: el concepto solo conserva la retención de ISR (`001`), y Fiscalapi descarta sus demás impuestos al timbrar; el total baja en el importe de esa retención ([Modelo factura](https://docs.fiscalapi.com/invoices-by-value/modelo-factura.md)).
- Cada impuesto: `taxCode` (`001` ISR, `002` IVA, `003` IEPS), `taxTypeCode` (`Tasa`, `Cuota` o `Exento`), `taxRate` y `taxFlagCode` (`T` traslado, `R` retención). Una retención no puede ser `Exento`. Con `Cuota`, envía también `base`: las unidades de la cuota (litros, piezas, gramos), obligatoria y mayor que 0. Con `Tasa` o `Exento`, Fiscalapi calcula la base: importe menos descuento y, en el IVA, más el IEPS trasladado del concepto ([bases de los impuestos](https://docs.fiscalapi.com/invoices-by-value/modelo-factura.md)).
- Reglas del SAT que Fiscalapi valida antes de cobrar el timbre y de llegar al PAC, con un 400 en el campo ([Mensajes de validación del timbrado](https://docs.fiscalapi.com/errors/mensajes-de-validacion-del-timbrado.md)):
  - `taxRate` debe estar en `c_TasaOCuota` para ese impuesto, su factor y si es traslado o retención: por ejemplo, el IVA trasladado por `Tasa` admite 0, 0.08 o 0.16, y el ISR retenido de 0 a 0.35 (CFDI40179 en un traslado, CFDI40185 en una retención). Un factor que el catálogo no tiene para ese impuesto, como un IVA por `Cuota`, falla en `taxTypeCode`.
  - El ISR (`001`) solo va como retención (`R`); trasladado, falla en `taxFlagCode`.
  - Un concepto con impuestos necesita base mayor que 0 (CFDI40174 y CFDI40181): `quantity` y `unitPrice` mayores que 0, y `discount` menor que el importe.
  - Por referencias, si un impuesto guardado del producto no cumple estas reglas, la falla va en `Items[n].Id`: corrige los impuestos del [producto](https://docs.fiscalapi.com/products.md).
- Decimales: `quantity`, `unitPrice`, `discount` y `taxRate` admiten hasta 6; Fiscalapi no redondea ([Decimales](https://docs.fiscalapi.com/errors/decimales-de-importes-cantidades-y-tasas.md)). En JavaScript, redondea antes de enviar: `0.1 + 0.2` llega como `0.30000000000000004` y se rechaza.

## 4. Método y forma de pago

- **PUE** (pago en una sola exhibición): ya se pagó o se paga al emitir. `paymentFormCode` es la forma real (`01` efectivo, `03` transferencia, `04` tarjeta de crédito, ...).
- **PPD** (pago en parcialidades o diferido): todavía no se paga. `paymentFormCode` es `99` (por definir), y cada pago posterior se registra con un complemento de pago (skill `fiscalapi-pagos`). Con PPD y otra forma de pago, el PAC rechaza con CFDI40105.
- Catálogos: [formas de pago](https://docs.fiscalapi.com/catalogs-info/cfdi-40/formas-de-pago.md) y [métodos de pago](https://docs.fiscalapi.com/catalogs-info/cfdi-40/metodos-de-pago.md).

## 5. Nota de crédito (egreso)

- `typeCode` `E` y `relatedInvoices: [{ "relationshipTypeCode": "...", "uuid": "<UUID de la factura de ingreso>" }]`; todos los elementos llevan el mismo tipo de relación ([tipos de relación](https://docs.fiscalapi.com/catalogs-info/cfdi-40/tipo-relacion.md)).
  - `01`: descuento o bonificación sobre la factura relacionada.
  - `03`: devolución de mercancía.
  - `07`: aplicación de anticipo (con forma de pago `30`).
- Método `PUE`; la forma de pago es con la que se efectúa la devolución, el descuento o la bonificación (`15` condonación si el ingreso aún no se pagó).
- Concepto típico: `itemCode` `84111506` (servicios de facturación), unidad `ACT`, cantidad 1.
- Primero emite y guarda el `uuid` del ingreso: la nota de crédito no existe sin él.

## 6. Factura global (público en general)

- Receptor: `tin` `XAXX010101000`, `legalName` `PUBLICO EN GENERAL`, `taxRegimeCode` `616`, `cfdiUseCode` `S01` y `zipCode` igual a `expeditionZipCode`. Fiscalapi lo valida antes del PAC: con el RFC genérico, otro régimen responde 400 en `Recipient.TaxRegimeCode` (equivale a CFDI40159) y otro código postal en `Recipient.ZipCode` (CFDI40149), sin consumir timbre.
- `globalInformation` es obligatoria en un ingreso a público en general; sin ella, 400 en `GlobalInformation` (CFDI40130): `periodicityCode` (`01` diario, `02` semanal, `03` quincenal, `04` mensual, `05` bimestral), `monthCode` y `year` ([periodo de facturación](https://docs.fiscalapi.com/global-invoice-info/periodo-de-facturacion.md)).
  - `year` es el de la fecha de la factura o hasta 5 años antes; si no, 400 en `GlobalInformation.Year` (CFDI40136).
  - `monthCode` va de `01` a `12`; solo con `05` (bimestral, emisor en régimen 621) va de `13` a `18`. Si no se cumple, el PAC rechaza: CFDI40132 si hay periodicidad `05` y el emisor no está en 621, y CFDI40134 o CFDI40135 si el mes no corresponde a la periodicidad.
- Método `PUE`. Conceptos: `itemCode` `01010101`, unidad `ACT`, cantidad 1, un concepto por venta o ticket con su folio en `itemSku`. Un concepto lleva una sola tasa por impuesto: una venta con tasas distintas (por ejemplo IVA 16 % y 0 %) va en un concepto por grupo de impuestos, todos con el mismo `itemSku` ([aspectos clave](https://docs.fiscalapi.com/global-invoice-info/aspectos-clave-de-la-factura-global.md)).
- Si las ventas están registradas como tickets en Fiscalapi, usa [Crear factura global de tickets](https://docs.fiscalapi.com/tickets/crear-factura-global-de-tickets.md).

## 7. Antes de timbrar

1. Cada clave del SAT existe en su catálogo; las confirmaste con la API de catálogos.
2. El régimen fiscal, el uso CFDI y el código postal del receptor vienen de su constancia y corresponden a su tipo de persona.
3. Cada concepto con `taxObjectCode` `02` lleva al menos un impuesto; con `01`, `03`, `04` o `05`, `itemTaxes` va vacío.
4. Cada tasa está en `c_TasaOCuota` para su impuesto y factor, el ISR va solo como retención y, con impuestos, el descuento es menor que el importe.
5. Ninguna cantidad, precio, descuento o tasa trae más de 6 decimales.
6. Con PPD, `paymentFormCode` es `99`; con PUE, es la forma real del pago.
7. La nota de crédito relaciona el `uuid` de la factura de ingreso con un solo tipo de relación.
8. La factura global lleva el receptor genérico, `globalInformation` y un `monthCode` que corresponde a la periodicidad (con `05`, el emisor está en régimen 621).
9. Generaste una `Idempotency-Key` para esta factura y la guardaste: si la respuesta no llega, reintenta con ella (sección 6 de la skill `fiscalapi-integracion`).

Guarda el `id` y el `uuid` que devuelve la API. Si el PAC rechaza, busca el código en [Errores CFDI 4.0](https://docs.fiscalapi.com/errors/cfdi-40/errores-cfdi-4-0.md) o usa la skill `fiscalapi-diagnostico`. Para cancelar, consultar el estatus ante el SAT o descargar el XML y el PDF, usa la skill `fiscalapi-ciclo-de-vida`; ahí está también cómo se comporta el estatus en el ambiente de pruebas.
