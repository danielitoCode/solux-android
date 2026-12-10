# Features mapeadas desde Solux Web

Análisis realizado sobre el repositorio `danielitoCode/solux` (branch master).

## Features existentes en Web (src/features + routes/backoffice)

| Feature Web | Ruta Backoffice | Notas |
|-------------|-----------------|-------|
| auth | /backoffice/login | Sesión staff + permisos |
| backoffice | /backoffice | Dashboard contenedor |
| catalog | /backoffice/catalogo | Productos / equipos (provider + scope) |
| consumables | /backoffice/consumibles | Consumibles |
| contact | (público) | Formulario de contacto |
| finance | /backoffice/finanzas | Finanzas / facturación |
| inventory | /backoffice/inventario | Inventario + comisiones proveedor |
| presentation | /backoffice/presentacion | Contenido presentación |
| projects | /backoffice/proyectos | Proyectos |
| reservations | /backoffice/reservas | Trabajos / Reservas (materials, closeout, liquidación) |
| support | /backoffice/soporte | Tickets de soporte |
| users | /backoffice/usuarios | Gestión de usuarios + grant matrix |
| mensajes | /backoffice/mensajes | Mensajes |

## Scope de Solux Android (Operativa)

Prioridad alta (MVP operativo):

1. **auth** — Login + sesión + permisos (hasFeature)
2. **reservations** — Lista de trabajos, detalle, cambio de estado/criterios, materials panel, job closeout, liquidación
3. **finance** — Facturación / liquidación de trabajos
4. **projects** — Alta rápida de proyectos terminados
5. **catalog** — CRUD productos/equipos
6. **inventory** — Stock, útiles, herramientas
7. **consumables** — Gestión de consumibles

Fuera de alcance inicial:
- usuarios (gestión completa)
- soporte / mensajes (pueden añadirse después)
- presentación
- formularios públicos

## Filosofía de interacción

Misma filosofía del backoffice web:
- Estados claros de trabajo
- Acciones contextuales (chips / bottom sheets)
- Closeout financiero como único camino a “complete”
- Tracking codes SLX-XXXXXXXX
- Lead source / intent donde aplique
