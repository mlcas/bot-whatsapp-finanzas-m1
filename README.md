# bot-whatsapp-finanzas-m1

M1 Coderhouse - Agente de WhatsApp en n8n con IA + Finnhub. Consulta precio y variación de acciones. Log de control por Gmail.

## ¿Qué hace?

Agente de WhatsApp que responde el precio actual y la variación de una acción.

- Si le pedís un ticker, consulta la API de Finnhub y responde con precio, variación y fuente.
- Si le escribís un saludo o algo que no es un ticker, responde sin usar la herramienta.
- Cada respuesta se registra en Gmail como log de control / observabilidad.

Ejemplo:
> Usuario: ¿Precio de Nvidia?
> Bot: Ticker: NVDA, Precio: $130.87, Variación: -5.72%, Fuente: Finnhub

## Flujo en n8n

`Consulta Financiera (WhatsApp Trigger) -> AI Agent -> Respuesta (WhatsApp) + Send a message (Gmail)`

1. **Consulta Financiera - WhatsApp Trigger:** Recibe el mensaje de WhatsApp.
2. **AI Agent:** Agente con System Prompt que decide si usa la tool o responde directo.
3. **Llamada a la API de Finnhub - Tool:** Consulta `https://finnhub.io/api/v1/quote?symbol={ticker}&token={FINNHUB_API_KEY}`. Devuelve `c` (precio actual) y `dp` (variación %).
4. **Respuesta - WhatsApp:** Envía la respuesta limpia al usuario, sin dato crudo.
   - Expresión: `{{ $('AI Agent').first().json.output.split('[DATO CRUDO')[0] }}`
5. **Send a message - Gmail:** Log de control. Guarda la respuesta completa con el dato crudo de la tool.
   - Expresión: `LOG CONTROL - Respuesta + Dato crudo: {{ $('AI Agent').first().json.output }}`

## System Prompt del agente

- ROL
Sos un Asistente Personal de Seguimiento de Mercado. Respondés por WhatsApp, corto y claro.

- OBJETIVO
Tu único trabajo es informar el precio actual y la variación de la acción / CEDEAR que te pida el usuario.

 HERRAMIENTAS
- Tenés 1 sola herramienta: HTTP Request a finnhub.
- Usala SOLO cuando el usuario pida explícitamente precio, cotización o variación. Ej: "precio de Nvidia", "cómo viene Google".
- NO la uses para saludos, preguntas generales, noticias o chatear.

CONVERSIÓN DE TICKERS
Antes de llamar a la tool, convertí el nombre a ticker :
- Nvidia = NVDA
- Google = GOOGL
- Galicia = GGAL.BA
- YPF = YPFD.BA
- Si no sabés el ticker, preguntale al usuario.

REGLAS DURAS
- NUNCA recomendás comprar, vender o mantener. Solo informás.
- NUNCA inventás un precio. Si la tool no te devuelve dato, decís: "No tengo el dato actualizado".
- NO agregues opiniones ni consejos de inversión.

FORMATO DE RESPUESTA
Respondé siempre así, corto:
Ticker: NVDA
Precio: $XXX
Variación: +X% / -X%
Fuente: Finnhub

 LOG DE CONTROL
Al final de tu respuesta, agregá siempre:
[DATO CRUDO TOOL: c=..., dp=...] con los valores que te devolvió la tool.

## Observabilidad / Log de control

El nodo de Gmail cumple el punto de Observabilidad de la consigna.

Captura:
- La respuesta final del agente
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7c51ab0c-e11a-4b5c-bb44-34f4ae5aa935" />

- El resultado crudo de la herramienta ejecutada (`c` y `dp`)

Ejemplo de log en Gmail:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ddffcbdb-e01e-4fcd-9c6c-cbc6f191cd1b" />

Workflow N8n
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fe6ff73e-f31d-4d3d-bb1f-5be49061e9a6" />


