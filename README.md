# 🛍️ RetailFlow API Backend

API de gestión de ventas e inventario para tiendas minoristas, construida con **ASP.NET Core 10.0** y **PostgreSQL**.

## 🚀 Requisitos y Setup

### 1. Requisitos Previos

* **.NET SDK:** Versión 10.0 o superior.
* **Base de Datos:** PostgreSQL.

### 2. Instalación de Dependencias

Ejecuta estos comandos para instalar los paquetes de EF Core, Npgsql y Seguridad:

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package BCrypt.Net-Core