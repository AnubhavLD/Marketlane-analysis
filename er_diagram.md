# MarketLane - ER / join diagram

## Mermaid
```mermaid
erDiagram
    WAREHOUSES ||--o{ CUSTOMERS : "home_warehouse_id"
    WAREHOUSES ||--o{ ORDERS : "warehouse_id"
    CUSTOMERS ||--o{ ORDERS : "customer_id"
    ORDERS ||--|{ ORDER_ITEMS : "order_id (1:N fan-out risk)"
    PRODUCTS ||--o{ ORDER_ITEMS : "sku"
    ORDERS ||--o| DELIVERIES : "order_id (exactly 1 here)"
    CUSTOMERS ||--o{ APP_SESSIONS : "customer_id (dup session_id)"
    CUSTOMERS ||--o{ SUPPORT_TICKETS : "customer_id"
    ORDERS ||--o{ SUPPORT_TICKETS : "order_id"
    ORDERS ||--o| CUSTOMER_FEEDBACK : "order_id (0..1)"
    CUSTOMERS ||--o{ CUSTOMER_FEEDBACK : "customer_id"
    CUSTOMERS ||--o{ SERVICE_OUTREACH : "customer_id (0..N)"
    CUSTOMERS { string customer_id PK
                datetime registered_at
                string home_warehouse_id FK }
    WAREHOUSES { string warehouse_id PK }
    PRODUCTS { string sku PK
               string category }
    ORDERS { string order_id PK
             string customer_id FK
             datetime placed_at
             string order_status "FINAL snapshot"
             datetime status_updated_at }
    ORDER_ITEMS { string order_item_id PK
                  string order_id FK
                  string sku FK
                  float line_total_inr }
    DELIVERIES { string delivery_id PK
                 string order_id FK
                 datetime delivered_at
                 float days_late }
    APP_SESSIONS { string session_id "logical PK, duplicated"
                   string customer_id FK
                   datetime started_at }
    SUPPORT_TICKETS { string ticket_id PK
                      string customer_id FK
                      string order_id FK
                      datetime opened_at
                      datetime resolved_at }
    CUSTOMER_FEEDBACK { string feedback_id PK
                        string order_id FK
                        int rating_1_to_5
                        datetime submitted_at }
    SERVICE_OUTREACH { string outreach_id PK
                       string customer_id FK
                       datetime contacted_at }
```

## ASCII
```

warehouses [PK warehouse_id]
  |-- 1:N -- customers [PK customer_id | FK home_warehouse_id | registered_at]
  |            |-- 1:N ---- orders [PK order_id | FK customer_id, warehouse_id | placed_at | order_status* | status_updated_at]
  |            |              |-- 1:N ---- order_items [PK order_item_id | FK order_id, sku | line_total_inr]   <-- FAN-OUT risk
  |            |              |                |-- N:1 -- products [PK sku | category]
  |            |              |-- 1:1 ---- deliveries [PK delivery_id | FK order_id | delivered_at, days_late]
  |            |              |-- 1:0..N -- support_tickets [PK ticket_id | FK order_id, customer_id | opened_at, resolved_at]
  |            |              |-- 1:0..1 -- customer_feedback [PK feedback_id | FK order_id, customer_id | submitted_at]
  |            |-- 1:N ---- app_sessions [logical PK session_id (DUPLICATED rows) | FK customer_id | started_at]
  |            |-- 1:0..N -- support_tickets  (via customer_id)
  |            |-- 1:0..N -- customer_feedback (via customer_id)
  |            |-- 1:0..N -- service_outreach [PK outreach_id | FK customer_id | contacted_at]
  |-- 1:N -- orders (via warehouse_id)

JOIN WARNINGS
  (1) Aggregate order_items to order_id BEFORE joining to orders (1 order : N lines => fan-out double counting).
  (2) De-duplicate app_sessions on session_id BEFORE any count or sum.
  (3) LEFT-join service_outreach / tickets / feedback / sessions to customer-months (most customer-months have none; an inner join would drop them).
  (4) * order_status and resolution_status are FINAL (hindsight) snapshots - always compare status_updated_at / resolved_at with the cutoff.

```
