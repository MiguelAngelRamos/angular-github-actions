# 06 · authInterceptor y guards

El `authInterceptor` adjunta el Bearer token a cada request y gestiona los
401 con refresh + reintento. Los 4 guards (`authGuard`, `rolesGuard`,
`roleRedirectGuard`, `uuidParamsGuard`) se ejecutan antes de activar
rutas.

> **Requiere:** haber completado los pasos 03 (modelos), 04 (`AuthService`).

---

## 1 — authInterceptor

### Generar

```bash
ng generate interceptor core/auth/auth
```

### `src/app/core/auth/auth.interceptor.ts`

```ts
import { inject } from '@angular/core';
import { HttpErrorResponse, HttpInterceptorFn, HttpRequest, HttpHandlerFn } from '@angular/common/http';
import { catchError, filter, switchMap, take, throwError } from 'rxjs';
import { AuthService } from './auth.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const authService = inject(AuthService);

  //* H-02: las peticiones contra /auth/login, /auth/register, /auth/refresh y
  //* /auth/logout no deben pasar por la lógica de gate ni de retry (un 401 en
  //* /auth/login significa "credenciales inválidas", no "token expirado").
  const isAuthEndpoint = req.url.includes('/auth/');

  //* H-02: si hay un refresh en vuelo y NO es una petición de auth, encolamos.
  //* Esto evita la "Ventana B": una petición que arranca después de iniciado el
  //* refresh saldría con el token viejo, recibiría 401 y dispararía un SEGUNDO
  //* POST /auth/refresh — NestJS lo interpretaría como reuso de refresh token y
  //* revocaría la sesión legítima.
  if (!isAuthEndpoint && authService.isRefreshing()) {
    return authService.isRefreshing$.pipe(
      filter(refreshing => !refreshing),
      take(1),
      switchMap(() => sendWithCurrentToken(req, next, authService)),
    );
  }

  return sendWithCurrentToken(req, next, authService).pipe(
    catchError((error: HttpErrorResponse) => {
      //* ¿Qué es un HTTP 401 Unauthorized?
      //* El servidor devuelve 401 cuando NO puede identificar quién hace la
      //* petición. Las causas más comunes son:
      //*   - El token de acceso (JWT) ha expirado o no se ha enviado.
      //*   - Las credenciales son incorrectas (ej. contraseña errónea en /login).
      //* NO confundir con 403 Forbidden, que sí identifica al usuario pero le
      //* niega el acceso por falta de permisos (ej. un paciente intentando
      //* acceder a /admin). Por eso este interceptor solo actúa ante 401 fuera
      //* de los endpoints de auth: en /login un 401 significa "credenciales
      //* inválidas", no "token expirado", y no tiene sentido intentar un refresh.
      //* Fuera de auth, aprovechamos el 401 para renovar el JWT silenciosamente
      //* (vía refresh token) y reintentar la petición original sin que el
      //* usuario note nada.
      //*
      //* H-02: solo intentamos refrescar para 401 fuera de endpoints de auth.
      //* Un 401 en /auth/refresh significa que el refresh cookie también expiró
      //* o fue revocado → cerrar sesión sin reintentar.
      if (error.status === 401 && !isAuthEndpoint) {
        //* H-02: si OTRA petición ya disparó el refresh esperamos al gate.
        //* Solo la primera petición que llega aquí con el gate en false
        //* dispara realmente el POST /auth/refresh — el resto se cuelga del
        //* shareReplay del AuthService.refresh().
        return authService.refresh().pipe(
          switchMap(() => sendWithCurrentToken(req, next, authService)),
          catchError(refreshError => {
            //* H-03: usamos clearSessionAndRedirect() en lugar de logout()
            //* completo — si el refresh falló el JWT viejo ya no nos sirve y
            //* no tiene sentido intentar otro POST /auth/logout que también
            //* fallará. El backend ya rotó/revocó el refresh.
            authService.clearSessionAndRedirect();
            return throwError(() => refreshError);
          }),
        );
      }
      return throwError(() => error);
    }),
  );
};

//* H-02: helper que adjunta el token vigente en cada envío. Lo extraemos para
//* poder reutilizarlo tanto en el envío inicial como en el reintento tras el
//* refresh — ambos deben leer el token EN EL MOMENTO del envío, no antes (de
//* lo contrario el reintento usaría el token viejo cacheado en una variable).
function sendWithCurrentToken(req: HttpRequest<unknown>, next: HttpHandlerFn, authService: AuthService) {
  const token = authService.accessToken();

  //* Operador ternario: comprobamos si existe un token de acceso en memoria.
  //*
  //* Rama TRUE (hay token):
  //*   Clonamos la petición original añadiéndole la cabecera Authorization con
  //*   el esquema Bearer — así el backend puede identificar al usuario — y
  //*   activamos withCredentials para que el navegador adjunte también la cookie
  //*   HttpOnly del refresh token.
  //*
  //* Rama FALSE (no hay token). Los casos más comunes son:
  //*   - /auth/login: el usuario aún no tiene token, está intentando obtenerlo.
  //*   - /auth/register: es la primera vez que interactúa con la app.
  //*   - Al arrancar la app: si el usuario tenía sesión pero cerró la pestaña,
  //*     el token en memoria se pierde. El authGuard llama a /auth/refresh antes
  //*     de tener token, por lo que también pasa por esta rama.
  //*   En todos estos casos enviamos la petición sin Authorization pero con
  //*   withCredentials, que permite al navegador adjuntar la cookie HttpOnly del
  //*   refresh token — imprescindible para renovar la sesión al arrancar la app.
  //*
  //* Usamos req.clone() en ambos casos porque las peticiones HTTP de Angular son
  //* inmutables por diseño — una vez creadas no se pueden alterar directamente.
  //* Esto es intencional: garantiza que ningún interceptor pueda modificar
  //* silenciosamente la petición original que otro código ya tiene referenciada,
  //* evitando efectos secundarios impredecibles.
  //* req.clone() crea una copia nueva con los cambios indicados (en este caso
  //* añadir la cabecera Authorization), dejando la original intacta. El resultado
  //* del clone es lo que se envía realmente al backend.
  const authenticatedRequest = token
    ? req.clone({
        setHeaders: { Authorization: `Bearer ${token}` },
        withCredentials: true,
      })
    : req.clone({ withCredentials: true });

  //* Pasamos la petición (ya clonada y autenticada) al siguiente manejador
  //* de la cadena de interceptores, o al backend si no hay más interceptores.
  return next(authenticatedRequest);
}

```

