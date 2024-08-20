# 1. Alcance.
### Objetivo del proyecto:
El proyecto tiene como objetivo reducir el desperdicio de alimentos por medio de la tecnología creando una plataforma web que conecte supermercados y restaurantes con consumidores, agricultores y organizaciones sin ánimo de lucro. La solución propuesta permite la venta de cajas sorpresa, oferta de descuentos en productos cercanos a caducar, venta de residuos orgánicos en el sector agropecuario y la facilitación de donaciones a entidades no lucrativas.

### Producto Mínimo Viable (PMV):
El PMV incluirá las siguientes funcionalidades:

- Registro y autenticación de usuarios (consumidores y administradores de establecimientos).
- Gestión de productos por parte de los establecimientos.
- Funcionalidad de compra de cajas sorpresa.
- Sistema de descuentos en productos próximos a caducar.
- Plataforma para la venta al por mayor al sector agro.
- Módulo para facilitar donaciones a organizaciones benéficas.
- Panel de control para administradores.
- Visualización de mapa mostrando establecimientos cercanos.
- Soporte de reservas o inconvenientes con establecimientos.

El software cubrirá las necesidades básicas de gestión de alimentos cercanos a su fecha de caducidad y facilitarán la interacción entre los establecimientos y los consumidores, agricultores y organizaciones benéficas. La solución inicialmente no incluirá características avanzadas como integración con sistema de inventario o análisis detallado de datos.

# 2. Descripción de Componentes.

## 2.1 Aspectos estructurales y arquitectónicos de la solución.

### 2.1.1 Estilos arquitectonicos usados:

