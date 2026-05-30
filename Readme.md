# 🛍️ Instagram Thrift Creator Store — Database Design

> **Web Dev Cohort 2026 · Databases Assignment**

---

## 📌 Overview

This repository contains the complete **Entity Relationship (ER) Diagram** for an Instagram-based thrift and handmade creator store. The design models a real-world small business that began taking orders via Instagram DMs and WhatsApp, and has grown to need proper product management, order tracking, inventory control, and payment + shipping records.

**File included:**
```
ERdiagram.svg       ← Full ER Diagram (open in any browser)
README.md           ← This file (design rationale + approach)
QuickReference.md   ← Cheat sheet of all entities, keys, and types
```

---

## 🧠 Step-by-Step Design Approach

### Step 1 — Understand the Business Before Drawing Anything

Before touching a diagram tool, I carefully read the problem and identified the **two core product types** this business deals with:

| Type | Nature | Uniqueness | Inventory |
|------|--------|------------|-----------|
| **Thrifted** | Pre-owned / second-hand | Always unique (qty = 1) | Single piece — gone once sold |
| **Handmade** | Creator-made originals | May have multiples | Can be restocked in batches |

This distinction is critical. A generic "Product" entity would lose this nuance. The design must reflect it structurally, not just as a text field.

**Business flow identified:**
```
Creator lists product → Customer sees it on Instagram
    → Customer DMs / WhatsApps → Order placed
    → Payment confirmed → Order packed and shipped
    → Delivered to customer
```

---

### Step 2 — Identify Core Entities

I listed every "real-world thing" the system needs to track:

1. **CUSTOMER** — Who is buying?
2. **PRODUCT** — What is being sold?
3. **ORDER** — What purchase event happened?
4. **ORDER_ITEM** — What items are inside that order? *(junction)*
5. **THRIFT_DETAIL** — Condition, source, uniqueness of thrifted items
6. **HANDMADE_DETAIL** — Material, craft type, batch, customizability
7. **INVENTORY** — How many units remain, reserved, sold?
8. **PAYMENT** — Was it paid? How? Reference number?
9. **SHIPPING** — Where is it going? Has it been dispatched?

> **Why separate THRIFT_DETAIL and HANDMADE_DETAIL from PRODUCT?**
> This is the most important design decision. Mixing all attributes into one PRODUCT table would mean:
> - Most columns would be NULL for most rows
> - The table would have poor normalization
> - Business logic would be unclear
>
> Instead, PRODUCT holds *shared* attributes, and the detail tables hold *type-specific* attributes. This pattern is called **Class Table Inheritance** (or Exclusive Arc pattern in ERDs).

---

### Step 3 — Define Relationships and Cardinality

Once entities were clear, I mapped how they relate to each other:

#### 3a. Customer → Order: **One-to-Many (1:N)**
A customer can place many orders over time, but each order belongs to exactly one customer.
```
CUSTOMER (1) ────────── (N) ORDER
```

#### 3b. Order ↔ Product via ORDER_ITEM: **Many-to-Many (M:N)**
One order can contain multiple products. One product can appear in multiple orders (especially handmade items). This requires a **junction table**.
```
ORDER (1) ── (N) ORDER_ITEM (N) ── (1) PRODUCT
```
The ORDER_ITEM table also stores `quantity`, `unit_price` (frozen at time of purchase), and `subtotal`.

#### 3c. Order → Payment: **One-to-One (1:1)**
Each order has exactly one payment record. Payment details are separated to keep ORDER clean and allow payment to be queried independently.
```
ORDER (1) ────────── (1) PAYMENT
```

#### 3d. Order → Shipping: **One-to-One (1:1)**
Each order ships to one address. Shipping address is stored separately from the customer's default address, as delivery address may differ per order.
```
ORDER (1) ────────── (1) SHIPPING
```

#### 3e. Product → ThriftDetail: **One-to-Zero-or-One (1:0..1)**
If the product is thrifted, it has exactly one thrift detail record. If handmade, this is absent.
```
PRODUCT (1) ────────── (0..1) THRIFT_DETAIL
```

#### 3f. Product → HandmadeDetail: **One-to-Zero-or-One (1:0..1)**
If the product is handmade, it has exactly one handmade detail record.
```
PRODUCT (1) ────────── (0..1) HANDMADE_DETAIL
```

#### 3g. Product → Inventory: **One-to-One (1:1)**
Every product has exactly one inventory record. For thrifted items, `quantity_available` is always 1. For handmade, it can be higher.
```
PRODUCT (1) ────────── (1) INVENTORY
```

