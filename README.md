# Automated Customer Health Triage Workflow (n8n + HubSpot + Groq + Slack + Pipedream)

An automated, closed-loop Customer Success workflow built in **n8n** that pulls customer records from **HubSpot**, filters on **MAU % utilization** (`mau_percentage` mapped to `mau_utilization`), evaluates churn propensity using **Groq LLM**, routes alerts to **Slack**, streams structured risk events via `POST` to **Pipedream**, and writes the assigned `risk_tier` directly back into **HubSpot**.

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
> *What separates a production revenue system from a demo is **commercial judgment, lean architecture, and closed-loop execution**:*
> 1. **Signal-Focused & Token-Efficient:** Instead of dumping noisy CRM payloads into an LLM, the workflow isolates **MAU % utilization** (`mau_percentage` → `mau_utilization`) as the primary behavioral leading indicator—keeping Groq inference fast, deterministic, and low-cost.
> 2. **True CRM Write-Back:** Updates the custom `risk_tier` property directly inside HubSpot via `PATCH` API so leadership dashboards and native HubSpot reports stay clean and accurate, while delivering AI-generated `next_steps` directly in Slack where reps take action.
> 3. **Extensible Event Streaming (Pipedream):** Sends a structured `POST` payload to a Pipedream webhook so downstream systems can log historical health trends, spin up CS tasks, or feed executive digests without bloating the core n8n triage engine.
> 4. **Built for Production Scale:** Engineered with batch looping (`Loop Over Items`), rate-limit pacing (`Wait`), structured JSON parsing, and deterministic routing (`Switch`) to process hundreds of live customer accounts reliably.

---

## 🏗️ Workflow Architecture (4-Stage Closed Loop)

![Workflow Architecture Diagram](./assets/workflow-canvas.png)
*(Note: Replace with your canvas screenshot path once uploaded)*

1. **Schedule Trigger & Contact Ingestion (HubSpot):**
   * Fires on a recurring schedule (`Schedule Trigger`) and executes **Get Many Contacts** from HubSpot.
2. **MAU Utilization Filtering (`mau_percentage` → `mau_utilization`):**
   * Uses a **Filter** node to isolate eligible contacts with valid usage telemetry, mapping HubSpot's `mau_percentage` property to `mau_utilization` for downstream evaluation.
3. **Batch Processing & AI Risk Classification (`Loop Over Items` + `Groq`):**
   * Iterates through filtered contacts in controlled batches using **Loop Over Items** and a **Wait** node to respect API rate limits.
   * Passes `mau_utilization` into a **Basic LLM Chain** powered by **Groq** with structured JSON output enforcement.
   * Classifies every account into one of three deterministic tiers (`churn_risk`, `watch`, or `healthy`) and generates tailored, actionable `next_steps` for the account owner.
4. **Deterministic Routing, Multi-Channel Action & HubSpot Write-Back:**
   * A **Switch** node routes each record based on its assigned `risk_tier`.
   * **Slack Alerts:** Delivers real-time notifications to Customer Success Managers containing the account's `mau_utilization`, risk tier, and AI-generated `next_steps` for immediate rep intervention.
   * **Pipedream Webhook (`POST`):** Streams the evaluated JSON event (`contactId`, `mau_utilization`, `risk_tier`, `next_steps`) to Pipedream for historical audit logging (e.g., Google Sheets/Airtable/SQL), downstream task creation (Asana/Jira), or weekly executive rollups.
   * **HubSpot Write-Back (`PATCH` API):** Updates the contact's `risk_tier` property directly in HubSpot using their numeric Contact ID, keeping CRM reporting accurate without cluttering contact records with long text blocks.
   * **Batch Audit:** Logs execution completion on the loop's `done` branch.

---

## 🛠️ Tech Stack

* **Orchestration:** n8n (Self-hosted or Cloud)
* **CRM / System of Record:** HubSpot CRM (Contacts / Custom Properties & REST API)
* **AI Inference:** Groq Cloud API (Fast, low-latency LLM classification)
* **Alerting & Collaboration:** Slack (Incoming Webhooks / Slack Node)
* **Downstream Event Routing & Logging:** Pipedream (HTTP Webhook Trigger)

---

## 📋 Prerequisites & HubSpot Property Setup

Before importing the workflow, ensure your HubSpot instance includes the following custom contact properties:

| Property Label | HubSpot Internal Name | Workflow Mapping | Field Type | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **MAU Percentage** | `mau_percentage` | `mau_utilization` | Number | Input telemetry used to filter and score churn propensity |
| **Risk Tier** *(Output)* | `risk_tier` | `risk_tier` | Dropdown / Text | Written back by n8n (`churn_risk`, `watch`, `healthy`) |

---

## 🚀 Quick Start Setup

### 1. Clone the Repository
```bash
git clone https://github.com<your-github-username>/customer_health_triage_workflow.git
cd customer_health_triage_workflow
```

### 2. Import the Workflow into n8n
1. Open your n8n instance and click **Add Workflow**.
2. Click the **`...` menu** in the top right → **Import from File**.
3. Select `customer-health-triage.json` from this repository.

### 3. Configure Credentials & Webhooks
Update the placeholder credentials and URLs in the following nodes:
* **HubSpot Nodes (Get Many Contacts & HTTP Request PATCH):** Add your HubSpot Private App Access Token (requires `crm.objects.contacts.read` and `crm.objects.contacts.write` scopes).
* **Groq Chat Model Node:** Add your Groq API Key.
* **Slack Node:** Connect your Slack workspace and select your `#cs-churn-alerts` channel.
* **Pipedream HTTP Request Node (`POST`):** Paste your Pipedream HTTP/Webhook trigger URL to receive structured JSON triage events.

### 4. Test With Sample Data
Use the included `sample-data/mock-hubspot-accounts.csv` (or JSON) to run a test execution before activating the `Schedule Trigger` on your live HubSpot database.

---

## 📂 Repository Structure

```text
├── workflow/
│   └── customer-health-triage.json  # Sanitized, import-ready n8n workflow
├── sample-data/
│   └── customers_2026_december.csv    # Anonymized test records across all 3 risk tiers
├── assets/
│   ├── ERD mau_utilization_workflow.png          # Full n8n architecture screenshot
│   └── hubspot-erd.png              # Data schema & HubSpot property mapping
└── README.md
```

---

## 🎥 Video Walkthrough

* **Watch the 45 second Loom Walkthrough** *(Add your Loom link here once recorded)* — Covers the Customer Success business case, live execution across `churn_risk` / `watch` / `healthy` accounts, Slack next-step alerts, Pipedream event streaming, and the resulting HubSpot CRM `risk_tier` updates.

---

## 👤 About the Author

Built by **Dave Theriault** — B2B Revenue & Customer Success leader specializing in bridging post-sale customer retention strategy with practical, low-cost AI automation.

* **Connect on LinkedIn:** [https://www.linkedin.com/in/dave-theriault-7132bb444/]
