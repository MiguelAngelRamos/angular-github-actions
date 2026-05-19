# 05 · errorInterceptor y SafeLogger

El interceptor de errores y el logger seguro viven en `core/http/`. Los
creamos ahora porque el `authInterceptor` del paso 6 los presupone como
parte de la cadena HTTP.

> **Requiere:** haber completado el paso 03 (`environment.ts`).

---

## 0 — Glosario: PHI / PII

Estos términos aparecen en todo el módulo `core/http/`. Conviene fijarlos
antes de leer el código:

- **PII** (*Personally Identifiable Information*) — cualquier dato que
  permita identificar a una persona, sola o combinada con otros datos.
  Ejemplos: nombre completo, DNI/NIE, email, teléfono, dirección, IP
  asociada a un usuario, número de cuenta, foto.

- **PHI** (*Protected Health Information*) — subconjunto de PII regulado
  por **HIPAA** (EE. UU.) y, en Europa, por **RGPD** como "categoría
  especial" (art. 9). Es información de salud vinculada a un individuo
  identificable. Ejemplos: diagnóstico, tratamiento, historia clínica,
  resultados de pruebas, fecha de la cita médica, datos del seguro.

> Regla práctica para esta app: el backend NestJS es una clínica. Casi
> cualquier campo de un `Patient`, `Appointment` o `MedicalRecord` es PHI.
> Si un error HTTP del backend incluye el cuerpo de la entidad
> (validación, conflicto, etc.), ese cuerpo **no puede acabar en
> `console.log` en producción** — ahí entra `SafeLogger`.

| Riesgo si se filtra                       | PII | PHI |
| ----------------------------------------- | --- | --- |
| Multa RGPD (hasta 20 M€ / 4 % facturación) | ✅  | ✅  |
| Multa HIPAA (hasta 1,5 M$ / año)          | ❌  | ✅  |
| Daño reputacional / pérdida de confianza  | ✅  | ✅✅ |

---

## 1 — SafeLogger

`SafeLogger` es un *envoltorio* alrededor de `console.error` /
`console.warn`. **No** loguea por sí solo: recibe un objeto de error y
decide **qué** se imprime en consola según el entorno.

### ¿Qué problema resuelve?

Cuando el backend devuelve un error HTTP, el objeto `HttpErrorResponse`
suele traer un campo `.error` con el cuerpo de la respuesta. Ese cuerpo
puede contener PHI/PII. Ejemplo real:

```jsonc
// Lo que el backend NestJS devuelve en un 400 de validación:
{
  "status": 400,
  "statusText": "Bad Request",
  "url": "https://api.clinic.com/patients",
  "error": {
    "message": "Validation failed",
    "patient": {
      "name": "María García López",        // ← PII
      "dni": "12345678X",                  // ← PII
      "birthDate": "1985-03-12",           // ← PHI (vinculado a salud)
      "diagnosis": "Diabetes tipo 2"       // ← PHI
    }
  }
}
```

Si en cualquier parte del frontend escribimos `console.error(error)` y
ese código corre en producción, **toda esa información acaba en la
consola del navegador del usuario**. Una extensión maliciosa, una
captura de pantalla de soporte, o una sesión de DevTools compartida la
expone. Eso es una brecha HIPAA / RGPD.

### ¿Qué hace `SafeLogger` exactamente?

Tiene dos modos según `environment.production`:

| Entorno          | Comportamiento de `logger.error('http', err)`                                              |
| ---------------- | ------------------------------------------------------------------------------------------ |
| **Desarrollo**   | Imprime el error **tal cual lo recibió** (incluido `.error.patient.diagnosis`). Sin filtro. |
| **Producción**   | Pasa el error por `sanitize()` y solo imprime los campos de la whitelist.                  |

#### "Dejar pasar el error completo" (modo desarrollo)

Significa que `SafeLogger` actúa como un `console.error` normal: imprime
el objeto íntegro. Lo hacemos porque:

1. Los devs **necesitan** ver el cuerpo del error para depurar (¿qué
   campo falló la validación? ¿qué dijo el backend?).
2. En desarrollo trabajamos con **datos de seed falsos**, no con
   pacientes reales — no hay PHI que filtrar.
3. La consola del dev no es pública.

#### "Whitelist de campos" (modo producción)

Una **whitelist** (lista blanca) es lo opuesto a una blacklist:

- *Blacklist*: "imprime todo **menos** estos campos prohibidos". Frágil
  — si mañana el backend añade un campo nuevo con PHI, se filtra hasta
  que alguien lo añada a la lista.
- *Whitelist*: "imprime **solo** estos campos permitidos, descarta
  todos los demás". Seguro por defecto — un campo nuevo se ignora hasta
  que alguien decide explícitamente que es seguro loguearlo.

En `SafeLogger` la whitelist son estos cuatro campos:

```ts
SAFE_FIELDS = ['status', 'statusText', 'url', 'name']
```

Aplicada al error del ejemplo de arriba, en producción solo se imprime:

```jsonc
{
  "status": 400,
  "statusText": "Bad Request",
  "url": "https://api.clinic.com/patients",
  "name": "HttpErrorResponse"
}
// .error.patient.* se descarta porque "error" NO está en SAFE_FIELDS
```

Suficiente para tener trazabilidad (sé que el endpoint `/patients`
devolvió 400) sin filtrar a quién pertenecen los datos.

### Resumen en una frase

> `SafeLogger.error()` en dev = `console.error(err)`.
> `SafeLogger.error()` en prod = `console.error(picotearSoloCamposSeguros(err))`.

### Generar

```bash
ng generate service core/http/safe-logger
```

### `src/app/core/http/safe-logger.ts`

