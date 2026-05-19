# Clave de corrección — Actividad 01 · `AuthService`

**Uso interno del docente.** No distribuir junto con el cuestionario.

**Distribución de puntaje sugerida:** 4 preguntas cerradas × 1 pt = 4 pts;
1 pregunta abierta = 3 pts (1 pt por cada criterio cumplido).
Total: **7 puntos** (escalable a 10 ó 100 según política del curso).

---

## Pregunta 1 · Almacenamiento del access token

**Respuesta correcta: `b)`**

> Cualquier script inyectado mediante un ataque XSS puede leer
> `localStorage` con `localStorage.getItem(...)`. Si el token estuviera
> ahí, el atacante podría exfiltrarlo y reutilizar la sesión.

**Justificación:**
- Patrón recomendado por OWASP para SPAs: access token efímero en
  memoria + refresh token como cookie `HttpOnly`.
- Comentario explícito en el código del propio servicio (líneas 91–106
  del `auth.service.ts`):
  > *"Si lo guardáramos en localStorage, cualquier script inyectado
  > mediante un ataque XSS podría leerlo y usurpar la sesión del usuario
  > de forma silenciosa."*

**Distractores y por qué son falsos:**
- `a)` Velocidad NO es el motivo. La diferencia entre signal y
  `localStorage` es despreciable en este contexto.
- `c)` Falso técnicamente — Angular sí permite acceder a `localStorage`
  desde un servicio `providedIn: 'root'`.
- `d)` El límite de `localStorage` es ~5 MB por origen, no 4 KB. Un JWT
  típico ocupa < 1 KB.

---

## Pregunta 2 · El gate `_isRefreshing$`

**Respuesta correcta: `c)`**

> Servir como gate observable que el `authInterceptor` consulta para
> decidir si una nueva petición se envía o se encola hasta que termine
> el refresh en vuelo.

**Justificación:**
- Comentario `H-02` en el propio archivo:
  > *"gate observable que indica si hay un refresh en vuelo. El
  > interceptor lo observa para encolar peticiones nuevas en lugar de
  > dispararlas con el token viejo (que provocaría un segundo POST
  > /auth/refresh y la consiguiente detección de reuso del refresh
  > token en NestJS)."*
- El método público `isRefreshing(): boolean` y el observable
  `isRefreshing$` exponen el estado del gate al exterior, justo para
  que el `authInterceptor` lo consulte.

**Distractores y por qué son falsos:**
- `a)` No hay spinner global aquí. El `BehaviorSubject` se usa para
  control de flujo HTTP, no para UI.
- `b)` El cierre de pestaña lo gestionaría algo como un
  `LogoutBeaconService`, no este `BehaviorSubject`.
- `d)` El reemplazo del access token lo hace `setSession()` tras el
  POST. El `_isRefreshing$` es solo el indicador del estado.

---

## Pregunta 3 · El operador `shareReplay` en `refresh()`

**Respuesta correcta: `b)`**

> Que se disparen múltiples `POST /auth/refresh` paralelos. El backend
> NestJS los interpretaría como reuso del refresh token y revocaría la
> sesión legítima.

