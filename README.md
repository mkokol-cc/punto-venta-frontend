# punto-venta-frontend — point-of-sale web client

Angular 17 client for a point-of-sale system: sales screen, sales history, article management, barcodes and PDF output.

> Part of the **POS** ecosystem: `punto-venta-frontend` (this repo) + `punto-venta-backend` and its security-hardened successor `tostado-backend` (both currently private).

## Features present in the code

- Dashboard shell with lazily loaded standalone components.
- Sales screen (`/venta`), personal sales list (`/mis-ventas`), article management (`/articulo`) and further child routes, protected by an `authUserGuard`.
- Barcode generation (`jsbarcode`) and PDF export (`jspdf`).
- Angular Material / CDK UI.
- 13 unit-test files.

## Stack

Angular 17.3, TypeScript, Angular Material + CDK, RxJS, jsPDF, JsBarcode.

## Run locally

```bash
npm install
npm start          # http://localhost:4200
npm test           # Karma unit tests
```

The API base URL is `apiUrl` in `src/environments/environment.ts` (`http://localhost:8080` by default); the backend must expose the article, customer and sales resources the services call.

## Known limitations

- The matching backend is not public yet, so the app cannot be run end to end from public repositories alone.
- Production `environment.prod.ts` points to a fixed hostname; replace it for your own deployment.
- The previous README was the Angular CLI boilerplate.
- No CI pipeline.
