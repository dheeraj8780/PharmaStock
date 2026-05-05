# PharmaStock

PharmaStock is a web-based **Hospital Pharmacy Inventory & Expiry Management** system built for multi-store pharmacy operations (Main Store, Satellite Stores, OR, ICU, Wards). It manages drug/SKU master data, multi-store stock, batch/lot tracking with expiry dates, cold-chain monitoring, purchasing and goods receipt, FEFO-based issuing, replenishment & internal transfers, cycle counting, recalls & quarantine, and operational analytics — all with strong lot traceability and role-based access control.

**Roles supported:** Pharmacy Admin, Procurement Officer, Inventory Controller, Quality & Compliance Officer, Store Pharmacist / Pharmacy Technician.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | ASP.NET Core 10.0 (C#) |
| Frontend | Angular 21.2 (TypeScript) |
| Database | Microsoft SQL Server (SQLEXPRESS) |
| ORM | Entity Framework Core 10.0 |
| Auth | JWT Bearer Tokens |
| Styling | TailwindCSS + Bootstrap 5 |

---

## Folder Structure

### Backend

```
Backend/
├── Controllers/                  # API endpoints grouped by domain
│   ├── Admin/
│   ├── Audit/
│   ├── Auth/
│   ├── Bin/
│   ├── Drug/
│   ├── GoodsReceipt/
│   ├── GRNItem/
│   ├── InventoryBalance/
│   ├── InventoryDashboard/
│   ├── InventoryLot/
│   ├── Item/
│   ├── Location/
│   ├── Lookup/
│   ├── Pharmacist/
│   ├── ProductItem/
│   ├── PurchaseOrder/
│   ├── QCO/
│   ├── Replenishment/
│   ├── Transfer/
│   └── Vendor/
│
├── Core/
│   ├── DTO/                      # Request/Response data transfer objects
│   │   ├── Audit/
│   │   ├── Auth/
│   │   ├── Bin/
│   │   ├── Common/
│   │   ├── Dashboard/
│   │   ├── Drug/
│   │   ├── GoodsReceipt/
│   │   ├── GRNItem/
│   │   ├── InventoryBalance/
│   │   ├── InventoryLot/
│   │   ├── Item/
│   │   ├── Location/
│   │   ├── Pharmacist/
│   │   ├── PurchaseOrder/
│   │   ├── QCO/
│   │   ├── Register/
│   │   ├── Replenishment/
│   │   ├── Transfer/
│   │   └── Vendor/
│   ├── Interfaces/
│   │   ├── Repository/           # Repository contracts
│   │   └── Service/              # Service contracts
│   ├── Services/                 # Business logic implementations
│   └── Validators/               # FluentValidation validators
│       ├── Auth/
│       └── Location/
│
├── Infrastructure/
│   ├── BackgroundJobs/           # Scheduled jobs (expiry scan, replenishment)
│   ├── Data/                     # EF Core DbContext
│   ├── Repositories/             # Data access layer implementations
│   └── Services/                 # Infrastructure-level services
│
├── Models/                       # Entity/domain model classes
├── database/                     # SQL migration scripts (run in order)
│   ├── module1_iam.sql
│   ├── module2_catalog.sql
│   ├── module3_procurement.sql
│   ├── module4_goods_receipt.sql
│   ├── module5_inventory.sql
│   ├── module6_stock_operations.sql
│   ├── module7_quality.sql
│   ├── module8_coldchain.sql
│   ├── module9_grn_statuses.sql
│   └── seed_data.sql
│
├── Properties/
├── appsettings.json              # DB connection string & JWT config
├── Program.cs                    # App bootstrap & DI registration
└── PharmaStock.csproj
```

### Frontend

```
Frontend/
├── src/
│   └── app/
│       ├── core/
│       │   ├── guards/           # Role-based route guards
│       │   ├── models/           # TypeScript interfaces for all entities
│       │   └── services/         # HTTP client services (one per domain)
│       │
│       ├── features/             # Role-scoped feature modules (lazy loaded)
│       │   ├── admin/            # Locations, bins, drugs, items, users, audit
│       │   │   └── replenishment-rules/
│       │   ├── auth/
│       │   │   └── login/
│       │   ├── audit/
│       │   ├── bin/
│       │   ├── dashboard/
│       │   ├── drug/
│       │   ├── inventory/
│       │   ├── inventory-controller/
│       │   │   ├── dashboard/
│       │   │   ├── ic-layout/
│       │   │   ├── inventory-lots/
│       │   │   ├── replenishment/
│       │   │   ├── stock-balance/
│       │   │   └── transfer-orders/
│       │   ├── item/
│       │   ├── location/
│       │   ├── pharmacist/
│       │   │   ├── dashboard/
│       │   │   ├── dispense/
│       │   │   ├── grn/
│       │   │   ├── pharmacist-layout/
│       │   │   ├── stock/
│       │   │   └── transfers/
│       │   ├── procurement/
│       │   │   └── procurement-layout/
│       │   ├── purchase-item/
│       │   ├── purchase-order/
│       │   ├── quality/
│       │   │   ├── dashboard/
│       │   │   ├── quality-layout/
│       │   │   └── quarantine/
│       │   ├── user/
│       │   └── vendor/
│       │
│       └── shared/
│           └── sidebar/          # Navigation sidebar component
│
├── app.routes.ts                 # Main routing with role-based guards
├── app.config.ts                 # App-level providers
├── package.json
└── angular.json
```

---

## Setup & Running

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js 20+](https://nodejs.org/) and npm
- [Angular CLI](https://angular.io/cli): `npm install -g @angular/cli`
- Microsoft SQL Server (SQLEXPRESS or full edition)

---

### 1. Database Setup

Open SQL Server Management Studio (or any SQL client) and run the migration scripts **in order**:

```sql
-- Run each file in this order against your SQL Server instance:
database/module1_iam.sql
database/module2_catalog.sql
database/module3_procurement.sql
database/module4_goods_receipt.sql
database/module5_inventory.sql
database/module6_stock_operations.sql
database/module7_quality.sql
database/module8_coldchain.sql
database/module9_grn_statuses.sql
database/seed_data.sql          -- optional: loads sample/test data
```

---

### 2. Backend Setup

**Update the connection string** in `Backend/appsettings.json` if your SQL Server instance name differs:

```json
"ConnectionStrings": {
  "PharmaDbConnection": "Server=YOUR_SERVER\\SQLEXPRESS;initial catalog=PharmaStock;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True;integrated security=true;"
}
```

**Install dependencies & run:**

```bash
cd Backend
dotnet restore
dotnet run
```

The API will start at `https://localhost:7xxx` (port shown in terminal).  
Swagger UI is available at `https://localhost:<port>/swagger`.

---

### 3. Frontend Setup

```bash
cd Frontend
npm install
ng serve
```

The Angular app will be available at `http://localhost:4200`.

---

### Quick Start (both servers)

Open two terminals:

```bash
# Terminal 1 — Backend
cd Backend && dotnet run

# Terminal 2 — Frontend
cd Frontend && npm install && ng serve
```
