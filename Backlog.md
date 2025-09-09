# Product Backlog

| Código | HU                              | PHU* | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 | Sprint 5 |
|--------|---------------------------------|------|----------|----------|----------|----------|----------|
| [HU001](HU‐001) | Registro de usuario             | 5    | X        |          |          |          |          |
| [HU002](HU‐003) | Inicio de sesión                | 3    | X        |          |          |          |          |
| [HU003](HU‐003) | Recuperar y cambiar contraseña  | 3    |          | X        |          |          |          |
| [HU004](HU‐004) | Asignar perfil al usuario       | 8    |          | X        |          |          |          |
| [HU005](HU‐005) | Editar perfil personal          | 5    |          | X        |          |          |          |
| [HU006](HU‐006) | Explorar perfiles recomendados  | 8    |          |          | X        |          |          |
| [HU007](HU‐007) | Notificaciones de solicitud de Roomie | 5 |          |          | X        |          |          |
| [HU008](HU‐008) | Chat en tiempo real             | 13   |          |          |          | X        |          |
| [HU009](HU‐009) | Bloquear usuario                | 3    |          |          |          | X        |          |
| [HU010](HU‐010) | Estado "Ya tengo Roomie"        | 2    |          |          | X        |          |          |
| [HU011](HU‐011) | Eliminar cuenta registrada      | 3    |          |          |          |          | X        |


# Tareas

## HU001 – Registro de usuario

| ID  | Actividad                                                      | Horas Estimadas |
|-----|----------------------------------------------------------------|-----------------|
| 1.1 | Diseñar formulario de registro con campos: nombre, correo, teléfono, usuario, contraseña | 3               |
| 1.2 | Implementar validación de correo y usuario únicos en la BD     | 4               |
| 1.3 | Programar lógica de registro y encriptación de contraseña      | 4               |
| 1.4 | Crear pantalla de confirmación/éxito de registro               | 2               |
| 1.5 | Manejar errores de registro (correo repetido, contraseña inválida) | 2               |
| 1.6 | Pruebas unitarias y de integración                             | 2               |
|     | **Subtotal HU001:**                                            | **17 horas**    |

## HU002 – Inicio de sesión

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 2.1 | Diseñar formulario de inicio de sesión                | 2               |
| 2.2 | Programar lógica de autenticación con correo y contraseña | 3               |
| 2.3 | Implementar persistencia de sesión                    | 4               |
| 2.4 | Manejar errores de credenciales inválidas             | 2               |
| 2.5 | Pruebas unitarias de login                            | 2               |
|     | **Subtotal HU002:**                                   | **13 horas**    |

## HU003 – Recuperar y cambiar contraseña

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 3.1 | Crear formulario para solicitar recuperación de contraseña | 2               |
| 3.2 | Implementar envío de enlace al correo registrado      | 3               |
| 3.3 | Crear formulario para nueva contraseña desde enlace   | 3               |
| 3.4 | Validar seguridad de contraseña nueva                 | 2               |
| 3.5 | Pruebas de recuperación                               | 2               |
|     | **Subtotal HU003:**                                   | **12 horas**    |

## HU004 – Asignar perfil al usuario

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 4.1 | Diseñar formulario de perfil con campos obligatorios y opcionales | 3               |
| 4.2 | Implementar carga de foto de perfil                   | 3               |
| 4.3 | Validar edad, presupuesto y ubicación                 | 3               |
| 4.4 | Guardar perfil en la BD                               | 3               |
| 4.5 | Pruebas de validación de perfil                       | 2               |
|     | **Subtotal HU004:**                                   | **14 horas**    |

## HU005 – Editar perfil personal

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 5.1 | Crear opción para editar información personal         | 2               |
| 5.2 | Programar actualización de perfil en BD               | 3               |
| 5.3 | Implementar eliminación de cuenta desde perfil        | 3               |
| 5.4 | Validar permisos de usuario                           | 2               |
| 5.5 | Pruebas de edición/eliminación                        | 2               |
|     | **Subtotal HU005:**                                   | **12 horas**    |

## HU006 – Explorar perfiles recomendados

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 6.1 | Diseñar interfaz de exploración de perfiles           | 3               |
| 6.2 | Programar lógica de recomendación (filtros y coincidencias) | 4               |
| 6.3 | Implementar tarjetas con foto, etiquetas y detalles básicos | 3               |
| 6.4 | Crear botones de interacción (aceptar, rechazar, retroceder) | 3               |
| 6.5 | Pruebas de navegación e interacción                   | 3               |
|     | **Subtotal HU006:**                                   | **16 horas**    |

## HU007 – Notificaciones de solicitud de Roomie

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 7.1 | Implementar envío de notificación push# Sprint Backlogs

