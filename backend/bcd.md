├── backend/                         # Node.js + Express + TypeScript
│   ├── src/
│   │   ├── controllers/             # 15 REST API Controllers
│   │   │   ├── authController.ts    # Login, register, JWT, password reset
│   │   │   ├── dashboardController.ts
│   │   │   ├── transactionController.ts # Income/expense CRUD + approvals
│   │   │   ├── maintenanceController.ts # Billing, payments, batch gen
│   │   │   ├── reserveFundController.ts
│   │   │   ├── auditController.ts   # Audit logs + financial reports
│   │   │   ├── memberController.ts  # Flat/resident management
│   │   │   ├── categoryController.ts
│   │   │   ├── societyController.ts
│   │   │   ├── noticeController.ts
│   │   │   ├── kpiController.ts     # KPI snapshots + collection rates
│   │   │   ├── financialYearController.ts
│   │   │   ├── reportHistoryController.ts
│   │   │   ├── exportHistoryController.ts
│   │   │   └── uploadController.ts  # Document attachment management
│   │   ├── routes/                  # 15 Express Route Modules
│   │   ├── models/
│   │   │   ├── types.ts             # 14 TypeScript entity interfaces
│   │   │   └── schemas.ts           # Mongoose schemas
│   │   ├── middleware/
│   │   │   └── auth.ts              # JWT verification + role guards
│   │   ├── services/
│   │   │   └── dataStore.ts         # Dual-mode data layer (720 lines)
│   │   ├── config/
│   │   │   └── db.ts                # MongoDB + JSON fallback
│   │   ├── scripts/
│   │   │   └── seed.ts              # Clean-slate seed data
│   │   └── index.ts                 # Express server + route registration
│   ├── data.json                    # Persistent JSON store (fallback)
│   ├── uploads/                     # Document attachment storage
│   └── package.json