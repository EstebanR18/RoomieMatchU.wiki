<img src="https://github.com/user-attachments/assets/446515db-cc84-4f83-a035-3ddce3f1a0a6#gh-light-mode-only" width="600" />
<img src="https://github.com/user-attachments/assets/8e193ead-4e8c-45a5-95e2-1fc476c3c593#gh-dark-mode-only" width="600" />

| Concepto              | Descripción                                                                 | Observaciones |
|------------------------|-----------------------------------------------------------------------------|---------------|
| **Invitado**          | Usuario no autenticado, puede registrarse o ver términos y políticas.       | Actor UF1. |
| **Estudiante/Joven profesional** | Usuario registrado que busca roomie o lugar.                           | Actor UF2. |
| **Sistema**           | Servicios y backend que gestionan autenticación, recomendaciones y seguridad. | Actor UF3. |
| **Asesor**            | Rol de revisión de calidad, no interactúa directamente con la app.           | Actor UF4. |
| **Usuario**           | Entidad que representa una cuenta (email, password, rol).                   | Asociado a un perfil. |
| **Perfil**            | Información principal del usuario (datos personales y tipo de perfil).      | Puede ser **Perfil A** (tengo lugar) o **Perfil B** (busco lugar). |
| **Lugar**             | Datos de la vivienda (si el usuario tiene un lugar disponible).              | Aplica solo a Perfil A. |
| **PreferenciasVivienda** | Condiciones de búsqueda de un lugar (presupuesto, zona, servicios).         | Aplica solo a Perfil B. |
| **Hábitos**           | Información de convivencia (sueño, limpieza, mascotas, fumar, alcohol, estilo). | Obligatorio para ambos perfiles. |
| **Solicitud de conexión** | Representa la acción de un usuario de conectar con otro.                  | Requiere aceptación mutua. |
| **Mensaje**           | Comunicación uno-a-uno entre usuarios con conexión aceptada.                | Relacionado a solicitudes. |
| **Recomendación**     | Sugerencias de perfiles compatibles calculadas por el algoritmo.            | Solo visible si el perfil tiene datos mínimos (RB-01). |
