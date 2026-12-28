# Generador de imágenes para clientes

Página para clientes de un servicio de generación de imágenes: la persona
sube su foto de referencia, escribe su descripción (prompt), elige
cantidad y ruta, y recibe su resultado.

## Estado

- Esta página es la vitrina, alojada en GitHub Pages.
- Está en **modo de prueba simulado**: no cobra y los resultados son
  vistas previas generadas en el navegador.
- El motor real corre en la computadora del dueño (Venice primero, modelo
  local de respaldo), con cola de solicitudes, revisión de derechos de
  autor —si la referencia ya existe, se genera una versión similar, no
  idéntica, y se avisa al cliente—, créditos descontados solo al entregar
  y registro de cada trabajo.
- Paso siguiente: conectar esta página con el motor mediante una cola
  segura (`CONFIG.motorUrl` en `index.html`), cuentas de clientes y cobro.

Ninguna clave vive en este repositorio.
