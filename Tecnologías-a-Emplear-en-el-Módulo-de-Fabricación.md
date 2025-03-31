# Arquitectura del Proyecto

## **Definición de la Arquitectura del Proyecto**
Dado que el módulo es para gestión de fabricación y debe ser intuitivo y eficiente, se empleará la arquitectura Modelo-Vista-Controlador (MVC). Estas arquitecturas son ideales para aplicaciones web o de escritorio, ya que separan la lógica de negocio, la interfaz de usuario y la interacción con la base de datos.
  
## **Elegir Tecnologías**

- Lenguaje de programación: C# 
- Framework: **ASP.NET Core** (para desarrollo web) o WPF (para aplicaciones de escritorio).
- Base de datos: SQL Server.
- Frontend: Si usas ASP.NET Core, puedes usar Html, Css y Bootstrap
- Docker: Ideal para contenerizar la aplicación y la base de datos, facilitando el despliegue y la escalabilidad.
- ORM: Entity Framework Core para manejar la base de datos de manera eficiente.
  
## Desarrollar las Funcionalidades Principales

**1. Panel de Control:**
- Crea una vista general con gráficos y KPI usando una librería como Chart.js o Syncfusion.
  
**2. Creación de Órdenes de Producción:**
- Desarrolla un formulario para registrar nuevas órdenes.
- Usa validaciones para garantizar que los datos ingresados sean correctos.
  
**3. Seguimiento de Producción:**
- Implementa una vista para monitorear el estado de las órdenes.
  
**4. Control de Materiales:**
- Crea una pantalla para monitorear el consumo de materiales y registrar desperdicios.
  
**5. Reportes y Análisis:**
-   Implementa la generación de reportes en PDF usando librerías como QuestPDF o iTextSharp.
-     Permite la exportación de datos en formato CSV.
  
**6. Implementar Seguridad**
- Usa ASP.NET Core Identity para gestionar la autenticación y autorización de usuarios.
- Define roles como Administrador, Gestor de Producción y Operario.
- Restringe el acceso a ciertas funcionalidades según el rol del usuario.
  
  
## Resumen de Tecnologías Recomendadas
- Backend: ASP.NET Core (C#).
- Frontend: javascript, html, css y Bootstrap
- Base de datos: SQL Server o PostgreSQL.
- ORM: Entity Framework Core.
- Contenedores: Docker.
- Seguridad: ASP.NET Core Identity.
- Reportes: QuestPDF o iTextSharp.
  
