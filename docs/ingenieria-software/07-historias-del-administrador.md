# Historias de usuario del administrador

Ahora tenemos las historias del administrador, que lógicamente consisten en aquellas cosas que tiene que hacer el administrador del sistema.

Dentro del ejemplo de la aplicación de estancias (una copia de *booking*) el administrador tiene que realizar las siguientes tareas:

- **HU-11 - Insertar/editar/borrar alojamientos:** Como administrador, quiero poder dar de alta (insertar), modificar o borrar alojamientos o estancias. 

    - Cada estancia tiene como atributos

        1. Título
        2. Descripción
        3. Un conjunto de imágenes
        4. Una dirección
        5. Si está disponible para ser reservado o no. Es decir: que esté disponible para salir en las búsquedas o no.

- **HU-12 - Insertar/editar/borrar de reservas:** Como administrador, quiero poder insertar, modificar o borrar reservas hechas por el usuario. 

    De esta forma, si alguien llama por teléfono, podría crear una reserva. O si alguien comete un error en la reserva, se puede editar. E incluso, si alguien quiere anular una reserva, el administrador siempre puede hacerlo.

    La inclusión de noches y suplementos, que también puede gestionar un administrador, se hace dentro de la edición de una reserva.

    Cancelar una estancia, formaría parte de borrar una reserva.

    Una reserva por tanto consta de:

    - Un alojamiento concreto.
    - Un usuario
    - Una fecha de entrada
    - Una fecha de salida.

- **HU-13 - Insertar/editar/borrar pagos:** Como administrador, quiero poder crear un pago, editar un pago o borrar pagos.

    De esta forma, un pago realizado por un usuario puede ser creado, editado e incluso borrado, si es que hay algún error.

    Dentro de esta historia, quiero poder ver el pago y de esta forma, generar el código QR asociado al pago y que sirva de comprobante del pago.

- **HU-14 - Insertar/editar/borrar usuarios/huéspedes:** Como administrador, quiero poder crear, editar y borrar usuarios o huéspedes. 

    De esta forma, puedo gestionar los usuarios que entran en el sitio.






