# Event-Driven Client Communication & Inventory Automation Pipeline

An automated, event-driven workflow built using **n8n**, **Groq LLM**, **Supabase**, and **Google Services** during my Software Engineering Internship at **Altaurux** under the mentorship of **Sir Umair**.

This system streamlines business operations by synchronizing inventory data from Google Sheets, generating AI-powered personalized responses using Groq LLM, dispatching client emails via Gmail, and logging all activity in Supabase.

---

## 🛠 Tech Stack & Tools
- **Workflow Automation:** n8n
- **LLM Engine:** Groq LLM (High-speed inference)
- **Database:** Supabase (PostgreSQL)
- **Integrations:** Google Sheets API, Gmail API, Custom Webhooks

---

## 📌 Workflow Architecture

1. **Trigger Phase:** - Captures incoming webhooks or Google Sheet updates whenever new client queries or inventory logs are registered.
2. **AI Processing Phase:**
   - Routes the prompt to **Groq LLM** for immediate contextual understanding and draft generation.
3. **Outreach & Sync Phase:**
   - Sends the finalized message via the **Gmail Node**.
   - Updates the client communication log and inventory status in **Supabase**.

---

## 🚀 How to Import and Use

1. Clone or download the repository containing the `workflow.json` file.
2. Open your local or hosted **n8n** instance.
3. Select **Workflows** -> **Import from File** and upload `workflow.json`.
4. Configure your credentials in n8n for:
   - **Groq API**
   - **Supabase Service Role / API Key**
   - **Google Sheets & Gmail OAuth2**
5. Activate the workflow and test with a Webhook payload or Google Sheet edit.