---

## 2 — authGuard

Bloquea rutas privadas hasta confirmar que hay sesión. Si no la hay,
intenta `refresh()` (la cookie HttpOnly puede estar viva aunque el access
token se haya perdido al cerrar pestaña). Solo redirige a `/login` si el
refresh también falla.

### Generar

```bash
ng generate guard core/auth/auth
```

Cuando el CLI pregunte el tipo de guard, elegir **`CanActivate`**.

### `src/app/core/auth/auth.guard.ts`

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { catchError, map, of } from 'rxjs';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) return true;

  return authService.refresh().pipe(
    map(() => true),
    catchError(() => {
      router.navigate(['/login']);
      return of(false);
    }),
  );
};
```

---

## 3 — rolesGuard

RBAC en frontend (defensa en profundidad — el backend es la frontera real).
Recibe la lista de roles permitidos y devuelve un `CanActivateFn`.

### Generar

```bash
ng generate guard core/auth/roles
```

> El CLI generará un esqueleto. Reemplaza el contenido completo.

### `src/app/core/auth/roles.guard.ts`

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';
import { UserRole } from '../models/auth.models';

//* OWASP A01 (Broken Access Control) — Defensa en profundidad.
//* El backend ya aplica RBAC con su propio RolesGuard sobre los endpoints
//* (@Roles(UserRole.ADMIN), etc.) — un atacante con rol "patient" recibe
//* 403 aunque manipule la URL. Aún así, este guard del frontend tiene dos
//* propósitos legítimos:
//*
//*   1) UX: redirige al usuario a /403 ANTES de hacer la petición,
//*      evitando un parpadeo donde se renderiza media pantalla y luego
//*      desaparece tras el 403.
//*   2) Reduce tráfico inútil: si un usuario navega manualmente a
//*      /admin/dashboard estando logueado como paciente, no llega ni
//*      una sola petición al backend — ahorra logs, rate-limiter y
//*      coste de cómputo.
//*
//* IMPORTANTE: este guard NO es la frontera de seguridad. La frontera real
//* está en el backend. Aquí solo aportamos comodidad y defensa en profundidad.
//* Por eso aceptamos tipar `allowedRoles` como un array y no encriptarlo —
//* un atacante puede leer este código en el bundle, pero no puede saltarse
//* el RolesGuard del NestJS.
export const rolesGuard = (allowedRoles: readonly UserRole[]): CanActivateFn => () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  const currentRole = authService.userRole();

  //* Si no hay rol en memoria, el authGuard previo se encargará de
  //* refrescar o redirigir a /login. Aquí tratamos ese caso como
  //* "no autorizado" para esta ruta y mandamos a /login — nunca a /403,
  //* porque /403 es para "estás logueado pero te falta permiso".
  if (currentRole === null) {
    router.navigate(['/login']);
    return false;
  }

  if (allowedRoles.includes(currentRole)) return true;

  //* skipLocationChange: la URL actual sigue siendo /admin/... mientras
  //* mostramos el 403. Si dejáramos cambiar la URL a /403, el botón "atrás"
  //* del navegador devolvería al usuario a la ruta prohibida y volvería a
  //* dispararse el guard — bucle visualmente incómodo.
  router.navigate(['/403'], { skipLocationChange: true });
  return false;
};
```

---

## 4 — roleRedirectGuard

Guard especial para `/dashboard`: lee el rol del usuario y devuelve un
`UrlTree` para redirigir directamente a `/admin/dashboard` o
`/patient/dashboard` sin renderizar componente intermedio.

### Generar

```bash
ng generate guard core/auth/role-redirect
```

