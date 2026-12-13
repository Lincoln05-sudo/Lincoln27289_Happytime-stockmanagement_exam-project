Happytime Stock Management System (Oracle PL/SQL)

**Student:** Bariruka Lincoln | **Student ID:** 27289 | **Group:** D  
**Course:** INSY 8311 – Database Development with PL/SQL | **Instructor:** Eric Maniraguha  
**Target PDB:** `d_27289_bariruka_happytime_db`

---

 1. Problem Statement
Hospitality outlets operating a combined bar, restaurant, and coffee shop—such as Happytime—face daily inventory shrinkage due to manual stock tracking, unrecorded spoilage or spillage, inaccurate recipe-based ingredient deductions when dishes and drinks are prepared, and a lack of real-time visibility across storage locations. Without automated stock thresholds, audit trails, and role-based database controls, outlets experience frequent stock-outs of fast-moving items, over-ordering of perishables, and unauthorized price or catalogue edits.

 2. Objectives
* **Main Objective:** Design and implement a normalized, rule-enforced Oracle PL/SQL stock management database for Happytime that tracks inventory across outlets, automates recipe ingredient deductions, and protects historical and catalogue data.
* **Specific Objectives:**
  1. Centralize purchases, direct sales, recipe-based menu sales, inter-outlet transfers, losses, and physical stock counts in a modular PL/SQL package (`stock_pkg`).
  2. Enforce data integrity and business rules in the database—blocking negative stock, locking historical movement logs, and auditing price or status updates.
  3. Restrict catalogue modifications (`items`, `menu_items`, `recipe_lines`, `suppliers`) on weekdays (Monday–Friday) and upcoming-month public holidays using triggers and an autonomous audit log.
  4. Provide analytical views and window-function reports on low stock, stock valuation, menu margins, and monthly profit, paired with a live interactive user interface.

## 3. Data Source
* **Dataset:** [TODO: Insert exact dataset title & link from Kaggle / UCI / HDX / Survey]
* **Licence & Size:** [TODO: e.g., CC BY 4.0 / Open Educational Use | 500+ anonymized records]
* **Record Description:** Each record represents a hospitality inventory item, supplier order, or point-of-sale transaction adapted and anonymized for Happytime's bar, kitchen, and coffee-shop operations.

## 4. Planned Innovation
* **Option Selected:** User Interface (Interactive Web App)
* **Tool Stack:** Streamlit + `python-oracledb` connected directly to `d_27289_bariruka_happytime_db`.
* **Functionality:** Staff record purchases, menu sales, transfers, and physical counts by calling `stock_pkg` procedures through a simple web form, while viewing live reorder alerts and margin dashboards without bypassing database triggers or role privileges.

## 5. Planned Database Tables (3NF)
* `OUTLETS` — Stores bar, restaurant, and coffee-shop outlet locations.
* `SUPPLIERS` — Stores vendor contact and supply details.
* `ITEMS` — Master catalogue of raw ingredients, beverages, and retail stock with unit costs and reorder levels.
* `OUTLET_STOCK` — Junction table tracking real-time on-hand quantities per item per outlet.
* `MENU_ITEMS` — Finished dishes and drinks sold to customers with selling prices.
* `RECIPE_LINES` — Bill-of-materials mapping each menu item to its required ingredient quantities.
* `STOCK_MOVEMENTS` — Immutable ledger of all purchases, sales, transfers, losses, and count adjustments.
* `HOLIDAYS` & `RULE_AUDIT_LOG` — Public holiday calendar and security audit trail for allowed/denied DML attempts.

## 6. Planned PL/SQL Features
* **Packages:** `stock_pkg` (core inventory transactions and private validation helpers) and `catalogue_pkg` (controlled price and menu updates).
* **Functions & Cursors:** `get_stock` (real-time outlet stock lookup), `fn_count_items_by_name` (bind-variable search), `rule_pkg.restriction_reason` (weekday/holiday check), and an explicit cursor iterating over `RECIPE_LINES` during `record_menu_sale`.
* **Triggers & Auditing:** Compound trigger on `ITEMS` and simple triggers on `MENU_ITEMS`, `RECIPE_LINES`, and `SUPPLIERS` enforcing the weekday/holiday restriction with autonomous-transaction logging, plus row-level guards preventing direct `OUTLET_STOCK` edits or `STOCK_MOVEMENTS` tampering.

## 7. References (APA)
See [docs/research/research_log.md](docs/research/research_log.md) for the complete annotated research log.
