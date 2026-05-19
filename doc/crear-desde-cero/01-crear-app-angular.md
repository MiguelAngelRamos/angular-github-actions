# 01 · Crear la app Angular desde cero

Pasos para reproducir el proyecto base **Angular v21 + Bootstrap 5 + pnpm + SCSS**
sin pasos intermedios. Resultado: estructura idéntica a la del repo.

---

## 1 — Crear el proyecto

```bash
ng new nombre-proyecto --style=scss --package-manager=pnpm
```

`ng new` es interactivo. Responder así para que coincida con este proyecto:

| Pregunta | Respuesta |
|---|---|
| Which routing? | **Yes** (necesario para Angular Router) |
| Server-Side Rendering and Static Site Generation? | **No** |
| Use zoneless change detection? *(Angular v20+)* | **Yes** |

> El `--style=scss` ya configura los componentes generados con `.scss`, pero
> aún hace falta el bloque `schematics` del paso 6 para que `ng generate`
> respete las convenciones del repo.

---

## 2 — Entrar al proyecto y limpiar lockfile residual

```bash
cd nombre-proyecto
```

`ng new` siempre crea `package-lock.json` aunque hayas pasado
`--package-manager=pnpm`. Hay que borrarlo para que solo exista
`pnpm-lock.yaml`:

```bash
rm package-lock.json
```

---

## 3 — Verificar el package manager en `angular.json`

`ng new` no siempre propaga `--package-manager=pnpm` al campo
`cli.packageManager` de `angular.json`. Abrir el archivo y confirmar (o
corregir):

```json
{
  "cli": {
    "packageManager": "pnpm"
  }
}
```

Si dice `"npm"`, cambiarlo a `"pnpm"`.

---

## 4 — Instalar Bootstrap

```bash
pnpm add bootstrap
```

> El bundle `bootstrap.bundle.min.js` que se referencia en el paso 5 ya
> incluye Popper. **No** hace falta instalar `@popperjs/core` aparte.

---

## 5 — Registrar Bootstrap CSS + JS en `angular.json`

Bootstrap se puede integrar de dos maneras **alternativas** (no las dos a la vez):

- **A) CSS precompilado** — más rápido de compilar, ideal si vas a personalizar
  con CSS custom properties (`:root { --bs-primary: ... }`).
- **B) Source SCSS via `@use 'bootstrap/scss/bootstrap';`** — permite
  sobrescribir variables SCSS antes del import (`$primary`, `$body-bg`, etc.).

Este proyecto usa **opción A**. En `angular.json`, dentro de
`projects.<nombre>.architect.build.options`:

```json
"styles": [
  "node_modules/bootstrap/dist/css/bootstrap.min.css",
  "src/styles.scss"
],
"scripts": [
  "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"
]
```

Si en su lugar quisieras la opción B, **deberás quitar** la entrada
`bootstrap.min.css` de `"styles"` y añadir esto al inicio de `src/styles.scss`:

```scss
@use 'bootstrap/scss/bootstrap';
```

Hacer las dos a la vez carga Bootstrap dos veces (peor rendimiento, posibles
conflictos de cascada).

---

## 6 — Configurar `schematics` en `angular.json`

Dentro de `projects.<nombre>`, añadir el bloque que define cómo
`ng generate <tipo>` crea los archivos. Con esto, los guards, interceptors,
pipes y resolvers se nombran como `auth.guard.ts` (con punto), no
`auth-guard.ts` (con guion):

```json
"schematics": {
  "@schematics/angular:component": {
    "style": "scss",
    "type": "component"
  },
  "@schematics/angular:directive": {
    "type": "directive"
  },
  "@schematics/angular:service": {
    "type": "service"
  },
  "@schematics/angular:guard": {
    "typeSeparator": "."
  },
  "@schematics/angular:interceptor": {
    "typeSeparator": "."
  },
  "@schematics/angular:pipe": {
    "typeSeparator": "."
  },
  "@schematics/angular:resolver": {
    "typeSeparator": "."
  }
}
```

---

## 7 — Arrancar el dev server

```bash
pnpm start
```

Sirve la app en `http://localhost:4200`. Los cambios en `src/**` recargan en
caliente; los cambios en `angular.json` o instalaciones nuevas requieren
reiniciar el server.

---

## Versiones de referencia

Las versiones que aparecen en este proyecto y que conviene fijar:

```
Angular CLI / framework: ^21.0.0
Bootstrap:               ^5.3.8
pnpm:                    10.x
TypeScript:              ~5.9.2
```

Angular v21 viene con **zoneless por defecto** (no instala `zone.js`). Si
ves errores de change detection que sugieren Zone.js, no estás en zoneless
— revisa `app.config.ts` y `main.ts`.
