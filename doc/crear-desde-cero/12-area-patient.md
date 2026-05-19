# 12 · Área del paciente

`PatientLayout`, `PatientDashboard` (próxima cita + historial),
`MiPerfilComponent` y `MisCitasComponent` como placeholders, y
`patient.routes.ts`.

> **Requiere:** haber completado los pasos 04 (`AuthService`) y 13
> (`DashboardService`).

---

## 1 — PatientLayoutComponent

### Generar

```bash
ng generate component features/patient/layout/patient-layout
```

### `src/app/features/patient/layout/patient-layout/patient-layout.component.ts`

```ts
import { ChangeDetectionStrategy, Component, computed, inject, signal } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
import { AuthService } from '../../../../core/auth/auth.service';

//* Layout del área del paciente. Espejo del AdminLayoutComponent pero con
//* las rutas hijas del paciente (panel, mi perfil, mis citas) y un esquema
//* de color más cálido. Mismo patrón: sidebar fija + topbar con logout.
@Component({
  selector: 'app-patient-layout',
  imports: [RouterLink, RouterLinkActive, RouterOutlet],
  templateUrl: './patient-layout.component.html',
  styleUrl: './patient-layout.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class PatientLayoutComponent {
  private readonly authService = inject(AuthService);

  protected readonly currentUser = this.authService.currentUser;

  protected readonly userInitial = computed(() => {
    const email = this.currentUser()?.email ?? '';
    return email.charAt(0).toUpperCase() || '?';
  });

  protected readonly isSidebarOpen = signal(false);

  protected toggleSidebar(): void {
    this.isSidebarOpen.update(previousState => !previousState);
  }

  protected closeSidebar(): void {
    this.isSidebarOpen.set(false);
  }

  protected onLogout(): void {
    //* Mismo razonamiento que AdminLayout: AuthService.logout siempre
    //* termina llamando a clearSessionAndRedirect() en su finalize, así
    //* que no necesitamos navegar manualmente aquí.
    this.authService.logout().subscribe();
  }
}
```

### `src/app/features/patient/layout/patient-layout/patient-layout.component.html`

```html
<div class="patient-shell">
  <aside
    class="patient-sidebar"
    [class.patient-sidebar--open]="isSidebarOpen()"
    aria-label="Navegación del paciente"
  >
    <div class="patient-sidebar__brand">
      <span class="patient-sidebar__brand__dot" aria-hidden="true"></span>
      <span class="fw-semibold">Mi clínica</span>
    </div>

    <p class="patient-sidebar__section-label">Mi cuenta</p>
    <nav class="patient-sidebar__nav">
      <ul class="nav nav-pills flex-column gap-1">
        <li class="nav-item">
          <a
            routerLink="/patient/dashboard"
            routerLinkActive="active"
            class="nav-link"
            (click)="closeSidebar()"
          >
            <span aria-hidden="true">▦</span>
            <span>Panel</span>
          </a>
        </li>
        <li class="nav-item">
          <a
            routerLink="/patient/mis-citas"
            routerLinkActive="active"
            class="nav-link"
            (click)="closeSidebar()"
          >
            <span aria-hidden="true">📅</span>
            <span>Mis citas</span>
          </a>
        </li>
        <li class="nav-item">
          <a
            routerLink="/patient/mi-perfil"
            routerLinkActive="active"
            class="nav-link"
            (click)="closeSidebar()"
          >
            <span aria-hidden="true">👤</span>
            <span>Mi perfil</span>
          </a>
        </li>
      </ul>
    </nav>
  </aside>

  <div class="patient-main">
    <header class="patient-topbar">
      <button
        type="button"
        class="btn btn-outline-secondary btn-sm d-md-none"
        (click)="toggleSidebar()"
        [attr.aria-expanded]="isSidebarOpen()"
        aria-controls="patient-sidebar"
        aria-label="Mostrar/ocultar menú"
      >
        <span aria-hidden="true">☰</span>
      </button>
      <h2 class="patient-topbar__title me-auto">Mi panel</h2>
      <div class="dropdown">
        <button
          type="button"
          class="btn btn-light d-flex align-items-center gap-2"
          data-bs-toggle="dropdown"
          aria-expanded="false"
        >
          <span class="patient-topbar__avatar" aria-hidden="true">{{ userInitial() }}</span>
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

    <main class="patient-content">
      <div class="app-content-shell">
        <router-outlet />
      </div>
    </main>
  </div>
</div>
```

### `src/app/features/patient/layout/patient-layout/patient-layout.component.scss`

