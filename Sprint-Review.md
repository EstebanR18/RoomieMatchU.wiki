# Sprint Review – Sprint 1

## Información General
| Campo | Detalle |
|-------|---------|
| **Fecha** | 2/10/2025 |
| **Hora** | 10:00 a.m. |
| **Participantes** | Developers: Luis Esteban Riaño Montiel, Valentina Rodríguez Casallas <br>Invitados: N.A. |

## Objetivo del Sprint
El objetivo principal del Sprint 1 fue implementar el flujo completo de registro, inicio de sesión y recuperación de contraseña, garantizando la conexión entre el frontend y backend bajo el módulo de autenticación del sistema RoomieMatchU.

## Historias de Usuario Entregadas
| Código | Nombre de la Historia | Estado | Responsable | Descripción del Entregable |
|--------|----------------------|--------|-------------|---------------------------|
| HU001 | Registro de usuario | Completada ✓ | Esteban | Implementación del registro de nuevos usuarios con validación de correo único y almacenamiento en base de datos. |
| HU002 | Inicio de sesión | Completada ✓ | Valentina | Desarrollo del servicio de autenticación en backend y la interfaz de inicio de sesión en Android con validaciones. |
| HU003 | Recuperación de contraseña | Completada ✓ | Esteban | Implementación del flujo completo de recuperación de contraseña: envío de token por correo, validación y restablecimiento exitoso. |

## Resumen de Avances Técnicos

### Backend
- Creación de endpoints REST: `/register`, `/login`, `/request`, `/validate`,`/reset`
- Configuración de envío de correos con token temporal para recuperación
- Validaciones de seguridad (correo único, formato de contraseña, validación del token)
- Manejo unificado de respuestas y códigos HTTP para facilitar consumo desde Android

### Frontend (Android - Jetpack Compose)
- Maquetación de pantallas: Registro, Inicio de sesión y Recuperar contraseña
- Integración completa con servicios del backend
- Validaciones de campos (correo, contraseñas, coincidencia, formato)
- Navegación fluida entre pantallas y mensajes de error contextualizados

## Demostración
[Video Demostracion Sprint 1](https://drive.google.com/file/d/1ACi_MwmJNuL1paWVNgZXP7P2yPHvqXsy/view?usp=sharing)

> Todo el flujo fue probado exitosamente en dispositivo físico Android y en Talend para endpoints backend.

## Cumplimiento del Sprint
| Métrica | Resultado |
|---------|-----------|
| Historias planificadas | 3 |
| Historias completadas | 3 |
| Porcentaje de cumplimiento | **100%** |

## Acciones para el Próximo Sprint
- Integrar módulo de perfiles de usuario (HU004 y HU005)
- Iniciar diseño del flujo de configuración inicial post registro (asignacion de perfil)


# Sprint Review – Sprint 2

## Información General
| Campo | Detalle |
|-------|---------|
| **Fecha** | 23/10/2025 |
| **Hora** | 10:00 a.m. |
| **Participantes** | Scrum Team: Luis Esteban Riaño Montiel, Valentina Rodríguez Casallas<br>Product Owner: —<br>Scrum Master: —<br>Invitados: N.A. |

## Objetivo del Sprint
El objetivo principal del Sprint 2 fue permitir que los usuarios gestionen su información personal mediante la creación y edición de su perfil, diferenciando los tipos "Busco un lugar" y "Tengo un lugar", e integrando la persistencia de datos en backend y frontend.

## Historias de Usuario Entregadas
| Código | Nombre de la Historia | Estado | Responsable | Descripción del Entregable |
|--------|----------------------|--------|-------------|---------------------------|
| HU004 | Asignar perfil al usuario | Completada ✓ | Valentina | Implementación completa del flujo de creación de perfil, validaciones en frontend y persistencia de datos en backend. Soporte para fotos de perfil y residencia con subida a la nube. |
| HU005 | Editar perfil personal | Parcial ⚠️ | Esteban | Backend finalizado con endpoints funcionales para actualización y validación de perfiles. En frontend se diseñó la interfaz visual y estructura de navegación, pendiente implementación lógica. |

## Resumen de Avances Técnicos

### Backend
- Creación de entidades: PerfilBuscoLugarEntity y PerfilTengoLugarEntity
- Implementación de repositorios, DTOs y servicios (PerfilService, PerfilController)
- Validación de edad, campos obligatorios y asociación del perfil con el usuario
- Integración del módulo de subida de fotos con almacenamiento en Amazon S3
- Respuestas unificadas en formato JSON (MensajeResponseDTO, UploadResponse)

### Frontend (Android - Jetpack Compose)
- Diseño de pantallas dinámicas según tipo de perfil elegido
- Implementación de formularios adaptativos, validación de campos y navegación entre pasos
- Estructura visual coherente con el diseño UI propuesto
- Integración completa para el flujo "Busco un lugar" y "Tengo Lugar"
- Subida exitosa de fotos y datos personales mediante peticiones REST

## Demostración

[Video Demostracion Sprint 2](https://drive.google.com/file/d/1Vj1IisDZudK1aB7uMjNtAxei6NOApP0f/view?usp=sharing)

Durante la sesión se presentó:
- Creación exitosa del perfil "Busco un lugar", con validación de edad y subida de fotos
- Creación del perfil "Tengo un lugar", resolviendo el error de campo fotoPerfil y validando la estructura del request
- Sincronización correcta con el backend, generando registros en base de datos y subiendo imágenes a S3
- Vista preliminar del diseño de la pantalla Editar Perfil en frontend

## Deuda Técnica
| Código | Descripción | Impacto | Plan de Acción |
|--------|-------------|---------|----------------|
| HU005 | La funcionalidad completa del frontend para edición de perfil no se alcanzó a implementar dentro del sprint. | Medio – afecta la posibilidad de editar datos desde la app. | Incluir la tarea pendiente en el Sprint 3, enfocándose en la conexión del frontend con los servicios del backend y validaciones dinámicas. |

## Cumplimiento del Sprint
| Métrica | Resultado |
|---------|-----------|
| Historias planificadas | 2 |
| Historias completadas | 1.5 |
| Porcentaje de cumplimiento | **75% ⚠️** _(Deuda técnica en HU005)_ |


## Acciones para el Próximo Sprint
- Completar la implementación del frontend de HU005 (Editar Perfil)
- Iniciar la HU006 (Explorar perfiles o lugares recomendados), integrando la información de perfiles creados
- Optimizar el manejo de validaciones y mejorar los mensajes de error
- Realizar pruebas de usabilidad sobre los formularios de creación y edición