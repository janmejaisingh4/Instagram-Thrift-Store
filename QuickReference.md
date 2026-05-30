# ⚡ Quick Reference — Instagram Thrift Creator Store DB

> All entities, attributes, data types, PKs and FKs at a glance.
> Use this alongside the ER diagram for fast review.

---

## 🧩 CUSTOMER

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `customer_id` | INT | **PK**, AUTO_INCREMENT | Surrogate key |
| `full_name` | VARCHAR(100) | NOT NULL | |
| `phone_number` | VARCHAR(20) | UNIQUE | May differ from WhatsApp |
| `whatsapp_number` | VARCHAR(20) | | Primary contact for DM orders |
| `instagram_handle` | VARCHAR(50) | UNIQUE | Business channel identifier |
| `email` | VARCHAR(100) | | Optional |
| `city` | VARCHAR(60) | | |
| `state` | VARCHAR(60) | | |
| `pincode` | VARCHAR(10) | | |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Account registration time |

> **Relationship:** One customer → many orders (1:N with ORDER)

---

## 📦 PRODUCT

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `product_id` | INT | **PK**, AUTO_INCREMENT | |
| `product_name` | VARCHAR(150) | NOT NULL | |
| `product_type` | ENUM | NOT NULL | `'thrifted'` or `'handmade'` |
| `category` | VARCHAR(80) | | e.g. tops, accessories, bags |
| `description` | TEXT | | Instagram caption style |
| `price` | DECIMAL(10,2) | NOT NULL | Current listing price |
| `size` | VARCHAR(20) | | S/M/L/XL/Free Size/numeric |
| `color` | VARCHAR(40) | | |
| `brand` | VARCHAR(80) | | |
| `image_url` | VARCHAR(255) | | Link to product photo |
| `instagram_post_id` | VARCHAR(100) | | For tracing back to IG post |
| `is_active` | BOOLEAN | DEFAULT TRUE | Soft delete / listing visibility |
| `listed_at` | TIMESTAMP | DEFAULT NOW() | |

> **Relationships:**
> - 1:N with ORDER_ITEM (via junction)
> - 1:0..1 with THRIFT_DETAIL (if thrifted)
> - 1:0..1 with HANDMADE_DETAIL (if handmade)
> - 1:1 with INVENTORY

---

## 🛒 ORDER

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `order_id` | INT | **PK**, AUTO_INCREMENT | |
| `customer_id` | INT | **FK** → CUSTOMER | NOT NULL |
| `order_date` | TIMESTAMP | DEFAULT NOW() | |
| `order_status` | ENUM | NOT NULL | See ENUM values below |
| `total_amount` | DECIMAL(10,2) | | Sum of all ORDER_ITEM subtotals |
| `source_channel` | ENUM | | `'instagram_dm'` or `'whatsapp'` |
| `notes` | TEXT | | Special instructions from customer |

**order_status ENUM values:**
`pending` → `confirmed` → `processing` → `shipped` → `delivered` → `cancelled`

> **Relationships:**
> - N:1 with CUSTOMER
> - 1:N with ORDER_ITEM
> - 1:1 with PAYMENT
> - 1:1 with SHIPPING

---

## 🔗 ORDER_ITEM  *(Junction Table)*

> Resolves the many-to-many relationship between ORDER and PRODUCT.

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `order_item_id` | INT | **PK**, AUTO_INCREMENT | |
| `order_id` | INT | **FK** → ORDER | NOT NULL |
| `product_id` | INT | **FK** → PRODUCT | NOT NULL |
| `quantity` | INT | NOT NULL | Usually 1 for thrifted items |
| `unit_price` | DECIMAL(10,2) | NOT NULL | Price locked at order time |
| `subtotal` | DECIMAL(10,2) | COMPUTED | unit_price × quantity |
| `customization_note` | TEXT | | For handmade custom requests |

**Unique constraint:** `UNIQUE(order_id, product_id)` — same product not duplicated in one order

---

## 👗 THRIFT_DETAIL  *(Extension Table — only for thrifted products)*

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `thrift_detail_id` | INT | **PK**, AUTO_INCREMENT | |
| `product_id` | INT | **FK** → PRODUCT, UNIQUE | One thrift detail per product |
| `condition` | ENUM | NOT NULL | See below |
| `original_brand` | VARCHAR(80) | | Brand as printed on item |
| `is_unique_piece` | BOOLEAN | DEFAULT TRUE | Always true for thrift |
| `sourced_from` | VARCHAR(100) | | Flea market / thrift store name |
| `sourced_date` | DATE | | When the creator found/bought it |

**condition ENUM values:**
`new_with_tags` · `excellent` · `good` · `fair`

---

