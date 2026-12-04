# Tablero del turno — Restaurante

Aplicación web estática en español para controlar metas, apertura, cierre, responsables, firmas y novedades por turno. La información operativa se guarda en una base de datos relacional PostgreSQL de Supabase.

## Servicios

- **GitHub:** https://github.com/zenyalarconq-design/tablero-turno-restaurante
- **Supabase:** proyecto `dovtoogqbhyscgtvrbzi`, región `sa-east-1` (São Paulo).
- **Render:** Static Site definido en `render.yaml`.

## Uso

1. Abre la URL publicada en Render o sirve `index.html) mediante HTTP/HTTPS.
2. Crea una cuenta con correo y contraseña.
3. Si la confirmación de correo está habilitada en Supabase Auth, confirma el correo y vuelve a iniciar sesión.
4. Registra el restaurante.
5. Completa metas, apertura, cierre, firmas y novedades.

Los cambios se sincronizan con Supabase mediante `save_shift_state`. El navegador conserva una copia local auxiliar para preferencias y recuperación visual; la base de datos es el almacenamiento persistente compartido.

## Modelo relacional

`profiles`, `restaurants`, `restaurant_members`, `shifts`, `shift_metrics`, `checklist_groups`, `checklist_tasks`, `shift_signatures`, `shift_notes` y `audit_events`. Las relaciones, restricciones, índices, funciones RPC y políticas RLS están desplegadas en Supabase. Consulta [`supabase/README.md`](supabase/README.md) para el inventario del esquema y las migraciones aplicadas.

## Seguridad

- Inicio de sesión con Supabase Auth.
- RLS habilitado en todas las tablas públicas.
- Roles: `admin`, `manager`, `operator` y `viewer`.
- El frontend utiliza exclusivamente la publishable key. Nunca colocar `service_role` ni claves secretas en el navegador o en GitHub.
- El repositorio es público; por ello el código fuente y la configuración pública de conexión son visibles. Los datos siguen sujetos a autenticación y RLS.

## Despliegue

`render.yaml` define un sitio estático servido desde la raíz del repositorio. No requiere Node, servidor backend ni variables secretas en Render. Render publica los archivos estáticos y Supabase proporciona autenticación y persistencia.

## Nota

La tabla `audit_events` registra eventos de operación. No sustituye una bitácora legal/inmutable de cada cambio de campo.
