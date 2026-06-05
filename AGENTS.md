# BRALO - Sistema Multi-Agente

## Visión General

Bralo utiliza 8 agentes autónomos que se comunican mediante Redis (pub/sub + colas).
Cada agente tiene responsabilidades claras, entradas/salidas definidas y registra
todas sus acciones en la base de datos (AgentLog).

## Arquitectura de Comunicación

```
Acción externa (API/Admin)
        │
        ▼
  ┌─────────────┐
  │  enqueueTask │  → Redis List (cola FIFO)
  └──────┬──────┘
         │ poll cada 2s
         ▼
  ┌─────────────┐
  │   BaseAgent │  → processTask()
  └──────┬──────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
  emit()   alertSupervisor()
    │         │
    ▼         ▼
  Redis    Redis
  Pub      Pub (canal supervisor)
    │         │
    └────┬────┘
         ▼
  ┌─────────────┐
  │  Supervisor │  → Reporte consolidado
  └─────────────┘
```

## Roles Detallados

### 1. Agente de Catálogo (`catalog`)
- **Acciones**: `crear_producto`, `actualizar_producto`, `eliminar_producto`, `crear_categoria`, `organizar_categorias`, `generar_descripcion`
- **Eventos que emite**: `producto_creado`, `producto_actualizado`, `producto_eliminado`, `categoria_creada`
- **Dependencias**: Ninguna
- **Límites**: Solo gestiona metadata de productos. No modifica stock ni precios.

### 2. Agente de Inventario (`inventory`)
- **Acciones**: `verificar_stock`, `ajustar_stock`, `alertas_bajo_stock`, `movimiento`
- **Eventos que emite**: `stock_actualizado`
- **Alertas**: Stock bajo respecto al umbral configurable
- **Dependencias**: Catalog (existe el producto)
- **Límites**: Solo maneja cantidades. No crea ni elimina productos.

### 3. Agente de Precios (`pricing`)
- **Acciones**: `aplicar_reglas`, `actualizar_precio`, `calcular_descuento`, `revisar_reglas`
- **Eventos que emite**: `precio_actualizado`, `descuento_aplicado`
- **Dependencias**: Catalog (existe el producto)
- **Límites**: Solo modifica precios según reglas. No altera productos.

### 4. Agente de Marketing (`marketing`)
- **Acciones**: `crear_campania`, `activar_campania`, `generar_textos`, `sugerir_promocion`
- **Eventos que emite**: `campania_creada`, `campania_activada`
- **Alertas**: Sugiere promociones para productos con stock bajo
- **Dependencias**: Catalog, Pricing
- **Límites**: No ejecuta envíos reales de email (preparado para integración futura).

### 5. Agente de Soporte (`support`)
- **Acciones**: `responder_mensaje`, `resolver_consulta`, `marcar_leido`, `procesar_mensajes_pendientes`
- **Auto-respuestas**: Basadas en palabras clave (horario, envío, pago, devolución, garantía, etc.)
- **Escalado**: Contenido sensible (queja, demanda, fraude) escala al supervisor
- **Dependencias**: Orders (para consultas de pedidos)
- **Límites**: No maneja pagos ni reembolsos directamente.

### 6. Agente de Pedidos (`orders`)
- **Acciones**: `crear_pedido`, `actualizar_estado`, `confirmar_pago`, `cancelar_pedido`, `revisar_pendientes`
- **Eventos que emite**: `pedido_creado`, `estado_pedido_actualizado`, `pago_confirmado`
- **Alertas**: Pedidos pendientes > 24h, cancelaciones, entregas
- **Dependencias**: Catalog, Inventory (descuenta stock)
- **Límites**: No procesa pagos reales (integración Stripe preparada).

### 7. Agente de Análisis (`analytics`)
- **Acciones**: `calcular_metricas`, `generar_reporte`, `productos_top`, `reporte_diario`
- **Eventos que emite**: `metricas_calculadas`, `reporte_diario`
- **Dependencias**: Orders, Catalog
- **Límites**: Solo lectura. No modifica datos operativos.

### 8. Agente Supervisor (`supervisor`)
- **Acciones**: `generar_reporte`, `mostrar_alertas`, `mostrar_metricas`, `limpiar_alertas`
- **Escucha**: Todos los canales de eventos de los 7 agentes operativos
- **Reportes**: Resumen consolidado con métricas, alertas y eventos recientes
- **Persistencia**: Crea registros en SupervisorReport

## Flujo de Trabajo Típico

```
1. Admin crea "Auriculares Bluetooth"  → API POST /api/products
2. CatalogAgent procesa → crea producto + inventario inicial
3. CatalogAgent emite "producto_creado"
4. PricingAgent escucha → aplica reglas de precio
5. SupervisorAgent registra evento
6. Cliente compra → API POST /api/orders
7. OrdersAgent procesa → crea orden, descuenta stock
8. InventoryAgent alerta si stock < umbral
9. SupportAgent responde consultas automáticas
10. AnalyticsAgent genera reporte diario
11. SupervisorAgent consolida todo en un reporte
```

## Comandos

```bash
# Iniciar todos los agentes
npm run agents:start

# Iniciar agente específico
npm run worker catalog
npm run worker inventory
npm run worker support

# Ver logs de agente en DB
# La tabla AgentLog contiene todo el historial
```

## Trazabilidad

Cada acción de cada agente queda registrada en `AgentLog` con:
- agentId, action, entity, entityId
- level (INFO, WARN, ERROR, CRITICAL)
- metadata (JSON con detalles)
- timestamp

Las alertas críticas se publican en el canal del supervisor y se registran
con nivel CRITICAL en el log.