```scss
:host {
  display: block;
  height: 100vh;
}

.patient-shell {
  display: grid;
  grid-template-columns: 248px 1fr;
  height: 100vh;
  overflow: hidden;
  background: var(--tk-bg);
}

.patient-sidebar {
  display: flex;
  flex-direction: column;
  background: var(--tk-bg-panel);
  border-right: 1px solid var(--tk-border);
  overflow-y: auto;
}

.patient-sidebar__brand {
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
    background: var(--tk-cyan);
    box-shadow: 0 0 12px rgba(125, 207, 255, 0.6);
  }
}

.patient-sidebar__section-label {
  padding: 1rem 1.25rem 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.7rem;
  color: var(--tk-fg-muted);
  font-weight: 600;
}

.patient-sidebar__nav {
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
      background: rgba(125, 207, 255, 0.18);
      color: var(--tk-cyan);
      font-weight: 600;
    }
  }
}

.patient-main {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.patient-topbar {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.85rem 1.5rem;
  background: var(--tk-bg);
  border-bottom: 1px solid var(--tk-border);
  min-height: 64px;
}

.patient-topbar__title {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--tk-fg-soft);
  margin: 0;
}

.patient-topbar__avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--tk-cyan), var(--tk-blue));
  color: #0e1320;
  font-weight: 700;
  font-size: 0.85rem;
}

.patient-content {
  flex: 1;
  overflow-y: auto;
  padding: 1.75rem;
  background: var(--tk-bg);
}

@media (max-width: 767.98px) {
  .patient-shell {
    grid-template-columns: 1fr;
  }

  .patient-sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    width: 248px;
    transform: translateX(-100%);
    transition: transform 0.2s ease-in-out;
    z-index: 1040;
    box-shadow: var(--tk-shadow-lg);
  }

  .patient-sidebar--open {
    transform: translateX(0);
  }

  .patient-content {
    padding: 1rem;
  }
}
```

---

## 2 — PatientDashboardComponent

### Generar

```bash
ng generate component features/dashboard/patient-dashboard
```

### `src/app/features/dashboard/patient-dashboard/patient-dashboard.component.ts`

```ts
import { ChangeDetectionStrategy, Component, computed, inject, signal } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { DashboardService } from '../dashboard.service';
import { PatientDashboardData } from '../../../core/models/dashboard.models';
import { AuthService } from '../../../core/auth/auth.service';

@Component({
  selector: 'app-patient-dashboard',
  imports: [],
  templateUrl: './patient-dashboard.component.html',
  styleUrl: './patient-dashboard.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class PatientDashboardComponent {
  private readonly dashboardService = inject(DashboardService);
  private readonly authService = inject(AuthService);

  //* Saludo personalizado: leemos el email del paciente desde el AuthService
  //* (en memoria, signals). NO almacenamos copia local — el computed se
  //* re-evalúa solo si el usuario cambia (logout/login en otra pestaña).
  protected readonly greetingName = computed(() => {
    const email = this.authService.currentUser()?.email;
    if (!email) return 'paciente';
    //* Tomamos solo la parte local del email para un saludo más cálido.
    //* No es información sensible — el propio usuario logueado lo ve.
    return email.split('@')[0];
  });

  protected readonly isLoading = signal(true);
  protected readonly dashboardData = signal<PatientDashboardData | null>(null);
  protected readonly errorMessage = signal<string | null>(null);

  protected readonly nextAppointment = computed(
    () => this.dashboardData()?.appointments.next ?? null,
  );
  protected readonly upcomingAppointments = computed(
    () => this.dashboardData()?.appointments.upcoming ?? [],
  );
  protected readonly pastAppointmentCount = computed(
    () => this.dashboardData()?.appointments.pastCount ?? 0,
  );
  protected readonly totalAppointmentCount = computed(
    () => this.dashboardData()?.appointments.total ?? 0,
  );

  constructor() {
    this.loadDashboard();
  }

  protected loadDashboard(): void {
    this.isLoading.set(true);
    this.errorMessage.set(null);

    this.dashboardService.getPatientDashboard().subscribe({
      next: response => {
        if (response.role !== 'patient') {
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

  //* Mismo patrón que en admin-dashboard. El backend puede devolver 403 si
  //* el usuario está autenticado pero NO tiene perfil de paciente creado
  //* (ver `dashboard.service.ts` del NestJS: "No existe perfil de paciente
  //* para este usuario"). Lo traducimos a un mensaje accionable.
  private toUserFacingMessage(errorResponse: HttpErrorResponse): string {
    if (errorResponse.status === 0) {
      return 'No se pudo conectar con el servidor. Revisa tu conexión.';
    }
    if (errorResponse.status === 403) {
      return 'Aún no tienes un perfil de paciente. Completa tu registro para continuar.';
    }
    return 'No se pudo cargar tu panel. Intenta refrescar.';
  }
}
```

