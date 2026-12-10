# Architecture — Solux Android

## Principios

1. **Feature-first**: cada dominio de negocio vive en su propio módulo de feature.
2. **Clean Architecture por feature**:
   - `domain` → puro (entities, contracts, usecases). Sin dependencias Android/Supabase/Room.
   - `data` → implementa los contratos del domain. Contiene DTO, Mapper, DataSources (Remote + Local), RepositoryImpl.
   - `ui` → UI Models, ViewModels, Composables. Solo conoce domain + UI models.
   - `di` → módulo Koin de la feature.
3. **Infrastructure**: declaraciones de instancias globales (Supabase client, Room DB, NetworkMonitor, SyncQueue, etc.).
4. **DI global**: ensambla módulos de features + infrastructure y gestiona scopes.

## Capas dentro de una Feature

```
feature/xxx/
├── data/
│   ├── dto/
│   ├── mapper/
│   ├── datasource/
│   │   ├── local/          # Room DAOs / local sources
│   │   └── remote/         # Supabase calls
│   └── repository/         # XxxRepositoryImpl : XxxRepository
├── domain/
│   ├── entities/
│   ├── repository/         # interface XxxRepository
│   └── usecases/           # por intención (GetPendingJobs, CloseJob, CreateInvoice...)
├── ui/
│   ├── model/              # UI models (state holders para Compose)
│   ├── viewmodel/
│   └── screen/             # Composables + Adaptive layouts
└── di/
    └── XxxModule.kt
```

## Infrastructure

```
infrastructure/
├── data/
│   ├── supabase/           # SupabaseClient singleton
│   ├── room/               # AppDatabase, DAOs compartidos si aplica
│   ├── network/            # ConnectivityObserver
│   └── sync/               # PendingOperation entity + SyncQueue + Worker
├── domain/
│   └── (contratos transversales si los hay)
└── ui/
    ├── theme/              # Material Expressive + motion scheme
    └── navigation/         # Nav3 graph, Adaptive configuration
```

## Sync Queue (Offline)

- Toda mutación crítica genera un `PendingOperation` (tipo, payload JSON, retry count, createdAt).
- Se guarda en Room.
- `SyncWorker` (WorkManager + Network constraint) procesa la cola FIFO.
- En foreground la app también observa conectividad y puede forzar flush.
- Estrategia: at-least-once + idempotencia en backend cuando sea posible.

## Navigation

Usamos **Navigation 3** con Adaptive Screen para soportar phone / foldable / tablet de forma nativa.

## UI / Motion

Material Design 3 **Expressive** + physics-based motion (spring, shared element transitions donde aporte valor operativo).
