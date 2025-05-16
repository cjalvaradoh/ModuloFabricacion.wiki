# 🚀 Guía Completa para Desarrolladores - Sistema de Gestión de Producción

---
## 🌟 Introducción
Sistema integral para la gestión de procesos de producción que incluye:
- Autenticación segura de usuarios
- Control completo de materiales e insumos
- Seguimiento en tiempo real de órdenes
- Generación avanzada de reportes

---

## 💻 Tecnologías y Entorno

### 🛠 Stack Tecnológico Principal
| Componente               | Tecnología                  | Versión  |
|--------------------------|-----------------------------|----------|
| IDE Principal            | Visual Studio 2022          | 17.5+    |
| Lenguaje Backend         | C#                          | .NET 6   |
| Arquitectura             | MVC                         | -        |
| Base de Datos            | SQL Server                  | 2019+    |
| ORM                      | Entity Framework Core       | 7.0      |

---

### 📚 Librerías Clave

- CloudinaryDotNet (1.16.0) - Para gestión de imágenes
- QuestPDF (2023.5.0) - Generación de PDFs
- Chart.js (3.9.1) - Visualización de datos
- Bootstrap (5.2.3) - Estilos frontend

---

## ⚙ Configuración Inicial

### 🔧 Requisitos Previos
1. Instalar [.NET 6 SDK](https://dotnet.microsoft.com/download)
2. SQL Server 2019+ con permisos suficientes
3. Cuenta activa en [Cloudinary](https://cloudinary.com/)
4. (Opcional) Docker Desktop para despliegues

---

---
### 🚀 Primeros Pasos

1. **Clonar repositorio:**  

   `git clone https://github.com/tu-repo/produccion-system.git  `
   `cd produccion-system`

2. **Restaurar paquetes:**  
   `dotnet restore`

3. **Configurar base de datos:**  
   `dotnet ef database update`

4. **Ejecutar aplicación:**  
   `dotnet run`
---

### 🗂️ Estructura del Proyecto
#### 📂 Directorios Principales

| Carpeta           | Descripción                        |
|-------------------|-------------------------------------|
| `Controllers/`     | Controladores MVC                  |
| `Models/`          | Modelos de datos                   |
| `Views/`           | Vistas Razor                       |
| `Services/`        | Lógica de negocio                  |
| `Migrations/`      | Migraciones de EF Core             |
| `wwwroot/`         | Archivos estáticos                 |
| `Properties/`      | Configuraciones adicionales        |

---

###🔗 Diagrama de Flujo**

![Clase UML](https://github.com/user-attachments/assets/70c7557c-8be8-45ba-b664-e6d5e85a6b6f)

---


