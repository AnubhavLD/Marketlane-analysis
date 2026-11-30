# MarketLane - Feature dictionary

All windows are calendar-month look-backs from `cutoff_ts` (00:00 on the 1st of the prediction month, Asia/Kolkata). Event rule: `event_ts < cutoff_ts`. `used_in_final_model` shows which features survived the Section 10 decision table.

| feature_name | family | definition_formula | lookback_window | availability_timestamp_column | missing_no_history_handling | section10_decision | used_in_final_model |
|---|---|---|---|---|---|---|---|
| orders_delivered_prev_1m | Purchase history | count of orders with final status DELIVERED | placed in previous 1 calendar month | placed_at < cutoff AND status_updated_at < cutoff | 0 (no known purchase) | REJECT | no |
| orders_delivered_prev_3m | Purchase history | same, previous 3 months | previous 3 months | placed_at < cutoff AND status_updated_at < cutoff | 0 | REJECT | no |
| orders_delivered_prev_6m | Purchase history | same, previous 6 months | previous 6 months | placed_at < cutoff AND status_updated_at < cutoff | 0 | KEEP | yes |
| sales_inr_prev_6m | Purchase history | sum of order_items.line_total_inr (merchandise, excl. shipping) over those orders | previous 6 months | placed_at < cutoff AND status_updated_at < cutoff | 0.0 | REJECT | no |
| avg_basket_value_prev_6m | Purchase history | sales_inr_prev_6m / orders_delivered_prev_6m | previous 6 months | same as above | NaN when no delivered order in window; in the model: train-median fill + missing flag (orders_delivered_prev_6m == 0) | REJECT | no |
| days_since_last_known_purchase | Purchase history | whole days from placed_at of last known DELIVERED order to cutoff_ts | all history in the file (starts 2024-01-01) | placed_at < cutoff AND status_updated_at < cutoff | NaN when none; paired with has_prior_purchase = 0; model: train-median fill + flag (never 0, which would mean "bought today") | KEEP | yes |
| has_prior_purchase | Purchase history | 1 if any known DELIVERED order exists before cutoff else 0 | all history | same as above | always defined (0/1) | KEEP | yes |
| distinct_categories_prev_6m | Purchase history | number of distinct product categories across those orders (order_items -> products) | previous 6 months | same as above | 0 | REJECT | no |
| prior_cancel_or_return_cnt_6m | Purchase history | count of CANCELLED or RETURNED orders whose status is already recorded | orders placed in previous 6 months | placed_at < cutoff AND status_updated_at < cutoff | 0 | REJECT | no |
| late_deliveries_prev_3m | Fulfilment experience | count of deliveries with days_late > 0 | delivered in previous 3 months | delivered_at < cutoff | 0 | KEEP | yes |
| late_delivery_rate_prev_6m | Fulfilment experience | late deliveries / all known deliveries | delivered in previous 6 months | delivered_at < cutoff | NaN if no known delivery; if used: fill 0 (no evidence of lateness) + missing flag | REJECT | no |
| avg_days_late_prev_6m | Fulfilment experience | mean days_late over known deliveries | delivered in previous 6 months | delivered_at < cutoff | NaN if no known delivery; same handling | REJECT | no |
| tickets_opened_prev_3m | Support & feedback | count of tickets opened | opened in previous 3 months | opened_at < cutoff | 0 | KEEP | yes |
| unresolved_tickets_at_cutoff | Support & feedback | tickets with opened_at < cutoff AND (resolved_at null OR resolved_at >= cutoff) | any age | opened_at < cutoff; resolution judged by resolved_at < cutoff (NOT resolution_status) | 0 | KEEP (hypothesis test) | yes |
| avg_rating_prev_6m | Support & feedback | mean rating_1_to_5 | submitted in previous 6 months | submitted_at < cutoff | NaN if none; has_prior_rating = 0; model: train-median fill + flag (never 0, not a valid rating) | REJECT | no |
| has_prior_rating | Support & feedback | 1 if at least one rating submitted in previous 6 months else 0 | previous 6 months | submitted_at < cutoff | always defined (0/1) | REJECT | no |
| low_rating_cnt_prev_6m | Support & feedback | count of ratings <= 2 | submitted in previous 6 months | submitted_at < cutoff | 0 | REJECT | no |
| sessions_prev_1m | App engagement | count of de-duplicated sessions (session_id unique) | started in previous 1 month | started_at < cutoff on app_sessions_clean | 0 | KEEP | yes |
| sessions_prev_3m | App engagement | same, previous 3 months | previous 3 months | started_at < cutoff on app_sessions_clean | 0 | REJECT | no |
| add_to_cart_prev_1m | App engagement | sum of add_to_cart_events over de-duplicated sessions | previous 1 month | started_at < cutoff on app_sessions_clean | 0 | REJECT | no |
| outreach_contacts_prev_3m | Outreach (selection marker) | count of prior outreach attempts | contacted in previous 3 months | contacted_at < cutoff | 0 | REJECT | no |
| tenure_days_at_cutoff | Customer tenure | (cutoff_ts - registered_at) in whole days | static | registered_at < cutoff by eligibility | always defined (>= 1) | KEEP (control) | yes |