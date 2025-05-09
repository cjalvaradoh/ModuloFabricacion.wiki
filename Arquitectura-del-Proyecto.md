Para el desarrollo del módulo de gestión de fabricación, se ha optado por emplear la arquitectura Modelo-Vista-Controlador (MVC). Esta decisión responde a la necesidad de construir un sistema eficiente, escalable e intuitivo para los usuarios finales. El patrón MVC divide la aplicación en tres componentes principales:

* **Modelo (Model):** Es el responsable de manejar los datos y la lógica de negocio. Se encarga de gestionar la interacción con la base de datos, validaciones y reglas internas del sistema.

* **Vista (View):** Representa la interfaz gráfica que ve el usuario. Muestra los datos recibidos desde el modelo, y responde a las interacciones del usuario a través del controlador.

* **Controlador (Controller):** Actúa como intermediario entre la vista y el modelo. Procesa las solicitudes del usuario, accede al modelo para obtener datos y selecciona la vista adecuada para mostrarlos.

## Elección de Tecnologías

* La implementación de esta arquitectura estará respaldada por tecnologías modernas y robustas. A continuación, se detallan las herramientas que se utilizarán:

* **Lenguaje de programación:** Se utilizará C#, por su integración nativa con el ecosistema .NET.

* **Framework:** Se empleará ASP.NET Core, que permite construir aplicaciones web modernas y multiplataforma con soporte para MVC.

* **Base de datos:** Se utilizará SQL Server, que ofrece rendimiento y seguridad adecuados para sistemas empresariales. 

* **Frontend:** En el desarrollo web con ASP.NET Core, se integrarán tecnologías como HTML, CSS, JavaScript y el framework de diseño Bootstrap, que permite una interfaz responsiva y moderna.

* **Contenedores:** Se utilizará Docker para contenerizar la aplicación y sus servicios, como la base de datos. Esto permitirá un despliegue más sencillo y consistente en distintos entornos.

* **Seguridad:** La autenticación y autorización de usuarios será gestionada mediante ASP.NET Core Identity, que proporciona una infraestructura completa para gestionar roles, contraseñas y permisos.

* **Generación de Reportes:** Se usarán librerías como QuestPDF para la creación de reportes en PDF. 

## Organización del Código
El proyecto se estructura en carpetas claramente definidas según responsabilidades, lo que facilita la navegación, comprensión y mantenimiento del código:

* **/Models:** Contiene las clases de datos y entidades del negocio.

* **/Views:** Archivos de interfaz y plantillas HTML.

* **/Controllers:** Lógica que responde a acciones del usuario y gestiona la interacción Modelo–Vista.

* **/Data:** Configuración del acceso a la base de datos y DbContext.

* **/Services:** Servicios personalizados y lógica adicional reutilizable.

* **/Reports:** Implementación de la generación de reportes PDF o CSV.

* **/wwwroot:** Archivos estáticos como hojas de estilo, scripts y recursos.

* **/DTOs:** Define los Data Transfer Objects, utilizados para intercambiar datos entre capas de la aplicación de forma segura y estructurada, evitando el acoplamiento directo con las entidades del modelo.
