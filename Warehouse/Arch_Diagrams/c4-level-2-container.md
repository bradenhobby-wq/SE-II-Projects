# C4 Level 2 — Containers

Monorepo split: browser SPA talks to a stateless REST API; API owns auth and `role` scoping; MySQL holds rows.

```mermaid
C4Container
title Container Diagram — Warehouse Management System

Person(user, "Employee/Customer", "Uses Warehouse Management System on an app connected to the internet.")

System_Boundary(warehouseApp, "Warehouse Management System") {
  Container(spa, "Web SPA", "Vue 3, Vuetify, axios", "Browser UI and UX-only route guards.")
  Container(api, "API", "Node.js, Express, Sequelize", "REST /warehouse — auth and ownership enforcement.")
  ContainerDb(db, "Database", "MySQL", "Supplier orders, customer orders, bills of lading, and products.")
}

Rel(user, spa, "Uses", "HTTPS")
Rel(spa, api, "JSON", "Bearer JWT")
Rel(api, db, "SQL", "Sequelize")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(user, spa, $offsetY="-20")
UpdateRelStyle(spa, api, $offsetY="-15")
UpdateRelStyle(api, db, $offsetX="15")
```

## Notes

- API routes are mounted under `/warehouse/`; authenticated requests carry a Bearer JWT backed by the Session table.
- The API assigns and scopes ownership from `req.user.id`; the browser never supplies a trusted owner ID.
- Dev ports: frontend `8082` · backend `3200`; CORS origin must match the SPA.

**Related:** [project-structure.mdc](../../.cursor/rules/project-structure.mdc) · [api.md](../../features/reference/api.md)
