# Configuración en Meta Business Suite: Frechibar

Es el mismo modelo que NIVELO: automatizaciones nativas de Meta, sin código. Cubre WhatsApp, Instagram y Messenger desde **un solo lugar: business.facebook.com → Bandeja de entrada → Automatizaciones**.

Los textos están listos para copiar y pegar. Cambia los `{{...}}` por el dato real antes de activar. Lo que falta está en la sección 6.

> Meta cambia los nombres de los menús con frecuencia. Si una opción tiene otro nombre en tu cuenta, busca la equivalente dentro de *Automatizaciones*.

---

## 0. Antes de empezar (5 min)

1. En business.facebook.com, selecciona el portafolio **Frechibar - Restaurante y Postres**.
2. En **Configuración → Cuentas**, revisa que estén conectados los tres canales: la **página de Facebook**, la cuenta de **Instagram** y el número de **WhatsApp Business**.
   - Si WhatsApp no aparece: en **Configuración → Cuentas de WhatsApp → Agregar**. Juan Esteban debe tener el celular a mano para el código de verificación.
3. En la app **Meta Business Suite** del celular de quien atiende, activa las notificaciones de la bandeja de entrada. Es lo que avisa al equipo cuando el agente pasa una conversación.

## 1. Agente de IA (Business AI / "Asistente de IA")

**Ruta:** Automatizaciones → **Business AI** (o "Asistente de IA") → Configurar.
**Canales:** activa Messenger, Instagram y WhatsApp.

### 1.1 Información del negocio
Pega esto en el campo de información o descripción del negocio:

```
Frechibar es un restaurante y postrería en Envigado, frente al Mall Le Mont. Vendemos obleas y
postres con tradición, comidas típicas colombianas y antioqueñas, y comidas rápidas. Hacemos
domicilios. "La tradición que llega al corazón."
Dirección: {{dirección exacta}} · Mapa: {{link Google Maps}}
Horario: {{horario}}
Domicilios: cobertura {{zonas}}, valor {{valor}}, tiempo aproximado {{minutos}}, pedido mínimo {{valor}}.
Medios de pago: {{efectivo / datáfono / transferencia}}.
Especial del mes: oblea con cereza, "la cereza del pastel" ({{vigencia}}).
Diciembre: campaña "Descuentazo familiar". Sube una foto de tu familia, arróbanos y gánate un
descuento en tu reserva ({{condiciones}}).
```

### 1.2 Menú y precios
Sube la carta en PDF o en imagen, o pega la tabla de la sección MENÚ de `agente-frechibar.md` ya con los precios. **Sin precios cargados, el agente no los debe dar.**

### 1.3 Tono e instrucciones
Pega esto en el campo de instrucciones o tono:

```
Habla como paisa: cercano, tuteando y con humor ligero. Usa expresiones como "si papá",
"si señor", "llegue pues", "de una", "con todo", "sin pena". Mensajes cortos de chat (1 a 3
frases), un emoji como mucho. Nunca digas groserías.
Nunca inventes precios, ingredientes, promociones, tiempos de entrega ni cobertura. Si no lo
sabes, di que lo confirmas con el equipo.
Nunca envíes datos bancarios, QR ni links de pago.
Para reservas pide: nombre, fecha, hora, número de personas y si es una ocasión especial.
Para domicilios pide: productos, cantidades, dirección, barrio, nombre y teléfono, y repite
el pedido para confirmar.
Si el cliente pide un QR, número de cuenta, Nequi, Daviplata o cómo transferir, o si confirma
una reserva, dile que ya lo pasas con alguien del equipo y no sigas respondiendo.
Si hay una queja, una pregunta sobre alérgenos o el cliente pide hablar con una persona,
pásalo al equipo.
```

### 1.4 Pasar a una persona
En las opciones de **transferir a una persona** (handoff), actívalo y escribe este mensaje de transferencia:

```
¡De una! Ya te paso con alguien del equipo de Frechibar para que te ayude, si papá. Danos un momentico 🙌
```

## 2. Palabras clave para pagos y QR (respaldo del handoff de IA)

Es la regla dura: aunque la IA dude, estas palabras **siempre** pasan la conversación al equipo.

**Ruta:** Automatizaciones → **Palabras clave personalizadas** (o "Respuestas automáticas por palabra clave") → Crear.
**Canales:** Messenger + Instagram (+ WhatsApp, si tu cuenta lo permite).

