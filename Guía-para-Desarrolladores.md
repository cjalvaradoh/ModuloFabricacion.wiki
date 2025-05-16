# 🚀 Guía Completa para Desarrolladores - Sistema de Gestión de Producción

## 📌 Tabla de Contenidos
1. [Introducción](#-introducción)
2. [Tecnologías y Entorno](#-tecnologías-y-entorno)
3. [Configuración Inicial](#-configuración-inicial)
4. [Estructura del Proyecto](#-estructura-del-proyecto)
5. [Módulos Detallados](#-módulos-detallados)
6. [API Reference](#-api-reference)
7. [Troubleshooting](#-troubleshooting)
8. [Contribuciones](#-contribuciones)
9. [Anexos Técnicos](#-anexos-técnicos)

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

### 📚 Librerías Clave
```text
- CloudinaryDotNet (1.16.0) - Para gestión de imágenes
- QuestPDF (2023.5.0) - Generación de PDFs
- Chart.js (3.9.1) - Visualización de datos
- Bootstrap (5.2.3) - Estilos frontend

### ⚙ Configuración Inicial
##🔧 Requisitos Previos
1. Instalar [.NET 6 SDK](https://dotnet.microsoft.com/download)
2. SQL Server 2019+ con permisos suficientes
3. Cuenta activa en [Cloudinary](https://cloudinary.com/)
4. (Opcional) Docker Desktop para despliegues

### 🚀 Primeros Pasos
''bash
# Clonar repositorio
git clone https://github.com/tu-repo/produccion-system.git
cd produccion-system

# Restaurar paquetes
dotnet restore

# Configurar base de datos
dotnet ef database update

# Ejecutar aplicación
dotnet run

###⚙ Configuración de Ambiente
##Archivo appsettings.json:

{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=ProduccionDB;Trusted_Connection=True;"
  },
  }
}


###� Estructura del Proyecto
##📂 Directorios Principales
ProduccionSystem/
├── Controllers/       # Controladores MVC
├── Models/            # Modelos de datos
├── Views/             # Vistas Razor
├── Services/          # Lógica de negocio
├── Migrations/        # Migraciones de EF Core
├── wwwroot/           # Archivos estáticos
└── Properties/        # Configuraciones adicionales

###🔗 Diagrama de Flujo

![Clase UML](https://github.com/user-attachments/assets/70c7557c-8be8-45ba-b664-e6d5e85a6b6f)

### 🏗 Módulos Detallados
## Módulo de Materiales
##MaterialesController.cs (Extracto)

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create(
    [Bind("MaterialId,Codigo,Nombre,Stock,PrecioUnidad")] 
    Material material,
    IFormFile FotoUrl)
{
    if (ModelState.IsValid)
    {
        if (FotoUrl != null)
        {
            var uploadResult = await _cloudinary.UploadAsync(new ImageUploadParams()
            {
                File = new FileDescription(FotoUrl.FileName, FotoUrl.OpenReadStream()),
                Transformation = new Transformation().Width(500).Crop("fill")
            });
            material.FotoUrl = uploadResult.SecureUrl.ToString();
        }
        _context.Add(material);
        await _context.SaveChangesAsync();
        return RedirectToAction(nameof(Index));
    }
    return View(material);
}

### 🤝 Contribuciones
## 🔄 Flujo de Trabajo
1. Crear rama:
git checkout -b feature/nombre-funcionalidad
2. Hacer commits descriptivos:
git commit -m "Agrega manejo de imágenes en materiales"


### 🧹 Convenciones de Código
* Nombres en PascalCase (clases, métodos)
* Variables en camelCase
* Comentarios en español
* Métodos async con sufijo Async

###  📚 Anexos Técnicos

## Diagrama de Clases
![Clase UML](https://github.com/user-attachments/assets/70c7557c-8be8-45ba-b664-e6d5e85a6b6f)

## Diagrama ER Fisico
![Clase UML (1)](https://github.com/user-attachments/assets/188551cb-55e4-467c-aff9-4c2cf47caeb0)

## Diagrama de Componentes
![Clase UML (2)](https://github.com/user-attachments/assets/b75293c0-f620-4bc9-9106-db0bb6bd3f6a)

## Diagrama Arquitectura MVC
![Clase UML (3)](https://github.com/user-attachments/assets/0e4cc688-dae0-49b5-af43-18c19476e5a3)

## 📌 Documentación actualizada: 2023-11-15
