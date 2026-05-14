# 📘 MANUAL MAESTRO: Sistema Giovanni (La Pizzaiolo)

Este es el documento central de referencia para la operación, arquitectura y mantenimiento del bot de ventas autónomo.

---

## 🛠️ 1. Arquitectura Técnica y Flujo de n8n

### A. Flujo de Ejecución Global (Estado Actual — Post-Migración Redis)

**Mapa de Nodos:**
```
Telegram Trigger
    ↓
Delay_admin_Filter ✅ (fusión de Random_Delay + Admin Filter)
    ↓
isAdmin
  ↓ false (rama cliente)
Code node (Preparar Body)       ← Serializa telegramId + texto con JSON.stringify
    ↓
Redis Acumular (HTTP POST)      ← Pipeline a Upstash: INCR + RPUSH + EXPIRE x2
    ↓
Guardar Ticket (Code)           ← Lee myTicket del INCR, guarda telegramId + chatId
    ↓
sleep en Code                   ← setTimeout 1500ms (reemplaza Wait nativo)
    ↓
Redis Check y Limpiar (Code)    ← Debounce atómico: verifica ticket, lock NX, LRANGE, DELETE
    ↓
Typing
    ↓
Get Datos Supabase ✅
    ↓
Calculate Next ID ✅            ← Lee textoFinal desde Redis Check y Limpiar
    ↓
If Tienda Cerrada
    ↓
AI Agent
    ├─ validar_direccion ✅
    ├─ gestion_cliente_supabase ✅
    └─ registrar_pedido_supabase ✅
    ↓
Responder_Al_Cliente ✅
```

**Rama Admin (isAdmin = true):**
```
isAdmin (true)
    ↓
Súper Router Admin
    ↓
¿Tiene URL?
    ↓
HTTP Request (Supabase)
    ↓
Formateador
    ↓
Switch (mode: Rules)
    ├─ HTTP Supabase PATCH         (toggle stock)
    ├─ HTTP Supabase PATCH Panic   (cierre de tienda)
    ├─ HTTP Supabase PATCH Price   (cambio de precio)
    └─ HTTP Telegram               (respuesta con inline_keyboard)
```

**Métricas de estado actual:**
- Dependencia Notion: ✅ Eliminada completamente de la rama cliente.
- Buffer concurrente: ✅ Redis (Upstash) con lock NX atómico.
- Race conditions: ✅ Resueltas.
- Cierre de ventas: ✅ Funcional.
- Cliente precargado en prompt: ✅ vía Calculate Next ID.
- Registro pedido en Supabase: ✅ Funcional.

---

### B. Detalle de Nodos del Buffer Redis

**1. Code node — Preparar Body**
- Toma `telegramId` y texto del mensaje desde el Telegram Trigger.
- Usa `JSON.stringify` para construir el pipeline de Redis, evitando errores por caracteres especiales.
- Output: `{ pipeline: "..." }`

**2. Redis Acumular — HTTP POST**
- Endpoint: `https://assured-tahr-119648.upstash.io/pipeline`
- Ejecuta 4 comandos en un solo request:
  - `INCR counter:{telegramId}` → número de turno
  - `RPUSH buffer:{telegramId} {texto}` → acumula el mensaje
  - `EXPIRE buffer:{telegramId} 30` → limpieza automática
  - `EXPIRE counter:{telegramId} 30` → limpieza automática
- Output: array con 4 results (llega como items individuales en n8n).

**3. Guardar Ticket — Code**
- Lee el result del INCR (`$input.first().json.result`).
- Guarda `myTicket`, `telegramId` y `chatId`.
- Output: `{ myTicket: 1, telegramId: 123, chatId: 123 }`

**4. sleep en Code**
- `await new Promise(r => setTimeout(r, 1500))` — espera 1.5s.
- Reemplaza el nodo Wait nativo (que requiere `WEBHOOK_URL` en self-hosted).
- Pasa el input sin modificar.

**5. Redis Check y Limpiar — Code (nodo crítico)**
- Verifica si `counter:{telegramId}` coincide con `myTicket`. Si no → retorna `[]`, flujo muere silenciosamente.
- Si coincide → intenta `SET lock:{telegramId} NX EX 10` (solo una ejecución puede ganarlo).
- Si no gana el lock → retorna `[]`.
- Si gana → `LRANGE buffer:{telegramId}`, borra buffer + counter + lock, une mensajes con `|`.
- Output: `{ textoFinal: "hola | quiero pizza", cantidadMensajes: 2, telegramId, chatId }`

---

