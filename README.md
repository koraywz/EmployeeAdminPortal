Employee Admin Portal

A modern RESTful API for managing employee records, built with ASP.NET Core 8.0 and Entity Framework Core.

Overview

Employee Admin Portal is a backend service providing full CRUD (Create, Read, Update, Delete) operations for employee management. It uses .NET 8.0, C# 12.0, and follows clean architecture principles with Entity Framework Core for database operations and SQL Server for data persistence.

Features
Full employee management: create, retrieve, update, delete records
RESTful API design for easy integration
Interactive Swagger/OpenAPI documentation
Entity Framework Core for modern ORM functionality
SQL Server integration for robust data handling
Nullable reference types and implicit usings for safer and cleaner C# code
Technology Stack
Framework: ASP.NET Core 8.0
Language: C# 12.0
Database: SQL Server
ORM: Entity Framework Core 8.0
API Docs: Swashbuckle.AspNetCore 6.6.2
Build System: .NET SDK

Project Structure:

EmployeeAdminPortal/
├── Controllers/
│   ├── EmployeesController.cs      # Main API endpoints
│   └── WeatherForecastController.cs # Sample controller
├── Models/
│   ├── Entities/
│   │   └── Employee.cs             # Employee entity model
│   ├── AddEmployeeDto.cs           # DTO for creating employees
│   └── UpdateEmployeeDto.cs        # DTO for updating employees
├── Data/
│   └── ApplicationDbContext.cs     # EF Core DbContext
├── Migrations/                      # Database migrations
├── Program.cs                       # Application entry point
└── EmployeeAdminPortal.csproj      # Project file