```ts
import { Injectable } from '@angular/core';
import { environment } from '../../../environments/environment';

//* H-06: Logger seguro frente a PHI/PII.
//* Reglas:
//*   - En producción NUNCA serializa cuerpos de error (error.error) ni payloads.
//*     Solo conserva metadatos no sensibles: status, url canónica, timestamp,
//*     code semántico (si lo da el backend).
//*   - En desarrollo deja pasar todo para facilitar debugging.
//*
//* Motivo: el backend NestJS puede devolver en errores de validación el cuerpo
//* del paciente (nombre, fecha de nacimiento, dirección, número de historia).
//* Si hacemos console.error(error) cualquier extensión del navegador o sesión
//* abierta de DevTools captura PHI — incumplimiento HIPAA §164.312.
@Injectable({ providedIn: 'root' })
export class SafeLogger {
  //* H-06: lista blanca de campos seguros que se pueden loguear en producción.
  //* Cualquier otra propiedad del error se descarta. Si en el futuro se añade
  //* un nuevo campo metadato (ej. requestId) hay que añadirlo aquí
  //* explícitamente — la lista corta es la garantía de seguridad.
  private static readonly SAFE_FIELDS = ['status', 'statusText', 'url', 'name'] as const;

  error(scope: string, err: unknown): void {
    if (environment.production) {
      //* H-06: en producción solo el meta-payload, sin posibles PHI.
      console.error(`[${scope}]`, this.sanitize(err));
    } else {
      //* H-06: en desarrollo conservamos el error completo para poder depurar.
      //* Los devs no deben tener PHI en sus seeds; si lo tienen, es un bug
      //* de los datos, no del logger.
      console.error(`[${scope}]`, err);
    }
  }

  warn(scope: string, message: string): void {
    //* H-06: warn solo acepta string fijo — no acepta payloads. Si necesitas
    //* loguear un valor variable usa error() con un objeto que pase por sanitize.
    console.warn(`[${scope}] ${message}`);
  }

  //* H-06: extrae solo los campos de la whitelist. Cualquier objeto recibido
  //* (HttpErrorResponse, Error, plain object) pasa por aquí — propiedades como
  //* .error, .body, .data o .message (que pueden contener PHI del backend) NO
  //* se incluyen porque no están en SAFE_FIELDS.
  private sanitize(err: unknown): Record<string, unknown> {
    if (err === null || typeof err !== 'object') return { value: '[non-object error]' };
    const source = err as Record<string, unknown>;
    const out: Record<string, unknown> = {};
    for (const key of SafeLogger.SAFE_FIELDS) {
      if (key in source) out[key] = source[key];
    }
    return out;
  }
}
```

---

## 2 — errorInterceptor

Captura errores HTTP, redirige a `/403`/`/404` cuando aplica y delega el
log a `SafeLogger`. Se registra en `app.config.ts` (paso 7).

### Generar

```bash
ng generate interceptor core/http/error
```

> El `--type=interceptor` ya está configurado en los schematics del paso 1.
> Si usas Angular CLI v17 o anterior, añade `--functional` para que sea un
> functional interceptor en lugar de class-based.

### `src/app/core/http/error.interceptor.ts`

```ts
import { inject } from '@angular/core';
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { Router } from '@angular/router';
import { catchError, throwError } from 'rxjs';
import { SafeLogger } from './safe-logger';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  //* H-06: usamos SafeLogger en lugar de console.error directo. Garantiza que
  //* en producción nunca se serialicen cuerpos de error que puedan contener
  //* PHI devuelta por el backend (ej. nombre/fecha de nacimiento del paciente
  //* en mensajes de validación).
  const logger = inject(SafeLogger);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 403) {
        router.navigate(['/403']);
      }
      if (error.status === 0) {
        //* H-06: mensaje genérico, sin info de la URL exacta — un atacante
        //* observando la consola no debería ver la topología interna.
        logger.warn('http', 'Error de red: no se pudo conectar con el servidor');
      }
      //* H-06: log estructurado con meta seguro únicamente. SafeLogger filtra
      //* error.error / error.message en producción.
      if (error.status >= 500) {
        logger.error('http', error);
      }
      return throwError(() => error);
    }),
  );
};
```

---

## Notas clave del diseño

- **No re-lanza errores en silencio**: cada `catchError` termina con
  `throwError(() => error)` para que el componente que disparó la petición
  pueda reaccionar (mostrar un mensaje al usuario, reintentar, etc.). El
  interceptor solo añade comportamiento transversal (redirigir, loguear).

- **403 redirige automáticamente**: si el backend devuelve "no tienes
  permisos" en cualquier endpoint, el usuario aterriza en `/403` sin que
  el componente tenga que manejar ese caso. Aporta consistencia.

- **404 NO se redirige aquí**: hacerlo escondería 404 legítimos (recurso
  inexistente que el componente quiere mostrar como "no se encontró tu
  cita"). Las páginas inexistentes las maneja el wildcard del router
  (`'**'`), no este interceptor.

- **Status `0`** = sin red (DNS roto, backend caído, CORS bloqueado). Lo
  logueamos como warning sin la URL exacta para no exponer topología
  interna en consola pública.

- **Status `>= 500`** = error del servidor. Lo logueamos con `SafeLogger`
  para tener trazabilidad sin filtrar PHI.

---

## Verificación

Hasta aquí no se puede arrancar la app porque aún no hay `app.routes.ts`.
Pero `pnpm exec ng build --configuration development` debe compilar sin
errores nuevos.

---

## Siguiente paso

Continuar con **[06-core-guards-e-interceptor.md](06-core-guards-e-interceptor.md)** —
el `authInterceptor` (que adjunta el Bearer y maneja 401/refresh) y los 4
guards de la app.
