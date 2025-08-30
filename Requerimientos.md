## Actores / Usuarios funcionales
 
- **UF1 – Cliente**: usuario registrado que puede ser Arrendador o Arrendatario.  
- **UF2 – Sistema**: servicios y backend.  
- **UF3 – Asesor**: rol de revisión y calidad (no opera la app).  


---

## Requerimientos funcionales (RF)

| Código | Descripción | Responsable (Rol) | Usuario funcional |
|--------|-------------|--------------------|-------------------|
| RF-01 | Registrar cuenta ingresando nombre completo y correo electrónico, confirmar que el correo no exista en el sistema, recibir un correo de validación con enlace único, acceder al enlace recibido, confirmar la cuenta y habilitar el inicio de sesión en la aplicación. | Arrendador / Arrendatario | Cliente |
| RF-02 | Autenticar escribiendo correo electrónico y contraseña en el formulario de acceso, validar credenciales con la base de datos, ingresar al sistema si los datos son correctos, mostrar mensaje de error si son incorrectos, cerrar sesión desde el menú de usuario para terminar la sesión activa, recuperar contraseña solicitando el correo electrónico registrado, recibir un enlace de restablecimiento en el correo, ingresar nueva contraseña en el formulario y confirmar el cambio para habilitar nuevamente el acceso. | Arrendador / Arrendatario | Cliente |
| RF-03 | Preguntar inmediatamente después de la autenticación si el usuario busca un roomie con quien compartir su lugar o si busca un roomie con lugar, seleccionar una de las dos opciones en pantalla, mostrar el formulario de creación de perfil adaptado a la selección realizada, cargar dinámicamente los campos correspondientes al tipo de perfil y permitir al usuario continuar con el registro. | Arrendador / Arrendatario | Cliente |
| RF-04 | Crear perfil completando los datos personales requeridos, ingresar información de hábitos de convivencia, registrar presupuesto mensual y zona preferida en caso de buscar lugar o registrar características del lugar en caso de ofrecer habitación, subir una foto de perfil en formato válido, validar los datos obligatorios, guardar la información en el sistema y habilitar el perfil para que pueda ser visualizado y recomendado en la aplicación. | Arrendador / Arrendatario | Cliente |
| RF-05 | Editar perfil ingresando a la sección de configuración, visualizar los datos previamente guardados, modificar cualquier campo de datos personales, hábitos de convivencia, presupuesto o zona, actualizar la foto si es necesario, guardar los cambios, reemplazar la información anterior en el sistema y mantener la consistencia de los datos ya asociados en búsquedas y recomendaciones. | Arrendador / Arrendatario | Cliente |
| RF-06 | Eliminar perfil ingresando a la opción de desactivar cuenta, confirmar la acción mediante ventana de advertencia, marcar el perfil como inactivo en la base de datos sin borrar la información, impedir que sea mostrado en búsquedas y recomendaciones, permitir posteriormente reactivar el perfil ingresando nuevamente al sistema y seleccionando la opción de reactivar cuenta. | Arrendador / Arrendatario | Cliente |
| RF-07 | Buscar perfiles ingresando criterios en el buscador, aplicar filtros por nombre, presupuesto, ubicación y hábitos de convivencia, mostrar la lista de resultados que cumpla con las condiciones establecidas, ordenar los resultados según coincidencia, permitir al usuario explorar opciones y refinar la búsqueda ajustando los filtros en cualquier momento. | Arrendador / Arrendatario | Cliente |
| RF-08 | Visualizar recomendaciones generadas automáticamente por el algoritmo de compatibilidad, recibir una lista de perfiles sugeridos según datos de hábitos, presupuesto y ubicación, presentar cada recomendación destacando el nivel de compatibilidad, mostrar perfiles en orden descendente de coincidencia y permitir al usuario acceder al detalle de cada perfil recomendado. | Arrendador / Arrendatario | Cliente |
| RF-09 | Ver detalle de perfil recomendado seleccionando un perfil sugerido, cargar información completa con datos personales visibles, mostrar coincidencias destacadas en un apartado de compatibilidad, resaltar puntos en común en hábitos y presupuesto, permitir regresar a la lista de recomendaciones y habilitar la opción de enviar solicitud de conexión. | Arrendador / Arrendatario | Cliente |
| RF-10 | Enviar solicitud de conexión seleccionando el botón correspondiente en el perfil de otro usuario, confirmar la acción en una ventana emergente, registrar la solicitud en la base de datos, notificar al usuario receptor en su cuenta, permitir al receptor aceptar o rechazar la solicitud, actualizar el estado de la conexión según la respuesta recibida. | Arrendador / Arrendatario | Cliente |
| RF-11 | Enviar mensaje uno-a-uno accediendo al chat con un usuario cuya solicitud haya sido aceptada, escribir un mensaje en el campo de texto, presionar enviar para transmitir el contenido, registrar el mensaje en la base de datos, mostrarlo inmediatamente en la conversación y recibir en tiempo real los mensajes de respuesta del otro usuario. | Arrendador / Arrendatario | Cliente |
| RF-12 | Guardar coincidencias marcando un perfil como favorito, almacenar la selección en la base de datos del usuario, visualizar en la sección de favoritos el listado de contactos potenciales guardados, acceder nuevamente al detalle de cada favorito desde el listado y mantener disponibles las coincidencias aún si el usuario cierra sesión. | Arrendador / Arrendatario | Cliente |
| RF-13 | Reportar usuario seleccionando la opción de reporte en el perfil o en el chat, especificar la causa en un formulario, registrar el reporte en la base de datos y enviarlo al sistema de soporte, bloquear el perfil reportado para que no pueda volver a conectarse con el usuario que hizo la denuncia, impedir visualización de mensajes futuros y conservar el historial del caso para seguimiento. | Arrendador / Arrendatario | Cliente |
| RF-14 | Cerrar coincidencia seleccionando la opción “ya encontré roomie” en el perfil del usuario, confirmar la acción en ventana emergente, registrar el cierre en la base de datos, marcar la coincidencia como finalizada, impedir que el perfil siga apareciendo en recomendaciones y permitir al usuario continuar accediendo al historial de coincidencias cerradas. | Arrendador / Arrendatario | Cliente |


