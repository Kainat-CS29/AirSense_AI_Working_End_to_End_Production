# 🌿 AirSense AI

### Intelligent Air Quality & Weather Health Advisor

\<p align="center">
&#x20; \<b>Turning real-time environmental data into meaningful health insights.\</b>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge\&logo=googlegemini\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/MCP-Model_Context_Protocol-526B45?style=for-the-badge](https://img.shields.io/badge/MCP-Model_Context_Protocol-526B45?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white](https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge\&logo=n8n\&logoColor=white)" />
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Status-Development-9CAF50?style=flat-square](https://img.shields.io/badge/Status-Development-9CAF50?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Domain-Artificial_Intelligence-556B2F?style=flat-square](https://img.shields.io/badge/Domain-Artificial_Intelligence-556B2F?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green?style=flat-square](https://img.shields.io/badge/License-MIT-green?style=flat-square)" />
\</p>

---

## 🌍 Overview

**AirSense AI** is an AI-powered environmental health advisor that combines real-time weather information, air quality monitoring, and intelligent risk assessment to help people make safer outdoor activity decisions.

Have you ever wondered:

- Is it safe to go jogging today?
- How polluted is the air in my city?
- Should children or elderly people spend time outdoors?
- Is the current air quality risky for someone with asthma?

AirSense AI answers these questions through an intelligent conversational agent.

Instead of simply displaying environmental numbers, it transforms live weather and pollution data into understandable health insights and practical recommendations.

The system uses the **Model Context Protocol (MCP)** to connect AI agents with backend tools, enabling intelligent access to real-time environmental information.

## ✨ Key Features

| Feature                    | Description                                                                |
| -------------------------- | -------------------------------------------------------------------------- |
| 🌤️ Live Weather           | Retrieves current temperature, humidity and rainfall information.          |
| 🌫️ Air Quality Monitoring | Tracks PM2.5, PM10 and US AQI values.                                      |
| 🧠 AI Risk Assessment      | Evaluates environmental conditions and determines risk levels.             |
| 👨‍👩‍👧 Health Profiles   | Supports general, child, elderly and asthma profiles.                      |
| 💬 AI Chat Assistant       | Understands natural-language questions and provides personalized guidance. |
| 🔗 MCP Integration         | Connects AI agents with backend capabilities through MCP tools.            |
| ⚙️ Workflow Automation     | Uses n8n to connect the AI agent, memory and MCP server.                   |
| 📊 Actionable Insights     | Converts technical environmental readings into simple recommendations.     |

## 🏗️ System Architecture

AirSense AI follows a modular architecture connecting the conversational interface, AI agent, MCP tools, FastAPI backend and external environmental data services.

```mermaid
flowchart TD
    A["👤 User"] --> B["💬 Web Chat Interface"]
    B --> C["🤖 n8n AI Agent"]
    C --> D["🧠 Gemini Model"]
    C --> E["💾 Conversation Memory"]
    C --> F["MCP Client"]
    F --> G["MCP Server"]
    G --> H["FastAPI Backend"]
    H --> I["Open-Meteo APIs"]
    I --> H
    H --> G
    G --> F
    F --> C
    C --> B
    B --> A
```

### 🔄 How It Works

1. A user asks an environmental or outdoor safety question.
2. The AI agent understands the request and identifies the city and health profile.
3. The MCP client communicates with the AirSense MCP server.
4. MCP tools call the FastAPI backend.
5. FastAPI retrieves live weather and air quality information from Open-Meteo.
6. The backend evaluates the environmental conditions and calculates a risk level.
7. The AI agent interprets the results and provides a clear recommendation.

## 🛠️ Technology Stack

| Category             | Technologies                     |
| -------------------- | -------------------------------- |
| Programming Language | Python                           |
| Backend Framework    | FastAPI                          |
| AI Model             | Google Gemini / Groq             |
| Agent Framework      | n8n AI Agent                     |
| Agent Communication  | Model Context Protocol (MCP)     |
| External APIs        | Open-Meteo Weather & Air Quality |
| Frontend             | HTML, CSS, JavaScript            |
| Memory               | n8n Conversation Memory          |
| Development          | Google Colab, VS Code            |
| Tunneling            | Cloudflare Tunnel                |
| Deployment           | Render / Cloud Hosting           |
| Version Control      | Git & GitHub                     |

## 🔧 MCP Tools

AirSense AI exposes three primary tools through its MCP server.

| Tool              | Purpose                                 | Backend Endpoint   |
| ----------------- | --------------------------------------- | ------------------ |
| `get_weather`     | Retrieves current weather information.  | `GET /weather`     |
| `get_air_quality` | Retrieves PM2.5, PM10 and AQI readings. | `GET /air-quality` |
| `assess_risk`     | Evaluates environmental health risks.   | `POST /risk`       |

### Supported Health Profiles

- `general` – General outdoor activity guidance.
- `child` – Guidance for children.
- `elderly` – Guidance for older adults.
- `asthma` – Additional caution for people with asthma.

## 📡 API Documentation

Once the FastAPI server is running, interactive API documentation is available at:

```text
http://localhost:8000/docs
```

### Available Endpoints

**1. Weather Information**

```http
GET /weather?city=Rawalpindi
```

**2. Air Quality Information**

```http
GET /air-quality?city=Rawalpindi
```

**3. Health Risk Assessment**

```http
POST /risk
Content-Type: application/json
```

```json
{
  "city": "Rawalpindi",
  "profile": "general"
}
```

*Note: The exact response fields depend on the backend implementation.*

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Git
- n8n instance
- Google Gemini API credentials (or configured Groq credentials)
- Internet connection

### 1. Clone the Repository

```bash
git clone https://github.com/Kainat-CS29/AirSense_AI_Working_End_to_End_Production.git
```

```bash
cd AirSense_AI_Working_End_to_End_Production
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file if your backend uses environment variables.

```env
GEMINI_API_KEY=your_api_key
```

Keep API credentials private. Never commit secrets to GitHub.

### 5. Start the FastAPI Backend

Run the backend using the actual application module in your repository.

```bash
uvicorn main:app --reload
```

### 6. Configure n8n Workflows

Import the provided workflow JSON files into n8n:

- `airsense_mcp_server.json`
- `airsense_mcp_client.json`

Configure the MCP endpoint and backend API URL in the relevant workflow nodes.

Connect your Gemini credentials and activate the required workflows.

### 7. Launch AirSense AI

Open the web interface and start asking environmental questions.

*Note: Adjust filenames, application entry points and configuration values to match your repository.*

## 💡 Example Interaction

**User:**

> Is it safe to go jogging in Rawalpindi today?

**AirSense AI:**

> Let me check the current weather and air quality conditions in Rawalpindi.

The agent retrieves live environmental information, evaluates the risk and provides a recommendation based on the available readings and selected health profile.

## ⚠️ Limitations

- Air quality values are API-based estimates, not street-level sensor measurements.
- An active internet connection is required.
- Environmental conditions can change throughout the day.
- Health recommendations are general informational guidance and do not replace professional medical advice.

## 🔮 Future Improvements

- Machine learning-based air pollution forecasting.
- Automated daily air quality alerts.
- Urdu language support.
- Location-based environmental monitoring.
- Historical pollution trends and visualization.
- Expanded environmental health recommendations.

## 👩‍💻 About the Developer

**Kainat Bibi**

Computer Science Graduate | AI/ML Developer | Python Developer

I am passionate about building practical AI-powered applications that solve real-world problems.

AirSense AI represents my interest in combining Artificial Intelligence, backend engineering, intelligent agents and automation to develop meaningful technology solutions.

**Connect with me:**

- 💼 [LinkedIn](https://www.linkedin.com/in/kainat-basharat-20bb7b221/)
- 🐙 [GitHub](https://github.com/Kainat-CS29)
- 🌐 [Portfolio](https://kainat-cs29.github.io/portfolio/)

---

\<p align="center">   \<b>🌿 AirSense AI — Breathe Smarter. Live Healthier.\</b>   \<br/>   Built with Python, AI and a vision for healthier communities. \</p>
