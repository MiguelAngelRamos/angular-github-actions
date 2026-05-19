# Análisis de seguridad — `AuthService`

**Archivo analizado:** `src/app/core/auth/auth.service.ts`
**Rol en la app:** servicio singleton que custodia el estado de sesión
del usuario (access token + perfil) y orquesta login / refresh /
logout contra el backend NestJS.
**Frontera de confianza:** primer línea de defensa del cliente. La
frontera real de seguridad sigue estando en el backend (NestJS valida
JWTs, aplica RBAC, rate-limiting, etc.). Aquí el objetivo es **no
debilitar** lo que el backend ya cubre y **complementar** con
mitigaciones que solo el cliente puede aplicar.

---

## Resumen ejecutivo

El `AuthService` implementa correctamente el **patrón recomendado por
OWASP para SPAs**: access token efímero en memoria (signals) +
refresh token de larga duración como cookie `HttpOnly`/`Secure`/
`SameSite=Strict`. Suma además mitigaciones contra una clase específica
de ataque que muchos frontends ignoran: la **carrera entre el refresh
y peticiones en vuelo** que dispara la detección de "reuso del refresh
token" en el backend y revoca sesiones legítimas.

| Calificación | Aspecto |
|---|---|
| ✅ Excelente | Almacenamiento de tokens (sin localStorage / sessionStorage) |
| ✅ Excelente | Encapsulación del estado (signals privados + readonly público) |
| ✅ Excelente | Mitigación de la "Ventana B" del refresh (gate + shareReplay) |
| ✅ Bueno | Robustez del logout (timeout + catchError + finalize) |
| ✅ Bueno | Ausencia de tokens en URLs (siempre body o header) |
| ⚠ Aceptable | URLs hardcodeadas (`'/api/v1/auth/...'` en vez de `environment.apiBaseUrl`) |
| ⚠ Observación | `setSession` privado pero `_accessToken` / `_currentUser` se podrían poblar vía `setSession`, así que el contrato depende de que ningún método público delegue maliciosamente — actualmente cumple |

No se identifican **vulnerabilidades de seguridad** en este archivo. Hay
mejoras de mantenibilidad y un par de observaciones defensivas
(detalladas abajo).

---

## Mapeo OWASP Top 10 (2021)

Las defensas del `AuthService` cubren — en parte o totalmente — los
siguientes ítems. Las que **dependen del backend** se anotan también
porque el frontend no puede asumirlas sin ayudar a no romperlas.

| OWASP | ¿Cubierto en `AuthService`? | Mecanismo |
|---|---|---|
| **A01** Broken Access Control | Parcial | El servicio no decide accesos — los guards y el backend sí. Aquí solo no se filtra el rol al exterior y no se permite mutar `_currentUser` desde fuera. |
| **A02** Cryptographic Failures | **Sí** | Access token nunca persistido. Refresh token nunca legible desde JS. Tokens nunca viajan en URLs. |
| **A03** Injection | N/A | Sin SQL, sin `eval`, sin `innerHTML`. Email/password viajan como JSON body, no concatenados a una URL. |
| **A04** Insecure Design | **Sí** | Diseño de la cola de refresh, timeout en logout, encapsulación del estado. |
| **A05** Security Misconfiguration | Parcial | `withCredentials: true` correctamente puesto en cada llamada de auth. Las URLs hardcodeadas son una mala configuración menor. |
| **A07** Identification & Authentication Failures | **Sí** | Maneja correctamente el ciclo de vida del JWT: refresh con rotación, single-flight, limpieza inmediata si el refresh falla. |
| **A08** Software/Data Integrity Failures | **Sí** | Encapsulación rigurosa: estado solo modificable por `setSession` privado. |
| **A09** Security Logging Failures | N/A directa | El servicio no loguea. Los interceptores delegan a `SafeLogger`, que sí filtra PHI. La separación es correcta. |

---

## Defensas implementadas — por qué cada una es código seguro

### 1. Tokens nunca en `localStorage` / `sessionStorage`

**Código:**
```ts
private readonly _accessToken = signal<string | null>(null);
private readonly _currentUser = signal<AuthUser | null>(null);
```

**Por qué es código seguro:**
- **Ataque que mitiga:** persistencia de tokens robados vía XSS.
  `localStorage.getItem('access_token')` es una sola línea para un
  payload XSS. Aquí no hay nada que leer.
- **Trade-off explícito:** al cerrar la pestaña, el access token
  desaparece. La sesión se reanuda al cargar la app porque el `authGuard`
  llama a `refresh()`, y la **cookie HttpOnly** del refresh token está
  fuera del alcance de XSS.
- **Cumple con OWASP A02:** "Avoid storing sensitive data in client-side
  storage. If you must, use sessionStorage… **prefer in-memory storage
  for short-lived secrets**".