---

## Requerimientos no funcionales (RNF)

| Código | Descripción | Responsable (Rol) | Usuario funcional |
|--------|-------------|--------------------|-------------------|
| RNF-01 | Disponibilidad 99% horario académico (L–S 7:00–22:00). | Arrendador / Arrendatario | Cliente |
| RNF-02 | Búsquedas y recomendaciones < 2s para 5k perfiles. | Arrendador / Arrendatario | Cliente |
| RNF-03 | Seguridad: hash de contraseñas (bcrypt/argon2), JWT. | Arrendador / Arrendatario | Cliente |
| RNF-04 | Privacidad: datos personales cifrados en tránsito (HTTPS). | Arrendador / Arrendatario | Cliente |
| RNF-05 | Usabilidad: UI responsive, ≤ 3 toques para enviar solicitud. | Arrendador / Arrendatario | Cliente |
| RNF-06 | Accesibilidad: contraste AA, labels, focus visible. | Arrendador / Arrendatario | Cliente |
| RNF-07 | Mantenibilidad: API REST con versionado `/v1`. | Arrendador / Arrendatario | Cliente |
| RNF-08 | Escalabilidad: paginación y carga diferida de tarjetas. | Arrendador / Arrendatario | Cliente |
| RNF-09 | Auditabilidad: logs de autenticación, solicitudes y bloqueos. | Arrendador / Arrendatario | Cliente |
| RNF-10 | Calidad: pruebas unitarias (≥60%), pruebas de usabilidad. | Arrendador / Arrendatario | Cliente |

---

## Algoritmo de compatibilidad

| Código | Descripción | Responsable | Usuario funcional |
|--------|-------------|-------------|-------------------|
| ALG-01 | Definir modelo de compatibilidad (score 0–100) con pesos: hábitos (40%), presupuesto (30%), zona (20%), horarios (10%). | Luis | UF2 |
| ALG-02 | Normalizar campos y calcular similitud (coseno/Jaccard para tags). | Luis | UF2 |
| ALG-03 | Exponer endpoint `/matches?userId=:id&limit=20` con orden por score. | Luis | UF1 |
| ALG-04 | UI muestra tarjetas con badges de coincidencia (ej. “No fuma”, “Madrugador”). | Valentina | UF1 |

---

## Reglas de negocio (RB)

| Código | Regla | Responsable |
|--------|-------|-------------|
| RB-01 | Solo perfiles con datos mínimos reciben recomendaciones. | Valentina |
| RB-02 | Mensajería habilitada solo con solicitud mutua aceptada. | Luis |
| RB-03 | Bloqueo elimina visibilidad mutua. | Luis |
| RB-04 | Solo se muestra zona aproximada, no dirección exacta. | Valentina |

---

## Especificación de campos – Crear Perfil (RoomieMatchU)

### Perfil A – “Tengo lugar y busco roomie”

### 1. Datos personales
| Campo              | Tipo de dato   | Validación                                    | Obligatorio |
|--------------------|---------------|-----------------------------------------------|-------------|
| Nombre completo    | Texto          | Máx. 100 caracteres                           | ✅ Sí |
| Correo electrónico | Texto (email) | Formato email, único en el sistema             | ✅ Sí |
| Edad               | Entero        | Rango 18–40                                   | ✅ Sí |
| Género             | Selección     | Masculino / Femenino / Otro / Prefiero no decir | ❌ No |
| Teléfono           | Numérico      | 10 dígitos                                    | ❌ No |

