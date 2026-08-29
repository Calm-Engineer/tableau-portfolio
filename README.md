# 📊 Tableau Data Visualization Portfolio

A collection of Tableau workbooks and dashboards created during a **Data Science training program**, covering data visualization fundamentals, advanced charting, joins, relationships, and interactive dashboard design.

---

## 📁 Project Structure

```
tableau-portfolio/
├── assignments/       # Graded assignments (DV1-DV8)
├── class-examples/    # In-class demonstrations and practice
├── datasets/          # Source data files (CSV, XLSX)
├── exercises/         # Hands-on exercises
├── .gitignore
└── README.md
```

---

## 📋 Assignments

| # | Workbook | Topic | Dataset |
|---|----------|-------|---------|
| DV1 | Office Supplies | Bar charts, filters, formatting | `D1_P1-OfficeSupplies.csv`, `D2_P1-Long-Term-Unemployment-Statistics.xlsx` |
| DV2 | Long Term Unemployment Statistics | Line charts, trend analysis | `D2_P1-Long-Term-Unemployment-Statistics.xlsx` |
| DV3 | Netflix Analysis | Data exploration, categorical analysis | `D3_netflix1.csv` |
| DV4 | Joins | Table joins in Tableau | `D4_P1-AmazingMartEU2.xlsx` |
| DV5a | Amazing Mart & Airline Comparison | Dual-axis charts, calculated fields. 2 workbooks — `DV5a_Amazing_Mart_Sales_Targets.twb`, `DV5a_Tableau_Airline_Comparison_Assignment_5.twb` | `D4_P1-AmazingMartEU2.xlsx`, `D5_P1-Airline-Comparison.xlsx` |
| DV6 | UK Bank Customers | Geographic maps, customer segmentation. 3 workbook variants — `DV6`, `DV6a`, `DV6b` — covering the same assignment | `D6_P1-UK-Bank-Customers.csv` |
| DV7 | Personal Vehicle Sales Global | Global sales dashboard | `D7a_PersonalVehicleSalesGlobal_V2.xlsx` |
| DV8 | Startups Analysis | Startup ecosystem visualization | `D8_Startups_April14_2025.xlsx` |

---

## 🛠 Class Examples

| Workbook | Concept |
|----------|---------|
| `Example_BLEND.twb` | Data blending across sources |
| `Example_JOIN.twb` | Join types (inner, left, right, full) |
| `Example_RELATIONSHIP.twb` | Tableau relationships model |
| `Example_UNION.twb` | Combining tables with unions |
| `Tableau_JOIN_class_example.twb` | Practical join exercise |
| `Tableau_Superstore_Example.twb` | Superstore dashboard walkthrough |

---

## 🧪 Exercises (Accelerator Templates)

| Workbook | Description |
|----------|-------------|
| `EX1_RETAIL - Retail Sales.twbx` | Tableau Accelerator template — a pre-built dashboard downloaded from Tableau's official Accelerator gallery, not originally authored. Self-contained with an embedded `.hyper` extract. |
| `EX2_Salesforce Sales Cloud - Weighted Sales Pipeline.twbx` | Tableau Accelerator template, same as above. Self-contained via an embedded `.hyper` extract; also carries a dormant live Salesforce connection (a Tableau demo org, not a working credential) that only matters if you try to Refresh rather than just view. |

---

## 🔧 Tools & Skills

- **Tableau Desktop** — Dashboard creation, calculated fields, parameters
- **Data Connections** — CSV, Excel, joins, blends, relationships, unions
- **Visualization Types** — Bar, line, pie, scatter, maps, dual-axis, tree maps
- **Interactivity** — Filters, actions, tooltips, drill-downs
- **Analysis** — Trend lines, reference lines, clustering, forecasting

---

## 📌 How to View

These workbooks can be opened with:
- [Tableau Public](https://public.tableau.com/) (free, online)
- [Tableau Desktop](https://www.tableau.com/products/desktop) (licensed)
- `.twbx` files are packaged and self-contained (include data)
- `.twb` files require the corresponding dataset from the `datasets/` folder,
  referenced via a relative path so opening the `.twb` from its normal
  location in this repo (with `datasets/` as a sibling of `assignments/` and
  `class-examples/`) resolves it automatically

> **Superstore data — resolved:** `Tableau_Superstore_Example.twb` and one
> connection inside `Tableau_JOIN_class_example.twb` originally pointed at
> Tableau's own bundled "Sample - Superstore" dataset, which ships with
> Tableau Desktop itself rather than being course content, so it wasn't in
> this repo's `datasets/` folder or any of the original course archives.
> The exact file (`Sample - Superstore.xlsx`, 10,194 rows) was recovered
> from Tableau Desktop's own installed sample workbook (`Superstore.twbx`,
> under its `help/Workbooks/en_US` folder), verified column-for-column
> against what these two workbooks' connections expect, and added to
> `datasets/`. Both live connections now point at it.
>
> `Tableau_Superstore_Example.twb` was originally extract-enabled with a
> cached `.hyper` extract pointing at a path that only existed on the
> original machine. It's since been opened and confirmed in Tableau
> Desktop with the extract converted to a live connection, so both this
> workbook and `Tableau_JOIN_class_example.twb`'s Superstore connection are
> now live-only, matching every other fixed connection in this repo.
>
> **Note on verification:** the `.twb` connection paths above were corrected
> by inspecting the XML and cross-checking column/field names against the
> recovered source files. DV1 and DV2 have since been manually confirmed —
> opened in Tableau Desktop with the fixed relative paths and verified to
> render real data. The remaining workbooks have not all been individually
> re-opened yet; if you're relying on a specific file's data connection,
> opening and refreshing it in Tableau Desktop yourself is recommended.

---

## 📜 License

This repository contains coursework completed as part of a data analytics training program. For educational reference only.