### `src/app/features/dashboard/patient-dashboard/patient-dashboard.component.html`

```html
<section class="patient-dashboard">
  <header class="mb-4">
    <p class="text-tk-muted text-uppercase small fw-semibold mb-1" style="letter-spacing: 0.08em;">
      Bienvenido
    </p>
    <h2 class="h3 mb-1">Hola, {{ greetingName() }}</h2>
    <p class="text-tk-soft mb-0">Este es tu panel personal de paciente.</p>
  </header>

  @if (isLoading()) {
    <output class="d-flex align-items-center gap-2 text-tk-soft" aria-live="polite">
      <span class="spinner-border spinner-border-sm" aria-hidden="true"></span>
      <span>Cargando tu panel...</span>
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
      <div class="col-12 col-md-6">
        <article class="card app-card-hover h-100">
          <div class="card-body">
            <h3 class="h6 text-tk-muted text-uppercase mb-3" style="letter-spacing: 0.06em;">Próxima cita</h3>
            @if (nextAppointment(); as appointment) {
              <p class="h5 mb-1" style="color: var(--tk-cyan);">{{ appointment.counterpartName }}</p>
              <p class="mb-2 text-tk-soft">
                {{ appointment.date }} · {{ appointment.startTime }} – {{ appointment.endTime }}
              </p>
              <span class="badge bg-info-subtle text-info-emphasis">
                {{ appointment.status }}
              </span>
            } @else {
              <p class="text-tk-soft mb-0">No tienes citas próximas.</p>
            }
          </div>
        </article>
      </div>

      <div class="col-12 col-md-6">
        <article class="card h-100">
          <div class="card-body">
            <h3 class="h6 text-tk-muted text-uppercase mb-3" style="letter-spacing: 0.06em;">Tu historial</h3>
            <div class="d-flex justify-content-between align-items-center mb-3 pb-3 border-bottom">
              <span class="text-tk-soft">Citas pasadas</span>
              <strong class="h5 mb-0" style="color: var(--tk-purple);">{{ pastAppointmentCount() }}</strong>
            </div>
            <div class="d-flex justify-content-between align-items-center">
              <span class="text-tk-soft">Total de citas</span>
              <strong class="h5 mb-0">{{ totalAppointmentCount() }}</strong>
            </div>
          </div>
        </article>
      </div>
    </div>

    <article class="card">
      <div class="card-body">
        <h3 class="h6 text-tk-muted text-uppercase mb-3" style="letter-spacing: 0.06em;">Próximas citas</h3>
        @if (upcomingAppointments().length === 0) {
          <p class="text-tk-soft mb-0">No tienes citas programadas.</p>
        } @else {
          <ul class="list-group list-group-flush">
            @for (appointment of upcomingAppointments(); track appointment.id) {
              <li class="list-group-item d-flex justify-content-between align-items-center px-0 py-3">
                <div>
                  <p class="mb-0 fw-semibold">{{ appointment.counterpartName }}</p>
                  <p class="mb-0 small text-tk-soft">
                    {{ appointment.date }} · {{ appointment.startTime }} – {{ appointment.endTime }}
                  </p>
                </div>
                <span class="badge bg-secondary-subtle text-secondary-emphasis">
                  {{ appointment.status }}
                </span>
              </li>
            }
          </ul>
        }
      </div>
    </article>
  }
</section>
```

### `src/app/features/dashboard/patient-dashboard/patient-dashboard.component.scss`

Vacío, mismo razonamiento que el admin dashboard.

```scss
```

---

## 3 — MiPerfilComponent (placeholder)

### Generar

```bash
ng generate component features/patient/mi-perfil
```

### `src/app/features/patient/mi-perfil/mi-perfil.component.ts`

```ts
import { ChangeDetectionStrategy, Component } from '@angular/core';

//* Placeholder mínimo para que la ruta /patient/mi-perfil resuelva. La
//* lógica real (formulario reactivo + PATCH /patients/:id) se construirá
//* en una iteración futura junto con `PatientService`. La pantalla actual
//* deja claro al usuario que la sección existe pero aún no es funcional —
//* preferible a una ruta que devuelve 404 o pantalla en blanco.
@Component({
  selector: 'app-mi-perfil',
  imports: [],
  templateUrl: './mi-perfil.component.html',
  styleUrl: './mi-perfil.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class MiPerfilComponent {}
```

### `src/app/features/patient/mi-perfil/mi-perfil.component.html`

