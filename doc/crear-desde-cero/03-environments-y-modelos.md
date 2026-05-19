# 03 · Environments y modelos

Creamos los archivos de configuración por entorno y los tipos compartidos
que usarán servicios y componentes. Sin esto el `SafeLogger` (paso 5) no
puede compilar.

---

## 1 — Environments

Los environments NO se generan con `ng new` en Angular v21 — hay que
crearlos a mano.

### `src/environments/environment.ts`

```ts
//* OWASP A05 (Security Misconfiguration) — fichero de entorno para DESARROLLO.
//* Lo importa SafeLogger para decidir si serializa el cuerpo completo del
//* error (dev) o solo metadatos seguros (prod). En desarrollo dejamos
//* `production: false` para que los devs vean el error completo en consola
//* y puedan depurar; en prod este flag debe quedar en `true` para evitar
//* filtrar PHI/PII devuelta por el backend en errores de validación.
export const environment = {
  production: false,
  //* `apiBaseUrl` se usa como prefijo en todas las llamadas HTTP. El valor
  //* coincide con el `setGlobalPrefix('api/v1')` del backend NestJS. Si en el
  //* futuro se versiona la API a v2 basta con cambiarlo aquí en un solo sitio.
  apiBaseUrl: '/api/v1',
};
```

### `src/environments/environment.prod.ts`

```ts
//* OWASP A05 (Security Misconfiguration) — fichero de entorno para PRODUCCIÓN.
//* `production: true` activa la rama "log seguro" de SafeLogger: solo se
//* registran metadatos en la whitelist (status, statusText, url, name) y
//* nunca el cuerpo del error. Esto previene que PHI/PII (nombre del paciente,
//* fecha de nacimiento, etc.) llegue a DevTools, extensiones del navegador o
//* logs externos — requisito HIPAA §164.312.
export const environment = {
  production: true,
  apiBaseUrl: '/api/v1',
};
```

---

## 2 — Modelos compartidos

Los archivos de `core/models/` son interfaces TypeScript puras (no llevan
`@Injectable`, no se generan con un schematic). Crearlos a mano.

### `src/app/core/models/auth.models.ts`

```ts
export type UserRole = 'admin' | 'doctor' | 'patient';

export interface AuthUser {
  id: string;
  email: string;
  role: UserRole;
}

export interface AuthResponse {
  accessToken: string;
  user: AuthUser;
}

export interface LoginRequest {
  email: string;
  password: string;
}

export interface RegisterRequest {
  email: string;
  password: string;
}
```

### `src/app/core/models/user.models.ts`

```ts
import { UserRole } from './auth.models';

export interface User {
  id: string;
  email: string;
  role: UserRole;
  isActive: boolean;
  createdAt: string;
  updatedAt: string;
}

export interface CreateUserDto {
  email: string;
  password: string;
  role: UserRole;
}

export interface UpdateUserDto {
  email?: string;
  password?: string;
  role?: UserRole;
  isActive?: boolean;
}
```

### `src/app/core/models/patient.models.ts`

```ts
export type Gender = 'male' | 'female' | 'other';

export interface Patient {
  id: string;
  userId: string;
  firstName: string;
  lastName: string;
  birthDate: string | null;
  gender: Gender | null;
  phone: string | null;
  address: string | null;
  createdAt: string;
  updatedAt: string;
}

export interface CreatePatientDto {
  firstName: string;
  lastName: string;
  birthDate?: string | null;
  gender?: Gender | null;
  phone?: string | null;
  address?: string | null;
}

export interface UpdatePatientDto extends Partial<CreatePatientDto> {}
```

### `src/app/core/models/specialty.models.ts`

```ts
export interface Specialty {
  id: string;
  name: string;
  description: string | null;
}

export interface CreateSpecialtyDto {
  name: string;
  description?: string | null;
}

export interface UpdateSpecialtyDto extends Partial<CreateSpecialtyDto> {}
```

### `src/app/core/models/doctor.models.ts`

```ts
import { Specialty } from './specialty.models';

export interface Doctor {
  id: string;
  userId: string;
  firstName: string;
  lastName: string;
  licenseNumber: string;
  phone: string | null;
  specialties: Specialty[];
  createdAt: string;
  updatedAt: string;
}

export interface CreateDoctorDto {
  firstName: string;
  lastName: string;
  licenseNumber: string;
  phone?: string | null;
}

export interface UpdateDoctorDto extends Partial<CreateDoctorDto> {}
```

