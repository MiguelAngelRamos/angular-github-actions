# 10 · RegisterComponent

Formulario de registro. Mismo patrón que el login pero con:
- Validador de coincidencia de password.
- Política de password idéntica al regex del backend NestJS, con feedback
  en vivo.
- Mensaje específico para el 409 (email duplicado).

> **Requiere:** haber completado el paso 04 (`AuthService`).

---

## Generar

```bash
ng generate component features/auth/register
```

---

## Código completo

### `src/app/features/auth/register/register.component.ts`

```ts
import { ChangeDetectionStrategy, Component, computed, inject, signal } from '@angular/core';
import {
  AbstractControl,
  FormBuilder,
  ReactiveFormsModule,
  ValidationErrors,
  ValidatorFn,
  Validators,
} from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { HttpErrorResponse } from '@angular/common/http';
import { finalize } from 'rxjs';
import { AuthService } from '../../../core/auth/auth.service';

//* OWASP A07 (Authentication Failures) — la regex de password debe coincidir
//* EXACTAMENTE con la del backend (`clinic-api/src/auth/dto/register.dto.ts`).
//* El conjunto de caracteres especiales aceptados es estrictamente @$!%*?&;
//* otros símbolos como `#` o `-` NO son válidos en el servidor. Si las regex
//* divergen, un usuario podría pasar la validación del cliente y recibir un
//* 400 confuso del backend.
//*
//* Por qué replicar la regex en cliente:
//*   - UX: feedback inmediato sin viajar al servidor (mejor que esperar el 400).
//*   - NO es seguridad: el backend es la única frontera real (ValidationPipe
//*     con forbidNonWhitelisted lo refuerza). Aquí solo evitamos un round-trip.
const PASSWORD_POLICY_REGEX =
  /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;

//* Validador a nivel de grupo: confirma que `password` y `passwordConfirmation`
//* coinciden. Vive en el grupo, no en el control, porque necesita comparar dos
//* controles hermanos. Se ejecuta cada vez que cualquiera de los dos cambia.
const matchPasswordsValidator: ValidatorFn = (
  formGroup: AbstractControl,
): ValidationErrors | null => {
  const password = formGroup.get('password')?.value;
  const passwordConfirmation = formGroup.get('passwordConfirmation')?.value;
  if (!password || !passwordConfirmation) return null;
  return password === passwordConfirmation ? null : { passwordMismatch: true };
};