**Justificación:**
- Si N peticiones reciben 401 a la vez y todas llaman a `refresh()`,
  sin `shareReplay` cada suscriptor crearía su propia llamada HTTP. El
  primer POST rota el refresh token; los siguientes llegan con el token
  ya marcado como usado → el backend (con detección de "refresh token
  reuse") revoca toda la familia de tokens.
- `bufferSize: 1` retiene la última emisión para nuevos suscriptores.
- `refCount: true` hace que el observable subyacente solo se mantenga
  vivo mientras hay al menos un suscriptor.
- Comentario en el código:
  > *"comparte la misma respuesta entre múltiples suscriptores y evita
  > repetir la petición si ya se ha hecho"*.

**Distractores y por qué son falsos:**
- `a)` `shareReplay` no afecta al ciclo de change detection del
  componente. Es un operador de RxJS sobre el flujo HTTP.
- `c)` No existe serialización a disco aquí. El JWT vive en memoria.
- `d)` El `OPTIONS` de preflight lo decide el navegador en función de
  CORS y headers, no `shareReplay`.

---

## Pregunta 4 · Flags de la cookie del refresh token

**Respuesta correcta: `b)`**

> `HttpOnly` impide que JavaScript del cliente la lea (mitiga el robo
> del refresh token vía XSS); `SameSite=Strict` impide que el navegador
> la envíe en peticiones cross-site (mitiga CSRF).

**Justificación:**
- `HttpOnly`: la cookie no aparece en `document.cookie` ni en ningún API
  de JavaScript. Un payload XSS NO puede leerla.
- `SameSite=Strict`: el navegador solo incluye la cookie cuando el
  origen de la petición coincide con el dominio de la cookie. Una página
  atacante no puede provocar que la víctima envíe la cookie con un
  formulario auto-enviado o un `<img src=...>`.
- Combinados, son la base del patrón de auth para SPAs sin
  almacenamiento accesible desde JS.

**Distractores y por qué son falsos:**
- `a)` Confusión léxica clásica. `HttpOnly` no tiene relación con HTTP
  vs HTTPS (eso lo controla `Secure`). `SameSite` es estándar W3C, no
  específico de Chrome.
- `c)` Falso radical. Los flags son aplicados por TODOS los navegadores
  modernos. El uso de un CSRF token explícito sería complementario, no
  necesario aquí gracias a `SameSite=Strict`.
- `d)` Ni cifrado ni firma. La cookie viaja en claro dentro del cuerpo
  del request (la confidencialidad la da TLS, no estos flags).

---

## Pregunta 5 · Pregunta abierta · Rúbrica

**Respuesta esperada (puntos clave):**

La limpieza está en `finalize` porque `finalize` se ejecuta **siempre**:
en éxito, en error y en cancelación / unsubscribe. Si la pusiéramos en
`next`, solo correría cuando el `POST /auth/logout` responde 2xx —
cualquier fallo dejaría al cliente con sesión local activa.

### Criterios de evaluación

#### Criterio 1 (1 pt) — Dos escenarios concretos donde `finalize` se diferencia de `next`

Se acepta cualquier combinación de los siguientes:

- **Escenario A — backend caído / red inaccesible:** el POST falla con
  `status: 0`. `catchError(() => of(void 0))` lo convierte en un
  Observable de éxito vacío, así que el `next` SÍ se ejecutaría aquí
  (truco del catchError). Pero **sin** ese `catchError`, el error
  saltaría `next` y solo `finalize` se ejecutaría.
- **Escenario B — timeout (servidor lento):** `timeout({ each: 3000 })`
  emite un `TimeoutError` después de 3 s. Sin `catchError`, ese error
  saltaría `next`. Con `catchError`, lo absorbe. En ambos casos
  `finalize` corre.
- **Escenario C — el componente que llamó a `logout()` se desmonta y
  hace `unsubscribe`** (p. ej. el usuario hace clic en logout y luego
  navega rápidamente a otra ruta antes de que el POST termine). En un
  unsubscribe, NI `next` NI `error` se ejecutan, **pero `finalize` sí**.
- **Escenario D — el subscribe del componente solo declara `error` y no
  `next`** (o viceversa). Si la limpieza estuviera en `next` del caller,
  desaparecería. `finalize` está dentro del propio servicio: no depende
  de cómo se suscriba el caller.

> Para conceder el punto, el alumno debe nombrar **dos** escenarios y
> describir el comportamiento observable, no solo decir "puede haber
> error".

#### Criterio 2 (1 pt) — Papel de `timeout` y `catchError`

Respuesta esperada:

- `timeout({ each: 3000 })` — corta la espera si el backend no responde
  en 3 segundos. Sin él, el método `logout()` podría quedar pendiente
  indefinidamente, dejando al usuario en pantalla "Cerrando sesión..."
  y con sesión local activa.
- `catchError(() => of(void 0))` — convierte cualquier error (timeout,
  4xx, 5xx, red) en un Observable que emite y completa. Sin él, el
  `Observable<void>` devuelto por `logout()` propagaría el error y
  obligaría al caller a manejarlo en `error`. La filosofía aquí es que
  `logout()` **nunca falla desde el punto de vista del cliente**:
  pase lo que pase con el backend, la sesión local se limpia.
- El conjunto **timeout + catchError + finalize** garantiza que la
  cadena complete de forma controlada y `clearSessionAndRedirect`
  siempre se ejecute.

> Para conceder el punto, el alumno debe identificar al menos uno de
> los dos operadores correctamente. Mejor si menciona los dos.

#### Criterio 3 (1 pt) — Riesgo de seguridad si la limpieza no ocurriera

Respuesta esperada:

Si el `POST /auth/logout` falla y la limpieza local NO se ejecuta:

- El `_accessToken` permanece en memoria → cualquier petición posterior
  desde la pestaña sigue saliendo con el `Authorization: Bearer ...`
  válido (mientras no expire por TTL del JWT).
- El usuario **cree** que cerró sesión, pero la pestaña sigue
  autenticada. Si entrega el equipo, deja la pantalla compartida o un
  atacante toma control vía XSS, dispone de toda la ventana de TTL del
  access token (~15 min según el comentario del backend) para actuar
  como el usuario.
- En el peor caso, el atacante puede iniciar otro `refresh()` durante
  ese tiempo y prolongar el acceso, ya que la cookie HttpOnly del
  refresh sigue presente en el navegador (el backend solo la invalida
  cuando recibe el `POST /auth/logout` con éxito).
- Propiedades violadas: **integridad** del estado de sesión (lo que el
  usuario cree no coincide con la realidad) y **confidencialidad**
  (acceso prolongado no autorizado).

> Para conceder el punto, el alumno debe mencionar concretamente que
> la sesión local seguiría activa (no basta con "es inseguro"). Mejor
> si añade el detalle del refresh token o de la ventana de TTL.

### Notas para el docente

- **No penalizar** si el alumno no menciona explícitamente RxJS por su
  nombre, siempre que describa el comportamiento (éxito / error /
  cancelación) correctamente.
- **Penalizar parcialmente** (medio punto) si el alumno explica
  correctamente el "qué" pero no aterriza el "por qué" en términos de
  un ataque o riesgo concreto en el criterio 3.
- **Bonus opcional (+0.5 pt)** si el alumno señala que mover la
  limpieza al `subscribe` del caller la repetiría en cada llamador y
  abriría la posibilidad de olvidar la limpieza en algún sitio.

---

## Tabla de pesos finales

| Pregunta | Tipo | Puntos |
|---|---|---|
| 1 | Selección única | 1.0 |
| 2 | Selección única | 1.0 |
| 3 | Selección única | 1.0 |
| 4 | Selección única | 1.0 |
| 5 | Abierta (3 criterios × 1 pt) | 3.0 |
| **Total** | | **7.0** |

Conversión sugerida a base 10: `nota = (puntaje / 7) × 10`.
Conversión sugerida a base 100: `nota = (puntaje / 7) × 100`.