### 2. Refresh token vía cookie HttpOnly (orquestado desde el cliente)

**Código:**
```ts
return this.http.post<AuthResponse>(
  '/api/v1/auth/login',
  { email, password },
  { withCredentials: true }   // ← clave
)
```

**Por qué es código seguro:**
- **Ataque que mitiga:** robo del refresh token vía XSS. El refresh
  token tiene una vida útil de 7 días (según `Set-Cookie` del backend).
  Si fuera accesible desde JS, un atacante con XSS de 30 segundos podría
  exfiltrar la cookie y mantener la sesión por una semana.
- **Mecanismo:** `withCredentials: true` indica al `fetch`/`XHR` que
  acepte y reenvíe cookies cross-origin. La cookie llega con flags
  `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth/refresh`
  (impuestos por el backend). Ningún `document.cookie` puede leerla.
- **`Path=/api/v1/auth/refresh` es least-privilege:** la cookie solo
  viaja hacia el endpoint que la necesita. Si en el futuro se monta una
  ruta hostil en el mismo dominio (ej. una integración mal configurada),
  no podrá capturar el refresh.

### 3. Refresh con gate de un solo vuelo (`shareReplay` + BehaviorSubject)

**Código:**
```ts
private readonly _isRefreshing$ = new BehaviorSubject<boolean>(false);
readonly isRefreshing$ = this._isRefreshing$.asObservable();

refresh(): Observable<AuthResponse> {
  if (this.refreshRequest$) return this.refreshRequest$;
  this._isRefreshing$.next(true);
  this.refreshRequest$ = this.http.post<AuthResponse>(
    '/api/v1/auth/refresh', {}, { withCredentials: true }
  ).pipe(
    tap(res => this.setSession(res)),
    finalize(() => {
      this.refreshRequest$ = null;
      this._isRefreshing$.next(false);
    }),
    shareReplay({ bufferSize: 1, refCount: true })
  );
  return this.refreshRequest$;
}
```

**Por qué es código seguro:**
- **Ataque que mitiga:** **revocación accidental de la propia sesión por
  detección de "refresh token reuse"** en el backend.
- **Escenario sin esta defensa:**
  1. Tres peticiones HTTP simultáneas reciben `401 Token expired`.
  2. Las tres llaman a `authService.refresh()`.
  3. Sin gate: tres `POST /auth/refresh` salen en paralelo, cada uno
     con la misma cookie de refresh.
  4. El backend rota el token al primero (genera un nuevo refresh,
     marca el viejo como usado).
  5. El segundo y tercer `POST /auth/refresh` llegan con un token YA
     marcado como usado → **NestJS interpreta esto como reuso (token
     replay attack) y revoca toda la familia de tokens**.
  6. El usuario, que estaba haciendo todo bien, queda **deslogueado por
     la propia defensa antifraude**.
- **Cómo lo evita el código:**
  - `if (this.refreshRequest$) return this.refreshRequest$;` — si ya hay
    un refresh en vuelo, devuelve la misma referencia.
  - `shareReplay({ bufferSize: 1, refCount: true })` — los N
    suscriptores comparten la misma respuesta; solo se hace un POST.
  - `_isRefreshing$` (`BehaviorSubject`) actúa como gate observable: el
    `authInterceptor` lo consulta antes de enviar nuevas peticiones,
    encolándolas hasta que el refresh termine.
- **Esto es la defensa contra la "Ventana B"** que mencionan los
  comentarios `H-02` del código original. Es una de las
  vulnerabilidades más frecuentes en SPAs con auth JWT y rotación.

### 4. Encapsulación rigurosa del estado de sesión

**Código:**
```ts
private readonly _accessToken = signal<string | null>(null);
private readonly _currentUser = signal<AuthUser | null>(null);

readonly accessToken = this._accessToken.asReadonly();
readonly currentUser = this._currentUser.asReadonly();
readonly isAuthenticated = computed(() => this._accessToken() !== null);
readonly userRole = computed(() => this._currentUser()?.role ?? null);

private setSession(authResponse: AuthResponse): void {
  this._accessToken.set(authResponse.accessToken);
  this._currentUser.set(authResponse.user);
}
```

**Por qué es código seguro:**
- **Ataque que mitiga:** componentes maliciosos (o simplemente buggy)
  que intenten:
  - Inyectar un token falso (`authService.accessToken.set('fake')`).
  - Asignarse rol admin (`authService._currentUser.set({role:'admin'})`).
  - Crear una sesión sin pasar por `/auth/login`.
