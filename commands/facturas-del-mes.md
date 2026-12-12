---
description: Lista las facturas emitidas en un mes en Facturium, con sus totales
argument-hint: "[mes, por ejemplo noviembre 2026]"
---

Usa la skill `facturium` y lista las facturas emitidas en el mes pedido con `list_invoices` (estado `sent`).

Mes pedido: $ARGUMENTS. Si está vacío, usa el mes en curso.

Recorre todas las páginas. Enseña una tabla con fecha, número, cliente, base imponible y total, ordenada por fecha.
Debajo, da la suma de bases y la de totales por emisor y por moneda. Marca aparte las anuladas (`verifactu_status`
`canceled`) y las sustituidas por otro documento (`superseded`) y no las cuentes en la suma. Las rectificativas por
diferencias sí cuentan y suman o restan a su original.
