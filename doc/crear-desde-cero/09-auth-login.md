# 09 · LoginComponent

Formulario de login con `Reactive Forms`, signals para el estado de UI y
manejo de errores OWASP-friendly (mensajes genéricos para no enumerar
emails, botón deshabilitado durante el request, manejo del 429 del
rate-limiter del backend).

> **Requiere:** haber completado el paso 04 (`AuthService`).

---

## Generar

```bash
ng generate component features/auth/login
```

---

## Código completo

### `src/app/features/auth/login/login.component.ts`

```ts
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import {
  FormBuilder,
  ReactiveFormsModule,
  Validators,
} from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { HttpErrorResponse } from '@angular/common/http';
import { finalize } from 'rxjs';
import { AuthService } from '../../../core/auth/auth.service';

@Component({
  selector: 'app-login',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './login.component.html',
  styleUrl: './login.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class LoginComponent {
  //* `inject()` por encima del constructor: cumple con la convención del
  //* CLAUDE.md del proyecto y permite que las clases sean tree-shakable y
  //* compatibles con migraciones futuras a inyección zoneless.
  private readonly formBuilder = inject(FormBuilder);
  private readonly authService = inject(AuthService);
  private readonly router = inject(Router);

  //* OWASP A07 (Authentication Failures) — Validators.email es relativamente
  //* permisivo (sigue HTML5). El backend valida con class-validator y es la
  //* fuente de verdad; aquí solo bloqueamos el envío evidente para mejorar UX.
  //* La longitud mínima de password en frontend NO debe ser inferior a la del
  //* backend — si el back exige 8, aquí también pedimos 8 para que el usuario
  //* no envíe un valor que sabemos que va a fallar.
  protected readonly loginForm = this.formBuilder.nonNullable.group({
    email: ['', [Validators.required, Validators.email, Validators.maxLength(254)]],
    password: ['', [Validators.required, Validators.minLength(8), Validators.maxLength(128)]],
  });

  //* Signals para estado de UI — siguen las convenciones de Angular v20+ y
  //* del CLAUDE.md del proyecto. `isSubmitting` deshabilita el botón mientras
  //* la petición está en vuelo, lo que cumple con OWASP A04 al evitar:
  //*   - Doble envío del formulario (un click impaciente lanza dos POST /login)
  //*   - Amplificación de tráfico contra el rate-limiter del backend (5/min)
  protected readonly isSubmitting = signal(false);
  protected readonly serverErrorMessage = signal<string | null>(null);

  //* Toggle de visibilidad de password — accesibilidad y prevención de typos
  //* sin guardar la password en variable separada (sigue ligada al FormControl).
  protected readonly isPasswordVisible = signal(false);

  protected togglePasswordVisibility(): void {
    this.isPasswordVisible.update(previousState => !previousState);
  }

  protected onSubmit(): void {
    //* OWASP A04 (Insecure Design) — re-marcamos el formulario como tocado
    //* para que los mensajes de validación se muestren incluso si el usuario
    //* dispara el submit con Enter sin haber tocado los campos.
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    if (this.isSubmitting()) return;

    this.isSubmitting.set(true);
    this.serverErrorMessage.set(null);

    const { email, password } = this.loginForm.getRawValue();

    this.authService
      .login(email, password)
      .pipe(finalize(() => this.isSubmitting.set(false)))
      .subscribe({
        //* En éxito redirigimos a /dashboard. El roleRedirectGuard de esa ruta
        //* leerá el rol del signal `currentUser` (que AuthService.setSession
        //* acaba de poblar dentro del tap del observable) y enviará al usuario
        //* a /admin/dashboard o /patient/dashboard.
        next: () => this.router.navigate(['/dashboard']),
        error: (errorResponse: HttpErrorResponse) =>
          this.serverErrorMessage.set(this.toUserFacingMessage(errorResponse)),
      });
  }

  //* OWASP A07 (Authentication Failures) — mensajes genéricos.
  //* NUNCA decimos "email no encontrado" vs "password incorrecta": ese
  //* detalle permitiría a un atacante enumerar emails registrados en la
  //* clínica (escenario de privacidad médica además de seguridad).
  //* Tampoco mostramos `error.error.message` directamente porque el backend
  //* puede devolver mensajes de validación con detalle interno.
  private toUserFacingMessage(errorResponse: HttpErrorResponse): string {
    if (errorResponse.status === 401) {
      return 'Credenciales inválidas. Verifica tu email y contraseña.';
    }
    if (errorResponse.status === 429) {
      //* OWASP A04 — el backend devuelve 429 cuando se supera el rate limit
      //* (5 intentos/minuto). Damos al usuario un mensaje accionable.
      return 'Demasiados intentos. Espera un minuto antes de volver a intentarlo.';
    }
    if (errorResponse.status === 0) {
      return 'No se pudo conectar con el servidor. Revisa tu conexión.';
    }
    return 'Ocurrió un error inesperado. Intenta de nuevo más tarde.';
  }
}
```

### `src/app/features/auth/login/login.component.html`