- **Por qué funciona:**
  - `_accessToken` / `_currentUser` son `private` → fuera de la clase no
    son accesibles.
  - `accessToken` y `currentUser` son `asReadonly()` → exponen lectura
    pero NO el método `set()`.
  - `setSession` es `private` → la única forma de poblar el estado es
    pasar por uno de los tres métodos públicos (`login`, `register`,
    `refresh`), y los tres lo invocan únicamente con la respuesta del
    backend.
  - `isAuthenticated`, `userRole`, `isAdmin`, etc. son `computed` →
    derivados, no se pueden desincronizar de la fuente.
- **OWASP A08 cubierto:** la integridad del estado de sesión depende
  exclusivamente del backend; ningún componente puede falsificarla.

### 5. Logout robusto e idempotente

**Código:**
```ts
logout(): Observable<void> {
  const token = this._accessToken();
  if (!token) {
    this.clearSessionAndRedirect();
    return of(void 0);
  }

  return this.http.post('/api/v1/auth/logout', {}, {
    headers: { Authorization: `Bearer ${token}` },
    withCredentials: true
  }).pipe(
    timeout({ each: 3000 }),
    catchError(() => of(void 0)),
    finalize(() => this.clearSessionAndRedirect()),
    tap(() => void 0)
  ) as Observable<void>;
}
```

**Por qué es código seguro:**
- **Ataque que mitiga:** un atacante (o un fallo de red) que mantenga la
  sesión local viva más allá de lo que el usuario quería. "Hice logout
  pero el botón se quedó pensando 30 segundos y al final no pasó nada"
  → la sesión local sigue activa y, si el atacante recupera el control
  de la pestaña, sigue autenticado.
- **Defensas en cadena:**
  1. **`timeout({ each: 3000 })`** — si el backend tarda > 3 s, el cliente
     no espera. Evita UI bloqueada por servidor lento o caído.
  2. **`catchError(() => of(void 0))`** — si el POST falla (timeout, 5xx,
     red caída), no propaga el error. El usuario no necesita saber que
     el backend tuvo un problema; lo que importa es que la sesión local
     se limpie.
  3. **`finalize(() => this.clearSessionAndRedirect())`** — se ejecuta
     **siempre**, sea éxito, error o cancelación. **Garantía dura** de
     que el estado local queda limpio y el usuario va a `/login`.
  4. **No hay retry** — un fallo en logout no se reintenta. Reintentar
     amplificaría el problema si el backend está caído y, sobre todo,
     no es necesario: el cliente local ya está limpio; el backend
     limpiará el refresh token cuando el cliente vuelva a presentarse o
     cuando expire por `Max-Age=7d`.
- **Caso especial sin token:** si `_accessToken()` es null no hay sesión
  contra la que pelear; limpia y redirige sin tocar el backend. Evita
  un `401 Authorization missing` innecesario.

### 6. Sin tokens en URLs

**Código:**
```ts
this.http.post(  '/api/v1/auth/login', { email, password }, ...)
this.http.post('/api/v1/auth/refresh', {}, ...)
this.http.post('/api/v1/auth/logout', {}, { headers: { Authorization: `Bearer ${token}` }, ...})
```

**Por qué es código seguro:**
- **Ataques que mitiga:**
  - Tokens en query string aparecen en `Referer` headers cuando se
    cargan recursos externos (imágenes, scripts) — fuga inmediata.
  - Quedan en logs de proxies, CDNs, web servers.
  - Aparecen en el historial del navegador.
- **Aquí ninguno de esos vectores existe:** credenciales y tokens
  viajan exclusivamente como `JSON body` o como header `Authorization`.

### 7. Siempre `Bearer` en `Authorization`, nunca custom

**Código:**
```ts
headers: { Authorization: `Bearer ${token}` }
```

- Estándar RFC 6750. Permite que infraestructura intermedia (proxies,
  WAFs) lo identifique como credencial y lo trate con cuidado (no log,
  enmascarar). Headers custom como `X-My-Token` no reciben ese trato
  por defecto.

---

## Lo que NO está en este archivo (y por qué eso también es correcto)

El `AuthService` deliberadamente **no** se ocupa de:

1. **Adjuntar el `Authorization` header en cada request** → eso lo hace
   el `authInterceptor`. Separación de responsabilidades: el servicio
   custodia el estado, el interceptor lo usa.
2. **Manejar 401 → refresh → reintento** → también el interceptor. El
   servicio solo expone `refresh()` con su gate; el interceptor decide
   cuándo invocarlo.
3. **Loguear errores con sanitización** → eso lo hace `SafeLogger` vía
   `errorInterceptor`. Si el `AuthService` logueara directamente,
   podría imprimir el access token en consola (bug clásico). Aquí
   simplemente no logueamos nada.
4. **Decidir si una ruta es accesible** → guards (`authGuard`,
   `rolesGuard`). El `AuthService` solo expone los signals, no toma
   decisiones de control de acceso.