### `src/app/core/models/appointment.models.ts`

```ts
import { Doctor } from './doctor.models';
import { Patient } from './patient.models';

export type AppointmentStatus =
  | 'scheduled'
  | 'confirmed'
  | 'cancelled'
  | 'completed'
  | 'no_show';

export interface Appointment {
  id: string;
  patientId: string;
  doctorId: string;
  date: string;
  startTime: string;
  endTime: string;
  status: AppointmentStatus;
  notes: string | null;
  patient?: Patient;
  doctor?: Doctor;
  createdAt: string;
  updatedAt: string;
}

export interface CreateAppointmentDto {
  patientId: string;
  doctorId: string;
  date: string;
  startTime: string;
  endTime: string;
  notes?: string | null;
}

export interface UpdateAppointmentDto extends Partial<CreateAppointmentDto> {}

export interface UpdateAppointmentStatusDto {
  status: AppointmentStatus;
}
```

### `src/app/core/models/dashboard.models.ts`

```ts
import { AppointmentStatus } from './appointment.models';

//* Tipos espejo de `clinic-api/src/dashboard/dashboard.service.ts`. El backend
//* devuelve un objeto distinto según el rol del usuario autenticado y el campo
//* `role` actúa como discriminador de unión — por eso usamos `union types`
//* etiquetadas: TypeScript estrechará el tipo automáticamente al hacer
//* `if (data.role === 'patient')` en los componentes, evitando casts unsafe.

//* Resumen mínimo de cita devuelto por el dashboard. El backend NUNCA serializa
//* el Appointment completo aquí — solo estos campos — para no exponer userId,
//* email, teléfono u otros datos sensibles del paciente o del médico (OWASP A02
//* Cryptographic Failures / exposición de datos).
export interface AppointmentSummary {
  id: string;
  date: string;
  startTime: string;
  endTime: string;
  status: AppointmentStatus;
  //* Nombre del médico cuando el dashboard es del paciente, o nombre del
  //* paciente cuando el dashboard es del médico. El backend lo determina
  //* a partir del rol y los componentes solo lo muestran como string —
  //* no hay que decidir nada en frontend.
  counterpartName: string;
}

export interface AdminDashboardData {
  role: 'admin';
  users: {
    total: number;
    byRole: { admin: number; doctor: number; patient: number };
  };
  appointments: {
    total: number;
    today: number;
    byStatus: Partial<Record<AppointmentStatus, number>>;
  };
  doctors: { total: number };
  patients: { total: number };
  specialties: { total: number };
}

export interface DoctorDashboardData {
  role: 'doctor';
  appointments: {
    today: AppointmentSummary[];
    upcoming: AppointmentSummary[];
    pendingConfirmation: number;
    total: number;
  };
  patients: { total: number };
}

export interface PatientDashboardData {
  role: 'patient';
  appointments: {
    next: AppointmentSummary | null;
    upcoming: AppointmentSummary[];
    pastCount: number;
    total: number;
  };
}

//* Unión discriminada — el frontend hace `switch (data.role)` y TypeScript
//* fuerza a manejar los tres casos. Si en el futuro se añade un cuarto rol
//* en el backend, el compilador romperá aquí avisándonos de qué pantallas
//* hay que actualizar (exhaustiveness check).
export type DashboardData =
  | AdminDashboardData
  | DoctorDashboardData
  | PatientDashboardData;
```

### `src/app/core/models/api-error.model.ts`

```ts
export interface ApiError {
  statusCode: number;
  message: string | string[];
  error: string;
  timestamp: string;
  path: string;
}
```

---

## Verificación

Hasta aquí no hay nada que arrancar — son solo tipos. Pero conviene
comprobar que no hay errores de TypeScript:

```bash
pnpm exec ng build --configuration development
```

Debe compilar limpio (algunos `unused` warnings esperables porque aún no
los usa nadie).

---

## Siguiente paso

Continuar con **[04-core-auth-service.md](04-core-auth-service.md)** — el
servicio de autenticación con signals + refresh token.
