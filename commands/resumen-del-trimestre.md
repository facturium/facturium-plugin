---
description: Resumen orientativo de un trimestre en Facturium (facturación, impuestos, retenciones y gastos)
argument-hint: "[trimestre y año, por ejemplo 3T 2026]"
---

Usa la skill `facturium` y prepara el resumen del trimestre con `quarter_summary`.

Trimestre pedido: $ARGUMENTS. Si está vacío, usa el trimestre en curso. Si estamos en los primeros veinte días de un
trimestre, pregunta si quiere el anterior, que es el que se suele declarar.

Da una tabla por emisor con la base imponible facturada, la cuota de cada impuesto y tipo, el IRPF retenido y los gastos
confirmados con su IVA escrito. No sumes emisores entre sí. Después avisa de lo que falta o no cuenta: gastos sin base,
gastos sin emisor, documentos en otra moneda y documentos anulados o sustituidos. Termina recordando que es una ayuda y
que lo que se declara lo decide el usuario o su gestor.
