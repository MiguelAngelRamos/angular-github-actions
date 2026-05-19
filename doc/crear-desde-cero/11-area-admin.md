# 11 · Área de administración

`AdminLayoutComponent` (sidebar + topbar + outlet),
`AdminDashboardComponent` (métricas agregadas) y `admin.routes.ts` (lazy
loading).

> **Requiere:** haber completado los pasos 04 (`AuthService`) y 13
> (`DashboardService` — todavía no lo hicimos pero `AdminDashboard` lo
> usa). Si quieres construir todo en orden estricto, salta primero al
> paso 13 y vuelve a este. Como alternativa puedes crear el componente
> sin la lógica del dashboard y volver a llenarla después.

---

## 1 — AdminLayoutComponent

### Generar

```bash
ng generate component features/admin/layout/admin-layout
```

### `src/app/features/admin/layout/admin-layout/admin-layout.component.ts`

```ts
import { ChangeDetectionStrategy, Component, computed, inject, signal } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
import { AuthService } from '../../../../core/auth/auth.service';

//* Layout del área de administración. Se monta como ruta padre de todas las
//* sub-rutas /admin/** (dashboard y, en el futuro, gestión de pacientes,
//* médicos, especialidades, etc.). Contiene la sidebar de navegación y el
//* topbar con el cerrar-sesión, y deja un <router-outlet /> para el contenido.
@Component({
  selector: 'app-admin-layout',
  imports: [RouterLink, RouterLinkActive, RouterOutlet],
  templateUrl: './admin-layout.component.html',
  styleUrl: './admin-layout.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class AdminLayoutComponent {
  private readonly authService = inject(AuthService);

  //* Re-exponemos los signals del AuthService directamente. Como son readonly
  //* signals de un servicio singleton, los componentes pueden leerlos sin
  //* duplicarlos ni mantener cache local. Cualquier cambio en la sesión
  //* (logout, refresh) se refleja inmediatamente en la UI.
  protected readonly currentUser = this.authService.currentUser;

  //* `computed` para el iniciar de avatar — capitaliza la primera letra del
  //* email. Se recalcula sólo cuando currentUser cambia, no en cada CD.
  protected readonly userInitial = computed(() => {
    const email = this.currentUser()?.email ?? '';
    return email.charAt(0).toUpperCase() || '?';
  });

  //* Estado local del componente: si la sidebar está colapsada (móvil).
  //* Es estado puramente visual, no tiene que vivir en el AuthService.
  protected readonly isSidebarOpen = signal(false);

  protected toggleSidebar(): void {
    this.isSidebarOpen.update(previousState => !previousState);
  }

  protected closeSidebar(): void {
    this.isSidebarOpen.set(false);
  }

  //* OWASP A01 — el logout invalida la sesión EN EL BACKEND (POST /auth/logout
  //* limpia el refresh token de la DB) y el AuthService limpia los signals.
  //* Después navegamos al login. No usamos location.reload() porque:
  //*   1) Es lento (recarga el bundle).
  //*   2) Se pierde el SPA state si el usuario tenía algo escrito.
  //* clearSessionAndRedirect() ya navega a /login dentro del AuthService.
  protected onLogout(): void {
    this.authService.logout().subscribe({
      //* No hace falta `next` ni `error`: AuthService.logout() siempre acaba
      //* navegando a /login en su `finalize`, incluso si el POST falla por
      //* timeout o el access token ya estaba expirado.
    });
  }
}
```

### `src/app/features/admin/layout/admin-layout/admin-layout.component.html`

```html
<div class="admin-shell">
  <aside
    class="admin-sidebar"
    [class.admin-sidebar--open]="isSidebarOpen()"
    aria-label="Navegación de administración"
  >
    <div class="admin-sidebar__brand">
      <span class="admin-sidebar__brand__dot" aria-hidden="true"></span>
      <span class="fw-semibold">Clínica · Admin</span>
    </div>

    <p class="admin-sidebar__section-label">Panel</p>
    <nav class="admin-sidebar__nav">
      <ul class="nav nav-pills flex-column gap-1">
        <li class="nav-item">
          <a
            routerLink="/admin/dashboard"
            routerLinkActive="active"
            class="nav-link"
            (click)="closeSidebar()"
          >
            <span aria-hidden="true">▦</span>
            <span>Resumen</span>
          </a>
        </li>
      </ul>
    </nav>
  </aside>

  <div class="admin-main">
    <header class="admin-topbar">
      <button
        type="button"
        class="btn btn-outline-secondary btn-sm d-md-none"
        (click)="toggleSidebar()"
        [attr.aria-expanded]="isSidebarOpen()"
        aria-controls="admin-sidebar"
        aria-label="Mostrar/ocultar menú"
      >
        <span aria-hidden="true">☰</span>
      </button>
      <h2 class="admin-topbar__title me-auto">Panel de administración</h2>
      <div class="dropdown">
        <button
          type="button"
          class="btn btn-light d-flex align-items-center gap-2"
          data-bs-toggle="dropdown"
          aria-expanded="false"
        >
          <span class="admin-topbar__avatar" aria-hidden="true">{{ userInitial() }}</span>
          <span class="d-none d-sm-inline text-tk-soft">{{ currentUser()?.email }}</span>
        </button>
        <ul class="dropdown-menu dropdown-menu-end">
          <li>
            <button type="button" class="dropdown-item" (click)="onLogout()">
              Cerrar sesión
            </button>
          </li>
        </ul>
      </div>
    </header>

    <main class="admin-content">
      <div class="app-content-shell">
        <router-outlet />
      </div>
    </main>
  </div>
</div>
```

