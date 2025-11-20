**Diseño UML de la Solución**

## Diagrama de Despliegue

<img width="946" height="965" alt="Diagrama de despliegue Roomie" src="https://github.com/user-attachments/assets/216c3db5-1c4c-4f47-a34f-7a48d7156304" />

El diagrama de despliegue describe la arquitectura física de la solución RoomieMatchU, mostrando cómo se distribuyen los componentes entre los distintos nodos de ejecución y cómo se comunican entre sí. Este modelo permite visualizar la interacción entre la aplicación móvil, los servicios backend y la infraestructura utilizada para almacenamiento de datos y recursos multimedia.

El sistema adopta una arquitectura distribuida en la cual el procesamiento se reparte entre:

- **Cliente Android (APK)**: ejecuta la aplicación y la lógica de interfaz.
- **Backend en Java/Quarkus** (archivo JAR): desplegable en cualquier servidor local o privado.
- **Base de datos PostgreSQL (Render)**: gestiona la persistencia de la información transaccional.
- **AWS S3**: almacena imágenes y archivos multimedia utilizados por los perfiles y publicaciones.

>**Nota**: Actualmente, el backend no está desplegado en la nube, por lo que la APK requiere actualizar manualmente la IP del servidor donde se ejecute el JAR para funcionar correctamente.

---

## Arquitectura General del Despliegue

### 1. Dispositivo Android
- Ejecuta la aplicación móvil (.apk).
- Consume servicios REST expuestos por el backend.
- Procesa datos JSON y gestiona la experiencia de usuario con Jetpack Compose.

### 2. Servidor Backend (JAR autoejecutable)
- Construido con Quarkus.
- Expone endpoints REST para perfiles, recomendaciones, match, autenticación y carga de imágenes.
- Se conecta directamente a PostgreSQL en Render.
- Orquesta la lógica principal del sistema.

### 3. Base de Datos PostgreSQL (Render)
- Almacena información persistente del sistema como usuarios, perfiles y solicitudes.
- Gestiona alta disponibilidad sin infraestructura local adicional.

### 4. Servicio de Almacenamiento AWS S3
- Recibe y almacena fotos de perfil y multimedia de publicaciones.
- Retorna URLs que se guardan en la base de datos y usa la app móvil.
