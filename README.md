# bff-coordinadores

> **Implementación futura:** la implementación de este BFF está **diferida por tiempo y no se descarta** (decisión de Cristian del 02/10, [ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)). En la Fase 1 los clientes hablan directo con Supabase: la RLS y las RPC ya hacen cumplir las reglas de negocio ([docs-organizacion#22](https://github.com/Colportores/docs-organizacion/pull/22)).

BFF del panel de coordinadores ([front-coordinadores-web](https://github.com/Colportores/front-coordinadores-web)), como Worker de Cloudflare.

**Estado: en construcción** — `GET /health`, verificación del JWT, rol `COORDINADOR` y `GET /v1/me` (front-coordinadores-web#18). Los endpoints de datos no llegan en la Fase 1: las HU del coordinador (HU-CAM-004/006) van directo por `inscribir_colportor()` y `asignar_zona()` ([ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)).

## Contexto

Parte del sistema [Colportaje App](https://github.com/Colportores). La arquitectura, los flujos y las decisiones viven en la [documentación de la organización](https://github.com/Colportores/docs-organizacion).

- Es un **adaptador sin estado** ([ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)): valida el JWT de Supabase Auth, lo reenvía a RPCs o vistas de Postgres y da forma a la respuesta. No tiene base propia y no contiene lógica de dominio.
- **La autoridad de permisos es la RLS**, no este Worker.
- Stack: Cloudflare Workers + TypeScript + Hono.
- Backend: [backend-supabase](https://github.com/Colportores/backend-supabase) ([ADR-012](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-012-backend-supabase-sa-east-1.md)).

### Alcance

Agregados por equipo y por zona, asignación de territorios, seguimiento de jornadas y reportes de la asociación a cargo del coordinador.

## Rutas

> Referencia para la implementación futura (hoy los clientes van directo a Supabase: ver [ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)).

| Ruta | Acceso | Qué hace |
|---|---|---|
| `GET /health` | público | Liveness. |
| `GET /v1/*` | JWT de Supabase Auth + rol `COORDINADOR` vigente | Todo lo del panel. |
| `GET /v1/me` | ídem | Perfil del coordinador para el topbar: `{ userId, nombre, iniciales }`. |
| `POST /v1/campanias/:campaniaId/colportores` | ídem | Inscribe un colportor (HU-CAM-004). Ver abajo. |

### Inscribir un colportor (HU-CAM-004)

> Referencia para la implementación futura (hoy los clientes van directo a Supabase: ver [ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)). Hoy se llama directo a la RPC `inscribir_colportor()`.

`POST /v1/campanias/:campaniaId/colportores` con `{ "usuarioId": "<uuid>" }`. Llama a `inscribir_colportor()` con el JWT del coordinador; las reglas las aplica la base. Con éxito responde **201** `{ id, campaniaId, usuarioId, zonaId, metaLibros, creadaEn }`. Los rechazos llevan `error` (código estable) y `mensaje` (texto para mostrar):

| Caso | Status | `error` |
|---|---|---|
| `campaniaId` o `usuarioId` no son UUID, o el cuerpo no es JSON | 400 | `entrada_invalida` |
| No coordina esa campaña (`42501`) | 403 | `sin_permiso_en_campania` |
| `CI001` campaña inexistente | 404 | `campania_no_encontrada` |
| `CI002` campaña no vigente | 409 | `campania_no_vigente` |
| `CI003` usuario inexistente o dado de baja | 422 | `usuario_no_encontrado` |
| `CI004` email sin verificar | 409 | `email_sin_verificar` |
| `CI005` cuenta suspendida | 409 | `cuenta_suspendida` |
| `CI006` ya inscripto (también un reintento) | 409 | `ya_inscripto` |
| `CI007` en otra campaña vigente: "Está en campaña X. Reasignar primero." + `campania: { id, nombre }` | 409 | `en_otra_campania` |
| `CI008` inscripción dada de baja en esta campaña | 409 | `inscripcion_dada_de_baja` |

Criterio de los status: 404 si no existe el recurso del path, 422 si el del cuerpo no existe o no sirve para esta campaña, 409 si un estado impide la operación.

### Asignar zona a un colportor (HU-CAM-006)

> Referencia para la implementación futura (hoy los clientes van directo a Supabase: ver [ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)). Hoy se llama directo a la RPC `asignar_zona()`.

`PUT /v1/campanias/:campaniaId/colportores/:usuarioId/zona` con `{ "zonaId": "<uuid>" }`. Llama a `asignar_zona()` con el JWT del coordinador y reemplaza la zona anterior. Responde **200** con la inscripción, con la misma forma que el alta; si ya tenía esa zona, devuelve la misma inscripción. Rechazos:

| Caso | Status | `error` |
|---|---|---|
| Algún id no es UUID, o el cuerpo no es JSON | 400 | `entrada_invalida` |
| No coordina esa campaña (`42501`) | 403 | `sin_permiso_en_campania` |
| `CZ001` campaña inexistente | 404 | `campania_no_encontrada` |
| `CZ002` campaña no vigente | 409 | `campania_no_vigente` |
| `CZ003` el colportor no está en esta campaña | 404 | `colportor_no_inscripto` |
| `CZ004` zona inexistente | 422 | `zona_no_encontrada` |
| `CZ005` zona de otra ciudad | 422 | `zona_de_otra_ciudad` |
| `CZ006` zona de otra campaña | 422 | `zona_de_otra_campania` |

### Auth

El panel hace el login directo contra Supabase Auth con `supabase-js` ([ADR-013](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-013-clientes-directo-a-rpc-de-supabase.md)) y manda el JWT en `Authorization: Bearer <jwt>`. En cada request a `/v1/*`:

0. `requireConfig` corta con **503** `config_error` si `SUPABASE_URL` o `SUPABASE_ANON_KEY` faltan o son un placeholder `REEMPLAZAR`.
1. `requireAuth` verifica firma, emisor (`${SUPABASE_URL}/auth/v1`), audiencia (`authenticated`), `exp` y `sub`. Sin token o con token inválido: **401**. Si el JWKS de Supabase Auth no responde o es inválido: **502**.
2. `requireCoordinador` llama a `public.tiene_rol('COORDINADOR')` por PostgREST **con el JWT del propio usuario**. La función respeta la vigencia (`valido_desde`/`valido_hasta`) y las bajas. Si no es coordinador: **403**. El rol nunca se lee de un claim del token ni de un header.
3. Las rutas leen de PostgREST con el mismo JWT: la RLS decide qué ve cada coordinador.

Si PostgREST rechaza el JWT (401 con `code` `PGRST3xx` o `42501`): **401**. Cualquier otra falla de Supabase, incluido un 401 sin ese `code` (API key inválida): **502** `upstream_error`. Config faltante o Supabase caído nunca son 401: el panel lo tomaría como sesión vencida y mandaría a todos a loguearse en loop.

### Configuración

| Variable | Dónde | Qué es |
|---|---|---|
| `SUPABASE_URL` | `wrangler.jsonc` → `vars` | Proyecto Supabase por entorno. |
| `SUPABASE_ANON_KEY` | `wrangler.jsonc` → `vars` | Clave anon/publishable para el header `apikey` de PostgREST. Es pública por diseño; los permisos los da el JWT. |
| `CORS_ORIGINS` | `wrangler.jsonc` → `vars` | Orígenes del panel que pueden llamar desde el navegador, separados por comas. **Staging y producción tienen un valor `REEMPLAZAR`: el dominio del panel todavía no está definido.** |
| `SUPABASE_JWT_SECRET` | `.dev.vars` / `wrangler secret put` | Solo para proyectos con firma HS256 legacy. Vacío: se valida contra el JWKS del proyecto. |

## Desarrollo

Todo corre en Docker; no hace falta Node en el host.

```sh
docker compose -f compose.dev.yml build
docker compose -f compose.dev.yml run --rm bff npm run check   # lint + typecheck + tests con cobertura
docker compose -f compose.dev.yml up                            # wrangler dev en http://localhost:8788
```

- **Imagen y cachés compartidas.** `-p <nombre>` propio está bien para aislar contenedores y `node_modules`; la imagen (`bff-coordinadores-dev:latest`) es compartida por todos los proyectos.
  `docker compose build` solo cuando cambia `dockerfile.dev`.

El puerto del host es 8788 para poder correr a la vez que `bff-colportores` (8787).

## Privacidad

Los datos personales de clientes (`persona.nombre`, `persona.apellido`, `persona.telefono`, `nota.texto`) son **local-only**: viven solo en el dispositivo del colportor y nunca llegan al cloud, por la Ley 18.331 de Uruguay. Ver [`02-restricciones.md`](https://github.com/Colportores/docs-organizacion/blob/main/docs/02-restricciones.md). Este repositorio no puede almacenarlos, transportarlos ni loguearlos.

## Licencia

© 2026 Cristian Leonel Osorio. Todos los derechos reservados. Ver [LICENSE](./LICENSE).
