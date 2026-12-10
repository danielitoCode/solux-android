# Solux Android — Operational App

Aplicación Android operativa para el equipo de Solux.

**No es una réplica del backoffice web.** Su objetivo es agilizar el trabajo en campo y en oficina operativa:

- Atender trabajos entrantes (reservas/jobs) y modificar criterios
- Flujo de facturación / liquidación
- Inserción de proyectos terminados
- Gestión de catálogo, inventario y consumibles (productos, útiles, herramientas)

## Arquitectura

**Clean Architecture + Feature-first** (misma filosofía que `solux` web)

```
app/
├── features/                 # Feature modules
│   ├── auth/
│   │   ├── data/             # dto, mapper, datasources (local/remote), repository impl
│   │   ├── domain/           # entities, repository contracts, usecases
│   │   ├── ui/               # ui models, ViewModels, Composables/Screens
│   │   └── di/               # Feature Koin module
│   ├── reservations/         # Trabajos / Reservas
│   ├── finance/              # Facturación / Liquidación
│   ├── projects/             # Proyectos terminados
│   ├── catalog/              # Productos / Equipos
│   ├── inventory/            # Inventario / Útiles / Herramientas
│   └── consumables/          # Consumibles
├── infrastructure/           # Instancias globales por capa
│   ├── data/
│   ├── domain/
│   └── ui/
└── di/                       # Global DI + scopes (Koin)
```

## Stack técnico

| Capa / Concern | Tecnología |
|----------------|------------|
| UI | Jetpack Compose + **Material 3 Expressive** + Motion Physics |
| Navigation | **Navigation 3** (Google) + Adaptive Screen |
| DI | **Koin** |
| Backend | **Supabase Kotlin Client** |
| Local DB | **Room** (Offline-first) |
| Sync Queue | Room + WorkManager (operaciones pendientes se sincronizan automáticamente cuando hay conectividad) |
| Language | Kotlin |

## Features mapeadas desde Solux Web

| Feature Android | Origen Web (backoffice) | Responsabilidad principal |
|-----------------|-------------------------|---------------------------|
| `auth` | `/backoffice/login` + auth feature | Sesión staff |
| `reservations` | `/backoffice/reservas` | Trabajos entrantes, materiales, closeout, criterios |
| `finance` | `/backoffice/finanzas` | Facturación y liquidación |
| `projects` | `/backoffice/proyectos` | Alta de proyectos terminados |
| `catalog` | `/backoffice/catalogo` | Productos / equipos |
| `inventory` | `/backoffice/inventario` | Stock, útiles, herramientas |
| `consumables` | `/backoffice/consumibles` | Materiales consumibles |

> Otras features del web (usuarios, soporte, mensajes, presentación) quedan fuera del alcance inicial de esta app operativa.

## Offline-first & Sync Queue

- Lecturas: Room como source of truth local.
- Escrituras: se intentan contra Supabase; si falla por red se encolan.
- Un worker (WorkManager) + observador de conectividad procesa la cola en background o en foreground cuando la app detecta red.
- El usuario **no** tiene que pulsar “sincronizar”.

## Próximos pasos

1. Configurar proyecto Android (Gradle, Koin, Supabase, Room, Navigation 3).
2. Implementar `infrastructure` + DI global.
3. Feature `auth` (login + session + permissions).
4. Feature `reservations` (lista + detalle + acciones operativas).
5. Feature `finance` + `projects`.
6. Features de catálogo/inventario/consumibles.

## Relación con el web

Comparte el mismo backend Supabase y la misma filosofía de Clean Architecture + Feature-first que [solux](https://github.com/danielitoCode/solux).
