# Rice Mill Management System

A Windows Forms desktop application for managing an automatic rice mill: inventory, customers, suppliers, purchases, sales, payments and reports. It is backed by Microsoft SQL Server. The user interface is branded **"KOHINOOR AUTO RICE LIMITED"**.

![C#](https://img.shields.io/badge/language-C%23-239120)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4)
![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078D6)
![SQL Server](https://img.shields.io/badge/database-SQL%20Server-CC2927)
![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)

## Overview

The application tracks the daily business of a rice mill:

- Raw material (paddy) bought from suppliers.
- Products (rice, bran, husk) sold to customers.
- Stock levels.
- Customer payments against invoices.

Every module opens from a shared navigation sidebar after the user signs in.

## Features

- **Login / Sign Up**: users register with a name, username and password, then sign in.
- **Dashboard**:
  - Total sales today, total purchases this month, and total customer and supplier counts.
  - A column chart of monthly sales for the last 6 months.
  - The 10 most recent sales.
  - A list of low-stock items (quantity at or below the minimum stock level).
- **Inventory**:
  - Add and update items (Paddy, Rice, Bran, Husk) with a quantity, unit (kg / ton / metric ton) and minimum stock level.
  - Print the inventory list.
- **Customers**: add and update customers (name, contact number, address, email) and print the customer list.
- **Suppliers**:
  - Add, update and search suppliers.
  - View the purchase history and total business with each supplier.
  - Print the supplier list.
- **Purchases**:
  - Record a purchase from a supplier, which **increases stock**. The stock update runs in a database transaction.
  - Filter the purchase history by date and print it.
- **Sales**:
  - Record a sale with an auto-generated invoice number (`INV-yyyyMMddHHmmss`). The sale checks available stock and **decreases stock** in a transaction.
  - View the sales history and print invoices.
- **Payments**:
  - Select a customer to see each invoice with the amount paid and the balance due, plus the total outstanding balance.
  - Record a payment by Cash, Bank or Mobile Payment, and print a receipt.
- **Reports**:
  - Sales Report and Purchase Report, both filtered by date range.
  - Inventory Status.
  - Customer Ledger (debits and credits for a customer over a date range).
  - All reports can be printed.

## Tech Stack

| Component     | Technology                                                    |
|---------------|---------------------------------------------------------------|
| Language      | C#                                                            |
| UI            | Windows Forms, `System.Windows.Forms.DataVisualization` (charts) |
| Framework     | .NET Framework 4.7.2                                          |
| Database      | Microsoft SQL Server                                          |
| Data access   | ADO.NET (`System.Data.SqlClient`) and a typed DataSet         |
| Packages      | NuGet (`packages.config`), including `Microsoft.Data.SqlClient` |
| IDE           | Visual Studio 2022                                            |

## Project Structure

```
RiceMillManagementSystem/
├── RiceMillManagementSystem.sln
├── SQLQuery1.sql                   # Ad-hoc queries used during development (not a schema script)
├── SQLQuery2.sql
└── RiceMillManagementSystem/
    ├── Program.cs                  # Entry point (starts the Login form)
    ├── Login.cs / Signup.cs        # Authentication
    ├── Dashboard.cs                # Summary cards, sales chart, recent sales, low stock
    ├── Inventory.cs
    ├── Customers.cs
    ├── Suppliers.cs
    ├── Purchases.cs
    ├── Sales.cs
    ├── Payments.cs
    ├── Reports.cs
    ├── ricemillmanagementDataSet.* # Typed DataSet (designer-generated)
    ├── App.config                  # Connection string used by the typed DataSet
    └── packages.config             # NuGet package references
```

## Getting Started

### Prerequisites

- Windows
- Visual Studio 2022 with the **.NET desktop development** workload
- .NET Framework 4.7.2 Developer Pack
- Microsoft SQL Server (Express or Developer edition) and SQL Server Management Studio (optional)

### 1. Clone the repository

```bash
git clone https://github.com/epsilonnotpstu/RiceMillManagementSystem.git
```

### 2. Create the database

The `.sql` files in the repository hold only queries, not the schema. The schema below is inferred from the queries in the source code. Adjust types and lengths as needed.

```sql
CREATE DATABASE ricemillmanagement;
GO
USE ricemillmanagement;
GO

CREATE TABLE Users (
    UserID   INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(100) NOT NULL UNIQUE,
    Password NVARCHAR(100) NOT NULL,
    Name     NVARCHAR(100) NULL
);

CREATE TABLE Inventory (
    ItemID            INT IDENTITY(1,1) PRIMARY KEY,
    ItemName          NVARCHAR(100) NOT NULL,
    Quantity          DECIMAL(18,2) NOT NULL,
    Unit              NVARCHAR(20)  NULL,
    MinimumStockLevel DECIMAL(18,2) NULL,
    LastUpdated       DATETIME      NOT NULL DEFAULT GETDATE()
);

CREATE TABLE Customers (
    CustomerID    INT IDENTITY(1,1) PRIMARY KEY,
    Name          NVARCHAR(100) NOT NULL,
    ContactNumber NVARCHAR(50)  NULL,
    Address       NVARCHAR(255) NULL,
    Email         NVARCHAR(100) NULL
);

CREATE TABLE Suppliers (
    SupplierID    INT IDENTITY(1,1) PRIMARY KEY,
    Name          NVARCHAR(100) NOT NULL,
    ContactNumber NVARCHAR(50)  NULL,
    Address       NVARCHAR(255) NULL,
    Email         NVARCHAR(100) NULL
);

CREATE TABLE Purchases (
    PurchaseID   INT IDENTITY(1,1) PRIMARY KEY,
    SupplierID   INT NOT NULL REFERENCES Suppliers(SupplierID),
    ItemID       INT NOT NULL REFERENCES Inventory(ItemID),
    Quantity     DECIMAL(18,2) NOT NULL,
    UnitPrice    DECIMAL(18,2) NOT NULL,
    TotalAmount  DECIMAL(18,2) NOT NULL,
    PurchaseDate DATETIME      NOT NULL
);

CREATE TABLE Sales (
    SaleID        INT IDENTITY(1,1) PRIMARY KEY,
    CustomerID    INT NOT NULL REFERENCES Customers(CustomerID),
    ItemID        INT NOT NULL REFERENCES Inventory(ItemID),
    Quantity      DECIMAL(18,2) NOT NULL,
    UnitPrice     DECIMAL(18,2) NOT NULL,
    TotalAmount   DECIMAL(18,2) NOT NULL,
    SaleDate      DATETIME      NOT NULL,
    InvoiceNumber NVARCHAR(50)  NOT NULL
);

CREATE TABLE Payments (
    PaymentID     INT IDENTITY(1,1) PRIMARY KEY,
    SaleID        INT NOT NULL REFERENCES Sales(SaleID),
    CustomerID    INT NOT NULL REFERENCES Customers(CustomerID),
    Amount        DECIMAL(18,2) NOT NULL,
    PaymentDate   DATETIME      NOT NULL,
    PaymentMethod NVARCHAR(50)  NOT NULL
);
```

### 3. Configure the connection string

The forms connect with a **hard-coded** connection string that points to a server named `Afridi` and the database `ricemillmanagement`. It is defined in these files:

- `Login.cs`
- `Signup.cs`
- `Dashboard.cs`
- `Inventory.cs`
- `Customers.cs`
- `Suppliers.cs`
- `Purchases.cs`
- `Sales.cs`
- `Payments.cs`
- `Reports.cs`

A matching entry also exists in `App.config` (`ricemillmanagementConnectionString`) for the typed DataSet.

Replace `Data Source=Afridi` with your own SQL Server instance (for example `.\SQLEXPRESS` or `(localdb)\MSSQLLocalDB`) in all of these places.

### 4. Build and run

1. Open `RiceMillManagementSystem.sln` in Visual Studio 2022.
2. Restore NuGet packages (right-click the solution, then **Restore NuGet Packages**).
3. Build the solution and press **F5**. The Login form opens first.

## Usage

1. Click **SignUp** to create an account, then sign in.
2. Add items under **Inventory**, and add **Customers** and **Suppliers**.
3. Record **Purchases** to add stock and **Sales** to sell stock and generate invoices.
4. Record customer **Payments** against outstanding invoices.
5. Use the **Dashboard** for a quick overview and **Reports** for printable reports.

> **Note:** Passwords are stored and compared as plain text. This project is for learning and should not be used in production without adding password hashing.

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, commit your changes and open a pull request. For larger changes, please open an issue first to discuss them.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto**
Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
