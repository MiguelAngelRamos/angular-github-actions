# 14 · app.routes.ts

Reemplazamos el stub vacío del paso 7 por las rutas raíz reales: lazy
loading de admin/patient, redirección por rol tras login, páginas de error.

> **Requiere:** haber completado los pasos 06 (guards), 08 (páginas error),
> 09–10 (auth), 11–12 (áreas).

---

## Reescribir el archivo

### `src/app/app.routes.ts`

```ts
import { Routes } from '@angular/router';
import { authGuard } from './core/auth/auth.guard';
import { rolesGuard } from './core/auth/roles.guard';
import { roleRedirectGuard } from './core/auth/role-redirect.guard';

//* Estructura de rutas raíz. Cada bloque comenta QUÉ guards lo protegen,
//* POR QUÉ y en qué orden se ejecutan.
//*
//* Convenciones aplicadas:
//*   - Lazy loading (loadChildren) por área para que el bundle inicial
//*     contenga solo login + páginas de error. El módulo admin/patient
//*     se descarga la PRIMERA vez que el usuario navega a su sección.
//*   - Composición de guards en `canActivate`: Angular los ejecuta en orden.
//*     authGuard SIEMPRE primero (si no, los demás guards trabajarían sobre
//*     un signal `currentUser` posiblemente nulo).
export const routes: Routes = [
  //* Redirección raíz — preferimos `/login` como entrada por defecto. Si el
  //* usuario ya tiene sesión, su próximo intento de cargar / pasará por
  //* /login y podríamos enviarlo automáticamente al dashboard (mejora futura).
  {
    path: '',
    pathMatch: 'full',
    redirectTo: 'login',
  },

  //* Rutas públicas de autenticación. NO llevan authGuard a propósito —
  //* un usuario no autenticado tiene que poder llegar al login.
  //* (Mejora opcional: añadir un guard inverso "publicOnly" que redirija
  //* a /dashboard si ya hay sesión, para evitar que un usuario logueado
  //* vea el formulario de login. Lo dejo fuera por simplicidad inicial.)
  {
    path: 'login',
    loadComponent: () =>
      import('./features/auth/login/login.component').then(module => module.LoginComponent),
    title: 'Iniciar sesión · Clínica',
  },
  {
    path: 'register',
    loadComponent: () =>
      import('./features/auth/register/register.component').then(
        module => module.RegisterComponent,
      ),
    title: 'Crear cuenta · Clínica',
  },

  //* Punto de entrada post-login. authGuard verifica que hay sesión
  //* (refresca con cookie HttpOnly si el access token expiró) y luego
  //* roleRedirectGuard devuelve un UrlTree apuntando a /admin/dashboard
  //* o /patient/dashboard según el rol. Sin componente intermedio:
  //* el router cancela la activación y navega directamente al destino.
  {
    path: 'dashboard',
    canActivate: [authGuard, roleRedirectGuard],
    //* `children: []` evita que Angular se queje por "ruta sin componente"
    //* — el guard siempre devuelve UrlTree así que esta lista no se usa.
    children: [],
  },

  //* Área de administración. Doble protección:
  //*   1) authGuard — exige sesión válida.
  //*   2) rolesGuard(['admin']) — exige que el rol del JWT sea 'admin'.
  //*      El backend ya filtra con su RolesGuard; aquí prevenimos
  //*      parpadeos visuales y reducimos tráfico inútil (ver roles.guard.ts).
  {
    path: 'admin',
    canActivate: [authGuard, rolesGuard(['admin'])],
    //* `canMatch` hace que Angular ni siquiera DESCARGUE el chunk del módulo
    //* admin si el usuario no es admin. Mejora seguridad por ofuscación
    //* (un patient nunca verá el código del área admin en su Network tab) y
    //* además evita un viaje innecesario al servidor de assets.
    canMatch: [authGuard, rolesGuard(['admin'])],
    loadChildren: () =>
      import('./features/admin/admin.routes').then(module => module.adminRoutes),
  },

  //* Área del paciente. Misma estructura que /admin pero rolesGuard(['patient']).
  {
    path: 'patient',
    canActivate: [authGuard, rolesGuard(['patient'])],
    canMatch: [authGuard, rolesGuard(['patient'])],
    loadChildren: () =>
      import('./features/patient/patient.routes').then(module => module.patientRoutes),
  },

  //* Páginas de error. SIN guards — un usuario no autenticado también puede
  //* aterrizar aquí (ej. el errorInterceptor redirige a /403 ante un 403 HTTP
  //* aunque la sesión haya expirado en mitad de una operación).
  {
    path: '403',
    loadComponent: () =>
      import('./shared/error-pages/forbidden/forbidden.component').then(
        module => module.ForbiddenComponent,
      ),
    title: 'Acceso denegado · Clínica',
  },
  {
    path: '404',
    loadComponent: () =>
      import('./shared/error-pages/not-found/not-found.component').then(
        module => module.NotFoundComponent,
      ),
    title: 'Página no encontrada · Clínica',
  },

  //* Wildcard al final — cualquier ruta no resuelta cae aquí. Reusamos el
  //* mismo componente que '/404' para que la experiencia sea consistente.
  {
    path: '**',
    loadComponent: () =>
      import('./shared/error-pages/not-found/not-found.component').then(
        module => module.NotFoundComponent,
      ),
    title: 'Página no encontrada · Clínica',
  },
];
```

