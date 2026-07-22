# 🚚 AI Bill of Lading (BOL) & POD Reconciliation Engine

An automated, production-ready n8n workflow designed for logistics providers, freight brokerages, and carriers. This system automatically ingests incoming delivery documents via email, extracts structured load data using Google Gemini Vision, enforces pre- and post-AI validation guardrails, and logs clean records to Google Sheets while dispatching real-time exception alerts.

---

## 🛠 Tech Stack & Tools
* **Orchestration:** [n8n](https://n8n.io/)
* **AI Model:** Google Gemini (Vision & Extraction)
* **Ingestion Source:** Gmail API
* **Database / Logging:** Google Sheets
* **Notifications:** Slack & Gmail

---

## ⚡ Key Features

1. **Automated Document Ingestion**  
   Monitors incoming email dispatch feeds for attached Bills of Lading (BOLs) and Proofs of Delivery (PODs).

2. **Pre-AI Validation Guardrail**  
   Filters out invalid payload structures or empty attachments *before* sending data to the LLM, reducing unnecessary API costs.

3. **Intelligent Data Extraction**  
   Leverages Google Gemini to extract critical load details from unstructured PDFs/images:
   * **BOL / Load Number**
   * **Delivery Dates & Timestamps**
   * **Shipper & Receiver Details**
   * **OS&D Flags** (Over, Short, and Damaged cargo notes)

4. **Post-AI Quality Control Guardrail**  
   Validates the AI output to ensure required fields are present and checks for flagged exceptions (e.g., cargo damage).

5. **Automated Logging & Exception Routing**  
   * **Clean Loads:** Auto-flattened and appended directly to the Google Sheet.
   * **Flagged Loads:** Instantly routes exception details to Slack and email channels for human review.

---

## 📂 Repository Structure

```text
├── workflow.json      # Main n8n workflow JSON file
└── README.md          # Project documentation<img width="1680" height="924" alt="Screenshot 2026-07-22 at 10 14 59 AM" src="https://github.com/user-attachments/assets/dbb9c2ca-7fe2-4ae1-a972-1341f0ff578a" />
