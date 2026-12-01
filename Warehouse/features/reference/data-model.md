### `Product` table
| Field | Type | Rules |
|-------|------|-------|
| `minStock` |INTEGER | Required |
| `maxStock` |INTEGER | Required |
| `currentStock` |INTEGER | Required |
| `sku` | STRING(30) PK | Required, unique |
| `upcs` | STRING(30) LIST | Required, minimum 1 |
| `name` | STRING(30) | Required; unique |
| `productDescription` | STRING(100) | Required |
| `salesPrice` | DOUBLE | Required |
| `supplierNumber` | STRING(30) | Optional |
| `active` | BOOLEAN | Default true |

### `UPC` table
| Field | Type | Rules |
|-------|------|-------|
| `sku` | STRING(30) | Required |
| `upc` | STRING(30) PK | Required, unique |
| `qtyPerCase` | INTEGER | Required |
| `unitPrice` | DOUBLE | Required |
| `totalPrice` | DOUBLE | Equals `qtyPerCase` * `unitPrice` |

### `CommonItems` table
| Field | Type | Rules |
|-------|------|-------|
| `products` | PRODUCT LIST | Required |
| `productCount` | INTEGER | Auto-increment with additions to `products` |

### `InventoryItems` table
| Field | Type | Rules |
|-------|------|-------|
| `items` | ITEM LIST |Required, mutable |

### `Item` table
| Field | Type | Rules |
|-------|------|-------|
| `inventorySlot` | STRING(50) |Required, unique |
| `aisleNumber` | INTEGER | Required |
| `serialNumber` | STRING(50) | Required, unique |
| `productId` | STRING(30) | Required, retrieved from the `Product.sku` the `Item` is created from |
| `id` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default true |

### `SuppliersList` table
| Field | Type | Rules |
|-------|------|-------|
| `list` | SUPPLIERS LIST | Required |
| `numOfSuppliers` | INTEGER | Auto-increment |

### `Supplier` table
| Field | Type | Rules |
|-------|------|-------|
| `name` | STRING(50) | Required |
| `supplierNumber` | INTEGER PK | Auto-increment |
| `ipAddress` | STRING(20) | Required, unique |
| `contactInfo` | STRING(100) | Required |
| `industry` | STRING(50) | Required |
| `supplierDescription` | STRING(100) | Required |
| `orderHistory` | SUPPLIER_ORDER LIST | Not required on initialization, must resize to fit new objects |
| `receiedOrderHistory` | RECEIVED_ORDER LIST | Not required on initialization, must resize to fit new objects |
| `active` | BOOLEAN | Default true |

### `SupplierOrdersList` table
| Field | Type | Rules |
|-------|------|-------|
| `list` | SUPPLIER_ORDER LIST | Dynamically sized |

### `SupplierOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `orderName` | STRING(50) | Required |
| `orderDate` | STRING(10) | Required |
| `orderNumber` | INTEGER PK | Auto-increment |
| `supplierNumber` | INTEGER | Required |
| `email` | STRING(50) | Required |
| `poNumber` | STRING(50) | Required |
| `order` | MERCHANDISE LIST | Required, dynamically sized |
| `totalQty` | INTEGER |  Required, calculate based on `order` |
| `totalCost` | INTEGER | Required, calculate based on `order` |
| `authorizer` | STRING(20) | Required |
| `active` | BOOLEAN | Default true |

### `BillOfLading` table
| Field | Type | Rules |
|-------|------|-------|
| `orderName` | STRING(50) | Required |
| `orderDate` | STRING(50) | Required |
| `shippedDate` | STRING(50) | Required |
| `orderNumber` | STRING(50) PK | Auto-increment, is the equavilent of an id |
| `poNumber` | STRING(50) | Required |
| `orders` | MERCHANDISE LIST | Default null, dynamically sized, not required upon initialization |
| `totalQty` | INTEGER | Default 0, calculated based on `orders` |
| `totalCost` | INTEGER | Default 0, calculated based on `orders` |
| `receiverName` | STRING(50) | Required, is the name of the employee who receives the shipment |
| `active` | BOOLEAN | Default false |

