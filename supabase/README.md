# Supabase: esquema de producción

Proyecto vinculado: `dovtoogqbhyscgtvrbzi` (región `sa-east-1`).

El esquema ya fue aplicado al proyecto Supabase y verificado mediante el conector. Las ocho migraciones aplicadas son:

1. `initial_relational_turn_board`
2. `fix_normalized_state_writer`
3. `role_based_access_controls`
4. `security_hardening_and_shift_history`
5. `optimize_rls_helper_functions`
6. `fix_audit_json_metric_count`
7. `fix_create_shift_and_team_management`
8. `signature_integrity_and_delete_audit`

## Tablas

- `profiles`: perfil vinculado a `auth.users`.
- `restaurants`: negocio y propietario creador.
- `restaurant_members`: membresía N:M con roles `admin`, `manager`, `operator`, `viewer`.
- `shifts`: turno asociado al restaurante.
- `shift_metrics`: metas y resultados por turno.
- `checklist_groups`: secciones y grupos de apertura/cierre.
- `checklist_tasks`: tareas vinculadas al grupo y al turno mediante FK compuesta.
- `shift_signatures`: firmas por turno y sección.
- `shift_notes`: notas del turno (relación 1:1).
- `audit_events`: eventos de auditoría.

Todas las tablas del esquema `public` tienen RLS habilitado. La aplicación web usa una clave publishable; nunca se debe colocar una clave `service_role` o `secret` en `index.html`.

## RPC

- `create_restaurant(p_name)`: crea el restaurante y registra al usuario autenticado como administrador.
- `create_shift(p_restaurant_id, p_shift_type, p_manager)`: crea un turno y cierra el turno abierto anterior del mismo restaurante.
- `save_shift_state(p_shift_id, p_payload)`: persiste metas, listas, firmas y notas en sus tablas normalizadas.

Las funciones de autorización `is_restaurant_member` e `is_restaurant_editor` apoyan las políticas RLS.

## Reproducción del esquema

Las migraciones históricas fueron aplicadas directamente al proyecto gestionado. Este repositorio conserva el inventario de migraciones y la documentación funcional; no presenta archivos SQL reconstruidos como si fueran las migraciones originales. Para reconstruir una instalación desde cero, exportar primero el esquema real desde Supabase y versionar ese dump revisado como migración inicial.
