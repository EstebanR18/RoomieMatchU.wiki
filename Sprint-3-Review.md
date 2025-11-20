# Sprint Review – Sprint 3

## Información General
| Campo | Detalle |
|-------|---------|
| **Fecha** | 19/11/2025 |
| **Hora** | 9:30 a.m. |
| **Participantes** | Scrum Team: Luis Esteban Riaño Montiel, Valentina Rodríguez Casallas<br>Product Owner: —<br>Scrum Master: —<br>Invitados: N.A. |

## Objetivo del Sprint
El objetivo principal del Sprint 3 fue completar la Historia de Usuario HU006, enfocada en permitir a los usuarios explorar perfiles o publicaciones recomendadas basadas en su tipo de perfil, incorporando navegación, visualización de detalles y manejo de estados sin datos.

## Historias de Usuario Entregadas
| Código | Nombre de la Historia | Estado | Responsable | Descripción del Entregable |
|--------|------------------------|--------|-------------|-----------------------------|
| HU005 | Editar perfil personal | Completada ✓ | Esteban | Se finalizó la deuda técnica pendiente, integrando la lógica de edición, validaciones dinámicas y comunicación completa con el backend. |
| HU006 | Explorar perfiles o lugares recomendados | Completada ✓ | Esteban & Valentina | Implementación completa del carrusel de recomendaciones, incluyendo navegación entre perfiles, manejo de estado "sin más perfiles", visual refinado y conexión con datos reales del backend. |

## Resumen de Avances Técnicos

### Backend
- Integración del servicio de sugerencias para obtener perfiles recomendados según tipo de perfil.
- Refinamiento del controlador y validaciones para prevenir solicitudes sin perfil asociado.
- Pruebas con datos reales para asegurar consistencia entre el tipo de usuario y las recomendaciones devueltas.

### Frontend (Android - Jetpack Compose)
- Implementación completa del carrusel animado para explorar perfiles.
- Manejo de estado inteligente: perfiles agotados, transición entre perfiles y reintentos.
- Detección automática del tipo de perfil del usuario para cargar recomendaciones correctas.
- Pantalla de detalles ajustada visualmente, mostrando fotos, ubicación, hábitos, presupuesto y reglas.
- Manejo de errores y visualización de mensajes amigables cuando no se tienen datos o el usuario no tiene perfil creado.
- Flujo estable validado en dispositivos reales.

## Demostración
En este sprint se probó el flujo completo del módulo de recomendaciones, validando:
- Navegación fluida entre perfiles.
- Correcta obtención de datos desde el backend.
- Comportamiento adecuado cuando no hay más perfiles disponibles.
- Transiciones visuales coherentes con la aplicación.

[Demostracion Sprint 3](https://drive.google.com/file/d/1NCMN71PLsqEZfQYiT36vfSNOQ3bHlQjA/view?usp=sharing)

## Deuda Técnica
En este sprint **no queda deuda técnica pendiente**, ya que:
- HU005 fue completada.
- HU006 fue entregada totalmente funcional en backend y frontend.

## Cumplimiento del Sprint
| Métrica | Resultado |
|---------|-----------|
| Historias planificadas | 1 + deuda técnica |
| Historias completadas | 2 |
| Porcentaje de cumplimiento | **100% ✓** |

## Acciones para el Próximo Sprint
- Iniciar diseño e implementación del sistema de solicitudes entre usuarios (Match / No-match).
- Mejorar el algoritmo de ordenamiento de recomendaciones con futuras métricas.
- Preparar optimización para cargas de imágenes y tiempos de respuesta.
- Integrar métricas internas para analizar comportamiento del usuario en la pantalla de recomendaciones.
