## **Diseño de la base de datos:**

 • Usuario
   
   Esta tabla representa a los usuarios que hagan uso de la aplicación para construir un curriculum.
 
  - Id (int, PK)
  - Correo (string)
  - Password (string)

 • DatosBasicos

   Esta tabla representa los datos más básicos del usuario, como número telefónico, correo, etc. 

  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - NombreDato (string – este atributo se refiere por ejemplo a “Número telefónico”, “Correo”, etc)
  - ValorDato (string -  este atributo representa los valores correspondiente al dato creado, como por ejemplo: “+56990304050”, jajaja@gmail.com, etc)

 • ExperienciaLaboral

   Esta tabla representa la experiencia laboral del usuario.

  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - FechaInicio (DateOnly)
  - FechaTermino? (DateOnly – este atributo no es obligatorio, puede ser nulo)
  - Vigente (bool – este atributo indica si el usuario aún está trabajando en la empresa indicada. Este atributo se debe marcar automáticamente dependiendo si el atributo “FechaTermino” es nulo (vigente es true) o no (vigente es false))
  - Empresa (string)
  - Descripcion (string)

• TipoInstitucion
 
  Esta tabla representa el tipo de institución en la que estudio el usuario.

  - Id (int, PK)
  - Tipo (string – “CFT” , “Instituto profesional” – “Universidad”)

 • FormacionAcademica
 
   Esta tabla representa la formación educacional superior del usuario.

  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - TipoInstitucion (int, FK -> TipoInstitucion.Id)
  - NombreInstitucion (string)
  - Carrera (string)
  - AnhoInicio (int)
  - AnhoTermino? (int – este atributo puede ser nulo)
  - Vigente (bool – este atributo indica si el usuario aún está estudiando la carrera indicada. Este atributo se debe marcar automáticamente dependiendo si el atributo “AnhoTermino” es nulo (vigente es true) o no (vigente es false))
  - Descripcion

 • Habilidad

   Esta tabla representa las habilidades blandas del usuario.

  - Id (int, PK)
  - UsuarioID (int, FK -> Usuario.Id)
  - Descripcion (string – descripción de refiere a la habilidad blanda que posee el usuario)

 • Conocimiento

   Esta tabla representa los conocimientos técnicos del usuario.

   - Id (int, PK)
   - UsuarioID (int, FK -> Usuario.Id)
   - Descripcion (string - descripción de refiere al conocimiento tecnico que posee el usuario)

 • Curriculum

   Esta tabla representa los curriculums que posee un usuario. Para este momento se puede tener solo un cv, pero para el cuarto incremento se podrá tener más, y esta tabla se editará de acuerdo con los requerimientos pertinentes.

   - Id (int,PK)
   - UsuarioID (int, FK -> Usuario.Id)

  • CurriculumSeleccion

    Esta tabla representa los ítems que el usuario incluye en su curriculum. Para el cuarto incremento su utilidad será mas necesaria ya que el usuario podrá tener mas de un curriculum, o podrá editar uno ya echo. 

    - Id (int, PK)
    - TipoDatoCurriculumID (int, FK -> TipoDatoCurriculum.Id – este atributo indica a que tabla pertenece el dato seleccionado)
    - TipoDatoID (int – este atributo indica el id del dato seleccionado)
    - CurriculumID (int, FK -> Curriculum.Id)


  • EncabezadoCurriculum (La implementación de este modelo es momentánea. En el cuarto incremento se precisará su utilidad)

    Esta tabla representa al encabezado que debe tener el curriculum del usuario.

    - Id (int, PK)
    - UsuarioID (int, FK -> Usuario.Id)
    - ValorEncabezado (string)

  • TipoDatoCurriculum

    Esta tabla define los tipos de datos existentes utilizados en la tabla CurriculumSeleccion. Se implemento esta tabla para facilitar la automatización del registro de los ítems seleccionados al crear un curriculum.
     - Id (int, PK)
     - NombreTipoDato (string – hace referencia a la tabla a la que pertenecerá el dato)




