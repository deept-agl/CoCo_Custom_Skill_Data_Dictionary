# Snowflake Cortex Code (CoCo) Custom Skill: generate a data dictionary automatically

**Build a reusable Cortex Code (CoCo) skill that writes a real data dictionary for any Snowflake table or view: business meaning of every column, decoded abbreviations, lineage and transformation logic, safe sample values, and data quality notes.** Tested on a Bronze → Silver → Gold retail model.

![Project overview](docs/data_dictionary_project_image.png)

▶️ **Video walkthrough:** [Build a Snowflake CoCo Skill](https://youtu.be/bwS6CIyiTJs)

---

## What this project does

Most "data dictionaries" are a list of column names and types. This skill makes CoCo (Snowflake's AI coding agent) do the work properly:

- Reads table metadata, view and CTAS SQL, and sample values.
- Decodes abbreviations (`CUST_ID`, `ORD_AMT`, `QTY`) into plain business language.
- Traces where each Silver and Gold column comes from and how it's calculated.
- Separates what it confirmed from the data from what it inferred.
- Follows one output template, so every table's documentation looks the same.

The skill is saved once and reused on any project.

## Architecture

```mermaid
flowchart LR
    subgraph RETAIL_DB
        B["BRONZE<br/>CUSTOMERS_RAW · ORDERS_RAW · ORDER_ITEMS_RAW"] --> S["SILVER<br/>CUSTOMERS · ORDERS · ORDER_ITEMS"] --> G["GOLD<br/>CUSTOMER_ORDER_SUMMARY<br/>DAILY_SALES_SUMMARY<br/>PRODUCT_SALES_PERFORMANCE (view)"]
    end
    SK[".snowflake/cortex/skills/<br/>data-dictionary/SKILL.md"] --> CO{{"Cortex Code (CoCo)"}}
    TPL["Data_Dictionary_Output_Template.md"] --> CO
    RETAIL_DB -->|metadata · SQL · samples| CO
    CO --> OUT["One .md per table<br/>+ database summary"]
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN`.
- Cortex Code (CoCo): in Snowsight, or the Cortex Code CLI pointed at this folder.

## Setup and run order

```bash
git clone https://github.com/deept-agl/CoCo_Custom_Skill_Data_Dictionary.git
cd CoCo_Custom_Skill_Data_Dictionary
```

| # | Step | What happens |
|---|---|---|
| 1 | `00_setup_dataset/00_infra.sql` | Creates `RETAIL_DB` with `BRONZE`, `SILVER`, `GOLD` and warehouse `CORTEX_DEMO_WH`. |
| 2 | `00_setup_dataset/01_bronze_layer.sql` | Raw customers, orders and order items, with messy, abbreviated column names. |
| 3 | `00_setup_dataset/02_silver_layer.sql` | Cleaned and typed Silver tables built from Bronze. |
| 4 | `00_setup_dataset/03_gold_layer.sql` | Two Gold summary tables and the `PRODUCT_SALES_PERFORMANCE` view. |
| 5 | Add the skill | The repo already has it in `.snowflake/cortex/skills/data-dictionary/SKILL.md`, where Cortex Code looks for project skills. For CoCo in Snowsight, create a skill from [`CoCo_instructions/dictionary_generator.md`](CoCo_instructions/dictionary_generator.md). |
| 6 | Ask CoCo | For example: *"Use the data-dictionary skill to document RETAIL_DB.SILVER.SILVER_ORDERS with the output template."* Or run it on the whole database. |
| 7 | Review | Compare with the sample outputs in `data_dictionary/` and `generated_retail_dictionary/`. |

**Sample prompt**

```text
Generate a complete enterprise-style data dictionary for the selected Snowflake table.
Use the provided data dictionary output template.
For each column, include: data type, business-friendly description, sample values,
transformation logic, source column or table, data quality notes, usage notes.
Explain abbreviations in simple business language.
```

No secrets or config: CoCo uses your Snowflake session.

## Expected output

One Markdown file per table or view, plus a database-level summary (`retail_db_data_dictionary.md`). Each file has a table overview, the layer and grain, upstream sources, and a column table with type, description, sample values, logic and notes. See [`data_dictionary/SILVER_ORDERS.md`](data_dictionary/SILVER_ORDERS.md) for a real example.

## Troubleshooting

| Problem | Fix |
|---|---|
| CoCo doesn't use the skill | Name it in the prompt ("use the data-dictionary skill") and check the skill file is in `.snowflake/cortex/skills/<name>/SKILL.md` with its `name:` front matter. |
| Descriptions are generic | Make sure CoCo can query the tables (warehouse running, role has `SELECT`), so it can read sample values and SQL. |
| Output format drifts | Point CoCo at `CoCo_instructions/Data_Dictionary_Output_Template.md` in the prompt. |

## Cleanup

Run `cleanup.sql`: drops the three schemas, `RETAIL_DB` and `CORTEX_DEMO_WH`.

## What you'll learn

- Writing and registering a Cortex Code custom skill
- Prompting for evidence-based documentation instead of guesses
- Documenting lineage across a medallion (Bronze/Silver/Gold) model
- Making AI output consistent with a template
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
