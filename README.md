# GasVehicular Chile

App web para encontrar puntos de carga de **GLP y GNC vehicular** en Chile, con dirección, horario y precio.

## Fuente de datos (oficial)
Usa la API de la **Comisión Nacional de Energía (CNE)**, la misma que alimenta *Bencina en Línea*.
Las estaciones están obligadas por ley a informar sus precios a la CNE.

- Login: `POST https://api.cne.cl/api/login` (form: `email`, `password`) → `{ "token": "..." }`
- Estaciones: `GET https://api.cne.cl/api/v4/estaciones` con encabezado `Authorization: Bearer <token>`
- Token: gratuito, registro en https://api.cne.cl/register (nombre, correo y contraseña). Documentación: https://apidocs.cne.cl · Soporte: soporteapi@cne.cl

## Uso
1. Abre `index.html` en el navegador.
2. Pulsa **Datos**, ingresa el correo y la contraseña de tu cuenta api.cne.cl y pulsa **Entrar y descargar**. La contraseña no se guarda; solo el token.

Los datos quedan guardados en el navegador y se refrescan solos cada 6 horas si hay token.

## Datos verificados (planilla de levantamiento)
1. Completa filas en `levantamiento/estaciones-datos-faltantes.csv` (sin cambiar columnas ni Código CNE).
2. Ejecuta `actualizar-datos.ps1` (clic derecho → Ejecutar con PowerShell).
3. Se regeneran `datos-verificados.js` (lo usa `index.html`) y `compartir/GasVehicular-Chile-prueba.html`.

Teléfono, correo y notas de la planilla son de uso interno: no se publican en la app.

Reglas: "no" en *¿Sigue vendiendo?* oculta ese gas (y la estación si no le queda ninguno); "no"/"sin atención" en un día = cerrado; "si" = abierto con horario por confirmar; "si" en *Precio confirmado* = se confirma el precio CNE; un número reemplaza el precio; unidad "L" muestra $/L.

## Funciones
- Filtro por tipo de gas (GLP / GNC), región, comuna y texto libre.
- Orden por menor precio, cercanía (GPS) o nombre.
- Marca el punto más barato y avisa si el precio informado tiene más de 15 días.
- Mapa (OpenStreetMap) y enlace "Cómo llegar" a Google Maps.

## Pendiente
- Confirmar el formato exacto de la respuesta con un token real (el lector de datos acepta varias variantes de nombres de campo).
- Si la API no permite CORS: agregar un pequeño backend/proxy que descargue y cachee los datos.
- Empaquetar como PWA o app móvil.
