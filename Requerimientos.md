## 🎯 Actores / Usuarios funcionales

- **UF1 – Invitado**: visitante no autenticado.  
- **UF2 – Estudiante/Joven profesional**: usuario registrado que busca roomie.  
- **UF3 – Sistema**: servicios y backend.  
- **UF4 – Asesor**: rol de revisión y calidad (no opera la app).  

---

## ✅ Requerimientos funcionales (RF)

| Código | Descripción | Responsable (Rol) | Usuario funcional |
|--------|-------------|-------------------|-------------------|
| RF-01 | Registro de cuenta con email, nombre y validación por correo. | Valentina | UF1, UF2 |
| RF-02 | Autenticación (login/logout) y recuperación de contraseña por email. | Luis | UF2 |
| RF-03 | Crear perfil: datos personales, hábitos de convivencia, presupuesto, zona preferida, foto. | Valentina | UF2 |
| RF-04 | Editar perfil: actualizar cualquier campo del perfil. | Valentina | UF2 |
| RF-05 | Eliminar perfil: baja lógica con opción de reactivación. | Luis | UF2 |
| RF-06 | Búsqueda con filtros: por nombre, presupuesto, ubicación, hábitos. | Valentina | UF2 |
| RF-07 | Visualizar recomendaciones generadas por algoritmo de compatibilidad. | Luis | UF2 |
| RF-08 | Ver detalle de perfil recomendado con coincidencias destacadas. | Valentina | UF2 |
| RF-09 | Enviar solicitud de conexión a otro usuario. | Luis | UF2 |
| RF-10 | Mensajería uno-a-uno entre usuarios con solicitud aceptada. | Luis | UF2 |
| RF-11 | Guardar coincidencias (favoritos) y listado de contactos potenciales. | Valentina | UF2 |
| RF-12 | Notificaciones in-app y por correo para solicitudes/mensajes. | Luis | UF2 |
| RF-13 | Configuración de privacidad: ocultar apellido, foto y mostrar zona aproximada. | Valentina | UF2 |
| RF-14 | Reporte/bloqueo de usuario por conducta inapropiada. | Luis | UF2 |
| RF-15 | Onboarding con checklist de perfil mínimo. | Valentina | UF2 |
| RF-16 | Historial básico: fecha de match, primer mensaje, estado. | Luis | UF2 |
| RF-17 | Cerrar coincidencia (marcar como “ya encontré roomie”). | Valentina | UF2 |
| RF-18 | Exportar listado de contactos potenciales (CSV). | Luis | UF2 |
| RF-19 | Ver términos y políticas de uso y aceptación. | Valentina | UF1, UF2 |
| RF-20 | Panel mínimo de soporte con métricas de uso. | Luis | UF3, UF4 |

---

## ⚙️ Requerimientos no funcionales (RNF)

| Código | Descripción | Responsable (Rol) | Usuario funcional |
|--------|-------------|-------------------|-------------------|
| RNF-01 | Disponibilidad 99% horario académico (L–S 7:00–22:00). | Luis | UF2 |
| RNF-02 | Búsquedas y recomendaciones < 2s para 5k perfiles. | Luis | UF2 |
| RNF-03 | Seguridad: hash de contraseñas (bcrypt/argon2), JWT. | Luis | UF2 |
| RNF-04 | Privacidad: datos personales cifrados en tránsito (HTTPS). | Luis | UF2 |
| RNF-05 | Usabilidad: UI responsive, ≤ 3 toques para enviar solicitud. | Valentina | UF2 |
| RNF-06 | Accesibilidad: contraste AA, labels, focus visible. | Valentina | UF2 |
| RNF-07 | Mantenibilidad: API REST con versionado `/v1`. | Luis | UF3 |
| RNF-08 | Escalabilidad: paginación y carga diferida de tarjetas. | Luis | UF2 |
| RNF-09 | Auditabilidad: logs de autenticación, solicitudes y bloqueos. | Luis | UF3 |
| RNF-10 | Calidad: pruebas unitarias (≥60%), pruebas de usabilidad. | Valentina | UF2 |

---

## 🧮 Algoritmo de compatibilidad

