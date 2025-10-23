# Sprint Review – Sprint 1

## Información General
| Campo | Detalle |
|-------|---------|
| **Fecha** | 27/09/2025 |
| **Hora** | 10:00 a.m. |
| **Participantes** | Developers: Luis Esteban Riaño Montiel, Valentina Rodríguez Casallas <br>Invitados: N.A. |

## Objetivo del Sprint
El objetivo principal del Sprint 1 fue implementar el flujo completo de registro, inicio de sesión y recuperación de contraseña, garantizando la conexión entre el frontend y backend bajo el módulo de autenticación del sistema RoomieMatchU.

## Historias de Usuario Entregadas
| Código | Nombre de la Historia | Estado | Responsable | Descripción del Entregable |
|--------|----------------------|--------|-------------|---------------------------|
| HU001 | Registro de usuario | ✅ Completada | Esteban | Implementación del registro de nuevos usuarios con validación de correo único y almacenamiento en base de datos. |
| HU002 | Inicio de sesión | ✅ Completada | Valentina | Desarrollo del servicio de autenticación en backend y la interfaz de inicio de sesión en Android con validaciones. |
| HU003 | Recuperación de contraseña | ✅ Completada | Esteban | Implementación del flujo completo de recuperación de contraseña: envío de token por correo, validación y restablecimiento exitoso. |

## Resumen de Avances Técnicos

### Backend
- Creación de endpoints REST: `/register`, `/login`, `/requestPasswordReset`, `/resetPassword`
- Configuración de envío de correos con token temporal para recuperación
- Validaciones de seguridad (correo único, formato de contraseña, validación del token)
- Manejo unificado de respuestas y códigos HTTP para facilitar consumo desde Android

### Frontend (Android - Jetpack Compose)
- Maquetación de pantallas: Registro, Inicio de sesión y Recuperar contraseña
- Integración completa con servicios del backend
- Validaciones de campos (correo, contraseñas, coincidencia, formato)
- Navegación fluida entre pantallas y mensajes de error contextualizados

## Demostración
Durante la reunión se presentó una demo funcional del flujo completo:
- Registro de nuevo usuario
- Inicio de sesión exitoso
- Solicitud y recuperación de contraseña mediante token enviado por correo
- Validación del cambio y reingreso al sistema

> Todo el flujo fue probado exitosamente en dispositivo físico Android y en Talend para endpoints backend.

## Cumplimiento del Sprint
| Métrica | Resultado |
|---------|-----------|
| Historias planificadas | 3 |
| Historias completadas | 3 |
| Porcentaje de cumplimiento | **100%** |

## Feedback del Product Owner
- Se resaltó la claridad de los mensajes de error en el login y la fluidez del flujo de autenticación
- Se recomendó incluir logs de auditoría de inicio de sesión en futuros sprints

## Acciones para el Próximo Sprint
- Integrar módulo de perfiles de usuario (HU004 y HU005)
- Iniciar diseño del flujo de configuración inicial post registro
- Documentar endpoints y estructura de base de datos en el Wiki técnico