### `ReceivedOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `supplierOrderNumber` | INTEGER | Required |
| `billOfLadingNumber` | INTEGER | Required |
| `receivingDoor` | STRING(20) | Required |
| `fullShipmentReceived` | BOOLEAN | Default true |
| `missingShipment` | MERCHANDISE LIST | Dynamically sized |
| `optimizedRoute` | STRING LIST | See FR-002 through FR-005 |
| `id` | INTEGER PK | Auto-increment |

### `Customer` table
| Field | Type | Rules |
|-------|------|-------|
| `address` | STRING(50) | Required |
| `name` | STRING(50) | Required |
| `email` | STRING(50) | Required |
| `id` | INTEGER PK | Required; auto-incremented |
| `password` | STRING(255) | Required; bcrypt hash only |
| `active` | BOOLEAN | Default true |

### `CustomerRoute` table
| Field | Type | Rules |
|-------|------|-------|
| `addresses` | STRING LIST | Default null |
| `route` | STRING(500) | Default "" |
| `driver` | STRING(50) | Default "" |

### `CustomerOrder` table
| Field | Type | Rules |
|-------|------|-------|
| `orderName` | STRING(50) |
| `orderDate` | STRING(20) | Required |
| `customerId` | CUSTOMER | Required |
| `order` | MERCHANDISE LIST | Required |
| `totalQty` | INTEGER | Default 0; based on `order` |
| `totalCost` | DOUBLE | Default 0; rounded to two decimal places; based on `order` |
| `authorizer` | STRING(20) |
| `deliveryDate` | STRING(20) |
| `fullShipmentDelivered` | BOOLEAN | Default true |
| `orderDelivered` | BOOLEAN | Default false |
| `missingShipment` | MERCHANDISE LIST | 
| `totalQtyMissing` | INTEGER | Default 0; based on `missingShipment` |
| `totalCostMissing` | DOUBLE | Default 0; rounded to two decimal places; based on `missingShipment` |
| `companyId` | INTEGER | Required, automatically generated based off of current session |
| `id` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default false |

### `Employee` table
| Field | Type | Rules |
|-------|------|-------|
| `employeeId` | INTEGER PK | Auto-increment |
| `name` | STRING(100) | Required |
| `password` | STRING(255) | Bcrypt hash only |
| `role` | STRING(20) | Required; Only six roles in existence |
| `email` | STRING(40) | Required |
| `warehouseId` | INTEGER | Id of the warehouse in the current session |
| `active` | BOOLEAN | Default true |

### `Merchandise` table
| Field | Type | Rules |
|-------|------|-------|
| `upc` | STRING(30) | Required |
| `price` | DOUBLE | Required |
| `totalPrice` | DOUBLE | Required, calculated with the formula listed in FR-004 |
| `cases` | INTEGER | Required |
| `qtyPerCase` | INTEGER | Required |
| `totalQty` | INTEGER | Required, calculated with the formula listed in FR-003 |
| `id` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default true |

### `CustomerUser` table
| Field | Type | Rules |
|-------|------|-------|
| `customer` | CUSTOMER | Required |
| `lastLogonTime` | STRING(200) | Required |
| `currentTime` | STRING(200) | Required |
| `userId` | INTEGER PK | Auto-increment |
| `finishingOrder` | BOOLEAN | Required; default false |
| `orderId` | INTEGER | Not required |
| `active` | BOOLEAN | Default true |


### `EmployeeUser` table
| Field | Type | Rules |
|-------|------|-------|
| `employee` | EMPLOYEE | Required |
| `lastLogonTime` | STRING(200) | Required |
| `currentTime` | STRING(200) | Required |
| `userId` | INTEGER PK | Auto-increment |
| `active` | BOOLEAN | Default true |

