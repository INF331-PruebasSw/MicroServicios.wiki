# ¿Cómo especificarías mejor el requerimiento?

### Gestión de eventos (CRUD) Crear, consultar, actualizar y eliminar eventos.
- Nombre (texto, obligatorio, máximo 100 caracteres)  
- Descripción (texto, obligatorio)  
- Fecha y hora (posterior a la fecha actual)  
- Categoría (Charla, Taller o Show, obligatorio)  
- Precio de entrada (entero positivo)  
- Cupos disponibles (entero positivo)  

### Registro de ventas y devoluciones
- Permitir registrar la venta de entradas, decrementando los cupos disponibles. No se puede vender más entradas de las disponibles.  
- Permitir registrar devoluciones de entradas, incrementando los cupos disponibles sin superar la capacidad máxima. No se puede devolver más entradas que las vendidas.  

### Filtrado y busqueda de eventos
- Permitir filtrar por título y categoría.  
- Mostrar solo eventos que coincidan con los criterios.  

### Generación de reportes
- Total de eventos registrados, cupos disponibles, lista de eventos agotados.

### Autenticación
- Solo usuarios registrados y autenticados pueden acceder a las funcionalidades de la página
- Solo se considera un tipo de usuario, el cual puede realizar todas las opciones ya mencionadas