### `src/app/features/admin/layout/admin-layout/admin-layout.component.scss`

```scss
:host {
  display: block;
  height: 100vh;
}

.admin-shell {
  display: grid;
  grid-template-columns: 248px 1fr;
  height: 100vh;
  overflow: hidden;
  background: var(--tk-bg);
}

.admin-sidebar {
  display: flex;
  flex-direction: column;
  background: var(--tk-bg-panel);
  border-right: 1px solid var(--tk-border);
  overflow-y: auto;
}

.admin-sidebar__brand {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 1.25rem;
  border-bottom: 1px solid var(--tk-border);
  color: var(--tk-fg);
  letter-spacing: -0.01em;

  &__dot {
    width: 0.7rem;
    height: 0.7rem;
    border-radius: 50%;
    background: var(--tk-blue);
    box-shadow: 0 0 12px rgba(var(--tk-blue-rgb), 0.6);
  }
}

.admin-sidebar__section-label {
  padding: 1rem 1.25rem 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.7rem;
  color: var(--tk-fg-muted);
  font-weight: 600;
}

.admin-sidebar__nav {
  flex: 1;
  padding: 0.5rem;

  .nav-link {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    padding: 0.55rem 0.85rem;
    border-radius: var(--tk-radius-sm);
    color: var(--tk-fg-soft);
    transition: background 0.15s ease, color 0.15s ease;

    &:hover {
      background: var(--tk-bg-elevated);
      color: var(--tk-fg);
      text-decoration: none;
    }

    &.active {
      background: rgba(var(--tk-blue-rgb), 0.18);
      color: var(--tk-blue);
      font-weight: 600;
    }
  }
}

.admin-main {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.admin-topbar {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.85rem 1.5rem;
  background: var(--tk-bg);
  border-bottom: 1px solid var(--tk-border);
  min-height: 64px;
}

.admin-topbar__title {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--tk-fg-soft);
  margin: 0;
}

.admin-topbar__avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--tk-blue), var(--tk-purple));
  color: #0e1320;
  font-weight: 700;
  font-size: 0.85rem;
}

.admin-content {
  flex: 1;
  overflow-y: auto;
  padding: 1.75rem;
  background: var(--tk-bg);
}

@media (max-width: 767.98px) {
  .admin-shell {
    grid-template-columns: 1fr;
  }

  .admin-sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    width: 248px;
    transform: translateX(-100%);
    transition: transform 0.2s ease-in-out;
    z-index: 1040;
    box-shadow: var(--tk-shadow-lg);
  }

  .admin-sidebar--open {
    transform: translateX(0);
  }

  .admin-content {
    padding: 1rem;
  }
}
```

---

## 2 — AdminDashboardComponent

### Generar

```bash
ng generate component features/dashboard/admin-dashboard
```

### `src/app/features/dashboard/admin-dashboard/admin-dashboard.component.ts`

