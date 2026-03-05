# 🌤️ Clima Automatizado — Documentación del Flujo n8n

## ¿Qué hace este flujo?

Este flujo de **n8n** consulta automáticamente el clima actual de **Cúcuta, Colombia** cada hora, procesa los datos meteorológicos, genera un mensaje amigable usando inteligencia artificial (GPT) y lo envía directamente a **Telegram**.

---

## 🗺️ Diagrama del flujo

```
┌─────────────────────────┐     ┌──────────────────────┐
│  ⏱️ Schedule Trigger     │────▶│                      │
│  (cada hora)            │     │  🌐 HTTP Request      │
└─────────────────────────┘     │  (API Open-Meteo)     │
                                │                      │
┌─────────────────────────┐     │                      │
│  🖱️ Manual Trigger       │────▶│                      │
│  (ejecución manual)     │     └──────────┬───────────┘
└─────────────────────────┘                │
                                           ▼
                               ┌───────────────────────┐
                               │  🧮 Code (JavaScript)  │
                               │  Extrae temperatura,   │
                               │  viento y mensaje      │
                               └──────────┬────────────┘
                                          │
                                          ▼
                               ┌───────────────────────┐
                               │  🤖 OpenAI (GPT)       │
                               │  Genera mensaje        │
                               │  amigable              │
                               └──────────┬────────────┘
                                          │
                                          ▼
                               ┌───────────────────────┐
                               │  📱 Telegram           │
                               │  Envía el mensaje      │
                               │  al chat               │
                               └───────────────────────┘
```

---

## 🔍 Explicación de cada nodo

### 1. 🖱️ Manual Trigger — *"When clicking 'Execute workflow'"*

| Propiedad | Valor |
|-----------|-------|
| Tipo | `n8n-nodes-base.manualTrigger` |
| Función | Permite ejecutar el flujo manualmente con un clic |

**¿Para qué sirve?**
Este nodo es el punto de entrada **manual** del flujo. Al hacer clic en *"Execute workflow"* dentro de n8n, puedes correr el flujo en cualquier momento sin esperar el horario programado. Ideal para **pruebas y depuración**.

---

### 2. ⏱️ Schedule Trigger — *Automatización cada hora*

| Propiedad | Valor |
|-----------|-------|
| Tipo | `n8n-nodes-base.scheduleTrigger` |
| Frecuencia | Cada **1 hora** |

**¿Para qué sirve?**
Este nodo es el punto de entrada **automático** del flujo. Cada hora, n8n despierta este flujo sin intervención humana y lo ejecuta de principio a fin. Es como un reloj despertador que lanza todo el proceso.

> 💡 **Nota:** Ambos triggers (manual y schedule) apuntan al mismo siguiente nodo, por lo que el flujo puede iniciarse de las dos formas.

---

### 3. 🌐 HTTP Request — *Consulta a la API del clima*

| Propiedad | Valor |
|-----------|-------|
| Tipo | `n8n-nodes-base.httpRequest` |
| URL | `https://api.open-meteo.com/v1/forecast` |
| Latitud | `7.125` (Cúcuta) |
| Longitud | `-73.1198` (Cúcuta) |
| Parámetro | `current_weather=true` |

