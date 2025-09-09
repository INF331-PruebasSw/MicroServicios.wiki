# ¿Cómo especificarías mejor el requerimiento?

### Almacenamiento de contraseñas
**Ubicación:** Las contraseñas se almacenarán en la base de datos SQLite local usando SQLAlchemy.  
**Motivo:** Facilita pruebas locales y mantiene la persistencia de datos sin necesidad de configurar un servicio externo.

### Gestión de acceso de usuarios
La aplicación contará con un sistema de inicio de sesión (login).  
Los usuarios podrán:  
- Registrarse con un nombre de usuario único y una contraseña.  
- Iniciar sesión para acceder a áreas privadas. 
- Las contraseñas se almacenan hasheadas usando `werkzeug.security` con `pbkdf2:sha256` para asegurar seguridad.

### Medidas de seguridad para contraseñas
- **Hashing seguro:** SHA256 con salt para que las contraseñas no se guarden en texto plano.  
- **No reversible:** Las contraseñas originales no pueden recuperarse, solo verificarse mediante comparación de hashes.  
- **Protección de sesión:** Uso de Flask-Login para manejar sesiones de usuario autenticadas.