5. **Validar la firma del JWT en cliente** → correcto NO hacerlo. El
   backend es la única fuente de verdad sobre la validez del token.
   Validar en cliente daría falsa sensación de seguridad y, peor,
   requeriría tener la clave pública de validación en el bundle (lo
   cual no es un problema criptográfico pero sí de superficie).

Esta delegación reduce la superficie del archivo y minimiza la
posibilidad de bugs cruzados. Cada responsabilidad está en un único
sitio.

---

## Hallazgos menores (no son vulnerabilidades)

### H1 — URLs hardcodeadas en lugar de `environment.apiBaseUrl`

```ts
this.http.post<AuthResponse>('/api/v1/auth/login', ...)
```

**Impacto:** ninguno hoy (el proxy de dev y el setup mismo-dominio en
prod cubren ambos casos). Pero si en el futuro se quiere apuntar a un
backend en otro dominio (`https://api.clinica.cl`) habrá que tocar este
archivo, mientras que `DashboardService` lo absorberá automáticamente
con `environment.apiBaseUrl`.

**Recomendación:** sustituir por
```ts
this.http.post<AuthResponse>(`${environment.apiBaseUrl}/auth/login`, ...)
```
para mantener consistencia con `DashboardService`. Cambio cosmético, no
de seguridad.

### H2 — `tap(() => void 0)` y cast `as Observable<void>` en `logout()`

El cast manual y el `tap` que no hace nada son indicios de que la
forma del observable se está manipulando para satisfacer al compilador.
No es inseguro, pero un `map(() => void 0)` en lugar del `tap` haría el
código más explícito.

**Impacto seguridad:** ninguno.
**Impacto mantenibilidad:** bajo.

### H3 — `setSession` confía ciegamente en la respuesta

```ts
private setSession(authResponse: AuthResponse): void {
  this._accessToken.set(authResponse.accessToken);
  this._currentUser.set(authResponse.user);
}
```

Si el backend devolviera `accessToken: null` o `user: null` (no
debería, pero teóricamente), el estado local quedaría parcialmente
poblado.

**Mitigación posible:** validación defensiva.
```ts
if (!authResponse.accessToken || !authResponse.user) {
  throw new Error('Invalid auth response');
}
```

**Impacto:** muy bajo. El backend está bajo nuestro control y su contrato
está tipado en `AuthResponse`. La validación añadiría ruido sin un
beneficio real.

### H4 — No hay re-validación en `visibilitychange`

Si el usuario deja la pestaña abierta 8 horas y vuelve, el primer
request tras volver recibirá 401 y disparará el refresh
(comportamiento correcto). Sin embargo, durante esa primera petición
fallida hay una pequeña ventana donde la UI muestra un estado optimista
con el access token caducado.

**Mitigación opcional:** un `effect` que escuche
`document.visibilityState` y dispare un `refresh()` proactivo al volver
a "visible".

**Impacto seguridad:** muy bajo (UX, no seguridad). El backend rechaza
cualquier petición con token expirado.

---

## Mejoras recomendadas, en orden de prioridad

| # | Cambio | Beneficio | Esfuerzo |
|---|---|---|---|
| 1 | Reemplazar URLs hardcodeadas por `environment.apiBaseUrl` | Mantenibilidad + portabilidad multi-entorno | 5 min |
| 2 | Cambiar `tap(() => void 0) as Observable<void>` por `map(() => undefined)` | Legibilidad | 2 min |
| 3 | Documentar en JSDoc el contrato del `setSession` privado | Documentación | 5 min |
| 4 | (Opcional) Refresh proactivo en `visibilitychange` | UX en sesiones largas | 30 min |

Ninguno de estos es un fix de seguridad — son mejoras de calidad de
código. El servicio cumple su función de seguridad correctamente tal
como está.

---

## Veredicto

**Sí, este archivo es código seguro.** Implementa el patrón de auth
para SPA recomendado por OWASP, con dos puntos finos especialmente
bien hechos:

1. **El `_isRefreshing$` gate + `shareReplay` resuelven la carrera del
   refresh token**, que es una vulnerabilidad **muy común** en SPAs con
   rotación. La mayoría de implementaciones que veo en producción
   tienen esto roto y los usuarios sufren deslogueos aleatorios bajo
   carga.
2. **La encapsulación del estado** (signals privados + readonly público
   + setter privado) hace que sea **mecánicamente imposible** que un
   componente cliente fabrique una sesión falsa sin pasar por el
   backend. Esto es A08 (Integrity) bien resuelto.

Los hallazgos enumerados son de **calidad de código**, no de seguridad.
El servicio puede pasar revisión de seguridad sin cambios funcionales.
