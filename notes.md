# Notas de configuración — OpenClaw

- Canal: bot de Telegram "Geeky". Al primer mensaje respondió "access not configured" y entregó un código de emparejamiento.
- Problema: enviar `openclaw pairing approve telegram <código>` desde el propio chat no sirve; el bot exige que lo apruebe el propietario configurado, por un canal autorizado (la CLI de OpenClaw).
- Tras el emparejamiento, probé consultas simples (clima en La Serena, hora en Italia) para confirmar que el agente respondía.
- Integraciones vía Zapier MCP: registré OpenClaw como cliente y limité el acceso a 3 apps (Google Calendar, Google Docs y Gmail) para no exponer más herramientas de las necesarias.
- Prueba de Calendar: el agente creó el evento "Estudiar OpenClaw" (3 dic, 10:00–11:00) con recordatorio de 30 minutos.
- Prueba de Docs: pedí un documento "openclaw" con un párrafo explicativo; se creó bien, pero tardó unos 5 minutos en responder (18:43 → 18:48).