| Código | Descripción | Responsable | Usuario funcional |
|--------|-------------|-------------|-------------------|
| ALG-01 | Definir modelo de compatibilidad (score 0–100) con pesos: hábitos (40%), presupuesto (30%), zona (20%), horarios (10%). | Luis | UF3 |
| ALG-02 | Normalizar campos y calcular similitud (coseno/Jaccard para tags). | Luis | UF3 |
| ALG-03 | Exponer endpoint `/matches?userId=:id&limit=20` con orden por score. | Luis | UF2 |
| ALG-04 | UI muestra tarjetas con badges de coincidencia (ej. “No fuma”, “Madrugador”). | Valentina | UF2 |

---

## 📜 Reglas de negocio (RB)

| Código | Regla | Responsable |
|--------|-------|-------------|
| RB-01 | Solo perfiles con datos mínimos reciben recomendaciones. | Valentina |
| RB-02 | Mensajería habilitada solo con solicitud mutua aceptada. | Luis |
| RB-03 | Bloqueo elimina visibilidad mutua. | Luis |
| RB-04 | Solo se muestra zona aproximada, no dirección exacta. | Valentina |

---

## 📋 Especificación de campos – Crear Perfil (RoomieMatchU)

### 1. Datos personales

| Campo              | Tipo de dato   | Validación                                    | Obligatorio |
|--------------------|---------------|-----------------------------------------------|-------------|
| Nombre completo    | Texto          | Máx. 100 caracteres                           | ✅ Sí |
| Correo electrónico | Texto (email) | Formato email, único en el sistema             | ✅ Sí |
| Edad               | Entero        | Rango 18–40                                   | ✅ Sí |
| Género             | Selección     | Opciones: Masculino / Femenino / Otro / Prefiero no decir | ❌ No |
| Teléfono           | Numérico      | 10 dígitos                                    | ❌ No |

---

### 2. Hábitos de convivencia

| Campo            | Tipo de dato   | Validación / Opciones                          | Obligatorio |
|------------------|---------------|-----------------------------------------------|-------------|
| Horario de sueño | Selección     | Madrugador / Nocturno / Flexible               | ✅ Sí |
| Limpieza y orden | Escala        | Escala 1–5 (1: desordenado – 5: muy ordenado)  | ✅ Sí |
| Mascotas         | Selección     | Sí tengo / No tengo / Me gustaría / No me gustan | ✅ Sí |
| Fuma             | Booleano      | Sí / No                                       | ✅ Sí |
| Consume alcohol  | Booleano      | Sí / No                                       | ❌ No |
| Estilo de vida   | Selección     | Tranquilo / Social / Mixto                     | ✅ Sí |

---

### 3. Presupuesto

| Campo                     | Tipo de dato | Validación                         | Obligatorio |
|---------------------------|--------------|------------------------------------|-------------|
| Presupuesto mínimo mensual | Numérico (COP) | Mayor a 0                           | ✅ Sí |
| Presupuesto máximo mensual | Numérico (COP) | Mayor o igual al mínimo             | ✅ Sí |
| Incluye servicios          | Booleano      | Sí / No                             | ❌ No |

---

### 4. Zona preferida

| Campo                  | Tipo de dato | Validación                         | Obligatorio |
|------------------------|--------------|------------------------------------|-------------|
| Ciudad                 | Texto        | Máx. 50 caracteres                 | ✅ Sí |
| Zona/Barrio            | Texto/Lista  | Selección de barrios/zona           | ✅ Sí |
| Distancia máxima campus | Numérico (km) | Rango 0–20                          | ❌ No |

---

### 5. Foto de perfil

| Campo          | Tipo de dato | Validación                         | Obligatorio |
|----------------|--------------|------------------------------------|-------------|
| Imagen de perfil | Archivo (JPG/PNG) | Máx. 2MB, formato válido | ✅ Sí (para habilitar recomendaciones) |

---

### 📌 Validaciones globales

- Correo debe ser **único** en el sistema.  
- Edad mínima: **18 años**.  
- Presupuesto máximo ≥ presupuesto mínimo.  
- Foto obligatoria para acceder a recomendaciones.  

---