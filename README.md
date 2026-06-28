# AI-Powered Customer Support Automation System using LangGraph

## Project Description

This project implements an AI-Powered Customer Support Automation System for ABC Technologies using LangGraph. The system automates customer support operations by classifying customer queries, routing them to appropriate departments, retrieving information from company documents, maintaining conversation history using SQLite, and handling high-risk requests through a Human-in-the-Loop approval mechanism.

The system is designed to reduce response time, improve customer experience, and minimize manual intervention in customer support processes.

---

## Features

* Intent classification of customer queries.
* Conditional routing to specialized support departments.
* Department-specific support agents:

  * Sales Support
  * Technical Support
  * Billing Support
  * Account Support
* Retrieval-Augmented Generation (RAG) using company documents.
* SQLite-based conversation memory.
* Human-in-the-Loop approval for high-risk requests.
* Supervisor agent for validating and generating final responses.
* End-to-end workflow implemented using LangGraph.

---

## Project Structure

```text
customer_support_langgraph/
│
├── app.py
├── graph.py
├── agents.py
├── state.py
├── memory.py
├── rag.py
├── memory.db
├── .env
│
├── documents/
│   ├── pricing.txt
│   ├── technical_manual.txt
│   ├── policy.txt
│   └── faq.txt
│
├── screenshots/
├── README.md
└── workflow_diagram.png
```

---

## Technologies Used

* Python
* LangGraph
* LangChain
* SQLite
* Google Gemini API
* Chroma/FAISS (for RAG)
* VS Code

---

## Installation Steps

### 1. Clone the repository

```bash
git clone <repository_url>
cd customer_support_langgraph
```

### 2. Create a virtual environment

```bash
python -m venv venv311
```

### 3. Activate the virtual environment

Windows:

```bash
venv311\Scripts\activate
```

Linux/Mac:

```bash
source venv311/bin/activate
```

---

## Required Packages

Install the required packages using:

```bash
pip install langgraph
pip install langchain
pip install langchain-community
pip install langchain-google-genai
pip install chromadb
pip install faiss-cpu
pip install python-dotenv
```

---

## Environment Setup

Create a `.env` file in the project root directory and add:

```text
GOOGLE_API_KEY=your_google_gemini_api_key
```

---

## Running the Application

Execute the following command:

```bash
python app.py
```

The system will prompt:

```text
Enter Customer Query:
```

Enter customer queries to interact with the support system.

---

## Sample Queries

### Sales Query

```text
What are the pricing plans available for your software?
```

### Account Query

```text
I forgot my account password.
```

### Technical Query

```text
My application crashes whenever I upload a file.
```

### Billing Query (Human Approval)

```text
I need a refund for my annual subscription.
```

### Memory Query

```text
What was my previous support issue?
```

---

## Workflow

1. Customer submits a query.
2. Intent classifier identifies the query category.
3. Query is routed to the appropriate support agent.
4. Relevant information is retrieved from company documents.
5. Customer interaction is stored in SQLite memory.
6. High-risk requests are sent for human approval.
7. Supervisor agent validates and generates the final response.
8. Response is returned to the customer.

---

## Human-in-the-Loop Requests

The following requests require supervisor approval:

* Refund requests
* Subscription cancellation requests
* Account closure requests
* Compensation requests
* Escalation to management

---

## Deliverables

* Source Code
* Workflow Diagram
* RAG Integration
* SQLite Memory Database
* Human-in-the-Loop Workflow
* Screenshots PDF
* Project Demonstration

---

## Author

Prateek H.Tolani
B.Tech Mechanical Engineering
Vellore Institute of Technology
