# 🤖 AI Lead Hunter Agent (n8n + Supabase)

An autonomous AI agent that searches the web, scrapes founder information, and populates a database with qualified leads.

## 🌟 Features
- **Self-Correcting Search:** Uses SerpAPI to find the most relevant company websites.
- **SSL-Resistant Scraping:** Custom HTTP Request tool configured to bypass SSL certificate issues during web scraping.
- **Relational Database Integration:** Direct connection to Supabase for structured data storage.
- **Optimized LLM Logic:** Uses "From AI" parameter mapping to minimize token bloat and stay within Groq's TPM limits.

## 🏗️ Architecture
1. **Trigger:** User sends a query via n8n Chat.
2. **Reasoning:** AI Agent (Llama 3.3 70B) creates a search plan.
3. **Execution:** Agent searches via **SerpAPI**, scrapes via **HTTP Request**, and saves via **Supabase**.
4. **Completion:** Results are confirmed back to the user in the chat.

## 🚀 Setup & Environment Variables
To run this workflow, you need to configure the following in your n8n instance:

| Variable | Description |
| :--- | :--- |
| `SERPAPI_API_KEY` | For Google search capabilities. |
| `GROQ_API_KEY` | To power the Llama 3.3 reasoning model. |
| `SUPABASE_URL` | Your Project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Your Service Role Secret for DB access. |

## 📊 Database Schema
Run this in your Supabase SQL Editor to prepare the table:
```sql
CREATE TABLE leads (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at timestamptz DEFAULT now(),
  company_name text,
  founder_name text,
  website_url text UNIQUE,
  lead_summary text
);
