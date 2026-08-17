# Valijas BI — tablero de documentación (DP World Logistics)

Front estático, sin build ni dependencias. Se despliega en Vercel tal cual.

```
valijas-bi/
├── index.html          app completa (estilos + lógica + payload embebido)
├── data/valijas.json   dataset generado por el ETL (contrato columnar)
├── vercel.json         cleanUrls + no-cache sobre /data
└── README.md
```

## Desplegar

```bash
npx vercel --prod          # o arrastrar la carpeta a vercel.com/new
```

No hay framework: en Vercel es "Other / Static". Cualquier `python -m http.server`
sirve igual para probar en local.

## Cómo obtiene los datos

Todo pasa por `DataProvider`, que siempre devuelve el mismo contrato:

```js
{ meta: { campos, campos_dic, epoch, embarques }, dic: { Campo: [valores] }, rows: [[...]] }
```

`rows` es columnar y con diccionario: cada campo de texto se guarda como índice
sobre `dic`, y las fechas como días enteros desde `epoch`. El dataset completo
(8,475 servicios) pesa 67 KB comprimido — por eso el tablero filtra en memoria y
no necesita paginar contra el servidor.

`DATA_SOURCE` en `index.html` decide de dónde salen:

| Valor | Origen | Cuándo usarlo |
|---|---|---|
| `auto` *(actual)* | intenta `./data/valijas.json` y si falla usa el payload embebido | desarrollo y demo — el archivo funciona incluso abierto con doble clic |
| `static` | `./data/valijas.json` | producción con actualización por deploy |
| `api` | `GET /api/valijas` de tu backend | **recomendado en producción** |
| `sharepoint` | Microsoft Graph contra el Excel | cuando no haya backend |

## Cuando construyas el backend

La opción `sharepoint` ya está esbozada en `index.html`: pide token, llama a

```
GET /sites/{siteId}/drive/items/{itemId}/workbook/worksheets/FACT_SERVICIO/usedRange(valuesOnly=true)
```

y pasa el resultado por `normalizarTabular(headers, filas)`, que convierte
cualquier tabla plana al contrato columnar. Esa función es el único punto que
toca la forma de la fuente.

Dos advertencias antes de ir por ese camino:

1. **El token no debería vivir en el navegador.** Con `sharepoint` necesitas MSAL
   y un flujo delegado; el usuario debe tener permiso sobre el sitio. Con `api`,
   el token se queda en el servidor y el front solo ve JSON.
2. **Graph devuelve el Excel, no el modelo.** Si apuntas a la hoja `VALIJAS 2026`
   original vas a recibir la data sucia. El ETL (`etl_valijas.py`) tiene que
   correr en algún lado: o programado, escribiendo `FACT_SERVICIO` de vuelta en
   el libro, o dentro de tu endpoint `/api/valijas`.

La ruta más simple que escala: un job (Power Automate, n8n o un cron en Vercel)
corre el ETL, escribe `data/valijas.json`, y el front sigue en `static`.

## Qué mide el tablero

- **% de cumplimiento** = servicios entregados dentro de su SLA / servicios medibles.
- **Cobertura de medición** = servicios medibles / servicios aplicables.
- Un servicio es *medible* cuando existen el hito que inicia el SLA y el que lo
  cierra. Lo no medible nunca cuenta como incumplimiento: se muestra aparte,
  porque es un problema de registro y no de operación.
- Grano: un booking × un servicio (CO, fitosanitario, courier). Un BK con los tres
  servicios produce tres filas y tres evaluaciones independientes.
