# Offline Sync Queue Design

## Objetivo

El usuario nunca debe tener que “sincronizar manualmente”. Las operaciones que fallen por falta de conectividad se encolan y se reintentan automáticamente.

## Componentes

1. **PendingOperation** (Room entity)
   - id (UUID)
   - type (enum: CREATE_RESERVATION_UPDATE, CLOSE_JOB, CREATE_PROJECT, UPSERT_CATALOG_ITEM, ...)
   - payload (JSON string)
   - createdAt
   - retryCount
   - lastError (nullable)
   - status (PENDING | IN_PROGRESS | FAILED_PERMANENT)

2. **SyncQueueRepository**
   - enqueue(operation)
   - getPending()
   - markInProgress / markDone / markFailed

3. **ConnectivityObserver**
   - Flow<Boolean> o StateFlow de conectividad real (NetworkCapabilities)

4. **SyncWorker** (WorkManager)
   - Constraints: NetworkType.CONNECTED
   - Procesa FIFO
   - Backoff exponencial
   - Máximo de reintentos configurable por tipo

5. **Foreground flush**
   - Cuando la app vuelve a foreground y hay red, puede disparar un one-shot worker o procesar en coroutine scope de aplicación.

## Flujo de escritura

```
UI → UseCase → Repository
                ├─ intenta remote
                │    ├─ success → actualiza local + return
                │    └─ network error → enqueue PendingOperation + actualiza local optimista (si aplica) + return Success(pending=true)
                └─ otros errores → propaga
```

## Idempotencia

Siempre que sea posible, las operaciones de la cola deben ser idempotentes en el backend (usar IDs generados en cliente, upserts, etc.).