![image](https://github.com/user-attachments/assets/2ebf490c-faf4-4d24-a4c4-d6d791953374)
![image](https://github.com/user-attachments/assets/762b6c11-cd27-4ed4-b7e9-9cdcfd0a6681)


### 2.1.2 Modelo C4:
- Diagrama de contexto:

![Diagrama en blanco (1)](https://github.com/user-attachments/assets/dceae31e-42d7-4b97-9532-ab9868bd4b06)


- Diagrama de contenedores:

![Diagrama en blanco (2)](https://github.com/user-attachments/assets/04fb34c4-c9ba-42a5-baaf-b8ca6d3e1279)


- Diagrama de componentes:

# 3. Dimensión del sistema.

### Tiempos Esperados en el Sistema:

- Tiempo de Respuesta: Se espera que el sistema tenga un tiempo de respuesta promedio de menos de 2 segundos por petición.
- Disponibilidad: El sistema será diseñado para tener una disponibilidad del 97.5% anual.

### Usuarios y Escenarios:

- Escenario Principal: La plataforma será utilizada por administradores de establecimientos y consumidores que buscan aprovechar ofertas o donar alimentos.
- Pico de Usuarios: Se espera que el pico de usuarios simultáneos sea de 100 usuarios en el primer año.
- Peticiones Concurrentes: El sistema será diseñado para manejar hasta 500 peticiones concurrentes sin degradación de rendimiento.


### Cantidad de Usuarios:

- Usuarios Activos Iniciales: Se espera que el sistema tenga entre 100 a 300 usuarios activos en el primer año (incluyendo tanto consumidores como administradores de establecimientos).
- Crecimiento Proyectado: Se espera un crecimiento anual del 50% en la base de usuarios.

### Peticiones a Recibir:

- Peticiones Diarias: Se estima que el sistema manejará entre 80 a 200 peticiones diarias en el primer año, con un crecimiento proporcional al aumento de usuarios.
- Escalabilidad: El sistema será diseñado para escalar de manera que pueda manejar hasta 2,000 peticiones diarias sin comprometer el rendimiento.

# 4. Requisitos no funcionales.

Requisitos No Funcionales

Rendimiento:
- La app debe cargar el mapa principal y mostrar establecimientos en menos de 2 segundos en redes móviles 4G o superiores.
- Las operaciones de búsqueda y filtrado deben completarse en menos de 1 segundo.

Escalabilidad:
- La arquitectura de la aplicación debe soportar un aumento del 100% en la cantidad de usuarios activos sin pérdida significativa de rendimiento.
- DynamoDB debe estar configurado para escalar automáticamente según la demanda.

Disponibilidad:
- La app debe tener una disponibilidad mínima del 99.9%, garantizando un tiempo de inactividad no superior a 8.76 horas al año.
- Se deben implementar mecanismos de recuperación automática ante fallos en AWS.

Seguridad:
- Todos los datos sensibles, como credenciales de usuario y detalles de pago, deben ser cifrados usando SSL/TLS durante la transmisión.
- El sistema de autenticación debe cumplir con las políticas de seguridad recomendadas por AWS Cognito, incluyendo la autenticación multifactor (MFA) opcional.

Usabilidad:
- La app debe ser intuitiva y fácil de usar, con un diseño responsivo que funcione correctamente en dispositivos móviles y tablets.
- El tiempo de aprendizaje para que un nuevo usuario entienda cómo navegar la app debe ser menor a 10 minutos.

Mantenimiento:
- El código debe seguir las mejores prácticas de programación, con una estructura modular y bien documentada para facilitar futuras actualizaciones y mantenimientos.
- Los logs y métricas deben ser accesibles a través de AWS CloudWatch para el monitoreo continuo y diagnóstico de problemas. (Opcional)

Compatibilidad:
- La app debe ser compatible con las versiones actuales y anteriores de los principales navegadores web (Chrome, Firefox, Safari, Edge).

Interoperabilidad:
- La app debe integrarse sin problemas con las API de Google Maps, OpenAI, y AWS Cognito, garantizando una comunicación eficaz entre servicios.

Tiempo de Respuesta del Chatbot:
- El soporte técnico del Chatbot tiene que estar disponible para resolver dudas todo el tiempo y debe responder de manera instantánea.

Legalidad y Cumplimiento:
La app debe cumplir con las regulaciones de protección de datos.


# 5. Diagrama de componentes del sistema.

![Diagrama en blanco (3)](https://github.com/user-attachments/assets/099b4bfe-4ebe-480c-a585-0d4484c15223)
Este diagrama esta muy enfocado en uno de los estilos arquitectonicos seleccionados, con este estilo arquitectónico separaremos la aplicación por capas (frontend o presentación, lógica de la aplicación o backend y acceso a datos o database), con lo que facilitaremos la escalabilidad, mantenimiento y gestión de esta. 
Tambien se evidencia el enfoque en el modelo vista controlador y client server en este diagrama, los cuales son importantes ya que el primero se enfoca bastente en como se trabajará la interfaz de usuario a pesar de ser pagina web para que funcione para dispositivos moviles y computadores y el segundo es fundamental para las aplicaciones clientes (como nuestro software web), ya que estas se comunican con un servidor que trabaja con la lógica del proyecto y el acceso a la base de datos. .


***
# 1. Equipo de trabajo.

| Persona  | Contacto | Rol | Skills |
| ------------- | ------------- |------- | ----------- |
| Laura Danniela Zárate Guerrero  | ldzarateg@eafit.edu.co  | Arquitecta/Tester | Diseño de arquitectura de software, comunicación técnica, colaboración interdisciplinaria, toma de decisiones, conocimiento de lenguajes de programación, frontend y backend y Testing y QA. |
| Valentina Morales Villada  | vmoralesv@eafit.edu.co  | Programadora/Tester | Frontend y Backend, despliegue en nube, organización y planeación.   |
| Sebastian Salazar Osorio  | ssalazaro1@eafit.edu.co  | Scrum Master/UI-UX | Diseño y prototipado de intefaces y experiencia de usuario, Backend, pensamiento y comunicación crítica y constructiva  |
| Felipe Uribe Correa | furibec1@eafit.edu.co  | UI-UX/Diseñador de Producto |Wireframes y prototipos, Diseño de interacción, Comunicación, Investigación de Usuarios y mercado.|
| Cristian Cárdenas Mogollón | cccardenam@eafit.edu.co  | Programador/Analista| Experiencia con JavaScript, código y diseño de interfaces de usuario, competencia en MongoDB y DynamoDB, incluyendo diseño de esquemas y optimización de consultas, capacidad para interpretar y traducir requisitos funcionales y no funcionales en soluciones técnicas y buen enfoque en la escalabilidad y eficiencia del código en proyectos. |


# 2. Alcance de pruebas.

### Historias de Usuario (Backlog):

- Serán probadas: Todas las historias de usuario críticas para el PMV, incluyendo registro de usuarios, gestión de productos, compra de cajas sorpresa, descuentos en productos, ventas al sector agro, y donaciones.
- No serán probadas: Características futuras o avanzadas que no van a ser parte del PMV tales como análisis de datos o la integración con un sistemas de inventario.
- Entornos de Prueba: Se realizarán pruebas en entornos de desarrollo, preproducción, y producción simulada.
- Tipo de Pruebas: Pruebas unitarias, pruebas de integración, pruebas de rendimiento, y pruebas de usabilidad.

# 3. Estrategia.

## Ciclo de Vida de Pruebas:

### 1. Planeación:
- Definición del plan de pruebas.
- Identificación de los casos de prueba.
- Estimación del tiempo y esfuerzo necesario para cada fase.
### 2. Diseño:
- Diseño de casos de prueba detallados.
- Preparación de datos de prueba.
- Configuración del entorno de pruebas.
### 3. Ejecución:
- Ejecución de pruebas unitarias y de integración durante el desarrollo.
- Ejecución de pruebas de rendimiento en el entorno de preproducción.
- Ejecución de pruebas de usabilidad con usuarios reales.
### 4. Reporte de Resultados:
- Documentación de los resultados de las pruebas.
- Identificación y reporte de defectos.
- Realización de ajustes y regresión de pruebas según sea necesario.


# 4. Recursos y costos.

### Recursos Necesarios:

- Software: Herramientas de desarrollo (React, Express.js), herramientas de pruebas (Selenium, JMeter), servidores para desarrollo, preproducción y producción.
- Hardware: Servidores para entornos de pruebas (AWS, GCP), dispositivos para pruebas móviles.
- Personas:
  - Desarrolladores: 3 desarrolladores a tiempo completo (19.231 COP/h por cada desarrollador).
  - Testers: 2 testers a tiempo (15.374 COP/h por cada tester).
  - Analista de pruebas: 1 analista (13.736 COP/h por cada Analista de pruebas).

### Costos Estimados:

- Desarrollo y pruebas: Aproximadamente 150,000,000 COP para el ciclo completo del PMV.
- Infraestructura: 1,300,000 COP anuales para servidores y herramientas de software.
- Otros Costos: 4,000,000 COP para pruebas de usabilidad y beta testing.


# 5. Tipos de pruebas y técnicas.

### Tipos de Pruebas:

- Caja Negra: Se utilizará para probar la funcionalidad del sistema sin conocimiento de la implementación interna. Esto incluye pruebas de integración, pruebas de sistema y pruebas de aceptación.
- Caja Blanca: Pruebas unitarias realizadas por los desarrolladores para validar la lógica interna del código.
- Caja Gris: Utilizada en pruebas de seguridad y rendimiento donde se requiere un conocimiento parcial del sistema interno.

### Técnicas:

- Pruebas Automatizadas: Para pruebas unitarias y de regresión.
- Pruebas Manuales: Para pruebas de usabilidad y aceptación