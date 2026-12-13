# AuraRetail Churn & Revenue Risk Extension

An extension built on top of the **AuraRetail Agentic Data Science** workflow using **Google Cloud BigQuery Studio**, **BigQuery Data Canvas**, and a custom agent skill.

## Extension & Use Case
- **Cross-Table Analytics:** Combines `customers`, `orders`, and `support_tickets` on `customer_id` in the `auraretail_ds` dataset to analyze customer counts, net order revenue (`net_amount_usd`), order counts, and support ticket volume across `region` and `churned` status.
- **Reusable Agent Skill:** Packaged the analysis workflow as a skill at `skills/regional_churn_risk/SKILL.md`.

## Repository Structure
- `skills/regional_churn_risk/SKILL.md` — Skill metadata, use cases, and BigQuery SQL workflow.
- `README.md` — Extension overview and setup instructions.

## How to Run
1. Open **Google Cloud Console → BigQuery Studio** (`my-gcp-project-516316`).
2. Verify the `auraretail_ds` dataset contains `customers`, `orders`, and `support_tickets`.
3. Execute the query in `skills/regional_churn_risk/SKILL.md` via SQL editor or Data Canvas.
