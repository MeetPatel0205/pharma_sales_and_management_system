# Pharma Sales & Management System
A web-based platform that digitizes the pharmaceutical supply chain, connecting **manufacturers**, **distribution agencies**, **medical shops** and **customers** in one application. Built with ASP.NET Core 6 MVC, Entity Framework Core and SQL Server.
## Overview
Medicines usually travel through several hands before reaching a patient. This system models that journey end to end:
```
Manufacturer  ->  Agency (distributor)  ->  Medical Shop  ->  Customer (User)
 (produces)       (buys & stocks)           (buys & sells)     (orders online)
```
Each participant has its own registration, login and dashboard, plus order, stock and confirmation workflows between neighbouring levels.
## Roles & Features
| Role | Capabilities |
|------|--------------|
| **User (customer)** | Register/login, browse medicines, search by name, filter by category, view product details, add to cart, update quantities, place orders, view order history and order details, submit feedback, manage profile and picture |
| **Medical Shop** | Register/login (with admin confirmation flag), browse and purchase medicine from agencies, manage shop stock, list products for sale, accept/handle customer orders, place orders to agencies |
| **Agency** | Register/login, manage product stock, receive medical-shop orders, confirm/deliver orders, place orders to manufacturers |
| **Manufacturer** | Register/login, manage company profile, view agency orders and fulfil them |
| **Admin-style management** | CRUD for product categories, product details, manufacturers, agencies, medical shops, feedback and orders |
Common features: session-based authentication, profile image upload, search, and scaffolded Create / Details / Edit / Delete screens for every entity.
## Tech Stack
- **Framework:** ASP.NET Core 6 (MVC, Razor views)
- **Language:** C# 10 (nullable reference types and implicit usings enabled)
- **ORM:** Entity Framework Core 6 (database-first scaffolded `pharma_managementContext`)
- **Database:** Microsoft SQL Server (SQL Server Express supported); SQLite package also referenced
- **Front end:** Bootstrap, jQuery, jQuery Validation, [AdminLTE](https://adminlte.io/) theme, Chart.js, DataTables and other bundled plugins
- **State:** ASP.NET Core session (30 minute idle timeout)
## Project Structure
```
pharma_sales_and_management_system.sln
pharma_sales_and_management_system/
├── Controllers/          # 17 MVC controllers (one per entity / role)
├── Models/               # EF Core entities, view models and DbContext
├── Views/                # Razor views, grouped per controller + Shared layout
├── wwwroot/              # Static assets (css, js, images, AdminLTE dist, plugins, lib)
├── Properties/           # launchSettings.json
├── Program.cs            # Service registration, session, routing
├── appsettings.json      # Logging, connection string, image upload path
└── *.csproj              # Project and NuGet dependencies
```
### Controllers
| Area | Controllers |
|------|-------------|
| Customer | `UserController` (login, catalog, cart, orders, history), `FeedbacksController` |
| Medical shop | `MedicalShopRegisterController`, `MedicalController`, `MedicalMedicineController`, `MedicalSellingProductsController`, `MedicalShopProductStocksController`, `MedicalOrdersController` |
| Agency | `AgencyController`, `AgencyOrdersController`, `AgencyOrdersConfirmController`, `AgencyMedicalOrdersController`, `AgencyProductStocksController` |
| Manufacturer / catalog | `ManufacturersController`, `ProductDetailsController`, `ProductCategoriesController` |
| General | `HomeController` |
## Database
Tables mapped by `pharma_managementContext`:
| Table | Purpose |
|-------|---------|
| `user_details` | Customer accounts |
| `user_cart` | Items in a customer's cart |
| `user_order` | Customer orders |
| `medical_shop_detail` | Medical shop accounts |
| `medical_shop_product_stock` | Shop inventory |
| `medical_selling_product` | Products a shop offers to customers |
| `medical_order` | Shop orders placed to agencies |
| `agency_details` | Agency accounts |
| `agency_product_stock` | Agency inventory |
| `agency_order` | Agency orders placed to manufacturers |
| `manufacturer` | Manufacturer accounts |
| `product_details` | Medicine catalog (price, disease, mfg/exp date, image) |
| `product_categories` | Medicine categories |
| `feedback` | Customer feedback |
## Getting Started
### Prerequisites
- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- SQL Server or SQL Server Express
- Visual Studio 2022 (optional) or any editor with the `dotnet` CLI
### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/MeetPatel0205/pharma_sales_and_management_system.git
   cd pharma_sales_and_management_system/pharma_sales_and_management_system
   ```
2. Create a database named `pharma_management` and create the tables listed above (the schema is defined by the entities in `Models/`).
3. Update the connection string in `appsettings.json` (or use user secrets) to point at your server:
   ```json
   "ConnectionStrings": {
     "DBConnectionStrings": "Data Source=YOUR_SERVER;Initial Catalog=pharma_management;Integrated Security=True;Trust Server Certificate=True"
   }
   ```
4. Restore and run:
   ```bash
   dotnet restore
   dotnet run
   ```
5. Open the URL printed in the console. The default route is `User/Index` (the customer storefront).
> Do not commit real credentials. Prefer user secrets or environment variables for connection strings.
## Routing
Default route: `{controller=User}/{action=Index}/{id?}`
Examples: `/User/Login`, `/User/Cart`, `/User/OrderHistory`, `/Agency/Login`, `/Manufacturers/Login`, `/MedicalShopRegister/Login`.
## Roadmap
- Password hashing and ASP.NET Core Identity / role-based authorization
- EF Core migrations and seed data for one-command setup
- Automated unit and integration tests
- Online payment integration and invoice generation
- Expiry alerts and low-stock notifications
- Sales analytics dashboards (Chart.js)
- REST API layer and Docker support
## Contributing
Contributions are welcome.
1. Fork the repository and create a feature branch.
2. Make your changes with clear, focused commits.
3. Open a pull request describing the change and how you tested it.
Please open an issue first for larger changes.
## License
No license has been specified yet. Add a `LICENSE` file (for example MIT) to define how others may use this project.
## Author
Maintained by [@MeetPatel0205](https://github.com/MeetPatel0205).
