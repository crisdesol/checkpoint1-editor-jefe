# Checkpoint 1: Editor jefe de Content Runs

Agente de n8n que escribe artículos de blog en español y en inglés para Content Runs.

## Cómo funciona

1. **Chat Trigger:** recibe el pedido.
2. **AI Agent:** pregunta lo que falta, propone 3 ideas, escribe y revisa. Máximo de iteraciones: 8.
3. **Herramientas laterales:**
   - `leer_manual_de_marca` (Google Docs): se usa antes de proponer o escribir.
   - `registrar_encargo` (Google Sheets): se usa solo cuando el artículo está terminado.
4. **Gmail:** envía el registro con la respuesta, el artículo, las herramientas usadas y su resultado.

El correo se envía cuando se guarda un artículo o cuando el agente escala el caso a una persona. Un filtro posterior al agente evita recibir un correo por cada mensaje del chat.

## Pruebas

| Mensaje | Resultado |
|---|---|
| Pide una receta de pizza | La rechaza, sin herramientas ni correo |
| Pide un artículo con todos los datos | Lo escribe, lo guarda en la hoja y envía el registro |
| Dice que está molesto | Se detiene, escala a Cristián y envía un aviso |

## Para importarlo

Conectar las credenciales propias y reemplazar `URL_DE_TU_MANUAL_DE_MARCA`, `ID_DE_TU_HOJA` y `tu-correo@ejemplo.com`.
