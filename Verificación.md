# ¿Cómo asegurarías que el programa cumpla el requerimiento?

### Gestión de eventos (CRUD)
- Verificar que se pueda crear un evento con datos válidos y que se almacene correctamente.  
- Verificar que se pueda consultar un evento y que la información coincida con lo registrado.  
- Verificar que se pueda editar un evento y que los cambios se reflejen correctamente en la base de datos y la interfaz.  
- Verificar que se pueda eliminar un evento y que desaparezca de la lista de eventos y del resumen de reportes.  

### Registro de ventas y devoluciones
- Verificar que la venta de entradas disminuya los cupos disponibles correctamente.  
- Verificar que no se pueda vender más entradas de las disponibles, mostrando un mensaje de error.  
- Verificar que la devolución de entradas aumente los cupos disponibles correctamente.  
-Verificar que no se pueda devolver más entradas que las vendidas.  

### Revisar que todas las transacciones se reflejen correctamente en la base de datos.
- Filtrado y búsqueda de eventos
- Aplicar filtros por título y verificar que solo se muestren los eventos correspondientes.
- Aplicar filtros por categoría y verificar coincidencia exacta.
- Comprobar que si no hay eventos que cumplan los criterios, no se muestre nada
- Verificar que los filtros funcionen de manera consistente y no alteren otros datos.

### Generación de reportes
- Revisar que el total de eventos registrados coincida con los datos reales.
- Verificar que el total de cupos disponibles sea correcto después de ventas y devoluciones.
- Verificar que la lista de eventos agotados solo incluya eventos con cupo 0.
- Comprobar que los reportes se actualicen automáticamente después de cualquier cambio.

### Autenticación
- Intentar acceder a cualquier funcionalidad sin iniciar sesión y verificar que se bloquee el acceso.
- Verificar que solo usuarios registrados y autenticados puedan crear, editar, eliminar eventos o registrar ventas/devoluciones.
- Comprobar que el logout cierre correctamente la sesión y redirija al login