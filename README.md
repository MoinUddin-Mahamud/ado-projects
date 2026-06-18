# 🖥️ ADO.NET & WinForms Projects

> Desktop application projects built with **C# .NET**, **ADO.NET**, and **SQL Server** — demonstrating direct database access without an ORM, Windows Forms UI development, Crystal Reports integration, and secure authentication patterns.

---

## 📁 Projects

| # | Project | Description | Repo |
|---|---------|-------------|------|
| 1 | **One Fashion — Cloth Shop Management** | Windows Forms desktop app for managing a clothing retail shop — orders, inventory, customers, and reports. SHA2-256 hashed login via stored procedure, master-detail order entry, live stock validation, Crystal Reports with CSV export | [View →](https://github.com/MoinUddin-Mahamud/clothshop-management-ado) |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Language | C# (.NET Framework 4.8) |
| UI | Windows Forms (WinForms) |
| Database | Microsoft SQL Server |
| Data Access | ADO.NET (SqlConnection, SqlCommand, SqlDataAdapter) |
| Reports | SAP Crystal Reports for Visual Studio |
| IDE | Visual Studio 2022 |

---

## 🗄️ Database Design

| Table | Purpose |
|-------|---------|
| `Users` | Login accounts with SHA2-256 hashed passwords |
| `ClothCategory` | Product categories |
| `ClothProduct` | Products — size, color, price, stock |
| `Customer` | Customer records |
| `Sales` | Order header — customer, date, total, status |
| `SalesDetails` | Order line items — product, qty, price |
| `Payment` | Payment records (Cash / Card / bKash) |
| `StockLog` | Audit trail for all stock changes |

**Key Views:** `vw_SalesReport`, `vw_CustomerSalesHistory`, `vw_LowStock`

**Key Stored Procedures:** `sp_LoginUser` (hashed auth), `sp_AddSale` (with OUTPUT), `sp_RestockProduct` (with audit log)

---

## 💡 What These Projects Demonstrate

- **ADO.NET** — raw SQL data access without ORM overhead
- **Stored procedure integration** — login, order creation, stock management via SPs
- **SHA2-256 password hashing** — secure credential storage
- **Master-detail order entry** — multi-product orders with live stock checking
- **Crystal Reports** — printable branded reports with logo and company name
- **CSV export** — data export from grid reports
- **WinForms UI** — desktop application architecture with event-driven patterns

---

## 👤 Author

**Moin Uddin Mahamud**
🔗 [GitHub Profile](https://github.com/MoinUddin-Mahamud)