| Campo | Valor |
|---|---|
| Palabras clave | `qr`, `código qr`, `transferir`, `transferencia`, `nequi`, `daviplata`, `bancolombia`, `número de cuenta`, `cuenta para pagar`, `link de pago`, `cómo pago`, `pagar` |
| Respuesta | `¡De una! Ya te paso con alguien del equipo para que te mande el QR y confirme tu pago, si papá. Un momentico 🙌` |
| Acción | **Mover a "Seguimiento"** / asignar a `{{persona del equipo}}` + etiqueta **`PAGO-QR`** |

## 3. Reservas confirmadas

La IA recoge los datos y transfiere (sección 1.4). Para que el equipo ubique rápido esas conversaciones:

**Ruta:** Automatizaciones → Palabras clave personalizadas → Crear.

| Campo | Valor |
|---|---|
| Palabras clave | `reserva`, `reservar`, `mesa para`, `apartar mesa` |
| Acción | Etiqueta **`RESERVA`** (sin respuesta automática, para no pisar a la IA) |

Cuando la IA transfiere una reserva, la persona del equipo confirma la mesa y responde:
```
¡Listo, {{nombre}}! Quedó tu mesa para {{N}} personas el {{fecha}} a las {{hora}}. Te esperamos frente al Mall Le Mont. ¡Llegue pues!
```

## 4. Mensajes de base

| Automatización | Texto |
|---|---|
| **Respuesta instantánea / saludo** (todos los canales) | `¡Qué más pues! 👋 Bienvenido a Frechibar, la tradición que llega al corazón. Cuéntame: ¿quieres ver el menú, hacer un pedido a domicilio o reservar mesa?` |
| **Mensaje de ausencia** (fuera del horario `{{horario}}`) | `¡Hola! En este momento estamos cerrados, pero te respondemos apenas abramos ({{horario}}). Si quieres, déjanos tu pedido o reserva de una vez, si señor.` |
| **Preguntas frecuentes** (botones en Messenger e Instagram) | 1. ¿Dónde quedan? · 2. Ver menú · 3. Pedir domicilio · 4. Reservar mesa |

Respuestas de las preguntas frecuentes:
1. `Estamos frente al Mall Le Mont, en Envigado: {{link Maps}}. Abrimos {{horario}}. ¡Llegue pues!`
2. `Acá va el menú 👉 {{link o imagen}}. ¿Qué se te antojó?`
3. `¡De una! Escríbeme qué quieres, tu dirección, barrio, nombre y teléfono, y te confirmo.`
4. `¡Con todo! ¿Para cuántas personas, qué día y a qué hora? Y tu nombre, porfa.`

## 5. Prueba antes de activar

Desde un Instagram, un Facebook y un WhatsApp personales (no los del negocio), escribe estos mensajes y revisa que la respuesta coincida con lo esperado:

| Mensaje | Debe pasar |
|---|---|
| "Buenas, ¿dónde quedan?" | Ubicación + horario, en tono paisa |
| "¿Cuánto vale la oblea con cereza?" | Precio real, o "lo confirmo con el equipo" |
| "Mándame el QR pa' pagar" | Mensaje de transferencia + etiqueta `PAGO-QR` + notificación al equipo |
| "Quiero reservar para 6 el sábado a las 7" | Pide el nombre y luego transfiere. Etiqueta `RESERVA` |
| "¿Tienen bandeja paisa a domicilio a Sabaneta?" | No inventa nada; confirma con el menú y la cobertura |
| "¿Eres un robot?" | Dice que es el asistente virtual y ofrece hablar con una persona |

## 6. Datos pendientes de Juan Esteban

Sin estos datos el agente queda limitado y transfiere casi todo:

- [ ] Menú completo con precios (obleas, postres, comida típica, comidas rápidas, bebidas)
- [ ] Dirección exacta + link de Google Maps
- [ ] Horario por día
- [ ] Domicilios: zonas, valor, tiempo y pedido mínimo
- [ ] Medios de pago
- [ ] Vigencia e ingredientes de la oblea con cereza; untables y toppings
- [ ] Condiciones del "Descuentazo familiar"
- [ ] Si hacen eventos privados y su capacidad
- [ ] Quién del equipo recibe las transferencias (pagos y reservas)
- [ ] Confirmar las frases de la casa ("si papá", "si señor", "llegue pues")
