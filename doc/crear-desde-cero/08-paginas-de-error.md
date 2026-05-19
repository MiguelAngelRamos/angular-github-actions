# 08 · Páginas de error 404 y 403

Componentes mínimos que renderizan los estados de error. Los usan tres
sitios:

- `errorInterceptor` redirige a `/403` ante un HTTP 403.
- `rolesGuard` redirige a `/403` cuando un usuario logueado entra a un
  área prohibida.
- `uuidParamsGuard` redirige a `/404` cuando recibe un UUID malformado.
- El wildcard `'**'` del router cae en `/404`.

---

## 1 — NotFoundComponent

### Generar

```bash
ng generate component shared/error-pages/not-found
```

> Ya está configurado en los schematics (paso 1) que los componentes
> usen SCSS y se llamen `*.component.ts`.

### `src/app/shared/error-pages/not-found/not-found.component.ts`

```ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { Location } from '@angular/common';
import { RouterLink } from '@angular/router';

//* Página de error 404. Se monta en la ruta '/404' y como wildcard '**'.
//* uuid-params.guard.ts redirige aquí con `skipLocationChange:true` cuando
//* detecta un UUID malformado en la URL — por eso también ofrecemos un
//* botón "Volver" usando Location.back() en lugar de router.navigate, así
//* el usuario regresa al estado anterior aunque la URL prohibida no esté
//* en el historial.
@Component({
  selector: 'app-not-found',
  imports: [RouterLink],
  templateUrl: './not-found.component.html',
  styleUrl: './not-found.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class NotFoundComponent {
  private readonly location = inject(Location);

  protected goBack(): void {
    this.location.back();
  }
}
```

### `src/app/shared/error-pages/not-found/not-found.component.html`

```html
<section class="d-flex align-items-center justify-content-center min-vh-100 bg-body-tertiary px-3">
  <div class="text-center">
    <p class="display-1 fw-bold text-primary mb-2">404</p>
    <h1 class="h3 mb-3">Página no encontrada</h1>
    <p class="text-secondary mb-4">
      La ruta que intentas abrir no existe o ya no está disponible.
    </p>
    <div class="d-flex gap-2 justify-content-center">
      <button type="button" class="btn btn-outline-secondary" (click)="goBack()">
        Volver
      </button>
      <a routerLink="/dashboard" class="btn btn-primary">Ir al panel</a>
    </div>
  </div>
</section>
```

### `src/app/shared/error-pages/not-found/not-found.component.scss`

```scss
:host {
  display: block;
}
```

---

## 2 — ForbiddenComponent

### Generar

```bash
ng generate component shared/error-pages/forbidden
```

### `src/app/shared/error-pages/forbidden/forbidden.component.ts`

```ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { Location } from '@angular/common';
import { RouterLink } from '@angular/router';

//* Página de error 403. La utilizan dos sitios:
//*   1) errorInterceptor: redirige aquí cuando una respuesta HTTP devuelve 403
//*      (ej. un paciente intenta GET /patients listando todos — solo admin).
//*   2) rolesGuard: navega aquí con skipLocationChange cuando un usuario
//*      autenticado intenta entrar a un área que no le corresponde
//*      (ej. patient intenta abrir /admin/dashboard).
//*
//* OWASP A01 — el mensaje es genérico ("no tienes permiso") y NO revela
//* qué rol haría falta para ver el recurso. Esto evita que un usuario
//* enumere áreas privilegiadas observando los mensajes de error.
@Component({
  selector: 'app-forbidden',
  imports: [RouterLink],
  templateUrl: './forbidden.component.html',
  styleUrl: './forbidden.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ForbiddenComponent {
  private readonly location = inject(Location);

  protected goBack(): void {
    this.location.back();
  }
}
```

### `src/app/shared/error-pages/forbidden/forbidden.component.html`

```html
<section class="d-flex align-items-center justify-content-center min-vh-100 bg-body-tertiary px-3">
  <div class="text-center">
    <p class="display-1 fw-bold text-danger mb-2">403</p>
    <h1 class="h3 mb-3">Acceso denegado</h1>
    <p class="text-secondary mb-4">
      No tienes permisos para acceder a esta sección.
    </p>
    <div class="d-flex gap-2 justify-content-center">
      <button type="button" class="btn btn-outline-secondary" (click)="goBack()">
        Volver
      </button>
      <a routerLink="/dashboard" class="btn btn-primary">Ir a mi panel</a>
    </div>
  </div>
</section>
```

### `src/app/shared/error-pages/forbidden/forbidden.component.scss`

```scss
:host {
  display: block;
}
```

---

## Notas clave del diseño

- **Bootstrap utilities** (`min-vh-100`, `d-flex`, `text-primary`,
  `display-1`) — todo el centrado y la tipografía vienen del CSS de
  Bootstrap. No hay SCSS propio más allá del `:host` que asegura que el
  componente sea un block element.

- **Botón "Volver"** usa `Location.back()` en lugar de
  `router.navigate(['..'])` porque `skipLocationChange:true` (con el que
  el guard nos trajo aquí) deja la URL anterior fuera del historial. La
  navegación nativa del navegador la resuelve sin problemas.

- **El SCSS está casi vacío** a propósito. El paso 15 (Tokyo Night)
  sobrescribirá los colores de Bootstrap a nivel global, así que estas
  páginas heredarán el tema sin tocar su SCSS.

---

## Siguiente paso

Continuar con **[09-auth-login.md](09-auth-login.md)** — el componente de
login con Reactive Forms, signals y mensajes OWASP-friendly.
