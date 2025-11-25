**Objetivo:** Configurar la solución de [ASP.NET](https://asp.net/) Core, definir el modelo de datos y permitir al usuario gestionar su perfil principal contra SQL Server.

## **Requerimientos Funcionales (RF):**
 - REQ - 1.1: La solución debe contener un proyecto de [ASP.NET](https://asp.net/) Core configurado.
 - REQ - 1.2: Se deben crear los modelos de C# para Usuario, Perfil, ExperienciaLaboral, FormacionAcademica y Habilidad.
 - REQ - 1.3: Configurar Entity Framework Core (DbContext) y crear la base de datos inicial en SQL Server usando Migrations.
 - REQ - 1.4: El usuario debe poder registrar una cuenta y loguearse en el sistema. (Ahora es necesario para asociar los datos a un usuario).
 - REQ - 1.5: El usuario debe poder crear y editar su Perfil principal (Nombre, correo, teléfono, etc.), el cual se guarda en SQL Server.

## **Diseño de la base de datos:**

 • Usuario:
  - Id (int, PK)
  - Correo (string)
  - Password (string)

 • DatosBasicos:
  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - Nombre (string)
  - Valor (string)

 • ExperienciaLaboral
  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - FechaInicio (DateOnly)
  - FechaTermino? (DateOnly)
  - Vigente (bool)
  - Empresa (string)
  - Descripcion (string)

• TipoInstitucion
  - Id (int, PK)
  - Tipo (string)

 • FormacionAcademica
  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - TipoInstitucion (int, FK -> TipoInstitucion.Id)
  - NombreInstitucion (string)
  - Carrera (string)
  - AnhoInicio (int)
  - AnhoTermino? (int)
  - Vigente (bool)
  - Descripcion

 • Hbilidad
  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - Descripcion (string)