## ⚙️ 2. Panel de Administración (Admin UI)

### A. Lógica de Ruteo (Súper Router Admin)

| Trigger (Entrada) | Acción / Consulta Supabase | Nuevo Estado | Salida |
| :--- | :--- | :--- | :--- |
| `admin_stock` | `GET menu` (select=categoria) | `categories_stock` | Lista de categorías |
| `admin_price` | `GET menu` (select=categoria) | `categories_price` | Lista de categorías |
| `stock_cat_<cat>` | `GET menu` (filtro categoria) | `products_stock` | Lista productos con ✅/❌ |
| `price_cat_<cat>` | `GET menu` (filtro categoria) | `products_price` | Lista de productos |
| `stock_toggle_<id>` | `GET menu` (select=stock) | `toggle_stock` | Confirmación de cambio |
| `price_prod_<id>` | `PATCH admin_log` (WAITING_PRICE) | `waiting_price` | "Escribe el nuevo precio" |
| `/status` | `GET pedidos` (select=total) | `status` | Reporte de Ventas y Tráfico |
| (Otro/Default) | N/A | `default_menu` | Menú Principal Admin |

### B. Implementación Técnica (Rama Admin)
1. **isAdmin (Code):** Valida si el `userId` está en `[1723037848, 7866989621]`.
2. **Súper Router (Code):** Arma URL, método y body para Supabase.
3. **HTTP Request (Supabase):** Ejecuta la acción con timeout de 10s.
4. **Formateador (Code):** Convierte datos crudos en JSON de Telegram (`text` + `reply_markup`).
5. **Switch:** Bifurca hacia PATCH de stock, PATCH de panic, PATCH de precio, o respuesta directa.
6. **HTTP Telegram:** Envía via API directa para asegurar renderizado de `inline_keyboard`.

---

## 📊 3. Modelo de Datos

### A. Supabase (fuente de verdad)
- **menu:** `id`, `notion_id`, `producto`, `categoria`, `precio`, `stock` (bool), `descripcion`, `updated_at`.
- **clientes:** `id`, `telegram_id` (bigint), `nombre`, `direccion`, `preferencias`, `telefono`, `total_pedidos`.
- **pedidos:** `id`, `id_pedido` (int), `total`, `estado`, `fecha`, `pago`, `direccion`, `detalle`, `nombre`.
- **admin_log:** `admin_id`, `accion` (Estado), `contexto_producto`.

### B. Redis — Upstash (buffer en memoria)
- `counter:{telegramId}` → número de turno actual (INCR). TTL: 30s.
- `buffer:{telegramId}` → lista de mensajes acumulados (RPUSH/LRANGE). TTL: 30s.
- `lock:{telegramId}` → mutex atómico (SET NX). TTL: 10s.

### C. Notion
- Ya no participa en el flujo cliente. Eliminado completamente.

---

## 🇮🇹 4. Prompt Maestro Giovanni v8

*(Lógica de personalidad, reglas de menú, flujo de dirección y secuencia de cierre obligatoria: Resumen → Pago → Confirmación → Registro → Incremento Total.)*

**Regla Crítica de Salida:** Escribir ÚNICAMENTE la respuesta final entre etiquetas `<r>` y `</r>`.

---

## ⚠️ 5. Configuraciones Críticas y Troubleshooting

**HTTP y timeouts:**
- `Body Content Type = JSON`, `JSON Body = {{ $('Formateador').first().json }}` (sin `=`).
- Timeout de 10,000ms en todos los nodos HTTP.
- Activar "Always Output Data" en nodos HTTP Request.
- Súper Router: siempre inicializar `req` con `chat_id`.

**Redis / Upstash:**
- El pipeline retorna un array — n8n lo separa en items individuales. Leer siempre con `$input.first().json.result`.
- Si el texto del usuario tiene caracteres especiales, construir el body con `JSON.stringify` en un Code node previo, nunca inline en el HTTP node.
- El nodo Wait nativo requiere `WEBHOOK_URL` en self-hosted. Usar `setTimeout` en Code node como reemplazo.
- TTL actual: 30s en buffer/counter, 10s en lock. Ajustar si se esperan ráfagas de más de 30s entre mensajes.

**Diagnóstico de flujo silencioso:**
- Si una ejecución muere sin responder al cliente, revisar si `Redis Check y Limpiar` retornó `[]` (comportamiento esperado para mensajes que no ganaron el turno ni el lock).
- Si Giovanni no responde en absoluto, verificar que `Calculate Next ID` esté referenciando `$('Redis Check y Limpiar').first().json.textoFinal`.