---

## Diagrama del flujo de navegación

```
Usuario llega a /
  ↓ redirectTo: 'login'
/login → LoginComponent
  ↓ tras login exitoso, AuthService.setSession() pobla el currentUser signal
  ↓ LoginComponent.onSubmit() llama router.navigate(['/dashboard'])
/dashboard
  ↓ canActivate: [authGuard, roleRedirectGuard]
  ↓ authGuard verifica isAuthenticated (true porque setSession acaba de correr)
  ↓ roleRedirectGuard lee userRole():
  ├─ 'admin'   → router.parseUrl('/admin/dashboard')   → UrlTree
  ├─ 'patient' → router.parseUrl('/patient/dashboard') → UrlTree
  └─ 'doctor'  → router.parseUrl('/403')               → UrlTree (no implementado)
  ↓ El router cancela esta activación y navega a la URL del UrlTree
/admin/dashboard
  ↓ canActivate + canMatch: [authGuard, rolesGuard(['admin'])]
  ↓ canMatch evita descargar el chunk admin si el usuario no es admin
  ↓ AdminLayoutComponent se monta
  ↓ Sub-ruta '' redirige a 'dashboard' (admin.routes.ts)
  ↓ AdminDashboardComponent se monta dentro del <router-outlet />
  ↓ AdminDashboard llama dashboardService.getAdminDashboard()
  ↓ HTTP GET /api/v1/dashboard:
     1. authInterceptor adjunta Authorization: Bearer <accessToken>
     2. Si responde 200 → renderiza métricas
     3. Si responde 401 → authInterceptor llama refresh() → reintenta
     4. Si responde 403 → errorInterceptor redirige a /403
     5. Si responde 0   → errorInterceptor loguea con SafeLogger
```

---

## Composición de guards: orden y razones

### En `/dashboard`

```ts
canActivate: [authGuard, roleRedirectGuard]
```

- `authGuard` primero porque `roleRedirectGuard` lee `userRole()` del
  signal. Si llega antes de que `authGuard` haya populado/refrescado la
  sesión, `userRole()` sería `null` y caería en el caso `default` que
  redirige a `/login` aunque el refresh hubiera sido viable.

### En `/admin` y `/patient`

```ts
canActivate: [authGuard, rolesGuard(['admin'])],
canMatch:    [authGuard, rolesGuard(['admin'])],
```

- **`canActivate`** corre cada vez que se navega a una sub-ruta de
  `/admin/**`. Es la frontera dinámica.
- **`canMatch`** corre **antes de descargar el chunk lazy**. Si el
  usuario no cumple el rol, Angular ni siquiera hace el HTTP GET del
  bundle admin. Doble beneficio:
  1. **Seguridad por ofuscación** — un patient nunca verá el JS del
     área admin en el Network tab del navegador.
  2. **Performance** — ahorra el download del chunk innecesario.

> Sin `canMatch`, `canActivate` solo bloquea la activación PERO el chunk
> se descarga igualmente. Por eso usamos los dos.

### En `app.routes.ts` vs `admin.routes.ts` / `patient.routes.ts`

Los guards se aplican **una sola vez en la ruta padre**. Las sub-rutas
hijas (`/admin/dashboard`, `/patient/mis-citas`, etc.) los heredan
automáticamente. Así evitamos repetir `canActivate` y reducimos la
posibilidad de añadir una nueva ruta hija olvidando un guard.

---

## Verificación

```bash
pnpm exec ng build --configuration development
```

Debe compilar limpio. El output debería mostrar chunks lazy separados:

```
Lazy chunk files            | Names                       | Raw size
chunk-XXXX.js               | login-component             | ~20 kB
chunk-XXXX.js               | register-component          | ~26 kB
chunk-XXXX.js               | admin-routes                | ~700 B
chunk-XXXX.js               | admin-layout-component      | ~16 kB
chunk-XXXX.js               | admin-dashboard-component   | ~16 kB
chunk-XXXX.js               | patient-routes              | ~1 kB
chunk-XXXX.js               | patient-layout-component    | ~16 kB
chunk-XXXX.js               | patient-dashboard-component | ~17 kB
...
```

Si no ves esos chunks separados, revisa que estés usando `loadComponent`
y `loadChildren` (no `component:` ni imports estáticos).

---

## Siguiente paso

Continuar con **[15-tema-tokyo-night.md](15-tema-tokyo-night.md)** — el
`styles.scss` global con la paleta Tokyo Night y los overrides de
Bootstrap.
