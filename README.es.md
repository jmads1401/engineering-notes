# Notas de ingeniería

Escritos de construir y operar [DateO](https://dateoapp.com) — un asistente de
agenda multi-tenant que atiende mensajes de WhatsApp para clínicas y pequeños
negocios, y reserva citas en un calendario real.

El producto es cerrado. Esto es lo que generaliza: decisiones, el razonamiento
detrás, y los fallos que me hicieron cambiar de opinión.

*[Read this in English](README.md)* — las notas están escritas en inglés.

---

**Empieza aquí: [Architecture](ARCHITECTURE.md)** — un turno de punta a punta,
las decisiones detrás y lo que cuestan. (En inglés, como las notas.)

## Las notas

| | |
|---|---|
| **[Code decides, the model phrases](notes/01-code-decides-model-phrases.md)** | Sacar la decisión de la salida del LLM y meterla en el backend. El cambio que eliminó más clases de bug. |
| **[Guarding LLM output](notes/02-guarding-llm-output.md)** | Dos jueces más un validador determinista. Por qué "pregúntale a otro LLM si esto está bien" no funciona, y qué sí. |
| **[Testing conversations, not messages](notes/03-testing-conversations.md)** | Los bugs que solo existen en secuencia, y por qué extraer una función pura para testear los esconde. |
| **[Ship it in shadow mode](notes/04-shadow-mode.md)** | Cómo desplegar un guardrail sin enterarte en producción de que reescribe respuestas correctas. |
| **[Postmortem: un typo que solo se disparaba para otros](postmortems/2026-06-26-session-callback-typo.md)** | Dos caracteres. Un 5xx en el login. Latente semanas por quién iniciaba sesión. |

## El sistema del que salieron

```
                    WhatsApp / Instagram
                             │
                    ┌────────┴────────┐
                    │ entrada mensajes│  debounce · media · dedup
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │  capa de decisión (código)  │  disponibilidad · reserva · estado
              └──────────────┬──────────────┘
                             │
              ┌──────────────┴──────────────┐
              │  LLM  (solo redacción)      │
              └──────────────┬──────────────┘
                             │
              ┌──────────────┴──────────────┐
              │  guardia de salida          │  2 jueces + validación de estado
              └──────────────┬──────────────┘
                             │
                    ┌────────┴────────┐
                    │  enviar + audit │
                    └─────────────────┘

  en paralelo: panel web por tenant · sync Google Calendar · pagos ·
               recordatorios · roles y permisos · audit log cifrado
```

Node.js, SQLite, EJS, Google Calendar API, WhatsApp Cloud API, desplegado en un
VPS detrás de Cloudflare. Multi-tenant desde la base de datos: cada tabla está
scopeada por tenant, y equivocarse en eso una vez es lo que me enseñó a hacerlo
estructural en vez de una convención.

## Extraído y liberado

Dos piezas generalizadas de lo anterior, con tests y sin dependencias:

- **[llm-output-guard](https://github.com/jmads1401/llm-output-guard)** — la guardia de la nota 02
- **[chat-scenario-harness](https://github.com/jmads1401/chat-scenario-harness)** — el harness de la nota 03
- **[appointment-bot-demo](https://github.com/jmads1401/appointment-bot-demo)** — ambas, montadas en un bot que puedes correr

## Sobre los números

Donde estas notas citan cifras, salen del historial del repositorio privado y de
los logs de producción. Son lo que son: un producto de una sola persona con
usuarios pagando de verdad, no un sistema a escala. Los problemas de ingeniería
fueron reales; el tráfico no fue grande. Prefiero decirlo claro a insinuar otra cosa.

---

**Jose Manuel Avila** · [github.com/jmads1401](https://github.com/jmads1401) ·
[jose.dossantos@dateoapp.com](mailto:jose.dossantos@dateoapp.com) ·
[joseavila14@outlook.es](mailto:joseavila14@outlook.es)