---

### Step 4 — Define Attributes for Each Entity

**Guiding principles used:**
- Each attribute answers a real business question
- No redundant data across tables
- ENUM types used for fields with fixed valid values
- Timestamps for traceability
- FKs placed in the "many" or "child" side of relationships

Key attribute decisions:

| Decision | Reasoning |
|----------|-----------|
| `instagram_handle` in CUSTOMER | Business receives orders via Instagram — handle is the primary identifier for social channels |
| `whatsapp_number` in CUSTOMER | Business also uses WhatsApp — separate from phone |
| `unit_price` in ORDER_ITEM | Price at time of purchase must be frozen; products can change price later |
| `source_channel` in ORDER | Tracks whether order came via Instagram DM or WhatsApp |
| `is_unique_piece` in THRIFT_DETAIL | Always true for thrifted items, but explicitly stored for clarity |
| `made_to_order` in HANDMADE_DETAIL | Some handmade items are custom, not pre-stocked |
| `quantity_reserved` in INVENTORY | For orders placed but not yet confirmed paid |
| Shipping address in SHIPPING | Separate from customer address — customers can ship to different locations |
| `transaction_ref` in PAYMENT | For UPI and bank transfer, the reference ID is essential for reconciliation |

---

### Step 5 — Assign Primary Keys and Foreign Keys

**Rules followed:**
- Every main entity gets a surrogate integer PK (e.g., `customer_id`, `order_id`)
- FKs are placed on the "child" side of every relationship
- Junction tables (ORDER_ITEM) have their own PK + composite unique constraint
- Detail tables (THRIFT_DETAIL, HANDMADE_DETAIL) use `product_id` as a unique FK

**FK Map:**

| Table | Foreign Key | References |
|-------|-------------|------------|
| ORDER | customer_id | CUSTOMER.customer_id |
| ORDER_ITEM | order_id | ORDER.order_id |
| ORDER_ITEM | product_id | PRODUCT.product_id |
| PAYMENT | order_id | ORDER.order_id |
| SHIPPING | order_id | ORDER.order_id |
| THRIFT_DETAIL | product_id | PRODUCT.product_id |
| HANDMADE_DETAIL | product_id | PRODUCT.product_id |
| INVENTORY | product_id | PRODUCT.product_id |

---

### Step 6 — Normalize and Review

**Normalization checklist:**

- [x] **1NF** — All attributes are atomic; no repeating groups
- [x] **2NF** — No partial dependencies; junction table includes own attributes
- [x] **3NF** — No transitive dependencies; payment and shipping details not duplicated in ORDER

**Review questions answered by the design:**

| Question | Answered By |
|----------|-------------|
| What products are being sold? | PRODUCT table |
| Is it thrifted or handmade? | `product_type` ENUM in PRODUCT |
| How many pieces are available? | INVENTORY.quantity_available |
| Who placed which order? | ORDER.customer_id → CUSTOMER |
| What items are in one order? | ORDER_ITEM joined with PRODUCT |
| Was the order paid? | PAYMENT.payment_status |
| Was it shipped / delivered? | SHIPPING.shipping_status |
| Can a customer have multiple orders? | Yes — 1:N CUSTOMER → ORDER |
| Can an order have multiple products? | Yes — M:N via ORDER_ITEM |
| Product-specific details (size, color, condition)? | PRODUCT + THRIFT_DETAIL / HANDMADE_DETAIL |

---

## 📊 Entity Summary

| Entity | Type | Description |
|--------|------|-------------|
| CUSTOMER | Core | Buyer information and contact details |
| PRODUCT | Core | Shared product attributes for all types |
| ORDER | Core | A purchase event linking customer to items |
| ORDER_ITEM | Junction | Line items in an order (resolves M:N) |
| THRIFT_DETAIL | Extension | Condition and source data for thrifted items |
| HANDMADE_DETAIL | Extension | Craft and production data for handmade items |
| INVENTORY | Support | Stock count per product |
| PAYMENT | Support | Payment method, status, and reference |
| SHIPPING | Support | Delivery address, carrier, and tracking |

---

## 🎨 Diagram Rendering

The `ERdiagram.svg` file can be:
- Opened directly in any modern web browser (Chrome, Firefox, Edge)
- Viewed in VS Code with SVG preview extension
- Imported into Figma or Excalidraw
- Printed as a PDF from the browser

---

## 📎 Tools Used

- Diagram created as SVG (vector, scalable, portable)
- No SQL written — design only, per assignment requirements