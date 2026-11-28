# Inventory Solutions

Inventory Solutions es un sistema de gestión de inventario que permite administrar productos, categorías, proveedores y movimientos de inventario.

## Funcionalidades

- Gestión de productos.
- Gestión de categorías.
- Gestión de proveedores.
- Entradas y salidas de inventario.
- Consulta de existencias.
- Historial de movimientos.
- Panel de estadísticas.
- Generación de reportes.

## Tecnologías utilizadas

- C#
- .NET 10
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- React
- JavaScript
- CSS
- Vite

## Ejecución del proyecto

Usa .NET 10, SQL Server y Node.js. La conexión de desarrollo apunta a `.\SQLEXPRESS` con autenticación de Windows. Para usar otra instancia, configura `ConnectionStrings__DefaultConnection`.

```powershell
$env:ASPNETCORE_ENVIRONMENT = 'Development'
dotnet tool restore
dotnet ef database update --project InventoryRD.Infrastructure --startup-project InventoryRD.API
dotnet run --project InventoryRD.API --launch-profile https
```

Abre otra terminal en la raíz del repositorio para ejecutar el frontend.

```powershell
cd InventoryRD.Frontend
npm ci
npm run dev
```

El proyecto reutiliza código propio de InventorySystemRD y el módulo de reportes de InventoryManagementRD.