```html
<section class="container-fluid p-0">
  <header class="mb-4">
    <p class="text-tk-muted text-uppercase small fw-semibold mb-1" style="letter-spacing: 0.08em;">
      Datos personales
    </p>
    <h2 class="h3 mb-1">Mi perfil</h2>
    <p class="text-tk-soft mb-0">Gestiona tus datos personales.</p>
  </header>

  <article class="card">
    <div class="card-body text-center py-5">
      <p class="display-4 mb-3" style="color: var(--tk-purple);" aria-hidden="true">⚙</p>
      <h3 class="h5 mb-2">Pronto disponible</h3>
      <p class="text-tk-soft mb-0">
        Aquí podrás actualizar tu nombre, teléfono y otros datos personales.
      </p>
    </div>
  </article>
</section>
```

### `src/app/features/patient/mi-perfil/mi-perfil.component.scss`

```scss
```

---

## 4 — MisCitasComponent (placeholder)

### Generar

```bash
ng generate component features/patient/mis-citas
```

### `src/app/features/patient/mis-citas/mis-citas.component.ts`

```ts
import { ChangeDetectionStrategy, Component } from '@angular/core';

//* Placeholder mínimo. La pantalla completa de gestión de citas (listar,
//* agendar, cancelar) consumirá GET /appointments y POST /appointments
//* del backend cuando se implemente. Por ahora la ruta resuelve y avisa
//* al usuario de que el módulo está en construcción.
@Component({
  selector: 'app-mis-citas',
  imports: [],
  templateUrl: './mis-citas.component.html',
  styleUrl: './mis-citas.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class MisCitasComponent {}
```

### `src/app/features/patient/mis-citas/mis-citas.component.html`

```html
<section class="container-fluid p-0">
  <header class="mb-4">
    <p class="text-tk-muted text-uppercase small fw-semibold mb-1" style="letter-spacing: 0.08em;">
      Agenda
    </p>
    <h2 class="h3 mb-1">Mis citas</h2>
    <p class="text-tk-soft mb-0">Consulta y gestiona tus citas médicas.</p>
  </header>

  <article class="card">
    <div class="card-body text-center py-5">
      <p class="display-4 mb-3" style="color: var(--tk-cyan);" aria-hidden="true">📅</p>
      <h3 class="h5 mb-2">Pronto disponible</h3>
      <p class="text-tk-soft mb-0">
        Aquí podrás ver tu historial completo y agendar nuevas citas.
      </p>
    </div>
  </article>
</section>
```

### `src/app/features/patient/mis-citas/mis-citas.component.scss`

```scss
```

---

## 5 — patient.routes.ts

### Crear el archivo

```bash
touch src/app/features/patient/patient.routes.ts
```

### `src/app/features/patient/patient.routes.ts`

```ts
import { Routes } from '@angular/router';

//* Rutas del área del paciente. Heredan los guards de la ruta padre `/patient`
//* declarada en app.routes.ts (authGuard + rolesGuard(['patient']) + canMatch).
//* Por eso aquí no se vuelven a aplicar — sería redundante y daría más
//* superficie de bug si en el futuro alguien añade una sub-ruta y olvida un guard.
export const patientRoutes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./layout/patient-layout/patient-layout.component').then(
        module => module.PatientLayoutComponent,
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
          import('../dashboard/patient-dashboard/patient-dashboard.component').then(
            module => module.PatientDashboardComponent,
          ),
        title: 'Mi panel · Clínica',
      },
      {
        path: 'mis-citas',
        loadComponent: () =>
          import('./mis-citas/mis-citas.component').then(module => module.MisCitasComponent),
        title: 'Mis citas · Clínica',
      },
      {
        path: 'mi-perfil',
        loadComponent: () =>
          import('./mi-perfil/mi-perfil.component').then(module => module.MiPerfilComponent),
        title: 'Mi perfil · Clínica',
      },
    ],
  },
];
```

---

## Notas clave del diseño

- **Cyan en lugar de azul** — el paciente usa `--tk-cyan` en el dot del
  brand y en el active state de la sidebar. Lo distingue visualmente del
  área admin.

- **Saludo con la parte local del email** — `email.split('@')[0]` para
  no mostrar el dominio. Un email "rodrigo.test@clinica.cl" se muestra
  como "Hola, rodrigo.test".

- **Manejo del 403 en el dashboard del paciente** — el backend devuelve
  403 si el usuario está autenticado pero NO tiene un perfil `Patient`
  creado. El mensaje le dice que complete su registro.

- **Placeholders explícitos** en mi-perfil/mis-citas — preferible a una
  pantalla en blanco o un 404. El usuario sabe que la sección existe
  pero aún no funciona.

---

## Siguiente paso

Continuar con **[13-dashboard-service.md](13-dashboard-service.md)** —
el servicio que ambos dashboards consumen.