## Sprint 1: Autenticación y Onboarding
**Objetivo:** Establecer la base de la aplicación permitiendo a los usuarios crear una cuenta y acceder al sistema de forma segura.

| Código | HU                  | PHU |
| :----- | :------------------ | :-- |
| HU001  | Registro de usuario | 5   |
| HU002  | Inicio de sesión    | 3   |
|        | **Total**           | **8 PHU** |

## Sprint 2: Gestión de Perfil Básica
**Objetivo:** Permitir a los usuarios personalizar su identidad en la plataforma, gestionar su información básica y recuperar el acceso a su cuenta si es necesario.

| Código | HU                              | PHU |
| :----- | :------------------------------ | :-- |
| HU003  | Recuperar y cambiar contraseña  | 3   |
| HU004  | Asignar perfil al usuario       | 8   |
| HU005  | Editar perfil personal          | 5   |
|        | **Total**                       | **16 PHU** |

## Sprint 3: Núcleo Social & Descubrimiento
**Objetivo:** Activar el core del negocio permitiendo a los usuarios descubrir potenciales roomies, conectarse con ellos y gestionar su estado de disponibilidad.

| Código | HU                                 | PHU |
| :----- | :--------------------------------- | :-- |
| HU006  | Explorar perfiles recomendados     | 8   |
| HU007  | Notificaciones de solicitud de Roomie | 5   |
| HU010  | Estado "Ya tengo Roomie"           | 2   |
|        | **Total**                          | **15 PHU** |

## Sprint 4: Comunicación & Moderación
**Objetivo:** Implementar la comunicación directa entre usuarios para que puedan concretar acuerdos y darles control sobre sus interacciones con herramientas de moderación.

| Código | HU                     | PHU |
| :----- | :--------------------- | :-- |
| HU008  | Chat en tiempo real    | 13  |
| HU009  | Bloquear usuario       | 3   |
|        | **Total**              | **16 PHU** |

## Sprint 5: Gestión de Cuenta & Pulido Final
**Objetivo:** Completar el ciclo de vida de la cuenta del usuario y dedicar tiempo a mejorar la calidad del código, la estabilidad y la experiencia general de la aplicación.

| Código      | HU                                            | PHU |
| :---------- | :-------------------------------------------- | :-- |
| HU011       | Eliminar cuenta registrada                    | 3   |
|             | **Total**                                     | **3 PHU** |

# TAREAS

## HU001 – Registro de usuario

| ID  | Actividad                                                      | Horas Estimadas |
|-----|----------------------------------------------------------------|-----------------|
| 1.1 | Diseñar formulario de registro con campos: nombre, correo, teléfono, usuario, contraseña | 3               |
| 1.2 | Implementar validación de correo y usuario únicos en la BD     | 4               |
| 1.3 | Programar lógica de registro y encriptación de contraseña      | 4               |
| 1.4 | Crear pantalla de confirmación/éxito de registro               | 2               |
| 1.5 | Manejar errores de registro (correo repetido, contraseña inválida) | 2               |
| 1.6 | Pruebas unitarias y de integración                             | 2               |
|     | **Subtotal HU001:**                                            | **17 horas**    |

## HU002 – Inicio de sesión

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 2.1 | Diseñar formulario de inicio de sesión                | 2               |
| 2.2 | Programar lógica de autenticación con correo y contraseña | 3               |
| 2.3 | Implementar persistencia de sesión                    | 4               |
| 2.4 | Manejar errores de credenciales inválidas             | 2               |
| 2.5 | Pruebas unitarias de login                            | 2               |
|     | **Subtotal HU002:**                                   | **13 horas**    |

## HU003 – Recuperar y cambiar contraseña

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 3.1 | Crear formulario para solicitar recuperación de contraseña | 2               |
| 3.2 | Implementar envío de enlace al correo registrado      | 3               |
| 3.3 | Crear formulario para nueva contraseña desde enlace   | 3               |
| 3.4 | Validar seguridad de contraseña nueva                 | 2               |
| 3.5 | Pruebas de recuperación                               | 2               |
|     | **Subtotal HU003:**                                   | **12 horas**    |

## HU004 – Asignar perfil al usuario

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 4.1 | Diseñar formulario de perfil con campos obligatorios y opcionales | 3               |
| 4.2 | Implementar carga de foto de perfil                   | 3               |
| 4.3 | Validar edad, presupuesto y ubicación                 | 3               |
| 4.4 | Guardar perfil en la BD                               | 3               |
| 4.5 | Pruebas de validación de perfil                       | 2               |
|     | **Subtotal HU004:**                                   | **14 horas**    |

