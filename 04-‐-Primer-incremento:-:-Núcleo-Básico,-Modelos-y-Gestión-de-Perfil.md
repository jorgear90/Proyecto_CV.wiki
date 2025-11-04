**Objetivo:** Configurar la solución de [ASP.NET](https://asp.net/) Core, definir el modelo de datos y permitir al usuario gestionar su perfil principal contra SQL Server.

## **• Requerimientos Funcionales (RF):**
 - REQ - 1.1: La solución debe contener un proyecto de [ASP.NET](https://asp.net/) Core (Razor Pages o MVC) configurado.
 - REQ - 1.2: Se deben crear los modelos de C# (POCOs) para Usuario, Perfil, ExperienciaLaboral, FormacionAcademica y Habilidad.
 - REQ - 1.3: Configurar Entity Framework Core (DbContext) y crear la base de datos inicial en SQL Server usando Migrations.
 - REQ - 1.4: El usuario debe poder registrar una cuenta y loguearse en el sistema. (Ahora es necesario para asociar los datos a un usuario).
 - REQ - 1.5: El usuario debe poder crear y editar su Perfil principal (Nombre, correo, teléfono, etc.), el cual se guarda en SQL Server.

## **• Diseño de la base de datos:**
 - EntidadBase:
  - Id (PK)
  - UsuarioID (FK -> Usuario)

 - Usuario:
  - Id (PK)
  - Correo
  - Password

 - Perfil: EntidadBase
  - Nombre
  - Descripcion

 - ExperienciaLaboral: EntidadBase
  - AñoInicio
  - AñoTermino?
  - Vigente?
  - Empresa
  - Descripcion

 - FormacionAcademica: EntidadBase
  - TipoInstitucion
  - Carrera?
  - AñoInicio
  - AñoTermino?
  - Vigente?

 - Hbilidad: EntidadBase
  - Descripcion
