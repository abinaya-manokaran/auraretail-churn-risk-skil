---
name: regional-churn-risk-analyzer
description: Analyzes customer churn, net revenue, order volume, and support ticket counts across regions in BigQuery (auraretail_ds) to highlight high-value and at-risk segments.
---

# Regional Churn Risk Analyzer Skill

## Overview
This skill extends the AuraRetail Agentic Data Science workflow on Google Cloud BigQuery by joining `customers`, `orders`, and `support_tickets` on `customer_id` and aggregating results by `region` and `churned` status.

## When to Use
- Evaluating regional net revenue alongside customer churn (`churned = 0` vs `churned = 1`).
- Comparing order volume and support ticket counts across regions such as `APAC`, `Europe`, and `LATAM`.

## BigQuery SQL Workflow
Run the following query in BigQuery Studio or BigQuery Data Canvas:

```sql
SELECT
  c.region,
  c.churned,
  COUNT(DISTINCT c.customer_id) AS customer_count,
  ROUND(SUM(o.net_amount_usd), 2) AS total_net_revenue,
  COUNT(DISTINCT o.order_id) AS order_count,
  COUNT(DISTINCT t.ticket_id) AS support_ticket_count
FROM `my-gcp-project-516316.auraretail_ds.customers` AS c
LEFT JOIN `my-gcp-project-516316.auraretail_ds.orders` AS o
  ON c.customer_id = o.customer_id
LEFT JOIN `my-gcp-project-516316.auraretail_ds.support_tickets` AS t
  ON c.customer_id = t.customer_id
GROUP BY c.region, c.churned
ORDER BY c.region, c.churned;
```

## Expected Output
- Regional summary of active and churned customers (`customer_count`), net order revenue (`total_net_revenue`), order volume (`order_count`), and support ticket volume (`support_ticket_count`).
