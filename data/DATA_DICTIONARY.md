# UrbanCart Data Dictionary

A reference guide to every field across the five tables in this dataset, in the style of a dictionary: one entry per field, in alphabetical order within its table.

## How to read an entry

> **field_name**  *type, required|optional*
> Plain-English definition of what the field represents.
> — **Rule:** the condition a valid value must satisfy.
> — **See:** a cross-reference to a related field in another table, where relevant.

*Required* means the field is never blank (`nullable = No` in the source system). *Optional* means the field may be empty.

---

## Customers
*One row per customer.*

> **customer_id**  *string, required*
> The pseudonymous code that uniquely identifies a customer.
> — **Rule:** unique across the valid population.

> **customer_since**  *date, required*
> The date the customer's relationship with UrbanCart began.
> — **Rule:** no later than that customer's first valid order date.

---

## Products
*One row per product — a seven-product catalogue.*

> **base_unit_cost**  *decimal, required*
> The reference cost, in USD, to UrbanCart of one unit of the product.
> — **Rule:** non-negative, and normally lower than `base_unit_price`.

> **base_unit_price**  *decimal, required*
> The reference selling price, in USD, for one unit of the product.
> — **Rule:** greater than zero.

> **category**  *category, required*
> The product group the item belongs to.
> — **Rule:** one of *Home Appliances*, *Personal Care*, or *Tech Accessories*.

> **product_id**  *string, required*
> The pseudonymous code that uniquely identifies a product.
> — **Rule:** unique and stable over time.
> — **See:** Order Items → product_id.

> **product_name**  *string, required*
> The canonical, human-readable name of the product.
> — **Rule:** unique across the catalogue.

> **shipping_weight_kg**  *decimal, required*
> The reference shipping weight of one unit of the product, in kilograms.
> — **Rule:** greater than zero.

---

## Orders
*One row per order — customer, date, channel, region, and shipping cost.*

> **customer_id**  *string, required*
> The customer who placed the order.
> — **Rule:** must match a valid customer.
> — **See:** Customers → customer_id.

> **customer_rating**  *integer, optional*
> The rating the customer gave the order, if one was given.
> — **Rule:** a whole number from 1 to 5 when present; otherwise blank.

> **order_date**  *date, required*
> The date the order was placed.
> — **Rule:** falls within 2025 in the valid population.

> **order_id**  *string, required*
> The pseudonymous code that uniquely identifies an order.
> — **Rule:** unique across the valid population.
> — **See:** Order Items → order_id.

> **order_shipping_cost**  *decimal, required*
> The total outbound shipping cost for the order, in USD.
> — **Rule:** non-negative.

> **region**  *category, required*
> The region the order was fulfilled from.
> — **Rule:** one of *North*, *South*, *East*, *West*, or *Central*.

> **sales_channel**  *category, required*
> The route through which the order was placed.
> — **Rule:** one of *Website*, *Mobile App*, or *Marketplace*.

---

## Order Items
*One row per product line within an order — quantity, price, cost, and discount.*

> **discount_rate**  *decimal, required*
> The discount applied to the line, expressed as a proportion of unit price.
> — **Rule:** from 0.00 to 0.35 in the valid population.

> **order_id**  *string, required*
> The order this product line belongs to.
> — **Rule:** must match a valid order.
> — **See:** Orders → order_id.

> **order_line_id**  *string, required*
> The pseudonymous code that uniquely identifies a product line within an order.
> — **Rule:** unique across the valid population.
> — **See:** Returns → order_line_id.

> **product_id**  *string, required*
> The product purchased on this line.
> — **Rule:** must match a valid product.
> — **See:** Products → product_id.

> **quantity**  *integer, required*
> The number of units of the product purchased on this line.
> — **Rule:** a positive whole number; normally 1 to 3.

> **unit_cost**  *decimal, required*
> The actual product cost per unit at the time of the transaction, in USD.
> — **Rule:** non-negative.

> **unit_price**  *decimal, required*
> The transaction price per unit, before discount, in USD.
> — **Rule:** greater than zero.

---

## Returns
*One row per returned order line.*

> **inventory_recovery_rate**  *decimal, required*
> The proportion of the returned product's cost that UrbanCart expects to recover — for example, by reselling or refurbishing the returned stock.
> — **Rule:** from 0.00 to 1.00.

> **order_line_id**  *string, required*
> The order line that was returned.
> — **Rule:** must match a valid order line; each order line can be returned at most once.
> — **See:** Order Items → order_line_id.

> **return_date**  *date, required*
> The date the return was recorded.
> — **Rule:** on or after the order date of the returned line.

> **return_id**  *string, required*
> The pseudonymous code that uniquely identifies a return.
> — **Rule:** unique across the valid population.

> **return_processing_cost**  *decimal, required*
> The incremental cost, in USD, of handling and freighting the return.
> — **Rule:** non-negative.

> **returned_quantity**  *integer, required*
> The number of units returned.
> — **Rule:** positive, and no greater than the quantity originally purchased on the line.

---

*Note on data quality: this dataset intentionally contains realistic imperfections — duplicates, missing values, inconsistent labels, invalid quantities — consistent with a live transactional export before cleaning. The rules above describe the valid population; rows that violate them are the data-quality issues the analysis is expected to catch.*
