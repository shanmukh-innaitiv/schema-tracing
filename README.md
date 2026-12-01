### Step-by-Step Trace: Follow One Created Bundle Across All 11 Tables

When you create a Product/Bundle in the Admin UI, trace it in this exact order by copying the UUID (`product_id`, `attribute_group_id`, `option_category_id`, etc.) from one table to the next:

---

#### **Table 1: `nai_catalog.products`** *(Every Product, Bundle, and Option)*
- **What it stores:** All sellable items, bundles, nested bundles, and option components.
- **Key columns:**
  - `product_id` (PK) — **copy this UUID** to look up Categories, Feature Groups, Option Groups, Options, and Prices
  - `sku`, `name`, `family`
  - `sales_type` (`standalone` | `option` | `bundle` | `option_group`)
  - `product_type` (`hardware` | `accessory` | `consumable` | `software` | `service`)
  - `config_type` (`configurable` | `fixed`)
  - `catalog_status` (`published` | `draft` | `archived`)
  - `kind` (`model` | `component` | `product_class` | `attribute` | `rule`)
```sql
SELECT product_id, sku, name, sales_type, product_type, config_type, kind, catalog_status, family
FROM nai_catalog.products
ORDER BY created_at DESC;
```

---

#### **Table 2: `nai_catalog.product_groups`** *(Categories)*
- **What it stores:** Category tree nodes (e.g. `Workstations`, `VSP 5000 Solutions`).
- **Mapping:** Self-referencing hierarchy via `parent_group_id` → another row's `product_group_id`.
```sql
SELECT product_group_id, name, parent_group_id, level, description
FROM nai_catalog.product_groups
ORDER BY level, name;
```

---

#### **Table 3: `nai_catalog.product_group_members`** *(Junction: Product ↔ Category)*
- **What it stores:** Which Product/Bundle belongs to which Category.
- **How mapping works:**
  - `product_id` → matches `products.product_id`
  - `product_group_id` → matches `product_groups.product_group_id`
  - `is_primary` (`true`/`false`), `sort_order`, `enabled_flag`
```sql
SELECT id, product_id, product_group_id, is_primary, sort_order, enabled_flag
FROM nai_catalog.product_group_members
ORDER BY created_at DESC;
```
*(To check your specific bundle: add `WHERE product_id = '<your-product_id>';`)*

---

#### **Table 4: `nai_catalog.attribute_groups`** *(Feature Groups)*
- **What it stores:** Reusable Feature Groups (e.g. `Hardware Specs`, `Quote details`).
- **Important (`0088` schema change):** There is **no** `product_id` here anymore — groups are shared.
```sql
SELECT attribute_group_id, name, description, created_at
FROM nai_catalog.attribute_groups
ORDER BY created_at DESC;
```

---

#### **Table 5: `nai_catalog.product_attr_groups`** *(Junction: Product/Bundle ↔ Feature Group)*
- **What it stores:** Which Feature Groups are attached to which Product/Bundle.
- **How mapping works:**
  - `product_id` → matches `products.product_id`
  - `attribute_group_id` → matches `attribute_groups.attribute_group_id`
  - `is_primary`, `sort_order`, `enabled_flag`
```sql
SELECT product_attr_group_id, product_id, attribute_group_id, is_primary, sort_order, enabled_flag
FROM nai_catalog.product_attr_groups
ORDER BY created_at DESC;
```
*(To check your bundle: add `WHERE product_id = '<your-product_id>';`)*

---

#### **Table 6: `nai_catalog.attributes`** *(Features inside a Feature Group)*
- **What it stores:** Individual features/questions (e.g. `Memory (RAM)`, `Product Type`).
- **How mapping works:**
  - `attribute_group_id` → matches `attribute_groups.attribute_group_id`
  - `attribute_id` (PK) — **copy this UUID** to check picklist values in Table 7
```sql
SELECT attribute_id, attribute_group_id, name, data_type, control_type, default_value, required_flag, is_price_driver
FROM nai_catalog.attributes
ORDER BY created_at DESC;
```
*(Filter by group: `WHERE attribute_group_id = '<your-attribute_group_id>';`)*

---