@Component({
  selector: 'app-register',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './register.component.html',
  styleUrl: './register.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class RegisterComponent {
  private readonly formBuilder = inject(FormBuilder);
  private readonly authService = inject(AuthService);
  private readonly router = inject(Router);

  //* OWASP A04 (Insecure Design) — política de password explícita y
  //* sincronizada con el backend. El usuario ve los requisitos ANTES de
  //* equivocarse; no se los esconde para "ahorrar UI".
  protected readonly registerForm = this.formBuilder.nonNullable.group(
    {
      email: ['', [Validators.required, Validators.email, Validators.maxLength(254)]],
      password: [
        '',
        [
          Validators.required,
          Validators.minLength(8),
          Validators.maxLength(128),
          Validators.pattern(PASSWORD_POLICY_REGEX),
        ],
      ],
      passwordConfirmation: ['', [Validators.required]],
    },
    { validators: matchPasswordsValidator },
  );

  protected readonly isSubmitting = signal(false);
  protected readonly serverErrorMessage = signal<string | null>(null);
  protected readonly isPasswordVisible = signal(false);

  //* `computed` derivado del valor del form para mostrar checks de política
  //* en vivo. Se recalcula automáticamente cuando el control cambia gracias
  //* a la suscripción al `valueChanges` que aún no hicimos — más abajo.
  protected readonly passwordValue = signal('');

  protected readonly hasUppercase = computed(() => /[A-Z]/.test(this.passwordValue()));
  protected readonly hasLowercase = computed(() => /[a-z]/.test(this.passwordValue()));
  protected readonly hasDigit = computed(() => /\d/.test(this.passwordValue()));
  protected readonly hasSpecialChar = computed(() => /[@$!%*?&]/.test(this.passwordValue()));
  protected readonly hasMinLength = computed(() => this.passwordValue().length >= 8);

  constructor() {
    //* Sincronizamos el signal con el valor del control sin usar effect()
    //* sobre formularios externos: simplemente nos suscribimos a valueChanges.
    //* No nos preocupa el unsubscribe porque el componente y el form viven
    //* exactamente el mismo tiempo (Angular destruye ambos juntos).
    this.registerForm.controls.password.valueChanges.subscribe(passwordValue =>
      this.passwordValue.set(passwordValue ?? ''),
    );
  }

  protected togglePasswordVisibility(): void {
    this.isPasswordVisible.update(previousState => !previousState);
  }

  protected onSubmit(): void {
    if (this.registerForm.invalid) {
      this.registerForm.markAllAsTouched();
      return;
    }

    if (this.isSubmitting()) return;

    this.isSubmitting.set(true);
    this.serverErrorMessage.set(null);

    const { email, password } = this.registerForm.getRawValue();

    //* OWASP A01 (Broken Access Control) — Nota: el frontend NUNCA envía
    //* el campo `role`. El backend lo asigna en el servidor (ver registerDto:
    //* "RegisterDto deja de extender CreateUserDto"). Aunque un atacante
    //* manipule el bundle para enviar `role: 'admin'`, el ValidationPipe
    //* del NestJS lo elimina (whitelist:true) o lo rechaza (forbidNonWhitelisted).
    this.authService
      .register(email, password)
      .pipe(finalize(() => this.isSubmitting.set(false)))
      .subscribe({
        next: () => this.router.navigate(['/dashboard']),
        error: (errorResponse: HttpErrorResponse) =>
          this.serverErrorMessage.set(this.toUserFacingMessage(errorResponse)),
      });
  }

  private toUserFacingMessage(errorResponse: HttpErrorResponse): string {
    //* OWASP A07 — el backend devuelve 409 cuando el email ya existe. Aquí
    //* SÍ podemos ser específicos: el usuario está tratando de crear su
    //* propia cuenta, no autenticarse, y necesita saber que debe ir al login.
    if (errorResponse.status === 409) {
      return 'Este email ya está registrado. Si es tuyo, inicia sesión.';
    }
    if (errorResponse.status === 400) {
      return 'Los datos ingresados no son válidos. Revisa el formulario.';
    }
    if (errorResponse.status === 429) {
      return 'Demasiados intentos de registro. Inténtalo de nuevo más tarde.';
    }
    if (errorResponse.status === 0) {
      return 'No se pudo conectar con el servidor. Revisa tu conexión.';
    }
    return 'Ocurrió un error inesperado. Intenta de nuevo más tarde.';
  }
}
```

### `src/app/features/auth/register/register.component.html`

```html
<section class="auth-shell">
  <div class="auth-card p-4 p-md-5">
    <div class="auth-card__brand">
      <span class="auth-card__brand__dot" aria-hidden="true"></span>
      <span>Clínica</span>
    </div>

    <h1 class="auth-title">Crea tu cuenta</h1>
    <p class="auth-subtitle">Regístrate para acceder a la clínica</p>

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

    <form [formGroup]="registerForm" (ngSubmit)="onSubmit()" novalidate>
      <div class="mb-3">
        <label for="register-email" class="form-label">Email</label>
        <input
          id="register-email"
          type="email"
          class="form-control"
          formControlName="email"
          autocomplete="email"
          inputmode="email"
          spellcheck="false"
          autocapitalize="off"
          [attr.aria-invalid]="registerForm.controls.email.invalid && registerForm.controls.email.touched"
          aria-describedby="register-email-help"
        />
        @if (registerForm.controls.email.touched && registerForm.controls.email.invalid) {
          <div id="register-email-help" class="invalid-feedback d-block">
            @if (registerForm.controls.email.errors?.['required']) {
              El email es obligatorio.
            } @else if (registerForm.controls.email.errors?.['email']) {
              Ingresa un email válido.
            }
          </div>
        }
      </div>

      <div class="mb-3">
        <label for="register-password" class="form-label">Contraseña</label>
        <div class="input-group">
          <input
            id="register-password"
            [type]="isPasswordVisible() ? 'text' : 'password'"
            class="form-control"
            formControlName="password"
            autocomplete="new-password"
            spellcheck="false"
            [attr.aria-invalid]="registerForm.controls.password.invalid && registerForm.controls.password.touched"
            aria-describedby="password-policy"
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

        <ul id="password-policy" class="list-unstyled small mt-2 mb-0 password-policy">
          <li [class.policy-ok]="hasMinLength()">
            <span aria-hidden="true">{{ hasMinLength() ? '✓' : '○' }}</span>
            Al menos 8 caracteres
          </li>
          <li [class.policy-ok]="hasUppercase()">
            <span aria-hidden="true">{{ hasUppercase() ? '✓' : '○' }}</span>
            Una letra mayúscula
          </li>
          <li [class.policy-ok]="hasLowercase()">
            <span aria-hidden="true">{{ hasLowercase() ? '✓' : '○' }}</span>
            Una letra minúscula
          </li>
          <li [class.policy-ok]="hasDigit()">
            <span aria-hidden="true">{{ hasDigit() ? '✓' : '○' }}</span>
            Un número
          </li>
          <li [class.policy-ok]="hasSpecialChar()">
            <span aria-hidden="true">{{ hasSpecialChar() ? '✓' : '○' }}</span>
            Un carácter especial (&#64; $ ! % * ? &amp;)
          </li>
        </ul>
      </div>

      <div class="mb-4">
        <label for="register-password-confirmation" class="form-label">
          Confirma tu contraseña
        </label>
        <input
          id="register-password-confirmation"
          [type]="isPasswordVisible() ? 'text' : 'password'"
          class="form-control"
          formControlName="passwordConfirmation"
          autocomplete="new-password"
          spellcheck="false"
          [attr.aria-invalid]="
            (registerForm.controls.passwordConfirmation.invalid || registerForm.errors?.['passwordMismatch'])
            && registerForm.controls.passwordConfirmation.touched
          "
          aria-describedby="register-password-confirmation-help"
        />
        @if (registerForm.controls.passwordConfirmation.touched) {
          <div id="register-password-confirmation-help" class="invalid-feedback d-block">
            @if (registerForm.controls.passwordConfirmation.errors?.['required']) {
              Debes confirmar la contraseña.
            } @else if (registerForm.errors?.['passwordMismatch']) {
              Las contraseñas no coinciden.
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
          <span>Creando cuenta...</span>
        } @else {
          <span>Crear cuenta</span>
        }
      </button>

      <p class="text-center mb-0 small text-tk-soft">
        ¿Ya tienes cuenta?
        <a routerLink="/login" class="link-primary">Inicia sesión</a>
      </p>
    </form>
  </div>
</section>
```

### `src/app/features/auth/register/register.component.scss`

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
    radial-gradient(circle at 85% 20%, rgba(var(--tk-blue-rgb), 0.18), transparent 45%),
    radial-gradient(circle at 15% 80%, rgba(125, 207, 255, 0.15), transparent 45%),
    var(--tk-bg);
}

.auth-card {
  width: 100%;
  max-width: 28rem;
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
    background: var(--tk-cyan);
    box-shadow: 0 0 12px rgba(125, 207, 255, 0.6);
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

.password-policy {
  li {
    color: var(--tk-fg-muted);
    transition: color 0.15s ease-in-out;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.15rem 0;

    &.policy-ok {
      color: var(--tk-green);
    }
  }
}

.auth-card .invalid-feedback {
  color: var(--tk-red);
  font-size: 0.825rem;
}
```

---

## Notas clave del diseño

- **Regex sincronizada** — la constante `PASSWORD_POLICY_REGEX` es **el
  mismo regex** que vive en `clinic-api/src/auth/dto/register.dto.ts`. Si
  el backend cambia el suyo, hay que cambiar este. No hay otra forma de
  mantenerlos en sync sin un paquete compartido.

- **Validador de grupo** (`matchPasswordsValidator`) — se aplica al
  `FormGroup`, no a los controles individuales. El error
  `passwordMismatch` se lee desde `registerForm.errors`, no desde
  `controls.passwordConfirmation.errors`.

- **Política de password en vivo** — los `computed` (`hasUppercase`,
  `hasLowercase`, etc.) se recalculan automáticamente porque dependen del
  `passwordValue` signal. La suscripción a `valueChanges` actualiza ese
  signal en cada keystroke.

- **`autocomplete="new-password"`** — distinto de `current-password` del
  login. Le dice al gestor de contraseñas: "esto es una password NUEVA,
  ofrece sugerencias y guarda al enviar".

- **Cyan en el dot del brand** — el login usa azul, el register cyan.
  Indicador visual sutil de en qué pantalla está el usuario.

---

## Siguiente paso

Continuar con **[11-area-admin.md](11-area-admin.md)** — `AdminLayout`,
`AdminDashboard` y `admin.routes.ts`.
