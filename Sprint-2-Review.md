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