### `src/app/core/auth/role-redirect.guard.ts`

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router, UrlTree } from '@angular/router';
import { AuthService } from './auth.service';

//* Guard de redirección por rol — se monta en la ruta `/dashboard` para que,
//* tras el login, el usuario aterrice automáticamente en el área que le
//* corresponde sin tener que conocer las URLs internas.
//*
//* Por qué un guard y no un componente "DashboardRedirect":
//*   - Un componente intermedio renderizaría un instante (incluso un blank
//*     frame) antes de navegar, lo que se ve como un parpadeo.
//*   - Devolver un UrlTree desde un guard hace que el router cancele la
//*     activación y navegue directamente a la URL final — sin componente
//*     intermedio, sin parpadeo, sin entrada extra en el historial.
//*
//* Este guard SIEMPRE corre DESPUÉS de authGuard. authGuard garantiza que
//* `currentUser()` ya está en memoria (con refresh si era necesario), así
//* que aquí la lectura del rol es síncrona.
export const roleRedirectGuard: CanActivateFn = (): UrlTree => {
  const authService = inject(AuthService);
  const router = inject(Router);

  const currentRole = authService.userRole();

  switch (currentRole) {
    case 'admin':
      return router.parseUrl('/admin/dashboard');
    case 'patient':
      return router.parseUrl('/patient/dashboard');
    case 'doctor':
      //* El doctor existe en el modelo del backend pero su área aún no está
      //* implementada en este frontend. Lo enviamos a /403 hasta que se
      //* construya `/doctor/**` — preferible a una ruta rota.
      return router.parseUrl('/403');
    default:
      //* Caso defensivo: authGuard ya debería haber bloqueado esto, pero si
      //* algo se cuela (rol desconocido en el JWT, sesión corrupta), mejor
      //* limpiar y mandar a login que dejar al usuario en una pantalla en blanco.
      authService.clearSessionAndRedirect();
      return router.parseUrl('/login');
  }
};
```

---

## 5 — uuidParamsGuard

Valida que los `:id` de las URLs sean UUIDs v4 antes de activar la ruta.
Evita que IDs malformados lleguen al backend.

### Generar

```bash
ng generate guard core/auth/uuid-params
```

### `src/app/core/auth/uuid-params.guard.ts`

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';

//* H-01: Regex UUID v4 estricto. Acepta solo el formato canónico:
//*   xxxxxxxx-xxxx-4xxx-[8|9|a|b]xxx-xxxxxxxxxxxx
//* La versión (4) y la variante ([89ab]) están bloqueadas por la spec — un
//* string que no las cumple NO es un UUID v4 y no debería llegar al backend.
//* Al validar antes del fetch evitamos:
//*   1) Tráfico inválido contra NestJS que ensucia logs y rate limiters.
//*   2) Enumeración por timing entre 400 (no-UUID), 404 (UUID inexistente) y
//*      200/401/403 (UUID real).
//*   3) Renderizado innecesario del componente con su loading state, que filtra
//*      métricas RUM de rutas que no debieron ejecutarse.
const UUID_V4 = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;

//* H-01: factory que recibe el nombre del param de ruta a validar (por defecto 'id').
//* Componer con rolesGuard / authGuard manteniendo un orden explícito en
//* canActivate: [authGuard, uuidParamsGuard()] — primero autenticación, luego
//* validación de inputs.
export const uuidParamsGuard = (paramName: string = 'id'): CanActivateFn => (route) => {
  const router = inject(Router);
  const value = route.paramMap.get(paramName);

  //* H-01: si el param no existe consideramos válido — la ruta puede haber sido
  //* configurada sin :id (caso "new"). El responsable de exigir el param es el
  //* matcher de la ruta, no este guard.
  if (value === null) return true;

  if (UUID_V4.test(value)) return true;

  //* H-01: redirigimos a /404 con skipLocationChange:true para no dejar la ruta
  //* malformada en el historial del navegador (de lo contrario el botón "atrás"
  //* repetiría el ataque y el usuario no podría salir fácilmente).
  router.navigate(['/404'], { skipLocationChange: true });
  return false;
};
```

---

## Cómo encajan los guards entre sí

Cuando una ruta tiene varios guards (ej. `canActivate: [authGuard, rolesGuard(['admin'])]`),
Angular los ejecuta **en el orden del array**. La cadena natural es:

1. **`authGuard`** primero — garantiza sesión válida (refresca si hace
   falta). Sin esto, los demás guards trabajarían sobre signals nulos.
2. **`rolesGuard([...])`** después — comprueba el rol leyendo del
   `currentUser` que `authGuard` acaba de poblar.
3. **`uuidParamsGuard()`** al final — valida los params de la URL antes de
   instanciar el componente.

Para `/dashboard` la cadena es **`authGuard` + `roleRedirectGuard`**:
primero asegura sesión, después redirige según rol.

---

## Siguiente paso

Continuar con **[07-app-config-y-bootstrap.md](07-app-config-y-bootstrap.md)** —
registrar HttpClient + interceptors + router en `app.config.ts` y limpiar
los archivos del componente raíz.
