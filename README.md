# Facturium para tu asistente de IA

Conecta tu cuenta de [Facturium](https://facturium.es) a Claude Code o a Codex. El asistente consulta tus facturas,
clientes y gastos, te da el resumen orientativo del trimestre y prepara clientes y borradores de factura.

Nunca emite, anula ni borra facturas. Los borradores los revisas y los emites tú en Facturium.

## Instalar en Claude Code

```bash
claude plugin marketplace add facturium/facturium-plugin
claude plugin install facturium@facturium
```

La primera vez que el asistente use Facturium se abre la página de Facturium. Entras con tu usuario, eliges la cuenta y
los permisos y pulsas «Permitir». No hay que copiar ningún token. También puedes conectarlo antes desde `/mcp`.

Hace falta una cuenta con un plan activo que incluya el acceso a la API.

### Qué trae

- El servidor de Facturium (`https://facturium.es/mcp`), con inicio de sesión OAuth.
- La skill `facturium`, que explica al asistente cómo leer tus datos sin equivocarse con impuestos, anuladas y
  rectificativas.
- Tres comandos:
  - `/facturium:facturas-del-mes [mes]`
  - `/facturium:resumen-del-trimestre [trimestre]`
  - `/facturium:borrador [cliente y conceptos]`

## Instalar en Codex

```bash
codex plugin marketplace add facturium/facturium-plugin
codex plugin add facturium@facturium
```

Al conectar, Codex abre la misma página de Facturium para entrar y dar permisos.

## Desconectar

En Facturium, abre «Conexiones con IA» en el menú de tu perfil y pulsa «Desconectar». Cambiar la contraseña también
desconecta todos los asistentes.

## Ayuda

[Conectar tu asistente de IA](https://facturium.es/es/ayuda/conectar-tu-asistente-de-ia)

## Desarrollo

Para probar el plugin contra el servidor de pruebas sin instalarlo:

```bash
FACTURIUM_MCP_URL=https://test.facturium.es/mcp claude --plugin-dir .
```

El manifiesto de Codex (`mcp.json`) apunta siempre a producción.

---

## English

Connect your Facturium account to Claude Code or Codex. The assistant reads your invoices, customers and expenses,
gives you an indicative quarterly summary, and prepares customers and draft invoices. It never issues, cancels or
deletes an invoice: you review and issue drafts yourself in Facturium. Sign-in uses OAuth, so there is no token to
copy. You need a Facturium plan with API access.