---

### 2. Información del lugar
| Campo                  | Tipo de dato | Validación / Opciones                       | Obligatorio |
|------------------------|--------------|---------------------------------------------|-------------|
| Dirección aproximada   | Texto        | Máx. 150 caracteres (sin datos sensibles exactos) | ✅ Sí |
| Tipo de vivienda       | Selección    | Apartamento / Casa / Estudio                | ✅ Sí |
| Número de habitaciones | Entero       | Mínimo 1                                    | ✅ Sí |
| Habitaciones disponibles | Entero     | ≥ 1                                         | ✅ Sí |
| Servicios incluidos    | Selección    | Agua / Luz / Gas / Internet / Otros         | ❌ No |
| Renta por habitación   | Numérico (COP) | Mayor a 0                                 | ✅ Sí |
| Reglas del lugar       | Texto        | Máx. 200 caracteres                         | ❌ No |

---

### 3. Hábitos de convivencia
| Campo            | Tipo de dato   | Validación / Opciones                          | Obligatorio |
|------------------|---------------|-----------------------------------------------|-------------|
| Horario de sueño | Selección     | Madrugador / Nocturno / Flexible               | ✅ Sí |
| Limpieza y orden | Escala        | Escala 1–5 (1: desordenado – 5: muy ordenado)  | ✅ Sí |
| Mascotas         | Selección     | Sí tengo / No tengo / Me gustaría / No me gustan | ✅ Sí |
| Fuma             | Booleano      | Sí / No                                       | ✅ Sí |
| Consume alcohol  | Booleano      | Sí / No                                       | ❌ No |
| Estilo de vida   | Selección     | Tranquilo / Social / Mixto                     | ✅ Sí |

---

### 4. Foto de perfil
| Campo          | Tipo de dato | Validación                       | Obligatorio |
|----------------|--------------|----------------------------------|-------------|
| Imagen de perfil | Archivo (JPG/PNG) | Máx. 2MB, formato válido | ✅ Sí |

---


### 🧳 Perfil B – “Busco un lugar con roomie”

### 1. Datos personales
| Campo              | Tipo de dato   | Validación                                    | Obligatorio |
|--------------------|---------------|-----------------------------------------------|-------------|
| Nombre completo    | Texto          | Máx. 100 caracteres                           | ✅ Sí |
| Correo electrónico | Texto (email) | Formato email, único en el sistema             | ✅ Sí |
| Edad               | Entero        | Rango 18–40                                   | ✅ Sí |
| Género             | Selección     | Masculino / Femenino / Otro / Prefiero no decir | ❌ No |
| Teléfono           | Numérico      | 10 dígitos                                    | ❌ No |

---

### 2. Preferencias de vivienda
| Campo                     | Tipo de dato | Validación / Opciones                       | Obligatorio |
|---------------------------|--------------|---------------------------------------------|-------------|
| Presupuesto mínimo mensual | Numérico (COP) | Mayor a 0                                  | ✅ Sí |
| Presupuesto máximo mensual | Numérico (COP) | Mayor o igual al mínimo                     | ✅ Sí |
| Incluye servicios          | Booleano      | Sí / No                                    | ❌ No |
| Zona preferida             | Texto/Lista   | Selección de barrios/zona                   | ✅ Sí |
| Distancia máxima al campus | Numérico (km) | Rango 0–20                                  | ❌ No |

---

### 3. Hábitos de convivencia
| Campo            | Tipo de dato   | Validación / Opciones                          | Obligatorio |
|------------------|---------------|-----------------------------------------------|-------------|
| Horario de sueño | Selección     | Madrugador / Nocturno / Flexible               | ✅ Sí |
| Limpieza y orden | Escala        | Escala 1–5 (1: desordenado – 5: muy ordenado)  | ✅ Sí |
| Mascotas         | Selección     | Sí tengo / No tengo / Me gustaría / No me gustan | ✅ Sí |
| Fuma             | Booleano      | Sí / No                                       | ✅ Sí |
| Consume alcohol  | Booleano      | Sí / No                                       | ❌ No |
| Estilo de vida   | Selección     | Tranquilo / Social / Mixto                     | ✅ Sí |

---

### 4. Foto de perfil
| Campo          | Tipo de dato | Validación                       | Obligatorio |
|----------------|--------------|----------------------------------|-------------|
| Imagen de perfil | Archivo (JPG/PNG) | Máx. 2MB, formato válido | ✅ Sí |

---

### Validaciones globales

- Correo debe ser **único** en el sistema.  
- Edad mínima: **18 años**.  
- Presupuesto máximo ≥ presupuesto mínimo (en Perfil B).  
- Foto obligatoria para acceder a recomendaciones.  
- En Perfil A, debe haber al menos **1 habitación disponible** para publicar el lugar.  

---