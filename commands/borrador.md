---
description: Prepara un borrador de factura en Facturium para que lo revises y lo emitas tú
argument-hint: "[cliente y conceptos, por ejemplo Acme SL, 10 horas de consultoría a 50 €]"
---

Usa la skill `facturium` y sigue sus pasos para preparar un borrador de factura.

Lo que pide el usuario: $ARGUMENTS

Pregunta lo que falte en un solo mensaje. Antes de llamar a `create_draft_invoice`, enseña el resumen del borrador y
espera a que el usuario lo confirme. Al terminar, da el enlace `review_url` y recuerda que la factura no existe hasta
que la emita él en Facturium.