## HU005 – Editar perfil personal

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 5.1 | Crear opción para editar información personal         | 2               |
| 5.2 | Programar actualización de perfil en BD               | 3               |
| 5.3 | Implementar eliminación de cuenta desde perfil        | 3               |
| 5.4 | Validar permisos de usuario                           | 2               |
| 5.5 | Pruebas de edición/eliminación                        | 2               |
|     | **Subtotal HU005:**                                   | **12 horas**    |

## HU006 – Explorar perfiles recomendados

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 6.1 | Diseñar interfaz de exploración de perfiles           | 3               |
| 6.2 | Programar lógica de recomendación (filtros y coincidencias) | 4               |
| 6.3 | Implementar tarjetas con foto, etiquetas y detalles básicos | 3               |
| 6.4 | Crear botones de interacción (aceptar, rechazar, retroceder) | 3               |
| 6.5 | Pruebas de navegación e interacción                   | 3               |
|     | **Subtotal HU006:**                                   | **16 horas**    |

## HU007 – Notificaciones de solicitud de Roomie

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 7.1 | Implementar envío de notificación push al enviar solicitud | 3               |
| 7.2 | Programar recepción de notificación en el dispositivo | 3               |
| 7.3 | Diseñar pantalla/listado de solicitudes recibidas     | 3               |
| 7.4 | Integrar solicitudes con el perfil del usuario        | 3               |
| 7.5 | Pruebas de notificaciones                             | 2               |
|     | **Subtotal HU007:**                                   | **14 horas**    |

## HU008 – Chat en tiempo real

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 8.1 | Diseñar interfaz de chat (lista + campo de texto)     | 3               |
| 8.2 | Implementar envío y recepción de mensajes en tiempo real (WebSocket/Firebase) | 5               |
| 8.3 | Guardar historial de conversaciones en BD             | 4               |
| 8.4 | Programar función para bloquear desde chat            | 2               |
| 8.5 | Pruebas de comunicación y rendimiento                 | 3               |
|     | **Subtotal HU008:**                                   | **17 horas**    |

## HU009 – Bloquear usuario

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 9.1 | Implementar opción de bloquear usuario desde perfil o chat | 2               |
| 9.2 | Guardar lista de bloqueados en BD                     | 2               |
| 9.3 | Evitar recepción de mensajes o solicitudes de usuarios bloqueados | 3               |
| 9.4 | Pruebas de bloqueo y desbloqueo                       | 2               |
|     | **Subtotal HU009:**                                   | **9 horas**     |

## HU010 – Estado "Ya tengo Roomie"

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------- al enviar solicitud | 3               |
| 7.2 | Programar recepción de notificación en el dispositivo | 3               |
| 7.3 | Diseñar pantalla/listado de solicitudes recibidas     | 3               |
| 7.4 | Integrar solicitudes con el perfil del usuario        | 3               |
| 7.5 | Pruebas de notificaciones                             | 2               |
|     | **Subtotal HU007:**                                   | **14 horas**    |

## HU008 – Chat en tiempo real

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 8.1 | Diseñar interfaz de chat (lista + campo de texto)     | 3               |
| 8.2 | Implementar envío y recepción de mensajes en tiempo real (WebSocket/Firebase) | 5               |
| 8.3 | Guardar historial de conversaciones en BD             | 4               |
| 8.4 | Programar función para bloquear desde chat            | 2               |
| 8.5 | Pruebas de comunicación y rendimiento                 | 3               |
|     | **Subtotal HU008:**                                   | **17 horas**    |

## HU009 – Bloquear usuario

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 9.1 | Implementar opción de bloquear usuario desde perfil o chat | 2               |
| 9.2 | Guardar lista de bloqueados en BD                     | 2               |
| 9.3 | Evitar recepción de mensajes o solicitudes de usuarios bloqueados | 3               |
| 9.4 | Pruebas de bloqueo y desbloqueo                       | 2               |
|     | **Subtotal HU009:**                                   | **9 horas**     |

## HU010 – Estado "Ya tengo Roomie"

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 10.1| Agregar opción "Ya tengo roomie" en perfil            | 2               |
| 10.2| Programar lógica para excluir perfil de recomendaciones | 2               |
| 10.3| Pruebas de cambio de estado                           | 1               |
|     | **Subtotal HU010:**                                   | **5 horas**     |

## HU011 – Eliminar cuenta registrada

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 11.1| Implementar opción de eliminar cuenta en perfil       | 2               |
| 11.2| Programar eliminación de datos en BD                  | 3               |
| 11.3| Validar confirmación antes de eliminar                | 1               |
| 11.4| Pruebas de eliminación de cuenta                      | 2               |
|     | **Subtotal HU011:**                                   | **8 horas**     |