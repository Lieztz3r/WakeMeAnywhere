# Política de privacidad — Wake Me Anywhere

*Vigente desde el 28 de noviembre de 2026 (versión 1.1).*

Wake Me Anywhere es una alarma por ubicación. Funciona sin cuentas, sin anuncios, sin analítica y
sin Google Play Services. Esta política explica qué datos usa la app y adónde van.

## Datos que se quedan en tu teléfono

- **Ubicación.** La app lee la ubicación del teléfono (GPS y red) para saber cuándo llegas a un
  destino o sales de él, incluso con la pantalla apagada. El seguimiento que activa las alarmas se
  procesa en el teléfono. No se envía una ruta de viaje al desarrollador.
- **Contactos (opcional).** Solo si eliges *Invitar desde tus contactos* y concedes el permiso, la
  app lee los contactos del teléfono (incluidos los de tu cuenta de Google) para mostrarte la lista.
  No se suben a ningún servidor ni al desarrollador. La invitación le llega solo a la persona que
  elijas, por la app que tú elijas (WhatsApp, SMS o correo). La app recuerda el nombre de a quién
  invitaste para mostrarte si aceptó.
- **Batería.** Las alarmas de batería leen el nivel de carga en el teléfono; no se envía a ningún lado.
- **Alarmas, favoritos, historial y ajustes.** Se guardan en el almacenamiento privado de la app.
  No se incluyen en los respaldos en la nube de Android. Solo salen del teléfono si tú los
  exportas a un archivo.

## Servicios externos que usa la app

| Servicio | Cuándo | Qué recibe |
|---|---|---|
| [OpenFreeMap](https://openfreemap.org) | Al mostrar o mover el mapa | Solicitudes de teselas para las zonas visibles y la dirección IP del teléfono |
| [Nominatim de OpenStreetMap](https://nominatim.org) | Cuando buscas un lugar o pides el nombre de un punto del mapa | El texto de búsqueda y, si está disponible, una zona aproximada alrededor de tu posición para ordenar resultados; al pedir el nombre de un punto sin etiqueta, sus coordenadas. También recibe la dirección IP ([su política](https://osmfoundation.org/wiki/Privacy_Policy)) |
| [ntfy](https://ntfy.sh) u otro servidor que elijas | Solo si activas *Compartir ubicación en vivo*, sigues a otra persona o invitas a alguien | En el caso de compartir, tu posición **cifrada de extremo a extremo** (AES-256-GCM), un tema aleatorio y la dirección IP. Al aceptar una invitación, tu propia invitación viaja **cifrada para el teléfono de quien te invitó** (ECDH P-256 + AES-256-GCM) a su buzón. El servidor no puede leer la posición ni las invitaciones, pero sí ve metadatos de conexión y mensajes cifrados |
| [Rutas de OpenStreetMap (FOSSGIS)](https://routing.openstreetmap.de/about.html) | Mientras hay una alarma de llegada o *Minutos antes* armada (se puede desactivar en Ajustes) | La posición actual de quien viaja (tú o la persona que sigues), las coordenadas del destino, el medio (auto, bici o a pie) y la dirección IP, para calcular el tiempo por calles. FOSSGIS guarda la solicitud en sus registros |
| [TomTom](https://www.tomtom.com/privacy/) | Solo si pones tu propia clave de TomTom | Lo mismo que el servicio anterior, para sumar el tráfico en vivo y los problemas en la vía |
| [GitHub Pages](https://pages.github.com) | Al tocar un enlace de invitación en un teléfono sin la app | La solicitud de la página y la dirección IP. Los datos de la invitación van después del `#` del enlace, que los navegadores no envían al servidor |

El desarrollador no recibe estas solicitudes ni mantiene una cuenta o servidor de usuarios. Los
proveedores anteriores reciben los datos descritos cuando usas esas funciones.

## Compartir ubicación en vivo

Es opcional y se activa a mano. Tú decides con quién compartir (mandando el enlace de invitación,
o aceptando una invitación con *Compartir también mi ubicación*) y durante cuánto tiempo. *Nueva llave* invalida todas las invitaciones anteriores. Desactivar el
compartir detiene el envío de inmediato. Las posiciones compartidas se cifran en el dispositivo
antes de enviarse; el servidor de relevo aún puede observar la IP, el tema aleatorio, los tiempos y
el tamaño de los mensajes cifrados.

## Permisos

- **Ubicación (también en segundo plano):** para que la alarma suene aunque la app esté cerrada o
  la pantalla apagada.
- **Notificaciones, pantalla completa y alarmas exactas:** para mostrar y hacer sonar la alarma
  sobre la pantalla de bloqueo.
- **Internet:** para el mapa, la búsqueda, las rutas por calles y la ubicación en vivo.
- **Contactos (opcional):** solo para elegir a quién invitar; se piden al tocar *Conectar mis contactos*.
- **Linterna, vibración e iniciar al encender:** para despertarte y para reanudar las alarmas
  armadas después de reiniciar el teléfono.

## Niños

La app no está diseñada específicamente para menores. La ubicación es un dato sensible de Android:
el seguimiento del viaje se procesa en el teléfono, pero las búsquedas y los nombres de puntos
pueden enviar los datos indicados arriba a OpenStreetMap/Nominatim. No se debe seleccionar un
público objetivo ni completar declaraciones de privacidad en Google Play sin revisar las prácticas
de todas las funciones y servicios externos.

## Borrar tus datos

Desinstalar la app borra todos sus datos del teléfono. Como el desarrollador no guarda datos tuyos,
no hay nada más que borrar.

## Contacto y cambios

Preguntas o solicitudes: abre un issue en
<https://github.com/Lieztz3r/WakeMeAnywhere/issues>.
Si esta política cambia, se publicará aquí con una nueva fecha.
