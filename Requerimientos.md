# 1. ¿Cómo especificarías mejor el requerimiento?

#### Gestión de eventos (CRUD) Crear, consultar, actualizar y eliminar eventos.  
- Nombre (texto, obligatorio, máximo 100 caracteres)  
- Descripción (texto, obligatorio)  
- Fecha y hora (posterior a la fecha actual)  
- Categoría (Charla, Taller o Show, obligatorio)  
- Precio de entrada (entero positivo)  
- Cupos disponibles (entero positivo)  

#### Registro de ventas y devoluciones
- Permitir registrar la venta de entradas, decrementando los cupos disponibles. No se puede vender más entradas de las disponibles.  
- Permitir registrar devoluciones de entradas, incrementando los cupos disponibles sin superar la capacidad máxima. No se puede devolver más entradas que las vendidas.  

#### Filtrado y busqueda de eventos
- Permitir filtrar por título y categoría.  
- Mostrar solo eventos que coincidan con los criterios.  

#### Generación de reportes
- Total de eventos registrados, cupos disponibles, lista de eventos agotados.

#### Autenticación
- Solo usuarios registrados y autenticados pueden acceder a las funcionalidades de la página
- Solo se considera un tipo de usuario, el cual puede realizar todas las opciones ya mencionadas

# 2. ¿Cómo asegurarías que el programa cumpla el requerimiento?

#### Gestión de eventos (CRUD)
- Verificar que se pueda crear un evento con datos válidos y que se almacene correctamente.  
- Verificar que se pueda consultar un evento y que la información coincida con lo registrado.  
- Verificar que se pueda editar un evento y que los cambios se reflejen correctamente en la base de datos y la interfaz.  
- Verificar que se pueda eliminar un evento y que desaparezca de la lista de eventos y del resumen de reportes.  

#### Registro de ventas y devoluciones
- Verificar que la venta de entradas disminuya los cupos disponibles correctamente.  
- Verificar que no se pueda vender más entradas de las disponibles, mostrando un mensaje de error.  
- Verificar que la devolución de entradas aumente los cupos disponibles correctamente.  
-Verificar que no se pueda devolver más entradas que las vendidas.  

#### Revisar que todas las transacciones se reflejen correctamente en la base de datos.
- Filtrado y búsqueda de eventos
- Aplicar filtros por título y verificar que solo se muestren los eventos correspondientes.
- Aplicar filtros por categoría y verificar coincidencia exacta.
- Comprobar que si no hay eventos que cumplan los criterios, no se muestre nada
- Verificar que los filtros funcionen de manera consistente y no alteren otros datos.

#### Generación de reportes
- Revisar que el total de eventos registrados coincida con los datos reales.
- Verificar que el total de cupos disponibles sea correcto después de ventas y devoluciones.
- Verificar que la lista de eventos agotados solo incluya eventos con cupo 0.
- Comprobar que los reportes se actualicen automáticamente después de cualquier cambio.

#### Autenticación
- Intentar acceder a cualquier funcionalidad sin iniciar sesión y verificar que se bloquee el acceso.
- Verificar que solo usuarios registrados y autenticados puedan crear, editar, eliminar eventos o registrar ventas/devoluciones.
- Comprobar que el logout cierre correctamente la sesión y redirija al login

# 3. Organización, explicar cómo se organizó el proyecto y el flujo de trabajo de éste.

El proyecto está organizado de manera modular y clara para facilitar su mantenimiento y colaboración:

MicroEventos/  
│  
├─ templates/  
├─ instance/  
├─ static/    
├─ app.py   
├─ models.py      
├─ routes.py         
├─ venv/   
├─ README.txt               
└─ requirements.txt       

#### Flujo de trabajo
- Paradigma de gestión de código: Git Flow
- Ramas principales:
main: Contiene código estable listo para producción.
develop: Rama de integración de nuevas funcionalidades antes de pasar a main.
- Ramas auxiliares:
feature/nombre-funcionalidad: Para implementar nuevas funcionalidades.

#### Ciclo de trabajo
- Creación de rama de funcionalidad
- git checkout -b feature/nueva-funcionalidad

#### Desarrollo y pruebas individuales
- Realizar cambios y commits frecuentes.
- Ejecutar pruebas unitarias y funcionales locales.
- Push de rama al repositorio remoto
- git push origin feature/nueva-funcionalidad

#### Pull Request (PR)
- Abrir PR hacia develop.
- Revisores validan el código (cumplimiento de requerimientos, calidad de código y pruebas).
- Resolución de conflictos
- Integrar cambios de develop si hay conflictos.
- Merge a develop tras aprobación del PR.

#### Roles y responsabilidades
- Revisión de PRs y pruebas cruzadas.
- Implementación de funcionalidades.

# 4. Incluir evidencia de flujo de trabajo y configuraciones realizadas

#### Flujo de trabajo
- Usuario se registra con nombre y contraseña → contraseña se hashea y se guarda en SQLite.  
- Usuario inicia sesión → Flask-Login valida usuario y contraseña.  
- Acceso a home → solo usuarios autenticados pueden acceder.  
- Usuario puede cerrar sesión → sesión finaliza y redirige al login.  

#### Evidencia de flujo de trabajo y configuraciones realizadas
- **Repositorio GitHub:** Se creó un repositorio público llamado `MicroServicios` dentro de la organización INF331-PruebasSw.  
- **Commits y Pull Requests:** Se realizaron commits para registrar cambios de rutas, modelos y templates.  
- **Entorno virtual:** `venv` usado para aislar dependencias.  
- **Dependencias:** Instaladas mediante `requirements.txt`.  
- **Capturas de pantalla:** 

<img width="1365" height="595" alt="image" src="https://github.com/user-attachments/assets/86622404-c7ab-41d7-8aec-7f9067d7a7c3" />

<img width="1338" height="593" alt="image" src="https://github.com/user-attachments/assets/34f24bbe-3bcc-4547-8456-80713046f7ec" />



# 5. Problemas encontrados y como se solucionaron
- Error de validación al vender más entradas que disponibles, se agregó validación en backend y mensaje de error claro.
- Solo el creador de un evento podría editar o eliminar, se modificaron restricciones.
- Redirección de rutas cuando no se podían realizar las acciones, se generaron mensajes de error y mantenimiento en la página actual.


