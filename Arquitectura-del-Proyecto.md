Para el desarrollo del módulo de gestión de fabricación, se ha optado por emplear la arquitectura Modelo-Vista-Controlador (MVC). Esta decisión responde a la necesidad de construir un sistema eficiente, escalable e intuitivo para los usuarios finales. El patrón MVC divide la aplicación en tres componentes principales:

* **Modelo (Model):** Es el responsable de manejar los datos y la lógica de negocio. Se encarga de gestionar la interacción con la base de datos, validaciones y reglas internas del sistema.

* **Vista (View):** Representa la interfaz gráfica que ve el usuario. Muestra los datos recibidos desde el modelo, y responde a las interacciones del usuario a través del controlador.

* **Controlador (Controller):** Actúa como intermediario entre la vista y el modelo. Procesa las solicitudes del usuario, accede al modelo para obtener datos y selecciona la vista adecuada para mostrarlos.

## Elección de Tecnologías

* La implementación de esta arquitectura estará respaldada por tecnologías modernas y robustas. A continuación, se detallan las herramientas que se utilizarán:

* Lenguaje de programación: Se utilizará C#, por su integración nativa con el ecosistema .NET y su rendimiento en aplicaciones empresariales.

* Framework:

* Para aplicaciones web, se empleará ASP.NET Core, que permite construir aplicaciones web modernas y multiplataforma con soporte para MVC.

* En caso de que se desarrolle una versión de escritorio, se optará por WPF (Windows Presentation Foundation).

* Base de datos: Se utilizará SQL Server, que ofrece rendimiento y seguridad adecuados para sistemas empresariales. Alternativamente, puede considerarse PostgreSQL si se requiere una solución open source.

* Frontend: En el desarrollo web con ASP.NET Core, se integrarán tecnologías como HTML, CSS, JavaScript y el framework de diseño Bootstrap, que permite una interfaz responsiva y moderna.

* ORM: Se trabajará con Entity Framework Core, un ORM que facilita el acceso y manipulación de datos en la base de datos, manteniendo el enfoque orientado a objetos.

* Contenedores: Se utilizará Docker para contenerizar la aplicación y sus servicios, como la base de datos. Esto permitirá un despliegue más sencillo y consistente en distintos entornos.

* Seguridad: La autenticación y autorización de usuarios será gestionada mediante ASP.NET Core Identity, que proporciona una infraestructura completa para gestionar roles, contraseñas y permisos.

* Generación de Reportes: Se usarán librerías como QuestPDF o iTextSharp para la creación de reportes en PDF. Además, se permitirá la exportación de datos en formato CSV.
