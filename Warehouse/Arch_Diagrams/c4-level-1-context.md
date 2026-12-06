# C4 Level 1 — System context

**Warehouse Management System** (the OC CS Speckit example application) stores each warehouse's data (users, orders, products) in MySQL through a server API. There are no external SaaS dependencies.

```mermaid
C4Context
title System Context - Warehouse Management System



Person(user, “Customer", "Selects products to order using the website.")
System_Boundary(warehouseApp, "Warehouse Management System")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```

```mermaid
C4Context
title System Context - Warehouse Management System



Person(user, "Warehouse Worker", "Uses Warehouse Management System on a tablet to receive and ship orders.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```

```mermaid
C4Context
title System Context - Warehouse Management System


Person(user, "Warehouse Manager", "Uses Warehouse Management System on a desktop computer to overview their employees, customers, and suppliers. They also use it to view warehouse performance.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```

```mermaid
C4Context
title System Context - Warehouse Management System


Person(user, "Company Manager", "Uses Warehouse Management System on a desktop computer to view their warehouses’ performance, suppliers, customers, and employees.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```


```mermaid
C4Context
title System Context - Warehouse Management System


Person(user, "Inventory Clerk", "Uses Warehouse Management System on a desktop computer to maintain products and inventory.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```


```mermaid
C4Context
title System Context - Warehouse Management System


Person(user, "Shipping Clerk", "Uses Warehouse Management System on a desktop computer to order from suppliers, verify check the progress of customer orders.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```

```mermaid
C4Context
title System Context - Warehouse Management System


Person(user, "Truck Driver", "Uses Warehouse Management System on a mobile tablet to record which items were actually delivered to the customer.")
System(warehouseApp, "Warehouse", "Keeps track of inventory as orders are sent to suppliers and orders received from customers.")
SystemDb_Ext(mysql, "MySQL", "Application system of record.")

Rel(user, warehouseApp, "Uses", "HTTPS")
Rel(warehouseApp, mysql, "Reads and writes", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, warehouseApp, $offsetY="-30")
UpdateRelStyle(warehouseApp, mysql, $offsetX="-40")
```


## Notes

- The Warehouse system contains the Vue SPA and Express API; the [container diagram](./c4-container.md) expands that boundary.
- The API is the source of truth. Browser storage is only a session/UX hint.

**Related:** [ADR-0001](../adr/0001-client-server-multi-user-architecture.md) · [ADR-0003](../adr/0003-mysql-relational-database.md)