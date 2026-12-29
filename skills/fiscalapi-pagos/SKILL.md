---
name: fiscalapi-pagos
description: Timbra con Fiscalapi el CFDI/Factura de pago (complemento de recepción de pagos 2.0, REP, tipo P) de una factura PPD, en una o varias parcialidades. Decide si hace falta (PUE o PPD), arma `complement.payment` con saldo anterior, importe pagado y saldo insoluto, el número de parcialidad, el tipo de cambio y la equivalencia, y los impuestos del documento pagado. Úsala cuando el receptor pague una factura con método PPD o te pidan un REP. No la uses para la factura original (usa `fiscalapi-ingreso-egreso`) ni para un error CRP que ya devolvió la API (usa `fiscalapi-diagnostico`).
---

# CFDI/Factura de pago (complemento de recepción de pagos 2.0)

Una factura con método de pago **PUE** ya está pagada: no lleva complemento. Una factura con método de pago **PPD** (y forma de pago `99`, por definir) se paga después, y cada pago se registra con un CFDI de tipo `P` que relaciona el UUID de la factura. El SAT pide emitirlo a más tardar el día 5 del mes siguiente al pago.

Antes de escribir el cuerpo, lee [Crear factura de pago](https://docs.fiscalapi.com/invoices-by-value/crear-factura-de-pago.md) (por referencias: [esta sección](https://docs.fiscalapi.com/invoices-by-reference/crear-factura-de-pago.md)). Los campos de `complement.payment` están en [Modelo factura](https://docs.fiscalapi.com/invoices-by-value/modelo-factura.md). El ambiente, la API key y el SDK están en la skill `fiscalapi-integracion`.

## 1. Comprobante de pago

Se emite con `POST /api/v4/invoices`. Manda:

- `typeCode` `P`, `currencyCode` `XXX` (cualquier otra responde 400), `exchangeRate` 1 u omitido, `exportCode` `01`, `series`, `date`, `expeditionZipCode`, `issuer` y `recipient` (el mismo receptor de la factura).
- `complement.payment` con el pago (sección 2).

**No mandes** `paymentFormCode`, `paymentMethodCode` ni `paymentConditions` en la raíz: el CFDI de pago no los lleva y el PAC lo rechaza (CRP20105, CRP20106, CRP20107). La forma de pago va dentro de `complement.payment`. Tampoco mandes `items`: la API arma el concepto (`84111506`, `ACT`, "Pago", importe 0), fija el uso CFDI en `CP01` y calcula los totales del pago.

## 2. Pago y documentos pagados

`complement.payment`:

| Campo | Qué es |
|---|---|
| `paymentDate` | Fecha y hora en que se recibió el pago (sin zona, `yyyy-MM-ddTHH:mm:ss`) |
| `paymentFormCode` | Forma real del pago (`03` transferencia, `01` efectivo, ...); nunca `99` (CRP20212) |
| `currencyCode` y `exchangeRate` | Moneda del pago y su tipo de cambio: con `MXN`, 1 u omitido; con otra moneda es obligatorio y mayor que 0, y en `USD` no puede ser 1 |
| `amount` | Monto total recibido |
| `paidInvoices` | Una entrada por factura que cubre este pago |
| `paymentTypeCode`, `base64PaymentCertificate`, `paymentOriginalString` y `signatureValue` | Opcionales: los datos del comprobante SPEI. Van los cuatro o ninguno, con `paymentTypeCode` `01` y `paymentFormCode` `03`; el certificado y el sello, en base64. Si no, la API responde 400 |

Cada `paidInvoices[]`:

- `uuid` de la factura PPD; `series` y `number` son opcionales.
- `currencyCode` de la factura y `equivalence`: 1 si es la misma moneda del pago; si no, las unidades de la moneda de la factura por cada unidad de la del pago.
- `partialityNumber`: 1 en el primer pago de esa factura y consecutivo en los siguientes.
- `previousBalance`: en la primera parcialidad, el total de la factura; después, el saldo insoluto del pago anterior. Mayor que 0.
- `paymentAmount`: lo que este pago abona a esa factura. Mayor que 0.
- `remainingBalance` = `previousBalance` menos `paymentAmount`, nunca negativo (CRP20244).
- `taxObjectCode` y `paidInvoiceTaxes`: ver la sección 3.

**Tu sistema lleva el saldo de cada factura PPD.** La API toma `uuid`, `partialityNumber` y los saldos tal como llegan, y el PAC rechaza lo incongruente. Guarda el saldo y el número de parcialidad de cada factura PPD al emitir cada pago. Con la misma moneda, la suma de los `paymentAmount` no puede pasar de `amount` (CRP20217).

## 3. Impuestos del documento pagado

`taxObjectCode` repite el objeto de impuesto de la factura. Fiscalapi lo valida contra `paidInvoiceTaxes` antes de cobrar el timbre y de llegar al PAC, y responde 400 en el campo ([Modelo factura](https://docs.fiscalapi.com/invoices-by-value/modelo-factura.md), [Mensajes de validación del timbrado](https://docs.fiscalapi.com/errors/mensajes-de-validacion-del-timbrado.md)):

| `taxObjectCode` | `paidInvoiceTaxes` |
|---|---|
| `01`, `03`, `04` y `05` | Vacío: el documento pagado no desglosa impuestos (CRP20247) |
| `02` | Al menos un impuesto (CRP20246) |
| `06` y `08` | Solo retenciones de ISR (`001`), o ninguno: no admite IVA ni IEPS (CRP20278) |
| `07` | Al menos un IEPS (`003`) trasladado; no admite IVA (CRP20279) |

Una clave fuera de `c_ObjetoImp` (CRP20245), o una clave que falta (el PAC respondería CFDI40170), responde 400 en `taxObjectCode`.

- Cada impuesto lleva `base`, `taxCode`, `taxTypeCode`, `taxRate` y `taxFlagCode` como en la factura. La `base` es **proporcional a lo pagado**: si se paga la mitad de una factura de 1,000 + IVA, la base del IVA es 500. Fiscalapi calcula el importe de cada impuesto y los totales del pago a partir de esa base. Manda siempre `base`: si la omites, la API toma `paidInvoices[].subTotal` como base del ISR y del IEPS, y en el IVA le suma el IEPS trasladado del mismo documento; con tasas distintas del mismo impuesto eso no basta. Un impuesto por `Cuota` exige su `base` en unidades.
- `taxRate` debe estar en `c_TasaOCuota`: el IVA trasladado admite 0, 0.08 o 0.16; el IVA retenido, de 0 a 0.16; el ISR retenido, de 0 a 0.35, y el IEPS, los valores de su tabla. El ISR (`001`) solo va como retención (`R`). Si no, la API responde 400 en `taxRate`, `taxTypeCode` o `taxFlagCode` antes de llegar al PAC (CRP20260 en un traslado y CRP20253 en una retención; con un valor fijo, la regla cubre también la tasa del total del pago, CRP20272).
- Decimales: hasta 6 en importes y tasas, 10 en `equivalence`; Fiscalapi no redondea.

## 4. Antes de timbrar

1. La factura es PPD y tienes su `uuid`, su total y los pagos previos.
2. `partialityNumber` y `previousBalance` siguen al pago anterior; `remainingBalance` cuadra.
3. El `taxObjectCode` de cada documento pagado cuadra con sus `paidInvoiceTaxes` (tabla de la sección 3), y cada tasa está en `c_TasaOCuota`.
4. La forma del pago no es `99` y, si mandas cuentas o RFC bancarios, la forma los admite (CRP20221 a CRP20228).
5. No hay `paymentFormCode` ni `paymentMethodCode` en la raíz.
6. Generaste una `Idempotency-Key` para este pago y la guardaste: si la respuesta no llega, reintenta con ella (sección 6 de la skill `fiscalapi-integracion`). Un CFDI de pago duplicado descuadra la parcialidad y los saldos que lleva tu sistema.

Si el PAC rechaza, busca el código en [Errores Pagos 2.0](https://docs.fiscalapi.com/errors/pagos-20/errores-pagos-2-0.md) o usa la skill `fiscalapi-diagnostico`. Para cancelar, consultar el estatus ante el SAT o descargar el XML y el PDF, usa la skill `fiscalapi-ciclo-de-vida`.
