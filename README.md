# LimaPay

> **Estado: en pausa.** Este repo guarda la idea. El código del prototipo vive en
> [`CoreCodev/LimaPay`](https://github.com/CoreCodev/LimaPay), donde se desarrolló en equipo.

## La idea

Billetera digital para el transporte público de Lima: un solo saldo para pagar el pasaje en distintos operadores
(Metropolitano, corredores y rutas de buses) escaneando un código QR desde el celular.

## Qué incluía el prototipo

- **App multiplataforma** en Python con [Flet](https://flet.dev) (escritorio y Android): registro, inicio de sesión,
  recuperación de clave, saldo, recargas, escáner QR con la cámara, historial de viajes, panel y perfil.
- **Base de datos PostgreSQL** con pasajeros, billeteras, recargas, viajes, tarifas, operadores, rutas, buses,
  paraderos y solicitudes de medio pasaje.
- **Backend en capas (DAO)** con pool de conexiones y generación y validación de códigos QR.

Stack: Python · Flet · PostgreSQL (`psycopg2`) · OpenCV · `qrcode`.

## Para retomarlo

1. Partir del código de `CoreCodev/LimaPay` (rama `main` y el PR #1, «backend completo POO-DAO»).
2. Traerlo aquí en una rama nueva y abrir un PR. Nunca subir `.env` ni credenciales de la base.
3. Actualizar este README con capturas, cómo ejecutarlo y una demo, si la hay.
