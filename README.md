# Automated Customer Success & Churn Risk Engine (n8n + HubSpot + Groq)

An automated, closed-loop Customer Success workflow built in **n8n** that ingests live customer utilization data from **HubSpot**, evaluates churn propensity using **Groq LLM**, delivers tailored next steps to Customer Success Managers in **Slack**, and writes the assigned `risk_tier` directly back into **HubSpot**.

---

## 🎯 The Business Problem: The Mid-Market Retention Gap

According to **TSIA’s 2026 State of Customer Success** and **ChurnZero’s 2026 Customer Revenue Leadership Study**, CS and revenue teams are under intense pressure to protect Net Revenue Retention (NRR) with leaner headcounts. Yet:
* **78% of organizations** still struggle with disconnected customer data across touchpoints *(Shopify / CCW Digital, 2026)*.
* **40% of teams** still rely on manual spreadsheets or calendar reminders to track contract renewals *(BetterCloud / Contracko, 2026)*.
* Enterprise Customer Success Platforms (like ChurnZero or Gainsight) typically carry a **\$60K–\$100K+ Year-1 cost** and require weeks of dedicated CS Ops implementation—putting them out of reach for most SMB and mid-market teams.

As a result, post-sale teams operate **reactively**, discovering drops in product adoption 30 days before renewal when it is already too late to save the account.

### 💡 Why This Workflow Is Different From Generic Templates
> *Could any automation builder wire HubSpot to an LLM? Sure—and plenty of tutorial templates stop at a generic Slack ping.*
>
> *What separates a production revenue system from a demo is **commercial judgment and closed-loop execution**:*
> 1. **Revenue-First Signal Weighting:** Evaluates **MAU % utilization** alongside **baseline ARR**, **health score**, **Time to First Value (TTFV)**, and **renewal proximity**—not generic email sentiment.
> 2. **True CRM Write-Back:** Updates the custom `risk_tier` property directly inside HubSpot via `PATCH` API so leadership dashboards and native HubSpot reports stay clean and accurate, while delivering AI-generated `next_steps` directly in Slack where reps take action.
> 3. **Built for Production Scale:** Engineered with batch looping, rate-limit pacing, structured JSON parsing, and deterministic routing to process hundreds of live customer accounts reliably—delivering enterprise-grade retention visibility on top of an existing SMB/mid-market stack.

---

## 🏗️ Workflow Architecture (4-Stage Closed Loop)

![Workflow Architecture Diagram](./assets/workflow-canvas.png)
*(Note: Replace with your canvas screenshot path once uploaded)*

1. **Data Ingestion & Filtering (HubSpot):**
   * Triggered on a recurring schedule to pull active customer contacts/accounts from HubSpot.
   * Filters for active accounts and extracts key telemetry properties: `unique_id`, `firstname`, `lastname`, `segment`, `product`, `baseline_arr____`, `mau____utilization_`, `active_users`, `health_score__1_10_`, `ttfv`, and `renewal_date`.
2. **Batch Processing & AI Risk Classification (n8n Loop + Groq):**
   * Iterates through accounts in controlled batches using **Loop Over Items** and a **Wait** node to respect API rate limits.
   * Passes customer telemetry into a **Basic LLM Chain** powered by **Groq** with structured JSON output enforcement.
   * Classifies every account into one of three deterministic tiers: `churn_risk`, `watch`, or `healthy`, and generates tailored, actionable `next_steps` for the account owner.
3. **Deterministic Routing & Real-Time Alerts (Switch + Slack):**
   * Routes accounts based on their assigned `risk_tier`.
   * Sends immediate, formatted alerts to **Slack** for `churn_risk` (and/or `watch`) accounts containing ARR at risk, current MAU % utilization, renewal date, and the AI-generated `next_steps` playbook for immediate rep intervention.
4. **Closed-Loop CRM Write-Back & Audit (HubSpot PATCH API):**
   * Executes an authenticated `PATCH` request back to HubSpot using the record's numeric Contact/Object ID.
   * Writes the updated `risk_tier` directly onto the HubSpot record, keeping CRM properties structured for native HubSpot reporting (*e.g., ARR at Risk by Owner*) and automated renewal workflows.
   * Logs batch execution completion on the loop's `done` branch for audit visibility.

---

## 🛠️ Tech Stack

* **Orchestration:** n8n (Self-hosted or Cloud)
* **CRM / System of Record:** HubSpot CRM (Contacts / Custom Properties & REST API)
* **AI Inference:** Groq Cloud API (Fast, low-latency LLM classification)
* **Alerting & Collaboration:** Slack (Incoming Webhooks / Slack Node)

---

## 📋 Prerequisites & HubSpot Property Setup

Before importing the workflow, ensure your HubSpot instance includes the following custom properties (internal names shown):

| Property Label | Internal Name | Field Type | Purpose |
| :--- | :--- | :--- | :--- |
| **MAU % Utilization** | `mau____utilization_` | Number | Active users vs. licensed seats |
| **Baseline ARR** | `baseline_arr____` | Number | Annual recurring revenue at stake |
| **Health Score (1-10)** | `health_score__1_10_` | Number | Quantitative account health baseline |
| **Time to First Value** | `ttfv` | Number | Onboarding velocity metric |
| **Renewal Date** | `renewal_date` | Date | Upcoming contract renewal window |
| **Risk Tier** *(Output)* | `risk_tier` | Dropdown / Text | Written back by n8n (`churn_risk`, `watch`, `healthy`) |

---

## 🚀 Quick Start Setup

### 1. Clone the Repository
```bash
git clone https://github.com
cd n8n-cs-churn-risk-engine
```

### 2. Import the Workflow into n8n
1. Open your n8n instance and click **Add Workflow**.
2. Click the **`...` menu** in the top right → **Import from File**.
3. Select `workflow/cs-mau-risk-engine.json` from this repository.

### 3. Configure Credentials
Update the placeholder credentials in the following nodes:
* **HubSpot Nodes (Read & HTTP Request PATCH):** Add your HubSpot Private App Access Token (requires `crm.objects.contacts.read` and `crm.objects.contacts.write` scopes).
* **Groq Chat Model Node:** Add your Groq API Key.
* **Slack Node:** Connect your Slack workspace and select your `#cs-churn-alerts` channel.

### 4. Test With Sample Data
Use the included `sample-data/mock-hubspot-accounts.csv` (or JSON) to run a test execution before activating the scheduled trigger on your live HubSpot database.

---

## 📂 Repository Structure

```text
├── workflow/
│   └── cs-mau-risk-engine.json      # Sanitized, import-ready n8n workflow
├── sample-data/
│   └── mock-hubspot-accounts.csv    # Anonymized test records across all 3 risk tiers
├── assets/
│   ├── workflow-canvas.png          # Full n8n architecture screenshot
│   └── hubspot-erd.png              # Data schema & HubSpot property mapping
└── README.md
```

---

## 🎥 Video Walkthrough

* **Watch the 4-Minute Loom Walkthrough** *(Add your Loom link here once recorded)* — Covers the Customer Success business case, live execution across `churn_risk` / `watch` / `healthy` accounts, Slack next-step alerts, and the resulting HubSpot CRM risk tier updates.

---

## 👤 About the Author

Built by **David Theriault** — B2B Revenue & Customer Success leader specializing in bridging post-sale customer retention strategy with practical, low-cost AI automation.

* **Connect on LinkedIn:** [Add Your LinkedIn URL]
