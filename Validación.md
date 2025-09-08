# ¿Cómo asegurarías que el programa cumpla el requerimiento? (Verificación)

- **Tests de registro/login:**  
  - Crear usuarios de prueba y verificar que las contraseñas se guarden hasheadas.  
  - Intentar iniciar sesión con contraseña incorrecta y confirmar que el acceso sea denegado.  

- **Tests de sesión:**  
  - Verificar que solo usuarios autenticados puedan acceder al dashboard.  
  - Verificar que `logout` cierre la sesión correctamente.  

- **Validación de contraseñas:**  
  - Probar longitud mínima/máxima de palabras clave y contraseñas generadas.  
  - Confirmar que los caracteres especiales, letras y números se acepten según lo especificado.
