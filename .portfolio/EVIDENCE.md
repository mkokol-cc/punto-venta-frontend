# EVIDENCE — punto-venta-frontend

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `angular.json` — Archivo relevante de implementación/configuración.
- `package.json` — Manifiesto Node/Angular: dependencias y scripts.
- `tsconfig.json` — Archivo relevante de implementación/configuración.
- `README.md` — Archivo relevante de implementación/configuración.
- `src/app/guards/auth.guard.ts` — Archivo relevante de implementación/configuración.
- `src/app/interceptors/auth.interceptor.ts` — Archivo relevante de implementación/configuración.
- `src/app/guards/auth.guard.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/interceptors/auth.interceptor.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/articulo.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/cliente.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/image.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/loader.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/pdf.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/sesion.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/tipo-pago.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/venta.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/app.config.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/articulo.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/cliente.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/image.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/loader.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/pdf.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/sesion.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/tipo-pago.service.spec.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/venta.service.spec.ts` — Archivo relevante de implementación/configuración.

## Rutas frontend detectadas (muestra)
- `` (src/app/app.routes.ts)
- `venta` (src/app/app.routes.ts)
- `mis-ventas` (src/app/app.routes.ts)
- `articulo` (src/app/app.routes.ts)
- `mis-articulos` (src/app/app.routes.ts)
- `tipo-pago` (src/app/app.routes.ts)
- `login` (src/app/app.routes.ts)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `src/app/guards/auth.guard.spec.ts:4` — `import { authGuard } from './auth.guard';`
  - `src/app/guards/auth.guard.spec.ts:6` — `describe('authGuard', () => {`
  - `src/app/guards/auth.guard.spec.ts:8` — `TestBed.runInInjectionContext(() => authGuard(...guardParameters));`
- **Testing:**
  - `src/app/guards/auth.guard.spec.ts:6` — `describe('authGuard', () => {`
  - `src/app/guards/auth.guard.spec.ts:14` — `it('should be created', () => {`
  - `src/app/interceptors/auth.interceptor.spec.ts:6` — `describe('authInterceptor', () => {`
  - `src/app/interceptors/auth.interceptor.spec.ts:14` — `it('should be created', () => {`
  - `src/app/services/articulo.service.spec.ts:5` — `describe('ArticuloService', () => {`
- **CI/CD:**
  - `src/app/services/sesion.service.ts:66` — `setUsername(username:string){`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
