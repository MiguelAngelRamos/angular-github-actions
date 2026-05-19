# Fix: login devolvía "error inesperado" en `localhost:4200`

## Síntoma

El backend NestJS respondía correctamente a un `curl` directo:

```bash
curl -i -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"rodrigo.test@clinica.cl","password":"Admin1234!"}'

# HTTP/1.1 200 OK
# Set-Cookie: refresh_token=...; HttpOnly; SameSite=Strict
# { "accessToken": "...", "user": { "role": "admin", ... } }
```

Pero al intentar el mismo login desde el formulario de Angular (`http://localhost:4200`),
el componente mostraba el mensaje genérico **"Ocurrió un error inesperado. Intenta
de nuevo más tarde."** — la rama `default` del `toUserFacingMessage` del
`LoginComponent`.

## Diagnóstico

El `AuthService` llama al endpoint con una **URL relativa**:

```ts
this.http.post<AuthResponse>('/api/v1/auth/login', ...)
```

Una URL relativa se resuelve contra el origen actual del navegador. En desarrollo
ese origen es `http://localhost:4200` (el dev server de Angular), no
`http://localhost:3000` (el backend NestJS).

Sin proxy, la petición viajaba a `http://localhost:4200/api/v1/auth/login`. El dev
server de Angular no conoce ese path y, como toda SPA, sirve `index.html` con un
`200 OK`. El `HttpClient` de Angular esperaba JSON, recibía HTML, fallaba al
parsear y emitía un error sintético — sin `status: 401` ni `status: 0`,
caía en la rama genérica del manejador de errores.

> **Nota**: aunque el backend tuviera `ALLOWED_ORIGINS=http://localhost:4200`
> configurado correctamente, el problema persistiría: la petición ni siquiera
> llegaba al backend.

## Solución elegida: proxy del dev server

En lugar de tocar el `AuthService` para hardcodear `http://localhost:3000` (lo
cual obligaría a cambiar de URL en cada despliegue y rompería en prod), usamos
la opción nativa de Angular CLI: un **proxy** que intercepta cualquier path
`/api/**` y lo redirige al backend.

### Archivos creados/modificados

**`proxy.conf.json`** (raíz del proyecto):

```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false,
    "changeOrigin": true,
    "logLevel": "debug"
  }
}
```

**`angular.json`** — añadido `proxyConfig` en `architect.serve.options`:

```json
"serve": {
  "builder": "@angular/build:dev-server",
  "options": {
    "proxyConfig": "proxy.conf.json"
  },
  ...
}
```

### Cómo funciona

1. El navegador hace `POST /api/v1/auth/login` contra `localhost:4200` (mismo
   origen del frontend).
2. El dev server de Angular ve que el path empieza por `/api` (regla del
   `proxy.conf.json`), abre una conexión interna a `http://localhost:3000` y
   reenvía la petición tal cual.
3. La respuesta del backend (incluyendo `Set-Cookie: refresh_token=...`) viaja
   de vuelta al navegador como si la hubiera devuelto el propio `localhost:4200`.
4. El navegador guarda la cookie bajo `localhost:4200` con
   `Path=/api/v1/auth/refresh`. Cuando el `AuthService.refresh()` haga
   `POST /api/v1/auth/refresh`, la cookie viajará automáticamente.

### Beneficios

- **CORS deja de importar en dev**: como todo es same-origin desde el punto de
  vista del navegador, no hay preflight, no hay restricciones de origin, no
  hay cabeceras `Access-Control-*` que validar.
- **El código es portable**: el `AuthService` no sabe que existe un proxy. En
  producción, cuando frontend y backend vivan tras el mismo dominio (Nginx /
  CloudFront delante de ambos), el código funcionará sin cambios.
- **Cookies HttpOnly funcionan sin más**: al estar en mismo dominio efectivo,
  la cookie de refresh con `SameSite=Strict` viaja sin chocar con políticas
  de terceros.
- **`logLevel: "debug"` ayuda a depurar**: cada request proxiada se loguea
  en la consola del dev server, lo que confirma que el reenvío ocurre y a
  qué URL final llega.

## Para producción

Este proxy es **solo de desarrollo** — en prod no se aplica ningún
`proxy.conf.json` porque el código compilado no usa el dev server de Angular.
Hay dos opciones razonables:

1. **Mismo dominio**: servir el bundle estático y la API tras el mismo host
   (típicamente con un Nginx / Cloudflare / API Gateway delante). El frontend
   sigue usando URLs relativas `/api/v1/**` y todo funciona sin tocar nada.
2. **Dominios separados**: configurar `ALLOWED_ORIGINS` en el backend con el
   dominio EXACTO del frontend (`https://app.clinica.cl`, sin comodines). Al
   usar `credentials: true` en CORS, NO se puede combinar con `*` — el
   navegador lo rechaza por especificación.

## Cómo verificar que el proxy funciona

Después de reiniciar `pnpm start`, en la consola del dev server debería
aparecer (gracias a `logLevel: "debug"`):

```
[HPM] POST /api/v1/auth/login -> http://localhost:3000
```

Y desde el navegador, en la pestaña Network, la petición aparece con
URL `http://localhost:4200/api/v1/auth/login` y status `200 OK` con el
`Set-Cookie` correspondiente.