```html
<section class="auth-shell">
  <div class="auth-card p-4 p-md-5">
    <div class="auth-card__brand">
      <span class="auth-card__brand__dot" aria-hidden="true"></span>
      <span>Clínica</span>
    </div>

    <h1 class="auth-title">Bienvenido</h1>
    <p class="auth-subtitle">Inicia sesión para acceder a tu panel</p>

    @if (serverErrorMessage(); as errorMessage) {
      <div
        class="alert alert-danger d-flex align-items-start gap-2 mb-3"
        role="alert"
        aria-live="polite"
      >
        <span aria-hidden="true">⚠</span>
        <span>{{ errorMessage }}</span>
      </div>
    }

    <form [formGroup]="loginForm" (ngSubmit)="onSubmit()" novalidate>
      <div class="mb-3">
        <label for="login-email" class="form-label">Email</label>
        <input
          id="login-email"
          type="email"
          class="form-control"
          formControlName="email"
          autocomplete="username"
          inputmode="email"
          spellcheck="false"
          autocapitalize="off"
          [attr.aria-invalid]="loginForm.controls.email.invalid && loginForm.controls.email.touched"
          aria-describedby="login-email-help"
        />
        @if (loginForm.controls.email.touched && loginForm.controls.email.invalid) {
          <div id="login-email-help" class="invalid-feedback d-block">
            @if (loginForm.controls.email.errors?.['required']) {
              El email es obligatorio.
            } @else if (loginForm.controls.email.errors?.['email']) {
              Ingresa un email válido.
            }
          </div>
        }
      </div>

      <div class="mb-4">
        <label for="login-password" class="form-label">Contraseña</label>
        <div class="input-group">
          <input
            id="login-password"
            [type]="isPasswordVisible() ? 'text' : 'password'"
            class="form-control"
            formControlName="password"
            autocomplete="current-password"
            spellcheck="false"
            [attr.aria-invalid]="loginForm.controls.password.invalid && loginForm.controls.password.touched"
            aria-describedby="login-password-help"
          />
          <button
            type="button"
            class="btn btn-outline-secondary"
            (click)="togglePasswordVisibility()"
            [attr.aria-pressed]="isPasswordVisible()"
            [attr.aria-label]="isPasswordVisible() ? 'Ocultar contraseña' : 'Mostrar contraseña'"
          >
            {{ isPasswordVisible() ? 'Ocultar' : 'Mostrar' }}
          </button>
        </div>
        @if (loginForm.controls.password.touched && loginForm.controls.password.invalid) {
          <div id="login-password-help" class="invalid-feedback d-block">
            @if (loginForm.controls.password.errors?.['required']) {
              La contraseña es obligatoria.
            } @else if (loginForm.controls.password.errors?.['minlength']) {
              La contraseña debe tener al menos 8 caracteres.
            }
          </div>
        }
      </div>

      <button
        type="submit"
        class="btn btn-primary w-100 mb-3"
        [disabled]="isSubmitting()"
      >
        @if (isSubmitting()) {
          <span class="spinner-border spinner-border-sm me-2" aria-hidden="true"></span>
          <span>Ingresando...</span>
        } @else {
          <span>Iniciar sesión</span>
        }
      </button>

      <p class="text-center mb-0 small text-tk-soft">
        ¿No tienes cuenta?
        <a routerLink="/register" class="link-primary">Regístrate</a>
      </p>
    </form>
  </div>
</section>
```

### `src/app/features/auth/login/login.component.scss`

```scss
:host {
  display: block;
}

.auth-shell {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
  background:
    radial-gradient(circle at 15% 20%, rgba(var(--tk-blue-rgb), 0.18), transparent 45%),
    radial-gradient(circle at 85% 80%, rgba(187, 154, 247, 0.15), transparent 45%),
    var(--tk-bg);
}

.auth-card {
  width: 100%;
  max-width: 26rem;
  background: var(--tk-bg-panel);
  border: 1px solid var(--tk-border);
  border-radius: var(--tk-radius-lg);
  box-shadow: var(--tk-shadow-lg);
}

.auth-card__brand {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  margin-bottom: 1.5rem;
  color: var(--tk-fg);
  font-weight: 600;

  &__dot {
    width: 0.7rem;
    height: 0.7rem;
    border-radius: 50%;
    background: var(--tk-blue);
    box-shadow: 0 0 12px rgba(var(--tk-blue-rgb), 0.6);
  }
}

.auth-title {
  text-align: center;
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--tk-fg);
  margin-bottom: 0.5rem;
}

.auth-subtitle {
  text-align: center;
  color: var(--tk-fg-soft);
  font-size: 0.95rem;
  margin-bottom: 2rem;
}

.auth-card .invalid-feedback {
  color: var(--tk-red);
  font-size: 0.825rem;
}
```

> Las variables `--tk-*` y `--bs-*` se definen en `src/styles.scss` en el
> paso 15. Si compilas ahora, los `var(--tk-blue-rgb)` se renderizarán como
> string vacío y la página se verá sin colores — eso se corrige al final.

---

## Notas clave del diseño

- **`inject()` no constructor injection** — convención del CLAUDE.md.

- **`formBuilder.nonNullable.group(...)`** — todos los controles se tipan
  como no-nulos. Permite hacer `getRawValue()` sin tener que filtrar
  `null`.

- **Validators.maxLength(254)** en email — RFC 5321 fija esa longitud
  máxima. Bloqueamos basura sin tener que tocar el backend.

- **`role="alert"` + `aria-live="polite"`** en el banner de error —
  lectores de pantalla anuncian el mensaje cuando aparece, sin
  interrumpir.

- **`autocomplete="username"`** en el email y `autocomplete="current-password"`
  en la contraseña — los gestores de contraseñas (1Password,
  Bitwarden, etc.) reconocen este formulario como "login existente" y
  ofrecen autocompletar con la cuenta correcta.

- **`spellcheck="false"`** en password — algunos navegadores envían el
  texto al servicio de corrección ortográfica si está activo. En un
  campo de password eso es una fuga.

- **`[type]="isPasswordVisible() ? 'text' : 'password'"`** — toggle
  show/hide. Algunos linters quejan que `autocomplete="current-password"`
  no encaja con `type="text"`, pero es el patrón recomendado por la WAI:
  conservar el autocomplete fijo aunque el tipo cambie.

---

## Siguiente paso

Continuar con **[10-auth-register.md](10-auth-register.md)** — el
componente de registro con la misma política de password que el backend.
