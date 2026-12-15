# Historias de usuario del sistema

Hay veces que incluso el propio **sistema**, y entendemos *sistema* como la propia aplicación, tiene que hacer ciertas cosas, después de que suceda un evento, por ejemplo:

- actualizar la disponibilidad de estancias después de una reserva
- activar nuevos alojamientos una vez que llega un determinado día.

Estas historias no forman parte ni del usuario ni del administrador: **forman parte de la propia aplicación**.

Dentro del ejemplo de la reserva de alojamientos, tenemos la siguiente historia de usuario donde el **actor** es el propio sistema, es decir, la propia aplicación.

- **HU-07 - Actualización de disponibilidad:** Como sistema, quiero restar las noches reservadas de la disponibilidad de la habitación o parcela para evitar reservas duplicadas.