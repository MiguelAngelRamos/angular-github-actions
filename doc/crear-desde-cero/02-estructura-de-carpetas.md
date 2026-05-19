# 02 · Estructura de carpetas

Antes de generar componentes hay que crear la estructura de directorios. Así
los `ng generate` siguientes caen en el sitio correcto y no hay que mover
archivos a posteriori.

---

## Árbol completo del proyecto

Esta es la estructura final a la que vamos a llegar. Los pasos siguientes
irán llenando estos archivos. Los marcados con ⚙ son archivos generados con
`ng generate` (no hay que crearlos a mano todavía).

```
practic-example/
├── doc/                                  ← documentación (esta guía)
├── proxy.conf.json                       ← se crea en el paso 16
├── src/
│   ├── environments/
│   │   ├── environment.ts
│   │   └── environment.prod.ts
│   ├── app/
│   │   ├── core/
│   │   │   ├── auth/
│   │   │   │   ├── auth.service.ts          ⚙
│   │   │   │   ├── auth.guard.ts            ⚙
│   │   │   │   ├── auth.interceptor.ts      ⚙
│   │   │   │   ├── roles.guard.ts           ⚙
│   │   │   │   ├── role-redirect.guard.ts   ⚙
│   │   │   │   └── uuid-params.guard.ts     ⚙
│   │   │   ├── http/
│   │   │   │   ├── error.interceptor.ts     ⚙
│   │   │   │   └── safe-logger.ts           ⚙
│   │   │   └── models/
│   │   │       ├── api-error.model.ts
│   │   │       ├── appointment.models.ts
│   │   │       ├── auth.models.ts
│   │   │       ├── dashboard.models.ts
│   │   │       ├── doctor.models.ts
│   │   │       ├── patient.models.ts
│   │   │       ├── specialty.models.ts
│   │   │       └── user.models.ts
│   │   ├── features/
│   │   │   ├── admin/
│   │   │   │   ├── admin.routes.ts
│   │   │   │   └── layout/
│   │   │   │       └── admin-layout/
│   │   │   │           ├── admin-layout.component.ts    ⚙
│   │   │   │           ├── admin-layout.component.html  ⚙
│   │   │   │           └── admin-layout.component.scss  ⚙
│   │   │   ├── auth/
│   │   │   │   ├── login/
│   │   │   │   │   ├── login.component.ts               ⚙
│   │   │   │   │   ├── login.component.html             ⚙
│   │   │   │   │   └── login.component.scss             ⚙
│   │   │   │   └── register/
│   │   │   │       ├── register.component.ts            ⚙
│   │   │   │       ├── register.component.html          ⚙
│   │   │   │       └── register.component.scss          ⚙
│   │   │   ├── dashboard/
│   │   │   │   ├── dashboard.service.ts                 ⚙
│   │   │   │   ├── admin-dashboard/
│   │   │   │   │   └── admin-dashboard.component.{ts,html,scss}  ⚙
│   │   │   │   └── patient-dashboard/
│   │   │   │       └── patient-dashboard.component.{ts,html,scss} ⚙
│   │   │   └── patient/
│   │   │       ├── patient.routes.ts
│   │   │       ├── layout/
│   │   │       │   └── patient-layout/
│   │   │       │       └── patient-layout.component.{ts,html,scss} ⚙
│   │   │       ├── mi-perfil/
│   │   │       │   └── mi-perfil.component.{ts,html,scss}          ⚙
│   │   │       └── mis-citas/
│   │   │           └── mis-citas.component.{ts,html,scss}          ⚙
│   │   ├── shared/
│   │   │   └── error-pages/
│   │   │       ├── forbidden/
│   │   │       │   └── forbidden.component.{ts,html,scss}          ⚙
│   │   │       └── not-found/
│   │   │           └── not-found.component.{ts,html,scss}          ⚙
│   │   ├── app.config.ts
│   │   ├── app.html
│   │   ├── app.routes.ts
│   │   ├── app.scss
│   │   └── app.ts
│   ├── index.html
│   ├── main.ts
│   └── styles.scss
└── angular.json
```

---

## Crear las carpetas vacías

Las carpetas que NO se crean con `ng generate` (porque solo van a contener
modelos o archivos de rutas planos) hay que crearlas a mano. Desde la raíz
del proyecto:

```bash
mkdir src/environments
mkdir -p src/app/core/auth
mkdir -p src/app/core/http
mkdir -p src/app/core/models
mkdir -p src/app/features/admin/layout
mkdir -p src/app/features/auth/login
mkdir -p src/app/features/auth/register
mkdir -p src/app/features/dashboard/admin-dashboard
mkdir -p src/app/features/dashboard/patient-dashboard
mkdir -p src/app/features/patient/layout
mkdir -p src/app/features/patient/mi-perfil
mkdir -p src/app/features/patient/mis-citas
mkdir -p src/app/shared/error-pages/forbidden
mkdir -p src/app/shared/error-pages/not-found
```

> En PowerShell, el flag `-p` no existe pero `mkdir` ya crea jerarquías
> intermedias por defecto. Los comandos funcionan igual.

---

## Convenciones de la estructura

Esta estructura sigue tres reglas que se repiten en toda la guía:

1. **`core/`** contiene infraestructura *singleton y transversal*: guards,
   interceptors, servicios de autenticación, modelos compartidos. Si lo
   eliminas y se rompe TODA la app, pertenece a core.

2. **`features/<area>/`** contiene componentes y servicios *propios de un
   área*. Si lo eliminas y solo se rompe ese área, va aquí. Las áreas
   actuales son `admin`, `auth`, `dashboard`, `patient`.

3. **`shared/`** contiene componentes *reutilizables sin lógica de negocio*:
   páginas de error, pipes, directivas. No hay servicios singleton aquí.

Las features se cargan con **lazy loading** desde `app.routes.ts` (paso 14)
para que el bundle inicial sea mínimo. Cada lazy chunk corresponde a un
área del árbol.

---

## Siguiente paso

Continuar con **[03-environments-y-modelos.md](03-environments-y-modelos.md)** —
crear los archivos de entorno y los modelos compartidos.
