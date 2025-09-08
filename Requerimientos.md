## ¿Cómo especificarías mejor el requerimiento?

### Almacenamiento de contraseñas
**Ubicación:** Las contraseñas se almacenarán en la base de datos SQLite local usando SQLAlchemy.  
**Motivo:** Facilita pruebas locales y mantiene la persistencia de datos sin necesidad de configurar un servicio externo.

### Gestión de acceso de usuarios
La aplicación contará con un sistema de inicio de sesión (login).  
Los usuarios podrán:  
- Registrarse con un nombre de usuario único y una contraseña.  
- Iniciar sesión para acceder a áreas privadas (dashboard).  
- Las contraseñas se almacenan hasheadas usando `werkzeug.security` con `pbkdf2:sha256` para asegurar seguridad.

### Medidas de seguridad para contraseñas
- **Hashing seguro:** SHA256 con salt para que las contraseñas no se guarden en texto plano.  
- **No reversible:** Las contraseñas originales no pueden recuperarse, solo verificarse mediante comparación de hashes.  
- **Protección de sesión:** Uso de Flask-Login para manejar sesiones de usuario autenticadas.

### Información adicional al agregar una contraseña
Cada usuario debe proporcionar una palabra clave asociada a su contraseña.  
La palabra clave debe ser:  
- Única para cada contraseña.  
- Contener letras mayúsculas o minúsculas y números.

### Longitud mínima y máxima de la palabra clave
- Mínima: 4 caracteres  
- Máxima: 25 caracteres

### Generador de contraseñas
- Longitud mínima permitida: 8 caracteres  
- Longitud máxima permitida: 32 caracteres  
- Caracteres permitidos al generar la contraseña:  
  - Letras mayúsculas: [A-Z]  
  - Letras minúsculas: [a-z]  
  - Números: [0-9]  
  - Caracteres especiales permitidos: `!"#$%&'()*+,-./:;¡=¿?@[]^'{|}~`

## ¿Cómo asegurarías que el programa cumpla el requerimiento?

## Organización, explicar cómo se organizó el proyecto y el flujo de trabajo de éste.

## Incluir evidencia de flujo de trabajo y configuraciones realizadas 

## Problemas encontrados y como se solucionaron