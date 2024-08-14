# 1. Alcance.
### Objetivo del Proyecto:
El software tiene como objetivo reducir el desperdicio de alimentos mediante la creación de una plataforma web que conecta a supermercados y restaurantes con consumidores, agricultores y organizaciones benéficas. El sistema permitirá la venta de cajas sorpresa, la oferta de descuentos en productos próximos a caducar, la venta de residuos orgánicos al sector agropecuario y la facilitación de donaciones a entidades sin fines de lucro.

### Producto Mínimo Viable (PMV):
El PMV incluirá las siguientes funcionalidades:

- Registro y autenticación de usuarios (consumidores y administradores de establecimientos).
- Gestión de productos por parte de los establecimientos.
- Funcionalidad de compra de cajas sorpresa.
- Sistema de descuentos en productos próximos a caducar.
- Plataforma para la venta al por mayor al sector agro.
- Módulo para facilitar donaciones a organizaciones benéficas.
- Panel de control para administradores.

El software cubrirá las necesidades básicas de gestión de alimentos próximos a caducar y facilitará transacciones entre los establecimientos y los consumidores/agricultores/entidades benéficas. No incluirá inicialmente características avanzadas como integración con sistemas de inventario o análisis detallado de datos.

# 2. Descripción de Componentes.

## 2.1 Aspectos estructurales y arquitectónicos de la solución.

### 2.1.1 Estilos arquitectonicos usados:

![image](https://github.com/user-attachments/assets/b0283f3d-3a67-4034-8c30-09acf13791d8)
![image](https://github.com/user-attachments/assets/a315b2dd-a45e-4027-ac0e-e72dedee8aee)


### 2.1.2 Vista lógica - Diagrama de clases de diseño:
### 2.1.3 Vista lógica - Diagrama Entidad-Relación (Modelo de datos o de persistencia):
### 2.1.4 Modelo C4:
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
# 5. Diagrama de clases.
# 6. Diagrama de componenetes del sistema.

![Diagrama en blanco](https://github.com/user-attachments/assets/bdcb6f7b-a5e6-4400-8a7c-f0077b18af89)

***
# 1. Equipo de trabajo.

| Persona  | Contacto | Rol | Skills |
| ------------- | ------------- |------- | ----------- |
| Laura Danniela Zárate Guerrero  | ldzarateg@eafit.edu.co  | Arquitecta/Tester | asdas |
| Valentina Morales Villada  | vmoralesv@eafit.edu.co  | Programadora/Tester | asdasd   |
| Sebastian Salazar Osorio  | ssalazaro1@eafit.edu.co  | Scrum Master/UI-UX | asdasdasa |
| Felipe Uribe Correa | furibec1@eafit.edu.co  | UI-UX/Diseñador de Producto | sdasdas  |
| Cristian Cárdenas Mogollón | cccardenam@eafit.edu.co  | Programador/Analista| asdasd  |


# 2. Alcance de pruebas.

### Historias de Usuario (Backlog):

- Serán probadas: Todas las historias de usuario críticas para el PMV, incluyendo registro de usuarios, gestión de productos, compra de cajas sorpresa, descuentos en productos, ventas al sector agro, y donaciones.
- No serán probadas: Características futuras o avanzadas que no forman parte del PMV, como análisis de datos o integración con sistemas de inventario.
- Entornos de Prueba: Se realizarán pruebas en entornos de desarrollo, preproducción, y producción simulada.
- Tipo de Pruebas: Pruebas unitarias, pruebas de integración, pruebas de rendimiento, y pruebas de usabilidad.


# 3. Estrategia.

## Ciclo de Vida de Pruebas:

### 1. Planeación:
- Definición del plan de pruebas.
- Identificación de los casos de prueba.
- Estimación del esfuerzo y tiempo necesario para cada fase.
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

- Software: Herramientas de desarrollo (), herramientas de pruebas (Selenium, JMeter), servidores para desarrollo, preproducción y producción.
- Hardware: Servidores para entornos de pruebas (), dispositivos para pruebas móviles.
- Personas:
  - Desarrolladores: 3 desarrolladores a tiempo completo (?? por hora).
  - Testers: 2 testers a tiempo parcial (??? por hora).
  - Analista de pruebas: 1 analista (??? por hora).

### Costos Estimados:

- Desarrollo y pruebas: Aproximadamente ??? para el ciclo completo del PMV.
- Infraestructura: ??? anuales para servidores y herramientas de software.
- Otros Costos: ??? para pruebas de usabilidad y beta testing.


# 5. Tipos de pruebas y técnicas.

### Tipos de Pruebas:

- Caja Negra: Se utilizará para probar la funcionalidad del sistema sin conocimiento de la implementación interna. Esto incluye pruebas de integración, pruebas de sistema y pruebas de aceptación.
- Caja Blanca: Pruebas unitarias realizadas por los desarrolladores para validar la lógica interna del código.
- Caja Gris: Utilizada en pruebas de seguridad y rendimiento donde se requiere un conocimiento parcial del sistema interno.

### Técnicas:

- Pruebas Automatizadas: Para pruebas unitarias y de regresión.
- Pruebas Manuales: Para pruebas de usabilidad y aceptación