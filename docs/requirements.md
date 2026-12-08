# Blinkit Delivery SLA Diagnostic — Requirements

## Stakeholder grid
| Stakeholder | Interest | Influence | Quadrant | Action |
|---|---|---|---|---|
| Regional operations director | Cares a lot | Can approve/block | Manage Closely | Own KPI and weekly intervention decision |
| Dark-store managers | Cares a lot | Can change local operations | Manage Closely | Validate and execute cluster-hour actions |
| Rider-fleet lead | Cares a lot | Can change rider allocation | Manage Closely | Assess targeted rider shifts |
| Finance partner | Cares less | Can approve budget | Keep Satisfied | Cost intervention options |
| Data/analytics lead | Cares a lot | Can change data definitions | Manage Closely | Maintain canonical data and metric calculation |
| Category operations lead | Cares a lot | Can change category processes | Manage Closely | Review produce/category pattern |
| Customer support lead | Cares less | Cannot change this analysis | Monitor | Share complaint themes if available |
| Promotions/CRM lead | Cares a lot | Can change promotion exposure | Keep Informed | Receive hotspot findings before promotion decisions |

**Official-number owners:** The regional operations director owns the operational compliance target; data/analytics owns the canonical `orders` data and calculation implementation; dark-store operations owns store-level operating records.

## Questions and playback
| Poor question | Open, problem-focused rewrite | Why original is poor |
|---|---|---|
| “Do you want a bar chart or a line chart?” | “Which comparisons or time changes would help you decide where to intervene?” | Prescribes a visual before understanding the decision. |
| “Should it be real-time?” | “How quickly must you see deterioration to take effective action?” | Assumes a solution instead of eliciting decision cadence. |
| “Do you need every late order listed?” | “At what detail level can you identify and act on recurring SLA failures?” | Assumes row-level detail is useful and ignores the cluster-hour decision. |

**Playback:** You asked for a real-time list of every late order. The actual decision is whether to add riders or staff to a particular dark-store cluster in particular hours, or hold back promotions there. A weekly view by cluster and hour band is actionable; daily action and live order surveillance are outside the stated review cadence. I will build a reproducible weekly segmented diagnostic and decision report.

## Ask → Need → Build
| Ask | Need | Build |
|---|---|---|
| Real-time dashboard | Find weak cluster-hour combinations in time for weekly review | Weekly compliance by cluster and hour band |
| Every late order | Identify recurring operational hotspots | Ranked cell view and focus-cell distributions |
| One city-wide figure | Compare clusters and categories consistently | City, cluster, band, category and daily cuts |

**Need statement:** The regional operations director needs to identify and prioritize cluster-hour interventions weekly so that at least 80% of delivered orders meet the 10-minute promise in every cluster and hour band.

## KPI definition
| Field | Definition |
|---|---|
| Name | Sub-10-Minute Compliance |
| Definition | Share of delivered orders completed in 10 minutes or less |
| Question answered | What proportion of delivered orders met the 10-minute promise? |
| Formula | `SUM(within_sla) * 100.0 / COUNT(delivery_minutes)`; `within_sla=1` iff `delivery_minutes <= 10`; delivered orders only; cancelled orders excluded |
| Counted on | Delivered orders with non-NULL delivery time |
| Date used | `order_date` |
| Cut by | City, cluster, hour band, product category and date |
| Target | At least 80% in every cluster and every hour band |
| Deadline | End of the next quarter |
| Starting point | **79.01%** overall |
| Owner | Regional operations director |
| Source | `orders` table in `blinkit_sla.db` |

**Boundary note:** Exactly 10 minutes is on time. The inclusive `<=10` rule yields **79.01%**, while a strict `<10` rule yields **57.75%**. The 21.26-point difference could materially change the intervention decision, so the boundary must be explicit.

## Decision log
| Date | Decision | Roles agreeing | Why it matters |
|---|---|---|---|
| 2026-12-08 | Use `delivery_minutes <= 10`; exclude cancelled orders | Regional operations director, data/analytics lead | Makes the KPI reproducible and avoids boundary ambiguity |
| 2026-12-08 | Use weekly review and cluster × hour-band action grain | Regional operations director, store managers, rider-fleet lead | Matches decision cadence and resource-allocation question |

## Out of scope
- Real-time refresh/late-order alerting: the director cannot act daily; weekly review is sufficient.
- Individual rider attribution: rider identifiers and shifts are not included.
- Causal diagnosis of traffic, staffing or picking delays: the simulated data contain outcomes, not causal measures.