```ts
import { ChangeDetectionStrategy, Component, computed, inject, signal } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { DecimalPipe } from '@angular/common';
import { DashboardService } from '../dashboard.service';
import { AdminDashboardData } from '../../../core/models/dashboard.models';

@Component({
  selector: 'app-admin-dashboard',
  imports: [DecimalPipe],
  templateUrl: './admin-dashboard.component.html',
  styleUrl: './admin-dashboard.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class AdminDashboardComponent {
  private readonly dashboardService = inject(DashboardService);

  //* Tres signals que modelan los estados del fetch — patrón "loading / data
  //* / error" sin necesidad de RxJS streams en plantilla. Cada uno se actualiza
  //* dentro del subscribe del observable. Limpio para usar con @if/@else en
  //* template.
  protected readonly isLoading = signal(true);
  protected readonly dashboardData = signal<AdminDashboardData | null>(null);
  protected readonly errorMessage = signal<string | null>(null);

  //* `computed` para derivar valores presentables. Mientras `dashboardData`
  //* es null, los stats devuelven 0. Así el template no necesita `?.` ni
  //* fallbacks por todos lados.
  protected readonly userCount = computed(() => this.dashboardData()?.users.total ?? 0);
  protected readonly doctorCount = computed(() => this.dashboardData()?.doctors.total ?? 0);
  protected readonly patientCount = computed(() => this.dashboardData()?.patients.total ?? 0);
  protected readonly specialtyCount = computed(() => this.dashboardData()?.specialties.total ?? 0);
  protected readonly appointmentTotal = computed(
    () => this.dashboardData()?.appointments.total ?? 0,
  );
  protected readonly appointmentToday = computed(
    () => this.dashboardData()?.appointments.today ?? 0,
  );
  protected readonly usersByRole = computed(
    () => this.dashboardData()?.users.byRole ?? { admin: 0, doctor: 0, patient: 0 },
  );

  constructor() {
    this.loadDashboard();
  }

  protected loadDashboard(): void {
    this.isLoading.set(true);
    this.errorMessage.set(null);

    //* OWASP A01 + A04 — confiamos en que la respuesta tiene `role: 'admin'`
    //* porque la ruta está protegida por rolesGuard(['admin']) y el backend
    //* solo devuelve la forma admin a usuarios admin. Si por alguna razón
    //* llega otra forma, el `switch` defensivo lo trata como error.
    this.dashboardService.getAdminDashboard().subscribe({
      next: response => {
        if (response.role !== 'admin') {
          this.errorMessage.set('Respuesta inesperada del servidor.');
          this.isLoading.set(false);
          return;
        }
        this.dashboardData.set(response);
        this.isLoading.set(false);
      },
      error: (errorResponse: HttpErrorResponse) => {
        this.errorMessage.set(this.toUserFacingMessage(errorResponse));
        this.isLoading.set(false);
      },
    });
  }

  //* Mensajes genéricos — mismas reglas que en login. Los detalles internos
  //* (status text crudo, message del backend) los registra SafeLogger en
  //* errorInterceptor; aquí solo decimos al usuario qué hacer.
  private toUserFacingMessage(errorResponse: HttpErrorResponse): string {
    if (errorResponse.status === 0) {
      return 'No se pudo conectar con el servidor. Revisa tu conexión.';
    }
    if (errorResponse.status === 403) {
      return 'No tienes permisos para ver este panel.';
    }
    return 'No se pudo cargar el panel. Intenta refrescar.';
  }
}
```

### `src/app/features/dashboard/admin-dashboard/admin-dashboard.component.html`

```html
<section class="admin-dashboard">
  <header class="mb-4">
    <p class="text-tk-muted text-uppercase small fw-semibold mb-1" style="letter-spacing: 0.08em;">
      Resumen general
    </p>
    <h2 class="h3 mb-1">Panel de administración</h2>
    <p class="text-tk-soft mb-0">Métricas agregadas de la clínica.</p>
  </header>

  @if (isLoading()) {
    <output class="d-flex align-items-center gap-2 text-tk-soft" aria-live="polite">
      <span class="spinner-border spinner-border-sm" aria-hidden="true"></span>
      <span>Cargando panel...</span>
    </output>
  } @else if (errorMessage(); as message) {
    <div class="alert alert-danger d-flex align-items-center gap-3 flex-wrap" role="alert">
      <span class="me-auto">{{ message }}</span>
      <button type="button" class="btn btn-sm btn-outline-danger" (click)="loadDashboard()">
        Reintentar
      </button>
    </div>
  } @else {
    <div class="row g-3 mb-4">
      <div class="col-12 col-sm-6 col-xl-3">
        <article class="card app-card-hover h-100">
          <div class="card-body">
            <p class="text-tk-muted text-uppercase small mb-2" style="letter-spacing: 0.06em;">Usuarios</p>
            <p class="display-6 fw-semibold mb-1" style="color: var(--tk-blue);">{{ userCount() | number }}</p>
            <p class="small text-tk-soft mb-0">
              {{ usersByRole().admin | number }} admin · {{ usersByRole().doctor | number }} médicos · {{ usersByRole().patient | number }} pacientes
            </p>
          </div>
        </article>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <article class="card app-card-hover h-100">
          <div class="card-body">
            <p class="text-tk-muted text-uppercase small mb-2" style="letter-spacing: 0.06em;">Médicos</p>
            <p class="display-6 fw-semibold mb-0" style="color: var(--tk-cyan);">{{ doctorCount() | number }}</p>
          </div>
        </article>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <article class="card app-card-hover h-100">
          <div class="card-body">
            <p class="text-tk-muted text-uppercase small mb-2" style="letter-spacing: 0.06em;">Pacientes</p>
            <p class="display-6 fw-semibold mb-0" style="color: var(--tk-green);">{{ patientCount() | number }}</p>
          </div>
        </article>
      </div>

      <div class="col-12 col-sm-6 col-xl-3">
        <article class="card app-card-hover h-100">
          <div class="card-body">
            <p class="text-tk-muted text-uppercase small mb-2" style="letter-spacing: 0.06em;">Especialidades</p>
            <p class="display-6 fw-semibold mb-0" style="color: var(--tk-purple);">{{ specialtyCount() | number }}</p>
          </div>
        </article>
      </div>
    </div>

    <div class="row g-3">
      <div class="col-12 col-md-6">
        <article class="card h-100">
          <div class="card-body">
            <h3 class="h6 text-tk-muted text-uppercase mb-3" style="letter-spacing: 0.06em;">Citas</h3>
            <div class="d-flex justify-content-between align-items-center mb-3 pb-3 border-bottom">
              <span class="text-tk-soft">Hoy</span>
              <strong class="h5 mb-0" style="color: var(--tk-orange);">{{ appointmentToday() | number }}</strong>
            </div>
            <div class="d-flex justify-content-between align-items-center">
              <span class="text-tk-soft">Total histórico</span>
              <strong class="h5 mb-0">{{ appointmentTotal() | number }}</strong>
            </div>
          </div>
        </article>
      </div>
    </div>
  }
</section>
```