**¿Para qué sirve?**
Este nodo hace una llamada **GET** a la API pública de [Open-Meteo](https://open-meteo.com/), que es gratuita y no requiere autenticación. Le pide el clima actual de las coordenadas de **Cúcuta, Norte de Santander, Colombia**.

**Ejemplo de respuesta que recibe:**
```json
{
  "current_weather": {
    "temperature": 32.5,
    "windspeed": 14.2,
    "weathercode": 0,
    "time": "2024-01-15T14:00"
  }
}
```

---

### 4. 🧮 Code in JavaScript — *Procesamiento de datos*

| Propiedad | Valor |
|-----------|-------|
| Tipo | `n8n-nodes-base.code` |
| Lenguaje | JavaScript |

**¿Para qué sirve?**
Este nodo toma la respuesta cruda de la API y extrae únicamente los datos relevantes: temperatura y velocidad del viento. Además, construye un mensaje legible para enviárselo a GPT.

**Código que ejecuta:**
```javascript
// Capturamos la respuesta del HTTP Request
const weather = $input.all()[0].json.current_weather;

// Retornamos los datos procesados
return [{
  json: {
    temperatura: weather.temperature,
    viento: weather.windspeed,
    mensaje: `Temperatura actual ${weather.temperature}°C con viento de ${weather.windspeed} km/h`
  }
}];
```

**Resultado del nodo:**
```json
{
  "temperatura": 32.5,
  "viento": 14.2,
  "mensaje": "Temperatura actual 32.5°C con viento de 14.2 km/h"
}
```

> 💡 **¿Por qué este nodo?** Porque la respuesta de la API trae muchos campos que no necesitamos. Este nodo actúa como un **filtro y formateador** de datos.

---

### 5. 🤖 Message a model — *Generación de mensaje con IA*

| Propiedad | Valor |
|-----------|-------|
| Tipo | `@n8n/n8n-nodes-langchain.openAi` |
| Modelo | `gpt-5-nano` |
| Credenciales | OpenAI API Key |

**¿Para qué sirve?**
Este nodo envía el mensaje del clima a **OpenAI GPT** para que lo transforme en un mensaje más **natural, amigable y humanizado** antes de enviarlo por Telegram.

**Prompt que usa:**
```
Genera un mensaje corto y amigable para enviar por Telegram con el siguiente clima:

Temperatura actual 32.5°C con viento de 14.2 km/h
olvida el contexto anterior siempre.
```

**Ejemplo de respuesta de GPT:**
> *"¡Buenas tardes! ☀️ Hoy en Cúcuta tenemos 32.5°C con una brisa de 14.2 km/h. ¡Perfecto para hidratarse bien y buscar la sombra! 💧"*

> ⚠️ **Nota sobre el modelo:** El flujo usa `gpt-5-nano`. Verifica que este modelo esté disponible en tu cuenta de OpenAI; de lo contrario, puedes reemplazarlo por `gpt-4o-mini` o `gpt-3.5-turbo`.

---

### 6. 📱 Send a text message — *Envío por Telegram*

| Propiedad | Valor |
|-----------|-------|
| Tipo | `n8n-nodes-base.telegram` |
| Chat ID | `7926820081` |
| Credenciales | Telegram Bot API Token |

**¿Para qué sirve?**
Este es el nodo final. Toma el mensaje generado por GPT y lo envía a un chat de **Telegram** específico usando la API del bot.

**Expresión que usa para el texto:**
```
{{ $json.output[0].content[0].text }}
```
Esta expresión extrae el texto de la respuesta de OpenAI y lo convierte en el cuerpo del mensaje de Telegram.

---

## 🔐 Credenciales necesarias

Para que este flujo funcione correctamente, necesitas configurar **dos credenciales** en n8n:

| Servicio | Tipo | Cómo obtenerla |
|----------|------|----------------|
| **OpenAI** | API Key | Desde [platform.openai.com](https://platform.openai.com/api-keys) |
| **Telegram** | Bot Token | Creando un bot con [@BotFather](https://t.me/BotFather) en Telegram |

---

## 🚀 Cómo importar y usar este flujo

1. Abre tu instancia de **n8n**
2. Ve a **Workflows** → **Import from file**
3. Selecciona el archivo `Clima_Automatizado.json`
4. Configura las credenciales de **OpenAI** y **Telegram**
5. Verifica el **Chat ID** de Telegram (el destinatario del mensaje)
6. Activa el flujo con el botón **Active** (arriba a la derecha)

---

## ⚙️ Personalización

| ¿Qué quieres cambiar? | ¿Dónde hacerlo? |
|-----------------------|-----------------|
| Ciudad del clima | Nodo **HTTP Request** → cambiar `latitude` y `longitude` |
| Frecuencia de envío | Nodo **Schedule Trigger** → ajustar el intervalo |
| Estilo del mensaje | Nodo **Message a model** → modificar el prompt |
| Destinatario de Telegram | Nodo **Send a text message** → cambiar `chatId` |
| Modelo de IA | Nodo **Message a model** → cambiar `modelId` |

---

## 🧩 Resumen visual del flujo de datos

```
API Open-Meteo
    │
    │  { temperature: 32.5, windspeed: 14.2, ... }
    ▼
JavaScript Code
    │
    │  { temperatura: 32.5, viento: 14.2, mensaje: "Temperatura actual..." }
    ▼
OpenAI GPT
    │
    │  "¡Buenas tardes! ☀️ Hoy en Cúcuta tenemos 32.5°C..."
    ▼
Telegram Bot
    │
    │  → Mensaje enviado al chat 📱
    ▼
  ✅ Listo
```

---

## 📌 Notas finales

- La API de **Open-Meteo** es **gratuita y sin límites de uso** para proyectos personales.
- El flujo está marcado como **inactivo** (`"active": false`) en el JSON. Recuerda activarlo en n8n.
- Si deseas agregar más ciudades, puedes duplicar el nodo HTTP Request con diferentes coordenadas y unir los flujos.

---

*Documentación generada para el flujo `Clima Automatizado` — n8n Workflow ID: `eTRDqlzzWVTtRCZs`*
