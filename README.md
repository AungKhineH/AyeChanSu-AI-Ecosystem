<p align="center">
  <img src="logo.png" alt="AyeChanSu AI Ecosystem Logo" width="180">
</p>

# 🛡️ AyeChanSu AI Ecosystem

**AyeChanSu** is a localized, multi-agent AI consulting framework built with **Streamlit** and powered by **Ollama**. It features a unique **Consensus Mode** where multiple specialized AI agents deliberate on a single problem to provide a unified, 360-degree strategic recommendation.

---

## 🌟 Key Features

* **Dual Operation Modes:**
  * **Single Agent:** Consult with a specific expert (e.g., Strategy Partner or Senior PM) for targeted advice.
  * **Consensus Mode (Multi-Agent):** Triggers a collaborative session where all 5 agents analyze the query, followed by a "Lead Orchestrator" synthesis for a master recommendation.
* **Real-Time Intelligence:** Integrated with DuckDuckGo Search to provide up-to-date market data and global context.
* **Local & Private:** Runs entirely on your local machine using **Llama 3** via Ollama—ensuring complete data sovereignty.
* **Automated Reporting:** Generates professional `.docx` consulting reports based on the individual or consensus analysis for immediate download.
* **Live Progress Tracking:** Visual status updates and progress bars to monitor agent deliberations in real-time.

---

## 🤖 Meet the Consulting Agents

| Agent | Expertise |
| :--- | :--- |
| **Strategy Partner** | High-level business planning and competitive analysis. |
| **Senior Project Manager** | Workflow optimization, risk assessment, and technical roadmaps. |
| **Trend Analyst** | Real-time market sentiment and emerging technology tracking. |
| **Prosperity Engineer** | Financial modeling and wealth-building strategies. |
| **Scholarship Scout** | Global educational opportunities and admission guidance. |

---

## 🛠️ Tech Stack

* **Language:** Python 3.9+
* **Web Framework:** [Streamlit](https://streamlit.io/)
* **Inference Engine:** [Ollama](https://ollama.com/) (Model: Llama 3)
* **Search Integration:** DuckDuckGo Search API
* **Document Generation:** `python-docx`

---

## 🚀 Getting Started

### 1. Prerequisites

Ensure you have **Ollama** installed on your system, then pull the Llama 3 model:

```bash
ollama pull llama3
```

### 2. Installation

Clone this repository and install the required Python packages:

```bash
# Clone the repository
git clone [https://github.com/AungKhineH/AyeChanSu-AI-Ecosystem.git](https://github.com/AungKhineH/AyeChanSu-AI-Ecosystem.git)
cd AyeChanSu-AI-Ecosystem

# Install dependencies
pip install -r requirements.txt
```

### 3. Running the Application

Start the Streamlit interface:

```bash
streamlit run app.py
```

---

## 📂 Project Structure

* `app.py`: The main application script containing the UI logic and agent configurations.
* `requirements.txt`: List of necessary Python libraries.
* `logo.png`: Project branding logo displayed in the UI and generated reports.
* `README.md`: Project documentation and setup guide.

---

## ⚡ Performance Note

> AyeChanSu runs entirely on your local hardware. **Consensus Mode** initiates 6 consecutive LLM inferences (5 Agents + 1 Orchestrator).
>
> * **Expected Time:** 30–90 seconds depending on your GPU/CPU.
> * **Hardware Recommendation:** 16GB+ RAM and an NVIDIA GPU with 8GB+ VRAM is recommended for the best experience with Llama 3.

---

## 📄 License

This project is open-source and available under the **MIT License**.

## ✨ Acknowledgments

Developed as part of the **AyeChanSu Intelligence** initiative to democratize access to high-level AI consulting tools.
