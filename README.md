# Lab 8: ASP.NET Core Razor Pages CRUD — Repository Design Pattern & Image Upload
- **Submitted by:** Sameed Mahmood (Roll Number: 23-ST-R-031)
- **Submitted to:** Umer Hayyat
- **Reference Video:** https://youtu.be/Mzmxhs-Ud7Q?si=S62CbDP-FKG2bS4h

## Overview
Refactored the Product Management System (PMS) Razor Pages application to use the **Repository Design Pattern**, separating data access and image-handling services from UI page models.

## Key Components
- **Model (`Models/Product.cs`):** Product attributes including image path.
- **Data Layer (`Data/`):**
  - `ProductRepository.cs`: Encapsulates `GetAll()`, `GetById()`, `Add()`, `Update()`, and `Delete()` SQL operations via `Microsoft.Data.SqlClient`.
  - `ProductImageService.cs`: Validates image file type/size and saves/deletes uploaded images under `wwwroot/images/products/`.
- **Dependency Injection (`Program.cs`):** Registered `ProductRepository` and `ProductImageService` in the service container.
- **Razor Pages (`Pages/Products/`):** `Index`, `Create`, `Edit`, `Details`, and `Delete`.