### `TestingObject` table
| Field | Type | Rules |
|-------|------|-------|
| `name` | STRING(50) | Required |
| `Description` | STRING(100) | Required |
| `id` | INTEGER PK | Auto-increment |

### `Warehouse` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `address` | STRING(255) | Required; follows postal service format |
| `name` | STRING(50) | Required |
| `warehouseDescription` | STRING(500) | Optional; contains any descriptive info about the warehouse deemed necessary |
| `managerName` | STRING(50) | Optional |
| `forkliftCount` | INTEGER | Optional |
| `capacity` | STRING(255) | Required; Describes how much/what kind of inventory the warehouse can hold |
| `numOfAisles` | INTEGER | Required |
| `operatingHours` | STRING(120) | Optional |
| `email` | STRING(120) | Optional |
| `phoneNumber` | STRING(50) | Optional |
| `active` | BOOLEAN | Default true |
| `companyId` | INTEGER | Required, refers to the company that owns the warehouse |

### `Company` table
| Field | Type | Rules |
|-------|------|-------|
| `companyId` | INTEGER PK | Auto-increment |
| `address` | STRING(255) | Required; follows postal service format |
| `companyDescription` | STRING(500) | Optional; contains any descriptive info about the company deemed necessary |
| `businessHours` | STRING(120) | Optional |
| `email` | STRING(120) | Optional |
| `website` | STRING(100) | Optional |
| `companyName` | STRING(100) | Required |
| `parentCompanyId` | INTEGER | Required if `hasParentCompany` is true |
| `hasParentCompany` | BOOLEAN | Required; Default false |
| `active` | BOOLEAN | Default true |
| `warehouses` | INTEGER LIST | List of warehouse ids |


### BARCODE SCANNER:
### `BarCodeScanner` table
| Field | Type | Rules |
|-------|------|-------|
| `upc` | UPC | Required |
| `connected` | BOOLEAN | Required; default false |



## Analytics:
### `availableItems` table
| Field | Type | Rules |
|-------|------|-------|
| `products` | PRODUCT LIST | Required, auto-generated from `allItems` based on which Products have `active` set to true |

### `allItems` table
| Field | Type | Rules |
|-------|------|-------|
| `products` | PRODUCT LIST | Required, retrieved from `CommonItems` |

### `ProductPerformance` table
| Field | Type | Rules |
|-------|------|-------|
| `sku` | STRING(30) PK | Required |
| `revenue` | DOUBLE | Default 0.0 |
| `dateSold` | LOCALDATE PK | Initialized to the current date when the object is created; doesn't have to be the LocalDate class (especially if it isn't Java), but it has to be a similar class |
| `underHalfStock` | BOOLEAN | Default false |
| `underQuarterStock` | BOOLEAN | Default false |

### `SupplierConsistency` table
| Field | Type | Rules |
|-------|------|-------|
| `missingQuantity` | INTEGER | Generated automatically from `ReceivedOrder` |
| `missingCost` | DOUBLE | Generated automatically from `ReceivedOrder` |
| `totalQuantity` | INTEGER | Generated automatically from `SupplierOrder` |
| `totalCost` | DOUBLE | Generated automatically from `SupplierOrder` |
| `supplierNumber` | INTEGER PK | Retrieved from `ReceivedOrder`, holds the id of the supplier these stats are for |
| `year` | STRING(30) | Required, generated from timestamp of first creation |

### `DeliveryGrading` table
| Field | Type | Rules |
|-------|------|-------|
| `customerName` | STRING(50) | Optional search criteria |
| `driverName` | STRING(50) | Optional search criteria |
| `date` | STRING(30) | Generated automatically from `CustomerOrder` |
| `missingQuantity` | INTEGER | Generated automatically from `CustomerOrder` |
| `missingCost` | DOUBLE | Generated automatically from `CustomerOrder` |
| `totalQuantity` | INTEGER | Generated automatically from `CustomerOrder` |
| `totalCost` | DOUBLE | Generated automatically from `CustomerOrder` |
| `id` | INTEGER PK | Auto-increment |