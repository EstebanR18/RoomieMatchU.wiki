## Requerimientos funcionales (RF)

| Código | Descripción | Responsable | Usuario funcional |
|--------|-------------|-------------|-------------------|
| RF-01 | Registrar cuenta ingresando nombre completo, correo electrónico, número de teléfono, nombre de usuario y contraseña; guardar los datos en la base de datos y habilitar el acceso inmediato a la aplicación. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-02 | Iniciar sesión ingresando usuario y contraseña, validar credenciales contra la base de datos y permitir el acceso si son correctas; recuperar contraseña solicitando el correo registrado, recibir un enlace y definir una nueva contraseña. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-03 | Seleccionar tipo de perfil en el primer acceso, eligiendo entre “Busco un lugar” o “Tengo un lugar”; cargar dinámicamente el formulario de completar perfil según la elección realizada. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-04 | Completar perfil diligenciando formulario con campos obligatorios (nombre completo, edad, presupuesto, ubicación por barrio, hábitos, foto de perfil) y opcionales (género, teléfono, idioma, descripción libre, reglas de convivencia, servicios incluidos). El formulario debe adaptarse dinámicamente según el tipo de usuario (con lugar o en búsqueda). | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-05 | Editar perfil accediendo a la sección de perfil, visualizar la información guardada, modificar cualquier campo, cambiar foto y actualizar datos; permitir cambiar el tipo de usuario (de “Busco un lugar” a “Tengo un lugar” y viceversa) cargando el formulario correspondiente. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-06 | Eliminar cuenta confirmando la acción en una ventana emergente y borrar definitivamente todos los datos asociados del sistema. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-07 | Explorar perfiles recomendados deslizando en la pantalla principal, visualizar la foto destacada, etiquetas principales y secundarias, y decidir interacción con botones de aceptar, rechazar o retroceder; aceptar genera automáticamente el envío de solicitud al usuario seleccionado. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-08 | Recibir solicitudes en el chat, visualizar notificación en el listado de conversaciones y acceder al perfil del solicitante; mostrar estado inicial de la conversación como “Esperando respuesta” hasta que el usuario decida aceptar o rechazar. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-09 | Aceptar o rechazar solicitudes recibidas desde el chat: al aceptar, habilitar la conversación en tiempo real y registrar el match como coincidencia activa; al rechazar, bloquear comunicación con el usuario y retirar la solicitud de la lista. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-10 | Chatear en tiempo real con usuarios con coincidencias aceptadas, acceder al listado de chats desde el menú superior, visualizar historial de mensajes, enviar y recibir mensajes instantáneos; mantener bloqueo de conversación si la solicitud aún no ha sido aceptada por ambos. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-11 | Guardar coincidencias marcando perfiles como favoritos con un botón de corazón o desmarcarlos posteriormente en la misma sección. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-12 | Reportar usuario seleccionando la opción de reporte en el perfil o chat, especificar motivo en formulario y bloquear la conexión para impedir comunicación futura. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |
| RF-13 | Cerrar coincidencia seleccionando la opción “Ya encontré roomie” desde el perfil; marcar coincidencia como finalizada y ocultar perfil de recomendaciones. | Usuario en búsqueda de lugar / Usuario con lugar disponible | Cliente |

---

## Requerimientos no funcionales (RNF)

| Código | Descripción | Responsable (Rol) | Usuario funcional |
|--------|-------------|--------------------|-------------------|
| RNF-01 | Disponibilidad 99% horario académico (L–S 7:00–22:00). | UF1 | Cliente |
| RNF-02 | Búsquedas y recomendaciones < 2s para 5k perfiles. | UF1 | Cliente |
| RNF-03 | Seguridad: hash de contraseñas (bcrypt/argon2), JWT. | UF1 | Cliente |
| RNF-04 | Privacidad: datos personales cifrados en tránsito (HTTPS). | UF1 | Cliente |
| RNF-05 | Usabilidad: UI responsive, ≤ 3 toques para enviar solicitud. | UF1 | Cliente |
| RNF-06 | Accesibilidad: contraste AA, labels, focus visible. | UF1 | Cliente |
| RNF-07 | Mantenibilidad: API REST con versionado `/v1`. | UF1 | Cliente |
| RNF-08 | Escalabilidad: paginación y carga diferida de tarjetas. | UF1 | Cliente |
| RNF-09 | Auditabilidad: logs de autenticación, solicitudes y bloqueos. | UF1 | Cliente |
| RNF-10 | Calidad: pruebas unitarias (≥60%), pruebas de usabilidad. | UF1 | Cliente |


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