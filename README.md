# Bralo - Tienda Online Multi-Agente

Bralo es una tienda online moderna con arquitectura multi-agente. Utiliza 8 agentes
autónomos que se coordinan mediante colas de tareas (Redis/BullMQ) para automatizar
catálogo, inventario, precios, marketing, soporte, pedidos, análisis y supervisión.

## Stack Tecnológico

| Componente | Tecnología |
|---|---|
| Frontend | Next.js 14 (App Router) + React + TypeScript |
| Estilos | Tailwind CSS + shadcn/ui |
| Base de Datos | PostgreSQL + Prisma ORM |
| Cola/Tareas | Redis + BullMQ |
| Workers | Node.js (tsx) |
| UI Admin | Panel administrador integrado |

## Arquitectura de Agentes

```
                    ┌─────────────────────────┐
                    │   SUPERVISOR AGENT (8)   │
                    └────────┬────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  CATÁLOGO (1) │  │ INVENTARIO(2) │  │  PRECIOS (3)  │
└───────┬───────┘  └───────┬───────┘  └───────┬───────┘
        └────────────────────┼────────────────────┘
                             │
                    ┌────────┴────────┐
                    │   REDIS QUEUE   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  MARKETING(4) │  │  SOPORTE (5)  │  │  PEDIDOS (6)  │
└───────────────┘  └───────────────┘  └───────┬───────┘
                                              ▼
                                    ┌───────────────────┐
                                    │  ANÁLISIS (7)     │
                                    └───────────────────┘
```

### Roles de los Agentes

1. **Catálogo** - Crea, actualiza y organiza productos, categorías y descripciones
2. **Inventario** - Controla stock, alertas de bajo inventario y movimientos
3. **Precios** - Aplica reglas de precio, descuentos y márgenes
4. **Marketing** - Genera campañas, textos promocionales y sugiere promociones
5. **Soporte** - Responde mensajes automáticamente, escala casos sensibles
6. **Pedidos** - Gestiona creación, estados, pagos y tracking
7. **Análisis** - Calcula métricas, genera reportes y productos top
8. **Supervisor** - Consolida todo, alerta, reporta al administrador

## Requisitos

- Node.js 18+
- PostgreSQL 14+
- Redis 7+
- npm o yarn

## Instalación y Ejecución Local

### 1. Clonar e instalar dependencias

```bash
cd bralo
npm install
```

### 2. Iniciar servicios (PostgreSQL + Redis)

```bash
docker-compose up -d
```

### 3. Configurar base de datos

```bash
# Copiar .env.example a .env (ya incluido)
npx prisma generate
npx prisma db push
npm run db:seed
```

### 4. Iniciar en desarrollo

```bash
# Terminal 1: Frontend + API (Next.js)
npm run dev

# Terminal 2: Workers de agentes
npm run agents:start

# O un worker específico:
npm run worker catalog
```

### 5. Acceder

- **Tienda**: http://localhost:3000
- **Admin**: http://localhost:3000/admin
- **Admin DB**: `npm run db:studio`

## Comandos Disponibles

```bash
npm run dev           # Iniciar Next.js en desarrollo
npm run build         # Build de producción
npm run agents:start  # Iniciar todos los agentes
npm run worker        # Iniciar agente específico
npm run db:seed       # Poblar DB con datos de ejemplo
npm run db:studio     # Abrir Prisma Studio
npm run db:migrate    # Ejecutar migraciones
npm run lint          # Verificar linting
```

## Estructura del Proyecto

```
bralo/
├── agents/              # Sistema multi-agente
│   ├── core/            # Clases base (Agent, Queue, Logger)
│   ├── catalog/         # Agente de catálogo
│   ├── inventory/       # Agente de inventario
│   ├── pricing/         # Agente de precios
│   ├── marketing/       # Agente de marketing
│   ├── support/         # Agente de soporte
│   ├── orders/          # Agente de pedidos
│   ├── analytics/       # Agente de análisis
│   ├── supervisor/      # Agente supervisor
│   └── runner.ts        # Iniciador de todos los agentes
├── prisma/
│   ├── schema.prisma    # Modelo de datos
│   └── seed.ts          # Datos de ejemplo
├── src/
│   ├── app/             # Next.js App Router
│   │   ├── api/         # API REST endpoints
│   │   ├── admin/       # Panel de administración
│   │   ├── productos/   # Páginas de productos
│   │   ├── carrito/     # Página de carrito
│   │   └── checkout/    # Página de checkout
│   ├── components/      # Componentes React
│   ├── lib/             # Utilidades (db, redis, utils)
│   └── types/           # TypeScript types
├── worker/              # Worker process
├── docker-compose.yml   # Infraestructura local
└── package.json
```

## Producción

Para desplegar en producción:

1. Configurar variables de entorno reales (secretos, DB, Redis)
2. Build: `npm run build`
3. Iniciar: `npm start` (Next.js) + workers con PM2
4. Usar PostgreSQL administrado (Supabase, Railway, etc.)
5. Usar Redis administrado (Upstash, Redis Labs, etc.)
6. Configurar dominio y SSL
7. Monitoreo con logs del supervisor

### Ejemplo con PM2

```bash
npm install -g pm2
pm2 start npm --name "bralo-web" -- start
pm2 start npm --name "bralo-agents" -- run agents:start
pm2 save
pm2 startup
```

## Licencia

Privado - Bralo
