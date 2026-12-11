# Junior Data Analyst Interview Preparation — Nokukhanya Ntombela

---

## Part 1: Five Technical Data Analyst Interview Answers

### 1. How do you ensure data quality before starting an analysis?
I treat data cleaning as a repeatable, auditable pipeline rather than ad-hoc edits. First, I inspect raw records for missing values, invalid dates, negative or zero quantities, and text inconsistencies such as extra whitespace or mixed casing on identifiers like `customer_id` and `order_id`. I run deduplication **after** standardising key formatting so near-duplicate entries are caught reliably. For missing numeric fields such as `unit_price`, I impute using category medians rather than a global mean so skewed categories do not pull totals off course, cap extreme upper outliers where appropriate, and log row counts before and after each cleaning rule so every adjustment is traceable.

### 2. What is the difference between `WHERE` and `HAVING` in SQL, and when do you use window functions?
`WHERE` filters individual rows **before** grouping or aggregation takes place—for example, excluding cancelled or returned transactions before calculating totals. `HAVING` filters grouped aggregates **after** `GROUP BY`—for example, filtering product categories or regions that pass a revenue or volume threshold.

I use **window functions** (`OVER (...)`) when I need running totals, rankings, or period-over-period comparisons while keeping each row intact rather than collapsing everything into a single summary line. For example, using `SUM(...) OVER (ORDER BY ...)` lets you track cumulative progression alongside period-by-period changes.

### 3. How does RFM segmentation work, and how do you use it to drive business action?
RFM groups customers based on three behavioural dimensions from valid transactions:
* **Recency (R):** How recently a customer purchased (more recent activity scores higher).
* **Frequency (F):** How frequently they purchase over the period.
* **Monetary (M):** How much total value they generate.

Scoring customers across R, F, and M turns raw order history into practical tiers. Instead of treating every customer identically, a business can reward high-value repeat buyers, run targeted win-back outreach for previously strong customers whose recency has dropped, and encourage one-time buyers toward a second purchase.

### 4. Why use a non-parametric test like Kruskal-Wallis instead of ANOVA for skewed data?
Standard one-way ANOVA assumes roughly normal distributions and similar variances across groups. Financial, transaction, and spend datasets are frequently right-skewed—most records sit at modest levels while high-value transactions stretch the upper tail. The **Kruskal-Wallis H-test** compares rank distributions across multiple independent groups without requiring normality, giving a more dependable test result when group distributions are skewed.

### 5. How do you communicate analytical findings to non-technical stakeholders?
I lead with business impact and clarity rather than raw technical jargon. I start with a concise executive summary highlighting headline metrics, data-quality checks, and concrete next steps, supported by clear charts and structured summary tables that stakeholders can verify easily. Every technical metric or segment is tied directly to a decision—such as where to focus retention effort, investigate anomalies, or allocate operational capacity.

---

## Part 2: Two Behavioral STAR Stories

### STAR Story 1: Addressing Customer Scam Concerns with an Official Document
* **Situation:** While working in the Refunds and Finance team at FlySafair, passengers receiving refund-related forms to submit banking details sometimes doubted whether the communication was genuine because the document lacked official branding and clear verification cues.
* **Task:** Reduce passenger hesitation and avoid back-and-forth delays by making the banking details form clearly identifiable as an official FlySafair document.
* **Action:** I proposed introducing an official branded document containing proper company branding and layout cues so passengers could immediately recognise it as legitimate when submitting sensitive banking details.
* **Result:** Passengers no longer had reason to feel they were being scammed when completing the form, helping refund requests move through verification more smoothly.

### STAR Story 2: Handling Booking Exceptions Caused by System Debit Errors
* **Situation:** In daily refunds and exceptions work at FlySafair, system debit errors could leave a passenger's booking showing as cancelled even after payment had been debited, creating a risk of travel disruption if not caught.
* **Task:** Review exceptions accurately, confirm payment and booking status, and reinstate valid bookings caused by system errors so passengers could fly as planned.
* **Action:** Using tools including Radixx, FlowCentric, Zendesk, and Microsoft Excel, I checked exception items against payment records, verified system-side debit/cancellation errors, and reinstated affected bookings while maintaining clear records across workflows.
* **Result:** Passengers affected by system debit errors had their bookings reinstated properly so they could travel without unnecessary disruption.
