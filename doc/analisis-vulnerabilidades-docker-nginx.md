# Análisis de vulnerabilidades — Dockerfile y nginx.conf

Revisión de seguridad y mejoras pedagógicas aplicadas a la configuración de despliegue de la SPA Angular.

---

## Dockerfile — antes

| # | Hallazgo | Severidad |
|---|---|---|
| 1 | Ya cumplía buenas prácticas: multi-stage, usuario no root, `--frozen-lockfile`, `chmod 555`, healthcheck. | — |
| 2 | Comentarios densos con siglas sin explicar (PII, devDependencies, Corepack, BusyBox). | Pedagógica |
| 3 | Imágenes ancladas por tag (`node:22-alpine`), no por digest SHA256. Para producción real conviene fijar por digest, pero para un proyecto educativo es aceptable. | Baja |

## nginx.conf — antes

| # | Hallazgo | Severidad |
|---|---|---|
| 1 | **Faltaba CSP (Content Security Policy)** — la cabecera más importante contra XSS. | **Alta** |
| 2 | **Faltaba HSTS** — sin forzar HTTPS, vulnerable a ataques downgrade/MITM. | Media (HTTPS) |
| 3 | **index.html sin Cache-Control** — tras un deploy, navegadores con index.html cacheado pedirían bundles con hashes que ya no existen. | Media |
| 4 | **Sin gzip** — respuestas hasta 5x más grandes de lo necesario. | Performance |
| 5 | **Sin `client_max_body_size`** — un POST de varios MB consumiría memoria innecesariamente. | Baja (DoS) |
| 6 | Regex de hash `{8}` exacto — Angular v20 usa hashes de 16+ caracteres, **el cache largo no se aplicaba**. | Media |
| 7 | No bloqueaba directorios ocultos (`.git/`, `.vscode/`). | Baja |
| 8 | `Permissions-Policy` solo cubría 3 APIs (geolocation, camera, microphone). | Baja |

---

## Cambios aplicados

### Dockerfile

- Bloque introductorio explicando el patrón multi-stage y por qué reduce el tamaño y la superficie de ataque.
- Siglas explicadas en línea: CVE, PII, devDependencies, Corepack, BusyBox, MIME, daemon-off, principio de mínimo privilegio.
- Razonamiento del `chmod 555` (no solo el "qué", también el "por qué" — evitar reescritura de `index.html` por un atacante).
- Explicación de *cache busting* y por qué los hashes evitan que los usuarios vean versiones viejas tras un deploy.

### nginx.conf

- Añadido **CSP** con política estricta y comentario explicativo sobre cómo ajustarla.
- Añadido **HSTS** comentado, con explicación de cuándo activarlo.
- Añadido **gzip** con tipos MIME relevantes para Angular.
- `expires -1` en `location = /index.html` para forzar revalidación.
- Regex de hash `{8,}` para soportar Angular v20 (16 chars) y antiguos.
- Bloqueo de directorios ocultos (`location ~ /\.`).
- `client_max_body_size 1m` contra DoS.
- `Permissions-Policy` ampliado a 8 APIs.
- `error_page 404 /index.html` para que Angular maneje los 404.
- Siglas explicadas: SPA, OWASP, CDN, MIME, XSS, CSP, HSTS, TLS, DoS.

---

## Glosario de siglas

| Sigla | Significado | Contexto |
|---|---|---|
| **SPA** | Single Page Application | Aplicación que carga una sola página HTML y maneja la navegación en el cliente. |
| **CSP** | Content Security Policy | Cabecera HTTP que restringe qué orígenes pueden cargar scripts/estilos/etc. |
| **XSS** | Cross-Site Scripting | Inyección de scripts maliciosos en una página. |
| **HSTS** | HTTP Strict Transport Security | Cabecera que fuerza HTTPS para todas las conexiones futuras. |
| **TLS** | Transport Layer Security | Protocolo que cifra HTTPS (la "S" de HTTPS). |
| **MITM** | Man-In-The-Middle | Atacante intercepta y modifica tráfico entre cliente y servidor. |
| **OWASP** | Open Worldwide Application Security Project | Organización que mantiene el "Top 10" de vulnerabilidades web. |
| **CDN** | Content Delivery Network | Red de servidores distribuidos que cachean contenido cerca del usuario. |
| **MIME** | Multipurpose Internet Mail Extensions | Identifica el tipo de un archivo (text/html, application/json, etc.). |
| **DoS** | Denial of Service | Ataque que satura recursos para impedir el servicio legítimo. |
| **CVE** | Common Vulnerabilities and Exposures | Catálogo público de vulnerabilidades de software conocidas. |
| **PII** | Personal Identifiable Information | Datos personales identificables (emails, DNIs, nombres, etc.). |
| **PR** | Pull Request | Propuesta de cambios en un repositorio Git. |

---

## Pendiente / opcional para el futuro

1. **Anclar imágenes por digest SHA256** en el Dockerfile cuando se vaya a un entorno serio de producción:
   ```dockerfile
   FROM node:22-alpine@sha256:abc123...
   ```
   Esto evita que un cambio silencioso del tag introduzca una imagen distinta entre builds.

2. **Activar HSTS** descomentando la línea correspondiente cuando se tenga TLS estable:
   ```nginx
   add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
   ```
   Ojo: durante el `max-age` (1 año), los navegadores rehusarán http:// para el dominio. Si se quita el TLS después, los usuarios verán errores.

3. **Ajustar la CSP**: si la app integra Google Fonts, una API externa o un CDN, añadirlos a `connect-src`/`font-src`/etc. Probar la app y mirar la consola del navegador buscando errores de CSP antes de desplegar.

4. **Logs estructurados**: configurar `access_log` con formato JSON para que sistemas de observabilidad (Loki, Elasticsearch) puedan parsearlos.

5. **Rate limiting**: si la SPA expone endpoints sensibles vía proxy_pass, añadir `limit_req_zone` para mitigar abuso.

---

## Referencias

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/)
- [Mozilla Observatory](https://observatory.mozilla.org/) — auditoría online de cabeceras HTTP.
- [securityheaders.com](https://securityheaders.com/) — escáner de cabeceras de seguridad.
- [Docker — best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Nginx — Pitfalls and Common Mistakes](https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/)
