# 07 · app.config.ts y archivos raíz

Registramos `HttpClient` con los interceptors, el router y los detectores
globales de error en `app.config.ts`. Limpiamos también el HTML/SCSS
placeholder que crea `ng new` para dejar el componente raíz como un simple
`<router-outlet />`.

> **Requiere:** haber completado los pasos 04, 05 y 06 (interceptors y
> servicios listos). El `app.routes.ts` aún está vacío; lo llenaremos en el
> paso 14.

---

## 1 — app.config.ts

`ng new` crea una versión mínima:

```ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes)
  ]
};
```

Vamos a sustituirla por la versión completa con HTTP + interceptors +
zoneless + scrolling.

### `src/app/app.config.ts`

```ts
import {
  ApplicationConfig,
  provideBrowserGlobalErrorListeners,
  provideZonelessChangeDetection,
} from '@angular/core';
import { provideRouter, withComponentInputBinding, withInMemoryScrolling } from '@angular/router';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';

import { routes } from './app.routes';
import { authInterceptor } from './core/auth/auth.interceptor';
import { errorInterceptor } from './core/http/error.interceptor';

//* OWASP A05 (Security Misconfiguration) — provideHttpClient + withFetch
//* utiliza la Fetch API moderna, que respeta `credentials: 'include'` de
//* forma nativa. Es necesario para que la cookie HttpOnly del refresh
//* token (sameSite=strict) viaje en POST /auth/refresh.
//*
//* OWASP A07 (Authentication Failures) — Orden de los interceptors:
//*   1) authInterceptor PRIMERO  → adjunta el Bearer token, gestiona la
//*      cola durante un refresh en vuelo y reintenta tras 401.
//*   2) errorInterceptor DESPUÉS → recibe el error YA decidido (no el 401
//*      transitorio que el authInterceptor convirtió en éxito tras refresh).
//*      Así evitamos redirigir a /403 o loguear errores que en realidad se
//*      resolvieron con un nuevo access token.
//*
//* Angular ejecuta los interceptors en el orden del array para la request
//* y en orden inverso para la respuesta — por eso authInterceptor envuelve
//* a errorInterceptor y no al revés.
export const appConfig: ApplicationConfig = {
  providers: [
    //* provideBrowserGlobalErrorListeners: captura `error` y `unhandledrejection`
    //* a nivel de window y los enruta a ErrorHandler de Angular. Sin esto, una
    //* promesa rechazada fuera de la zone podría dejar la UI en estado inconsistente.
    provideBrowserGlobalErrorListeners(),

    //* Zoneless change detection — el AuthService se basa en signals (sin Zone.js)
    //* y este modo es el recomendado en Angular v20+. Reduce ruido de change
    //* detection en peticiones HTTP largas (refresh, dashboard).
    provideZonelessChangeDetection(),

    provideRouter(
      routes,
      //* withComponentInputBinding: permite leer params de ruta como `input()`
      //* del componente. Se aprovecha en componentes que reciben :id por la URL.
      withComponentInputBinding(),
      //* withInMemoryScrolling: tras navegación, restaura el scroll en back/forward
      //* y vuelve al top en navegación nueva. Mejora la UX y evita "flash" de
      //* contenido viejo que podría confundir al usuario sobre qué datos ve.
      withInMemoryScrolling({ scrollPositionRestoration: 'enabled', anchorScrolling: 'enabled' }),
    ),

    provideHttpClient(
      withFetch(),
      //* OWASP A01/A07 — registramos los interceptors aquí (NO con HTTP_INTERCEPTORS
      //* clásico) porque withInterceptors es la API moderna funcional, soportada
      //* por standalone components y zoneless. El orden importa: ver bloque
      //* explicativo arriba.
      withInterceptors([authInterceptor, errorInterceptor]),
    ),
  ],
};
```

---

## 2 — Limpiar el componente raíz

`ng new` deja un `app.html` con un placeholder enorme (logo de Angular,
pills, links externos). Lo sustituimos por solo el `<router-outlet />`.

### `src/app/app.ts`

```ts
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class App {}
```

### `src/app/app.html`

```html
<router-outlet />
```

### `src/app/app.scss`

Vacío. `ng new` lo deja sin contenido y nosotros tampoco añadimos
nada — los estilos globales viven en `src/styles.scss` (paso 15).

```scss
```

---

## 3 — Archivos que NO se tocan

Estos los crea `ng new` correctamente y se quedan tal cual:

### `src/main.ts`

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

### `src/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>PracticExample</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

> Si tu proyecto se llama distinto, el `<title>` será otro. Eso es
> irrelevante — el título real de cada pantalla lo pone el `title:` de
> cada ruta (paso 14).

---

## 4 — Crear app.routes.ts vacío de momento

`app.config.ts` importa `routes` de `./app.routes`. Si ese archivo no
existe el build falla. De momento creamos un stub que iremos llenando.

### `src/app/app.routes.ts` (stub temporal)

```ts
import { Routes } from '@angular/router';

//* TODO: se llenará en el paso 14 con las rutas raíz, lazy loading y guards.
export const routes: Routes = [];
```

> El paso 14 reemplaza esto entero. Por ahora nos basta con que compile.

---

## Verificación

```bash
pnpm exec ng build --configuration development
```

Debe compilar limpio. Si arrancas `pnpm start` ahora verás una página en
blanco — esperado, porque `routes: []` no resuelve nada.

---

## Siguiente paso

Continuar con **[08-paginas-de-error.md](08-paginas-de-error.md)** —
crear los componentes 404 y 403 que necesitarán los interceptors y el
router.
