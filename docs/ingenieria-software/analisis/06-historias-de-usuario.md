# Historias de usuario

## Configurar Trello

En primer lugar, vamos a crearnos un trello para establecer nuestro entorno de trabajo basado en scrum.

!!! tip "Scrum"
    [Sigue los pasos que están indicados en este enlace](06-trello/index.md).

Ahora, configura el tablero de trello para que puedan entrar todos los integrantes del equipo.

Añade también al profesor `alejandrogomez@ieasmachado.org` pero solo como **Observador**.

## Qué son las historias de usuario

Volvamos a nuestro proyecto. Las historias de usuario son una herramienta que se tiene en la ingeniería del software para detectar qué cosas hay que hacer en una aplicación que a priori, pueden pasar inadvertidas.

## Usuarios

Se trata de pensar en qué usuarios va a tener la aplicación. En nuestro caso, al menos, habrá dos:

- El cliente.
- El administrador de la aplicación, el que gestiona todo.

!!! tip "Usuarios y actores"
    Este concepto de usuario también se conoce como **actor**.
  
**Piensa**

¿Debería haber más? Probablemente **sí**.


!!! info "Define dos tareas en trello"
    Las tareas son:

    - Crear las historias de usuario para el cliente.
    - Crear las historais de usuario para el administrador.
  
    Dependiendo del grupo puede que una tarea haya que dividirla en dos para que la hagan dos personas.

## Historias

Ahora, poniéndonos en el lugar de ese *actor*, tenemos que ver **absolutamente todas** las cosas que puede realizar.
Normalmente a las historias de usuario se les pone un número para poder identificarlas

Ejemplos:

- **HU-01 - Consulta de alojamientos:** Como usuario, quiero explorar el catálogo de habitaciones o parcelas filtrando por tipo para ver las opciones disponibles y su precio base por noche.
    - Se muestra una cuadrícula con nombre, tipo y descripción del alojamiento.
    - El usuario puede filtrar por habitación, parcela o suplemento.
- **HU-02 - Selección de estancia:** Como usuario, quiero seleccionar un alojamiento y ver las fechas disponibles para elegir check-in, check-out y una habitación o parcela libre.
    - Solo se muestran estancias cuya fecha de entrada sea igual o posterior a la actual.
    - Una habitación o parcela sin disponibilidad se deshabilita y se muestra como "Ocupada".
- **HU-03 - Creación de la reserva:** Como usuario, quiero iniciar una reserva de estancia para registrarla con mi usuario y la fecha actual, dejando su estado en "Pendiente".
- **HU-04 - Añadir noches y suplementos:** Como usuario, quiero indicar la cantidad de noches y los huéspedes o suplementos para calcular el importe total.
- **HU-05 - Procesamiento del pago:** Como usuario, quiero seleccionar un método de pago y confirmar la estancia para cambiar su estado a "Confirmada".
- **HU-06 - Comprobante de alojamiento:** Como usuario, quiero recibir un código localizador o QR al pagar para presentarlo en la recepción del hotel o camping.
- **HU-07 - Actualización de disponibilidad:** Esta no la hace el cliente: la hace la aplicación por sí sola. Consiste en actualizar la disponibilidad de los alojamientos según se van reservando.
- **HU-08 - Registro de huésped:** Como usuario, quiero registrar nombre, email, teléfono y tipo de tarifa para obtener mi identificador y reservar estancias.
- **HU-09 - Historial de reservas:** Como usuario, quiero consultar mis estancias anteriores para revisar su estado, fechas e importe total.
- **HU-10 - Cancelación de estancia:** Como usuario, quiero cancelar una reserva confirmada antes del check-in para liberar la habitación o parcela.

## Práctica

Vamos a crear un documento compartido en Google donde os pongáis todas las y todos los integrantes del grupo y tenéis que crear al menos 3 historias de usuario por cada actor.

**No está hecho en los ejemplos**. Hay que detallar con bastante detalle el proceso para completar una historia de usuario por cada uno de los actores.

Después, las vamos a revisar en clase para continuar trabajando sobre ellas y hacerlas correctamente.

Al finalizar tenéis que entregar dos cosas en Classroom.

1. El enlace con vuestro trello
2. El documento compartido con las historias de usuario.