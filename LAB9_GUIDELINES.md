# CS 5542 Big Data Analytics and Apps — Lab 9: Application and Deployment Enhancement

**Deadline:** Friday, March 20
**Grace Period:** Monday, March 23 at 12:00 PM (no penalty)
**Submission:** Canvas

---

## 1. Overview

This lab focuses on improving the usability, reliability, and deployment readiness of your AI system.

Students will enhance the application developed in Project 2 and Labs 6–8 by improving:

- Application workflow and user interaction
- System evaluation and monitoring
- Logging and debugging support
- Deployment and system stability

By the end of this lab, your system should be close to a production-ready demonstration for the Research-A-Thon competition.

---

## 2. Areas for System Enhancement

**Teams must improve at least two of the following areas.**

### A. Application Workflow and User Interaction

Improve the usability of the application interface.

Examples:

- Improved Streamlit interface layout
- Enhanced chat interaction
- Response formatting and explanation panels
- Displaying retrieved documents or reasoning steps
- Query history or analytics dashboard

Example workflow:

```
User Query → Agent reasoning → Tool execution → Retrieved evidence → Generated response
```

### B. System Evaluation and Monitoring

Add mechanisms to monitor system performance.

Examples:

- Logging user queries
- Response quality evaluation
- Agent tool usage tracking
- Response latency measurement

Example metrics:

| Metric | Description |
|---|---|
| Response accuracy | Correctness of answers |
| Response time | System latency |
| Retrieval relevance | Quality of retrieved context |
| Agent reasoning steps | Number of tool calls |

### C. Logging and Debugging Support

Improve transparency and debugging capabilities.

Examples:

- Query logs
- Error logs
- Tool execution logs
- Model output tracking

Example log output:

```
User Query → Agent
Tool Call → Retrieve documents
Tool Call → Query Snowflake
Response generated
Execution Time: 2.1 seconds
```

### D. Deployment and System Stability

Prepare the application for deployment and demonstration.

Examples:

- Dependency management
- Environment configuration files
- API key management
- Error handling
- Containerization or cloud deployment

---

## 3. Deployment Options

Teams may deploy their applications using any of the following platforms or frameworks.

### Option 1 — Streamlit Community Cloud (Recommended)

Best for AI dashboards and RAG applications.

Features:

- Free hosting
- GitHub integration
- Easy deployment

Platform: https://streamlit.io/cloud

### Option 2 — Hugging Face Spaces

Excellent for AI model demos.

Supports:

- Streamlit
- Gradio
- Docker

Platform: https://huggingface.co/spaces

### Option 3 — Flask / FastAPI Cloud Deployment

Students using Flask or FastAPI may deploy their backend using:

- **Render:** https://render.com
- **Railway:** https://railway.app

These services allow simple GitHub-based deployments.

### Option 4 — Vercel (Frontend Deployment)

Vercel is commonly used for frontend applications.

Best for:

- React / Next.js dashboards
- Frontend interfaces connected to AI APIs

Typical architecture:

```
Frontend (Vercel) → API backend (Render / Railway / FastAPI) → AI model or RAG pipeline
```

Platform: https://vercel.com

### Option 5 — Docker Deployment

Teams may provide a Docker configuration for local deployment.

Example commands:

```bash
docker build -t ai-app .
docker run -p 8501:8501 ai-app
```

The repository must include clear run instructions.

---

## 4. Use of Agentic AI Development Tools

Students may use AI-assisted development tools such as:

- Antigravity IDE
- Cursor AI
- Anthropic Claude
- GitHub Copilot

These tools may assist with:

- Debugging errors
- Generating deployment scripts
- Improving application interfaces
- Creating logging or monitoring modules

**Students must document how these tools were used.**

---

## 5. Deliverables

### Group Submission

Submit a 1–2 page development report describing:

- Application improvements
- Monitoring and evaluation features
- Deployment method used
- How the system extends the Phase-2 prototype

Include:

- GitHub repository link
- Application deployment link or screenshots

### Individual Submission

Each student must submit a short contribution report including:

- Personal contributions
- GitHub commit evidence
- Tools used (if applicable)

---

## 6. Expected Outcome

After completing Lab 9, your system should be a stable AI application that includes:

```
Data Sources
  → Knowledge Base
  → Retrieval Pipeline
  → Domain-Adapted Model
  → AI Agent Reasoning
  → Snowflake Data Warehouse
  → Application Interface
  → Monitoring and Deployment
```

This prepares your project for:

- **Project 3** (Final Integrated System Report)
- **Research-A-Thon** development and demonstration
