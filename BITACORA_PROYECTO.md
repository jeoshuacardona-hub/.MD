# 📝 BITACORA_PROYECTO: Bot de Pizzería Italiana (Giovanni)

## 🚀 Logros e Implementaciones

### 🏗️ Pipeline y UX (n8n)
- **Sincronización de Identidad:** Implementado pre-filtro CRM antes del AI Agent para eliminar duplicados y errores de saludo.
- **Sistema Anti-Ráfaga v1 (Buffer Notion):** Acumulador de mensajes en Notion — reemplazado (ver migración Redis).
- **Sistema Anti-Ráfaga v2 (Buffer Redis + Lock Atómico):** Migración completa del buffer de Notion a Redis (Upstash). Implementado patrón debounce con lock NX para soporte de alta concurrencia sin race conditions. Ver sección dedicada abajo.
- **Humanización:** Implementado `Random_Delay` dinámico y `Typing` indicator para simular comportamiento humano.
- **Extracción de Respuesta:** Sistema de tags `<r>...</r>` con regex para limpiar el "thinking" de los modelos cloud.
- **BOT_NAME Determinista:** Asignación de nombre italiano basada en el ID del cliente.
- **Migración Supabase (Rama Cliente):**
    - Implementada tool `gestion_cliente_supabase` con lógica upsert.
    - Implementado `registrar_pedido_supabase` con incremento automático de total de pedidos.
    - Fusión de nodos: `Delay_y_Filtro_Admin` y `Responder_Al_Cliente`.
    - Optimización de contexto: `Get Datos Supabase` y `Calculate Next ID` con precarga de cliente.

### 🔴 Migración Buffer: Notion → Redis (Upstash) ✅
- **Problema resuelto:** Colisiones entre usuarios simultáneos y rate limits de Notion.
- **Patrón implementado:** Debounce atómico con lock NX en Redis.
- **Nodos nuevos agregados:** `Code node (Preparar Body)` → `Redis Acumular (HTTP POST)` → `Guardar Ticket (Code)` → `sleep en Code` → `Redis Check y Limpiar (Code)`.
- **Nodos eliminados:** Todos los nodos Notion de la rama cliente (Get, If, Update, Create, Get page), `Check_Last`, `Filter`, `Buffer_Mensajes`, `Redis Verificar (HTTP)` separado, `IF: ¿Soy el último?`, `HTTP: Redis Leer y Limpiar`, `Code: Unir Mensajes`.
- **Nodo modificado:** `Calculate Next ID` — ahora lee `textoFinal` desde `Redis Check y Limpiar` en lugar de nodos Notion eliminados.
- **Problemas resueltos en el proceso:**
    - JSON Body inválido por caracteres especiales → resuelto con `JSON.stringify` en Code previo al HTTP.
    - `Cannot read properties of undefined` → resuelto leyendo `$input.first().json.result`.
    - Nodo Wait nativo colgado 2 min en self-hosted → reemplazado por `setTimeout` en Code node.
    - Múltiples respuestas en ráfaga (race condition) → resuelto con lock atómico `SET NX`.
    - `Calculate Next ID` referenciando nodos eliminados → actualizado para leer desde Redis.

### 🧠 Inteligencia y Personaje (AI Agent)
- **Evolución de Personalidad:** Transición a un "dueño de restaurante cordial".
- **Venta Sugerida:** Lógica de sugerencia de un solo acompañante específico según el pedido.
- **Gestión de Ingredientes:** Restricción de no inventar ingredientes; uso estricto de la descripción del menú.
- **Flujo de Dirección:** Implementación de validación de formato colombiano y normalización vía Google Maps.
- **Secuencia de Cierre:** Flujo obligatorio: Resumen → Pago → Confirmación → Registro → Incremento de Total Pedidos.

### 💾 Gestión de Datos
- **Sincronización de IDs:** Migración de `Telegram ID` a tipo Number en Supabase.
- **Automatización de Pedidos:** Implementación de `incrementar_total_pedidos` inmediatamente después del registro.
- **Fix IDs:** Corrección de ordenamiento y lectura de IDs de pedido para incremento secuencial correcto.
- **Base de Datos:** Migración completa de tablas `menu`, `clientes`, `pedidos` y `admin_log` a Supabase.
- **Eliminación total de Notion en rama cliente:** Buffer y CRM migrados. Notion ya no participa en el flujo principal.

### 🛠️ Panel de Administración (Admin UI)
- **Súper Router Admin:** Implementación de máquina de estados para gestión de stock y precios.
- **Soporte Multi-Admin:** Nodo `isAdmin` con array de IDs autorizados.
- **Renderizado de Botones:** Migración de nodo nativo de Telegram a HTTP Request directo para soportar `inline_keyboard` dinámicos.
- **Optimización HTTP:** Configuración de timeouts de 10s y "Always Output Data" para evitar colgamientos del flujo.

### 📉 Lecciones Aprendidas
- **Upsert vs Insert:** El modelo ignoraba la existencia de clientes; se solucionó con lógica upsert interna en la tool.
- **Contexto n8n:** Los nodos Code no tienen `fetch` global; se debe usar `this.helpers.httpRequest`.
- **Prompt Injection/Syntax:** Errores de `invalid syntax` corregidos revirtiendo el prompt a estado limpio.
- **Concurrencia resuelta:** La migración a Redis con lock NX elimina las race conditions que producía Notion.
- **Wait nativo en self-hosted:** Requiere `WEBHOOK_URL` configurado; alternativa robusta = `setTimeout` en Code node.
- **Pipelines Redis en n8n:** El array de resultados llega como items individuales; siempre leer con `$input.first().json.result`.

---

## 📋 Tablero de Pendientes (Roadmap)

### 🔴 Prioridad Alta
- [x] **Migración Total a Supabase:** CRM Clientes y Pedidos migrados. Notion eliminado del flujo cliente.
- [x] **Redis para Buffer:** Buffer de Notion reemplazado por Redis (Upstash) con debounce atómico y lock NX.
- [ ] **Comandos de Analítica:** Implementar lógica completa del comando `/status` (Ventas brutas, Volumen de pedidos, Chats hoy/mes y Tasa de conversión).

### 🟡 Prioridad Media
- [x] **Modo Pánico:** Botón de "Cierre de Tienda" implementado (HTTP Supabase PATCH Panic).
- [ ] **Alertas de Stock:** Notificaciones automáticas cuando un producto llegue a stock bajo.
- [ ] **Promociones Relámpago:** Marcar productos como `[OFERTA ⚡]` para que el AI Agent los priorice.

### 🟢 Escalabilidad (Futuro)
- [ ] **n8n Modo Cola:** Activar `EXECUTIONS_MODE=queue` con workers para escalar a +100 conversaciones simultáneas. Con Redis ya listo, este es el siguiente paso natural.
- [ ] **Ajuste de TTL Redis:** Evaluar si 30s de TTL en buffer/counter es suficiente para ráfagas largas o si conviene subirlo.
- [ ] **Monitoreo de ejecuciones:** Implementar alertas si el lock NX queda huérfano (crash mid-execution).
