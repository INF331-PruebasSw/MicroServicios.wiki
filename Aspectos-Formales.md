## Administración de fuentes

### Paradigma elegido: Git Flow
El paradigma seleccionado para la administración de fuentes es **Git Flow**, ya que:  
- Permite separar el código estable del código en desarrollo mediante ramas principales (`main` y `develop`).  
- Facilita la integración de nuevas funcionalidades a través de ramas específicas (feature, hotfix, release).  
- Mejora la colaboración en equipo al establecer un flujo de trabajo ordenado y claro.  
- Soporta buenas prácticas de despliegue continuo y control de versiones.

### Aspectos mínimos de administración

#### Protección de ramas
- **Rama `main`**: protegida, no se permite *push* directo. Solo se actualiza a través de *pull requests*.  
- Las ramas auxiliares se eliminan tras ser fusionadas para mantener limpio el historial.  

#### Revisores / Aprobadores
- Todo *pull request* debe ser revisado por el otro integrante del grupo.  
- El revisor debe verificar:  
  - Cumplimiento del requerimiento asociado.  
  - Calidad del código (estilo, modularidad, legibilidad).  
  - Que todas las pruebas automáticas y manuales se ejecuten exitosamente.  
- No se permite fusionar un *pull request* sin al menos **una aprobación**.