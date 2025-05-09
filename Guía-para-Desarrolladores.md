## Herramientas y Entorno de Desarrollo
Para el desarrollo del módulo se utilizaron las siguientes herramientas:

* IDE: Visual Studio 2022

* Lenguaje: C#

* Arquitectura: MVC (Modelo-Vista-Controlador)

* Base de Datos: SQL Server

* Contenedores: Docker (para control de ambientes y despliegue)

* ORM: Entity Framework Core

* Control de versiones: Git

* Almacenamiento de imágenes: Cloudinary

Esta configuración permite mantener un entorno de desarrollo controlado, reproducible y fácilmente escalable entre diferentes máquinas.

Layout de Pantallas

* Login, Registro y Dashboard

* Orden y Seguimiento Produccion

* Materiales y Reportes
Concepto General
Ambas pantallas siguen el patrón de arquitectura MVC, con una separación clara de responsabilidades entre modelos, vistas y controladores.

Materiales
Esta pantalla permite gestionar todos los materiales requeridos para los procesos de producción. Se contemplan materias primas e insumos. Entre los datos gestionados están:

* Nombre

* Descripción

* Unidad de medida

* Precio por unidad

* Dimensiones

* Stock actual

* Imágenes del material (almacenadas vía Cloudinary)

## **Modelo**
El modelo Material contiene las propiedades necesarias con sus respectivos tipos de datos (string, int, float, etc.).
Además, se definió en el DbContext para su integración con Entity Framework y persistencia en la base de datos.

## **Controlador**
El controlador de Materiales fue generado con Entity Framework, permitiendo operaciones CRUD básicas.
Se realizaron las siguientes personalizaciones:

En el método HttpPost Edit, se agregó lógica para almacenar imágenes a través de Cloudinary, mediante la recepción de parámetros adicionales que contienen las URLs.

Validación de datos y redireccionamiento adecuado tras edición o creación.

**## Vista**
La vista fue diseñada con:

HTML y Bootstrap para una interfaz responsive y amigable.

CSS personalizado para colores, botones, fuentes, tablas y barra de búsqueda.

JavaScript vanilla, para recopilar datos del formulario, manipular elementos dinámicos y enviarlos al controlador.

