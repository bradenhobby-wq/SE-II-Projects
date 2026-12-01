# C4 Level 1 — System context

**Warehouse Management System** (the OC CS Speckit example application) stores each warehouse's data (users, orders, products) in MySQL through a server API. There are no external SaaS dependencies.

```mermaid
C4Context
title System Context — Warehouse Management System

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")

Person(user, "Employee/Customer", "Can maintain inventory, make orders, and more depending on their role.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```

## Notes

- The Warehouse system contains the Vue SPA and Express API; the [container diagram](./c4-container.md) expands that boundary.
- The API is the source of truth. Browser storage is only a session/UX hint.

**Related:** [ADR-0001](../adr/0001-client-server-multi-user-architecture.md) · [ADR-0003](../adr/0003-mysql-relational-database.md)
