# Actividad 01 — `AuthService`

**Archivo de referencia:** `src/app/core/auth/auth.service.ts`
**Tiempo sugerido:** 25 minutos
**Modalidad:** 4 preguntas de selección múltiple + 1 pregunta abierta

---

## Instrucciones

1. Antes de responder, lee con atención el archivo `auth.service.ts`.
2. Las preguntas 1 a 4 son de **selección única**: marca con una "X" la
   alternativa correcta.
3. La pregunta 5 es **abierta**: responde en el espacio indicado.
   Justifica tu respuesta haciendo referencia a fragmentos concretos del
   código.
4. Puedes consultar la documentación oficial de Angular y los comentarios
   del propio archivo.

**Identificación**

- Nombre: ________________________________
- Curso / Sección: ________________________
- Fecha: __________________________________

---

## Pregunta 1 · Almacenamiento del access token

¿Cuál es la **principal razón de seguridad** por la que el `_accessToken`
se guarda en un `signal` (memoria del proceso) en lugar de en
`localStorage` o `sessionStorage`?

- [ ] **a)** Los signals son más rápidos de leer que `localStorage` y
  reducen el tiempo de renderizado.
- [ ] **b)** Cualquier script inyectado mediante un ataque XSS puede
  leer `localStorage` con `localStorage.getItem(...)`. Si el token
  estuviera ahí, el atacante podría exfiltrarlo y reutilizar la sesión.
- [ ] **c)** Angular v21 no permite que servicios `providedIn: 'root'`
  accedan a `localStorage`.
- [ ] **d)** `localStorage` está limitado a 4 KB por dominio y un JWT
  puede superar ese tamaño.

---

## Pregunta 2 · El gate `_isRefreshing$`

¿Cuál es el **propósito** del `BehaviorSubject` privado `_isRefreshing$`?

- [ ] **a)** Mostrar un spinner global mientras el `HttpClient` realiza
  cualquier petición.
- [ ] **b)** Detectar cuándo el usuario cierra la pestaña para invalidar
  la sesión en el backend.
- [ ] **c)** Servir como gate observable que el `authInterceptor`
  consulta para decidir si una nueva petición se envía o se encola
  hasta que termine el refresh en vuelo.
- [ ] **d)** Reemplazar automáticamente al `_accessToken` cuando este
  expire, sin necesidad de llamar a `/auth/refresh`.

---

## Pregunta 3 · El operador `shareReplay` en `refresh()`

```ts
this.refreshRequest$ = this.http.post<AuthResponse>('/api/v1/auth/refresh', ...)
  .pipe(
    tap(res => this.setSession(res)),
    finalize(() => { this.refreshRequest$ = null; this._isRefreshing$.next(false); }),
    shareReplay({ bufferSize: 1, refCount: true })
  );
```

¿Qué problema concreto evita el `shareReplay({ bufferSize: 1, refCount: true })`?

- [ ] **a)** Que el componente que llama a `refresh()` se renderice más
  de una vez por ciclo de change detection.
- [ ] **b)** Que se disparen múltiples `POST /auth/refresh` paralelos.
  El backend NestJS los interpretaría como reuso del refresh token y
  revocaría la sesión legítima.
- [ ] **c)** Que el JWT se serialice a disco antes de tiempo.
- [ ] **d)** Que el navegador realice una petición `OPTIONS` de
  preflight antes del POST.

---

## Pregunta 4 · Flags de la cookie del refresh token

El backend devuelve la cookie del refresh token con los flags
`HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth/refresh`.

¿Qué afirmación describe correctamente el efecto de **`HttpOnly`** y
**`SameSite=Strict`**?

- [ ] **a)** `HttpOnly` significa que la cookie solo viaja en HTTP (no
  HTTPS); `SameSite=Strict` significa que solo funciona en Chrome.
- [ ] **b)** `HttpOnly` impide que JavaScript del cliente la lea
  (mitiga el robo del refresh token vía XSS); `SameSite=Strict` impide
  que el navegador la envíe en peticiones cross-site (mitiga CSRF).
- [ ] **c)** Son flags decorativos sin efecto real — el navegador los
  ignora si no se acompañan de un CSRF token explícito en el body.
- [ ] **d)** `HttpOnly` cifra el contenido de la cookie en el cliente;
  `SameSite=Strict` la firma con la clave del servidor.

---

## Pregunta 5 · Pregunta abierta (justifica con fragmentos del código)

Observa la implementación del método `logout()`:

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

**Explica** por qué la limpieza de la sesión local
(`clearSessionAndRedirect()`) se coloca dentro de `finalize(...)`
**en lugar de** dentro del callback `next` del `subscribe()` de quien
llama a `logout()`. Tu respuesta debe:

1. Describir **al menos dos escenarios concretos** en los que la
   ubicación dentro de `finalize` cambia el comportamiento observable
   por el usuario respecto a haberlo puesto solo en `next`.
2. Mencionar el papel que juegan `timeout({ each: 3000 })` y
   `catchError(() => of(void 0))` en esa decisión.
3. Indicar qué **riesgo de seguridad** se materializaría si la limpieza
   local NO se ejecutara cuando el `POST /auth/logout` falla.

Espacio para responder:

```
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
________________________________________________________________
```
