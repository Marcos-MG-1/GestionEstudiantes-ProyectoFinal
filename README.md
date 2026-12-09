# Sistema de Gestión de Estudiantes

Aplicación web desarrollada como proyecto final de Programación III en ITLA. Permite administrar estudiantes mediante un sistema de autenticación y operaciones CRUD, utilizando ASP.NET Core MVC.

## 1. Objetivo del proyecto

Desarrollar una aplicación web que facilite la administración de estudiantes, permitiendo registrar, consultar, editar y eliminar información de manera organizada y segura.

## 2. Funcionalidades principales

- Registro de usuarios.
- Inicio y cierre de sesión.
- Protección del módulo de estudiantes mediante autenticación.
- Consulta del listado de estudiantes.
- Registro de nuevos estudiantes.
- Consulta de detalles de cada estudiante.
- Edición de información.
- Eliminación de estudiantes.
- Validación de los datos ingresados.

## 3. Tecnologías utilizadas

- C#
- ASP.NET Core MVC (.NET 10)
- Entity Framework Core
- SQLite
- ASP.NET Core Identity
- Bootstrap
- Selenium WebDriver
- MSTest

## 4. Estructura del proyecto

- **GestionEstudiantes:** aplicación principal, controladores, modelos y vistas.
- **GestionEstudiantes.Tests:** proyecto de pruebas automatizadas.
- **Resultados:** resultados de las pruebas y reporte HTML.
- **InformeHTML:** informe HTML generado con las pruebas automatizadas.

## 5. Requisitos para ejecutar el proyecto

- Visual Studio 2026.
- .NET 10 SDK.
- Microsoft Edge para las pruebas automatizadas.
- Git para descargar el repositorio.

## 6. Instalación y ejecución

1. Clonar el repositorio:

```bash
git clone https://github.com/Marcos-MG-1/GestionEstudiantes-ProyectoFinal.git
```

2. Entrar en la carpeta del proyecto:

```bash
cd GestionEstudiantes-ProyectoFinal
```

3. Abrir el archivo `GestionEstudiantes.slnx` con Visual Studio 2026.

4. Restaurar los paquetes NuGet.

5. Compilar la solución.

6. Ejecutar el proyecto `GestionEstudiantes`.

La aplicación utiliza SQLite y aplica las migraciones de Entity Framework Core al iniciar.

## 7. Pruebas automatizadas

El proyecto incluye siete pruebas automatizadas desarrolladas con Selenium WebDriver y MSTest.

Las pruebas verifican:

1. Apertura de la aplicación.
2. Inicio de sesión con credenciales válidas.
3. Inicio de sesión con contraseña incorrecta.
4. Registro de estudiantes.
5. Edición de estudiantes.
6. Eliminación de estudiantes.
7. Cierre de sesión.

Para ejecutar las pruebas desde la terminal:

```bash
dotnet test GestionEstudiantes.Tests/GestionEstudiantes.Tests.csproj
```

Se incluyen capturas de pantalla como evidencia y un informe HTML con los resultados de las pruebas.

## 8. Evidencias

Los resultados y evidencias se encuentran en las carpetas:

- `GestionEstudiantes.Tests/Capturas`
- `Resultados/InformeHTML`
- `Resultados/ResultadosSelenium.trx`

## 9. Autor

**Proyecto final de Programación III**

Instituto Tecnológico de Las Américas (ITLA).

**Repositorio:**  
https://github.com/Marcos-MG-1/GestionEstudiantes-ProyectoFinal