## 🧵 HANDMADE_DETAIL  *(Extension Table — only for handmade products)*

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `handmade_detail_id` | INT | **PK**, AUTO_INCREMENT | |
| `product_id` | INT | **FK** → PRODUCT, UNIQUE | One handmade detail per product |
| `material` | VARCHAR(100) | | e.g. cotton, resin, macramé |
| `craft_type` | VARCHAR(80) | | e.g. crochet, embroidery, clay |
| `batch_number` | VARCHAR(30) | | Optional production batch ID |
| `customizable` | BOOLEAN | DEFAULT FALSE | Can buyer request custom options? |
| `made_to_order` | BOOLEAN | DEFAULT FALSE | Produced only after order? |
| `production_time_days` | INT | | Lead time in days if made-to-order |

---

## 📊 INVENTORY

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `inventory_id` | INT | **PK**, AUTO_INCREMENT | |
| `product_id` | INT | **FK** → PRODUCT, UNIQUE | One record per product |
| `quantity_available` | INT | DEFAULT 0 | In-stock units (1 for thrifted) |
| `quantity_reserved` | INT | DEFAULT 0 | Held for pending orders |
| `quantity_sold` | INT | DEFAULT 0 | Historical sales count |
| `restock_threshold` | INT | | Alert if quantity falls below this |
| `last_restocked_at` | TIMESTAMP | | For handmade batch tracking |

> **Note:** For thrifted items, `quantity_available` is always 1. Once sold, `is_active` in PRODUCT is set to FALSE.

---

## 💳 PAYMENT

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `payment_id` | INT | **PK**, AUTO_INCREMENT | |
| `order_id` | INT | **FK** → ORDER, UNIQUE | One payment per order |
| `payment_method` | ENUM | NOT NULL | See below |
| `payment_status` | ENUM | NOT NULL | See below |
| `amount_paid` | DECIMAL(10,2) | | Actual amount received |
| `transaction_ref` | VARCHAR(100) | | UPI ref / bank transfer ID |
| `upi_id` | VARCHAR(100) | | Customer's UPI ID if used |
| `paid_at` | TIMESTAMP | | When payment was confirmed |

**payment_method ENUM:** `upi` · `cod` · `bank_transfer` · `online`

**payment_status ENUM:** `pending` · `paid` · `partial` · `failed` · `refunded`

---

## 🚚 SHIPPING

| Column | Type | Constraint | Notes |
|--------|------|------------|-------|
| `shipping_id` | INT | **PK**, AUTO_INCREMENT | |
| `order_id` | INT | **FK** → ORDER, UNIQUE | One shipping record per order |
| `recipient_name` | VARCHAR(100) | NOT NULL | May differ from customer name |
| `address_line` | TEXT | NOT NULL | Full street address |
| `city` | VARCHAR(60) | NOT NULL | |
| `state` | VARCHAR(60) | NOT NULL | |
| `pincode` | VARCHAR(10) | NOT NULL | |
| `carrier` | VARCHAR(60) | | e.g. India Post, DTDC, Delhivery |
| `tracking_number` | VARCHAR(100) | | Carrier tracking ID |
| `shipping_status` | ENUM | DEFAULT 'pending' | See below |
| `dispatched_at` | TIMESTAMP | | When parcel was handed to carrier |
| `delivered_at` | TIMESTAMP | | When confirmed delivered |

**shipping_status ENUM:** `pending` · `packed` · `dispatched` · `in_transit` · `delivered` · `returned`

---

## 🗺️ Relationship Map

```
CUSTOMER ─────────────────────── ORDER
   (1)                              (N)
                                     │
                           ┌─────────┴──────────┐
                           │                    │
                        PAYMENT              SHIPPING
                          (1:1)               (1:1)
                           
ORDER ─── ORDER_ITEM ─── PRODUCT
 (1)    (junction M:N)     (1)
                            │
              ┌─────────────┼──────────────┐
              │             │              │
       THRIFT_DETAIL  HANDMADE_DETAIL  INVENTORY
          (0..1)          (0..1)          (1:1)
```

---

## 🔑 All Foreign Keys at a Glance

| Table | FK Column | → References |
|-------|-----------|--------------|
| ORDER | `customer_id` | CUSTOMER(`customer_id`) |
| ORDER_ITEM | `order_id` | ORDER(`order_id`) |
| ORDER_ITEM | `product_id` | PRODUCT(`product_id`) |
| PAYMENT | `order_id` | ORDER(`order_id`) |
| SHIPPING | `order_id` | ORDER(`order_id`) |
| THRIFT_DETAIL | `product_id` | PRODUCT(`product_id`) |
| HANDMADE_DETAIL | `product_id` | PRODUCT(`product_id`) |
| INVENTORY | `product_id` | PRODUCT(`product_id`) |

---

## 📐 Design Decisions Summary

| Decision | Reason |
|----------|--------|
| Separate THRIFT_DETAIL & HANDMADE_DETAIL tables | Avoids NULLs; keeps product table normalized; reflects real business logic |
| unit_price in ORDER_ITEM | Prices can change — must store the price at time of sale |
| INVENTORY as separate table | Keeps stock management decoupled from product listing |
| Shipping address separate from customer address | Customer may ship to different addresses each time |
| `source_channel` in ORDER | Tracks how the order came in (IG DM vs WhatsApp) — useful for business analytics |
| Soft delete via `is_active` | Don't delete sold thrifted products — order history must still reference them |