### `src/app/features/dashboard/admin-dashboard/admin-dashboard.component.scss`

Vacío — el styling viene de las clases utility de Bootstrap + el tema
Tokyo Night global. No hace falta SCSS local.

```scss
```

---

## 3 — admin.routes.ts

Las rutas hijas del área admin. La protección con guards la pone la ruta
padre `/admin` en `app.routes.ts` (paso 14).

### Crear el archivo

```bash
# desde la raíz del proyecto
touch src/app/features/admin/admin.routes.ts
```

> En PowerShell: `New-Item src/app/features/admin/admin.routes.ts`.

### `src/app/features/admin/admin.routes.ts`

```ts
import { Routes } from '@angular/router';

//* Rutas del área de administración. Se cargan via lazy loading desde
//* app.routes.ts. La protección (authGuard + rolesGuard(['admin'])) se
//* aplica en la ruta padre `/admin` de app.routes.ts — las sub-rutas heredan
//* esa protección, así que aquí no la repetimos (DRY y reduce riesgo de
//* olvidar un guard en una ruta nueva).
export const adminRoutes: Routes = [
  {
    path: '',
    //* Componente "shell" con sidebar y topbar. Las sub-rutas se renderizan
    //* dentro de su <router-outlet />.
    loadComponent: () =>
      import('./layout/admin-layout/admin-layout.component').then(
        module => module.AdminLayoutComponent,
      ),
    children: [
      {
        path: '',
        pathMatch: 'full',
        redirectTo: 'dashboard',
      },
      {
        path: 'dashboard',
        loadComponent: () =>
          import('../dashboard/admin-dashboard/admin-dashboard.component').then(
            module => module.AdminDashboardComponent,
          ),
        title: 'Panel · Admin',
      },
    ],
  },
];
```

---

## Notas clave del diseño

- **Layout = ruta padre + outlet**: el router monta el layout una sola
  vez y dentro de su `<router-outlet />` carga el componente activo. Al
  cambiar entre sub-rutas, el sidebar y topbar NO se desmontan — solo
  cambia el contenido del outlet.

- **`app-content-shell` envuelve el outlet** — clase definida en
  `styles.scss` (paso 15) que limita a `max-width: 1200px` y centra. En
  monitores anchos las cards no se desparraman.

- **`closeSidebar()` en cada nav-link** — en móvil, al hacer click sobre
  un enlace queremos cerrar el panel deslizable. En desktop el método
  no hace daño (la sidebar siempre está visible).

- **`router.parseUrl()` no lo usamos aquí** — los `routerLink` strings
  son suficientes y más declarativos. `parseUrl` solo es necesario en
  guards que devuelven `UrlTree`.

- **Lazy loading anidado**: las sub-rutas (`/admin/dashboard`) también
  usan `loadComponent`. Esto fragmenta aún más el bundle: el dashboard
  solo se descarga cuando el usuario navega a él.

---

## Siguiente paso

Continuar con **[12-area-patient.md](12-area-patient.md)** —
`PatientLayout`, `PatientDashboard` y los placeholders `mi-perfil` /
`mis-citas`.