#### **Table 7: `nai_catalog.attribute_values`** *(Allowed Picklist Values for a Feature)*
- **What it stores:** Dropdown/picklist options for a feature (e.g. `16GB`, `32GB`).
- **How mapping works:**
  - `attribute_id` → matches `attributes.attribute_id`
  - `value`, `label`, `is_default`, `sort_order`
```sql
SELECT id, attribute_id, value, label, is_default, sort_order, enabled_flag
FROM nai_catalog.attribute_values
ORDER BY sort_order, value;
```
*(Filter by feature: `WHERE attribute_id = '<your-attribute_id>';`)*

---

#### **Table 8: `nai_catalog.option_categories`** *(Option Groups attached to a Bundle)*
- **What it stores:** The tabs/sections/option groups inside a Bundle.
- **How mapping works:**
  - `option_category_id` (PK) — **copy this UUID** to see the options inside it in Table 9
  - `product_id` → matches the **Bundle's** `products.product_id`
  - `parent_option_category_id` → if nested (e.g. a section inside a tab), points to another `option_category_id` in this same table
  - `content_type` (`options` | `attributes` | `detail_page`), `min_qty`, `max_qty`, `is_shared`, `sort_order`
```sql
SELECT option_category_id, product_id, parent_option_category_id, code, name, content_type, min_qty, max_qty, is_shared, sort_order
FROM nai_catalog.option_categories
ORDER BY created_at DESC;
```
*(Filter by bundle: `WHERE product_id = '<your-bundle-product_id>';`)*

---

#### **Table 9: `nai_catalog.option_category_products`** *(Junction: Option Group ↔ Parent Bundle ↔ Option/Component)*
- **What it stores:** Which option components (or nested bundles) sit inside each Option Group.
- **How mapping works (`0092` schema change):**
  - `option_category_id` → matches `option_categories.option_category_id`
  - `parent_product_id` → matches the **parent Bundle's** `products.product_id`
  - `component_product_id` → matches the **child Option / Nested Bundle's** `products.product_id`
  - `is_default`, `sort_order`, `price_delta_pct`, `enabled_flag`
```sql
SELECT option_category_product_id, option_category_id, parent_product_id, component_product_id, is_default, sort_order, price_delta_pct, enabled_flag
FROM nai_catalog.option_category_products
ORDER BY created_at DESC;
```
*(Filter by option group: `WHERE option_category_id = '<your-option_category_id>';` or by bundle: `WHERE parent_product_id = '<your-bundle-product_id>';`)*

---

#### **Table 10: `nai_catalog.catalogs`** *(Price Lists / Price Books)*
- **What it stores:** Top-level price lists (e.g. `US Price List`).
- **Key columns:** `catalog_id` (PK), `name`, `currency`, `enabled_flag`.
```sql
SELECT catalog_id, name, currency, enabled_flag, created_at
FROM nai_catalog.catalogs;
```

---

#### **Table 11: `nai_catalog.catalog_products`** *(Price List Items / Charges)*
- **What it stores:** Actual prices/charges for each Product/Bundle/Option.
- **How mapping works:**
  - `catalog_id` → matches `catalogs.catalog_id`
  - `product_id` → matches `products.product_id`
  - `sku`, `list_price`, `currency`, `price_type` (`One Time`, `Recurring`, `list`, etc.), `charge_type`, `billing_frequency`
```sql
SELECT catalog_product_id, catalog_id, product_id, sku, price_type, charge_type, billing_frequency, list_price, currency, enabled_flag
FROM nai_catalog.catalog_products
ORDER BY created_at DESC;
```
*(Filter by product: `WHERE product_id = '<your-product_id>';`)*

---

###  Mapping in tables
1. Open **Table 1 (`products`)** → point to your Bundle row (`sales_type = 'bundle'`) and copy its `product_id`.
2. Paste that `product_id` into:
   - **Table 3 (`product_group_members`)** → shows its Category (`product_group_id` → Table 2)
   - **Table 5 (`product_attr_groups`)** → shows its Feature Group (`attribute_group_id` → Table 4 → Table 6 → Table 7)
   - **Table 8 (`option_categories`)** → shows its Option Groups (`option_category_id`)
   - **Table 9 (`option_category_products`)** → shows `option_category_id` + `parent_product_id` → `component_product_id` (which points back to Table 1 `products`!)
   - **Table 11 (`catalog_products`)** → shows its `list_price` & `price_type` (`One Time` / `Recurring`).
