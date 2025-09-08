### Flujo de trabajo
1. Usuario se registra con nombre y contraseña → contraseña se hashea y se guarda en SQLite.  
2. Usuario inicia sesión → Flask-Login valida usuario y contraseña.  
3. Acceso a `dashboard` → solo usuarios autenticados pueden acceder.  
4. Usuario puede cerrar sesión → sesión finaliza y redirige al login.  


## Evidencia de flujo de trabajo y configuraciones realizadas
- **Repositorio GitHub:** Se creó un repositorio público llamado `MicroServicios`.  
- **Commits y Pull Requests:** Se realizaron commits para registrar cambios de rutas, modelos y templates.  
- **Entorno virtual:** `venv` usado para aislar dependencias.  
- **Dependencias:** Instaladas mediante `requirements.txt`.  
- **Capturas de pantalla:** *(Aquí insertar screenshots de GitHub mostrando commits, configuración de SQLite, terminal con Flask corriendo.)*
