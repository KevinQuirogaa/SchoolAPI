# School API

API REST para gestionar estudiantes: permite crearlos, consultarlos, editarlos y eliminarlos. Está hecha con ASP.NET Core y SQL Server, y organizada en una arquitectura de N capas.

## Tecnologías

| Tecnología | Uso |
|---|---|
| C# / .NET 8 | Lenguaje y plataforma |
| ASP.NET Core Web API | Endpoints HTTP |
| Entity Framework Core 8 | Acceso a datos y migraciones |
| SQL Server | Base de datos |
| MediatR | Patrón Mediator, con comandos y consultas |
| AutoMapper | Conversión entre entidades y modelos |
| Swagger | Documentación y prueba de la API |

## Arquitectura

```mermaid
flowchart LR
    A[School<br/>Controladores] --> B[School.Mediator<br/>Comandos y consultas]
    B --> C[Student.Logic<br/>Servicios]
    C --> D[Student.Infraestructure<br/>Repositorios]
    D --> E[(SQL Server)]
```

| Proyecto | Responsabilidad |
|---|---|
| `School` | Controladores, configuración y arranque de la API |
| `School.Mediator` | Comandos, consultas y sus handlers |
| `School.Modules.Student.Logic` | Servicios con la lógica de la aplicación |
| `School.Modules.Student.Infraestructure` | `DbContext`, entidades, migraciones y repositorios |
| `School.Modules.Student.BO` | Modelos, DTO y contratos que comparten las demás capas |

**Patrones aplicados:** Mediator, repositorio genérico, Unit of Work e inyección de dependencias.

## Instalación

Necesitas el [SDK de .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0) y SQL Server.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/KevinQuirogaa/SchoolAPI.git
   cd SchoolAPI/School
   ```

2. Configura la conexión en `School/appsettings.json` con tu servidor, usuario y contraseña:

   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=localhost;Database=SchoolDatabase;User Id=sa;Password=TU_PASSWORD;TrustServerCertificate=True"
   }
   ```

3. Instala la herramienta de Entity Framework, si no la tienes, y crea la base de datos:

   ```bash
   dotnet tool install --global dotnet-ef --version 8.0.7
   dotnet ef database update --project School.Modules.Student.Infraestructure --startup-project School
   ```

4. Ejecuta la API:

   ```bash
   dotnet run --project School
   ```

Abre http://localhost:5046/swagger para ver y probar los endpoints.

## Endpoints

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| `POST` | `/student` | Crea un estudiante | `204` |
| `GET` | `/student` | Lista todos los estudiantes | `200` |
| `GET` | `/student/id?id=1` | Consulta un estudiante | `200` |
| `PUT` | `/student/id?id=1` | Actualiza un estudiante | `200` |
| `DELETE` | `/student/1` | Elimina un estudiante | `204` |

Si falta un campo obligatorio, la API responde `400` con el detalle del error.

### Ejemplo

Cuerpo para crear o actualizar un estudiante:

```json
{
  "fullName": "Ana Torres",
  "age": 20,
  "dateOfBirth": "2004-05-10"
}
```

Respuesta de `GET /student/id?id=1`:

```json
{
  "id": 1,
  "fullName": "Ana Torres",
  "age": 20,
  "dateOfBirth": "2004-05-10T00:00:00"
}
```

## Autor

**Kevin Gómez**: [GitHub](https://github.com/KevinQuirogaa) · [LinkedIn](https://www.linkedin.com/in/kevin-gomez-quiroga-b81824357/)
