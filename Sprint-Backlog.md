# Sprint 1: Autenticación y Onboarding
**Objetivo:** Establecer la base de la aplicación permitiendo a los usuarios crear una cuenta y acceder al sistema de forma segura.

| Código | HU                  | PHU | Responsable |
| :----- | :------------------ | :-- |:--|
| [HU001](HU‐001)  | Registro de usuario | 5   |Esteban |
| [HU002](HU‐002)  | Inicio de sesión    | 3   |Valentina |
| [HU003](HU‐003)  | Recuperar y cambiar contraseña | 3   | Esteban |
|        | **Total**           | **11 PHU** | |

## TAREAS

### HU001 – Registro de usuario

| ID  | Actividad                                                      | Horas Estimadas |
|-----|----------------------------------------------------------------|-----------------|
| 1.1 | Diseñar formulario de registro con campos: nombre, correo, teléfono, usuario, contraseña | 3               |
| 1.2 | Implementar validación de correo y usuario únicos en la BD     | 4               |
| 1.3 | Programar lógica de registro y encriptación de contraseña      | 4               |
| 1.4 | Crear pantalla de confirmación/éxito de registro               | 2               |
| 1.5 | Manejar errores de registro (correo repetido, contraseña inválida) | 2               |
| 1.6 | Pruebas unitarias y de integración                             | 2               |
|     | **Subtotal HU001:**                                            | **17 horas**    |


### HU002 – Inicio de sesión

| ID  | Actividad                                             | Horas Estimadas |
|-----|-------------------------------------------------------|-----------------|
| 2.1 | Diseñar formulario de inicio de sesión                | 2               |
| 2.2 | Programar lógica de autenticación con correo y contraseña | 3               |
| 2.3 | Implementar persistencia de sesión | 4               |
| 2.4 | Manejar errores de credenciales inválidas             | 2               |
| 2.5 | Pruebas unitarias de login                            | 2               |
|     | **Subtotal HU002:**                                   | **13 horas**    |

### HU003 – Recuperar y cambiar contraseña

| ID  | Actividad                                                         | Horas Estimadas |
| --- | ----------------------------------------------------------------- | --------------- |
| 3.1 | Crear formulario para solicitar recuperación de contraseña        | 2               |
| 3.2 | Implementar envío de código al correo registrado                  | 3               |
| 3.3 | Crear formulario para ingresar y validar el código recibido       | 3               |
| 3.4 | Crear formulario para establecer nueva contraseña tras validación | 3               |
| 3.5 | Validar seguridad de contraseña nueva                             | 2               |
| 3.6 | Pruebas completas del flujo de recuperación con código            | 2               |
|     | **Subtotal HU003:**                                               | **15 horas**    |


# Sprint 2: Perfil y Preferencias del Usuario
**Objetivo:** Permitir que el usuario gestione su información personal y configure sus preferencias dentro de la aplicación.
| Código | HU                  | PHU | Responsable |
| :----- | :------------------ | :-- |:--|
| [HU004](HU‐004)  | Asignar perfil al usuario | 8   |Valentina |
| [HU005](HU‐005)  | Editar Perfil | 5   |Esteban|
|        | **Total**           | **13 PHU** | |

## TAREAS

### HU004 – Asignar perfil al usuario

| ID  | Actividad                                                                 | Horas Estimadas |
|-----|---------------------------------------------------------------------------|-----------------|
| 4.1 | Crear pantalla inicial para elegir tipo de perfil (“Busco un lugar” / “Tengo un lugar”) | 2 |
| 4.2 | Diseñar formularios dinámicos según el tipo de perfil elegido            | 3 |
| 4.3 | Implementar validación de campos obligatorios (foto, edad, presupuesto, barrio, hábitos) | 3 |
| 4.4 | Guardar perfil y datos en la base de datos al completar el formulario    | 2 |
| 4.5 | Mostrar mensajes de error si faltan campos obligatorios                  | 1 |
|     | **Subtotal HU004:**                                                      | **11 horas**    |



### HU005 – Editar perfil personal

| ID  | Actividad                                                               | Horas Estimadas |
|-----|-------------------------------------------------------------------------|-----------------|
| 5.1 | Crear pantalla para visualizar y editar los datos actuales del usuario | 2 |
| 5.2 | Implementar actualización de datos en backend y front                  | 3 |
| 5.3 | Validar que los campos obligatorios no queden vacíos                   | 1 |
| 5.4 | Permitir cambio de tipo de perfil y recarga del formulario correspondiente | 2 |
|     | **Subtotal HU005:**                                                    | **8 horas**     |


# Sprint 3: Recomendaciones e Interacciones entre Usuarios
**Objetivo:** Implementar la visualización de perfiles o lugares recomendados según el tipo de usuario y permitir la interacción básica (enviar solicitud, rechazar, retroceder). Además, completar la deuda técnica pendiente del Sprint 2.
| Código | HU                  | PHU | Responsable |
| :----- | :------------------ | :-- |:--|
| [HU005](HU‐005)  | Editar perfil personal _(deuda técnica del Sprint 2)_ | 5   |Esteban|
| [HU006](HU‐006)  | Explorar perfiles o lugares recomendados | 13   |Esteban|
|        | **Total**           | **18 PHU** | |

### Deuda Técnica del Sprint 2

| HU | Descripción | Estado anterior | Acciones pendientes|
|-- | -- | -- | --|
HU005 | Editar perfil personal (Tengo un lugar) | Backend completado y probado. Diseño del frontend finalizado, pero sin implementación funcional. | Implementar en Jetpack Compose la lógica completa del formulario y conexión con los endpoints existentes. Probar flujo completo de edición y actualización.|

## TAREAS

### HU005 – Editar perfil personal _(Deuda técnica del Sprint 2)_

| ID  | Actividad                                                               | Horas Estimadas |
|-----|-------------------------------------------------------------------------|-----------------|
| 5.1 | Implementar pantalla funcional de edición de perfil en Jetpack Compose | 3 |
| 5.2 | Conectar los campos con el ViewModel y endpoints del backend                 | 2 |
| 5.3 | Validar edición de campos obligatorios y guardar cambios                 | 2 |
| 5.4 | Probar flujo completo (actualización exitosa, errores y recarga) | 1 |
|     | **Subtotal HU005:**                                                    | **8 horas**     |

### HU006 – Explorar perfiles o lugares recomendados

| ID  | Actividad                                                               | Horas Estimadas |
|-----|-------------------------------------------------------------------------|-----------------|
| 6.1 | Diseñar interfaz en Compose con carrusel de recomendaciones | 3 |
| 6.2 | Implementar lógica de carga de perfiles según tipo de usuario y recomendacion | 8 |
| 6.3 | Implementar acciones (enviar solicitud, rechazar, retroceder) | 3 |
| 6.4 | Conectar la vista con el backend y guardar interacciones | 2 |
| 6.5 | Pruebas de usabilidad y rendimiento | 2 |
|     | **Subtotal HU005:**                                                    | **18 horas**     |