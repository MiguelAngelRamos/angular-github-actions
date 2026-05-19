# 13 · DashboardService

Servicio HTTP que consume `GET /api/v1/dashboard`. El backend devuelve una
forma distinta según el rol del usuario autenticado (admin / doctor /
patient); en frontend lo expresamos con tipos discriminados.

> **Requiere:** haber completado el paso 03 (`dashboard.models.ts`,
> `environment.ts`).

---

## Generar

```bash
ng generate service features/dashboard/dashboard
```

---

## Código completo

### `src/app/features/dashboard/dashboard.service.ts`

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import {
  AdminDashboardData,
  DashboardData,
  PatientDashboardData,
} from '../../core/models/dashboard.models';

//* Servicio de feature — solo habla con el endpoint GET /dashboard. NO vive
//* en core/ porque su uso está acotado al área dashboard. Si en el futuro lo
//* utilizan dos features distintas, lo movemos a core. (Regla del CLAUDE.md
//* del proyecto: "si lo eliminas y solo una feature se rompe, no es de core").
@Injectable({
  providedIn: 'root',
})
export class DashboardService {
  private readonly http = inject(HttpClient);

  //* OWASP A05 — la URL se construye a partir de `environment.apiBaseUrl`
  //* en lugar de un literal hardcodeado, para que en prod apunte al dominio
  //* real sin tener que tocar este archivo.
  private readonly endpoint = `${environment.apiBaseUrl}/dashboard`;

  //* Devuelve la unión discriminada `DashboardData`. El componente que
  //* consume este observable hace `switch (data.role)` y TypeScript fuerza
  //* exhaustividad — si el backend introduce un cuarto rol, este código
  //* sigue compilando pero los componentes verán un type-error que recuerda
  //* añadir la nueva rama.
  //*
  //* No filtramos por rol aquí en el frontend: el BACKEND decide qué forma
  //* devolver según el JWT (ver dashboard.service.ts del NestJS, switch
  //* sobre currentUser.role). Esto cumple con OWASP A01 — la decisión de
  //* acceso vive en el servidor, no en el cliente.
  getDashboard(): Observable<DashboardData> {
    return this.http.get<DashboardData>(this.endpoint);
  }

  //* Helpers tipados para los componentes que SOLO necesitan una variante.
  //* Usan el mismo endpoint pero documentan en el tipo qué espera el
  //* componente. Si el rol del JWT no coincide, el observable emitirá un
  //* objeto con `role` distinto y el componente puede defenderse haciendo
  //* un check antes de renderizar (defensa en profundidad — el rolesGuard
  //* del frontend ya bloqueó la ruta, esto es solo extra).
  getAdminDashboard(): Observable<AdminDashboardData> {
    return this.http.get<AdminDashboardData>(this.endpoint);
  }

  getPatientDashboard(): Observable<PatientDashboardData> {
    return this.http.get<PatientDashboardData>(this.endpoint);
  }
}
```

---

## Notas clave del diseño

- **Endpoint centralizado** — `this.endpoint` se calcula una vez con el
  `environment.apiBaseUrl`. Si en el futuro se versiona la API a `/v2`,
  basta tocar `environment.ts` y todo el frontend lo refleja.

- **Tres helpers tipados** (`getDashboard`, `getAdminDashboard`,
  `getPatientDashboard`) en lugar de uno genérico — los componentes que
  saben de antemano qué rol tiene el usuario obtienen el tipo correcto sin
  tener que hacer `as AdminDashboardData`. Si la respuesta no encaja, el
  componente lo descubre en runtime con un check defensivo.

- **No interceptamos errores aquí** — el `errorInterceptor` (paso 5) ya
  redirige los 403 a `/403`, registra los 5xx con `SafeLogger` y advierte
  de los status 0. El servicio solo expone el observable; cada componente
  decide cómo presentar el error al usuario.

- **No expone POST/PATCH/DELETE** — el dashboard es read-only por diseño.
  Modificar entidades (pacientes, citas) será trabajo de servicios
  separados (`PatientService`, `AppointmentService`) que se crearán
  cuando se implementen esas pantallas.

---

## Siguiente paso

Continuar con **[14-app-routes.md](14-app-routes.md)** — sustituir el
stub de `app.routes.ts` por las rutas raíz reales con lazy loading y los
guards encadenados.
