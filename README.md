# JARVIS Dashboard

Interfaz web de monitoreo eléctrico para ESP32 + PZEM-004T.

## Publicación

Sube `index.html`, `styles.css`, `app.js` y `README.md` a la raíz de tu repositorio GitHub y activa GitHub Pages desde `Settings > Pages`.

## Conexión con Cloudflare

La interfaz viene configurada para consultar la API pública:

`https://jarvis-api.gmarquina292.workers.dev`

La API debe exponer estas rutas:

- `GET /api/health`
- `GET /api/ultima`
- `GET /api/mediciones?limit=5000&desde=<fecha ISO>`

La interfaz no incluye ni necesita la clave secreta de escritura. La clave `API_KEY` debe permanecer únicamente en Cloudflare y en el firmware del ESP32.

## Campos esperados

La API devuelve los nombres de columnas de D1: `fecha_hora`, `voltaje`, `corriente`, `potencia`, `energia`, `factor_potencia`, `frecuencia`.

## Importante sobre la forma de onda

El PZEM-004T entrega magnitudes eléctricas calculadas, pero no proporciona una serie de muestras instantáneas para reconstruir la forma de onda. La captura real requiere un circuito de adquisición aislado y un firmware de muestreo específico. La gráfica ilustrativa no debe interpretarse como una medición real.
