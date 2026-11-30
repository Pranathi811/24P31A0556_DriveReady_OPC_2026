This is the task for day-7
# 🍰 AI Workforce – Human Approval Workflow

A simple AI-powered order management system built using **Python, LangChain, Groq and LangGraph**.

This project demonstrates how multiple workflow roles can work together, with a human approval step before an order is saved.

## 🎯 Project Overview

The application accepts customer cake orders in natural language, extracts structured information using an LLM, and requests human approval before saving the order.

The workflow has four main nodes:

1. **Sales:** Extracts customer order details using an AI model.
2. **Owner Approval:** Pauses the workflow and asks the owner to approve or reject the order.
3. **Operations:** Saves the approved order into a CSV file.
4. **Decline:** Returns a rejection message when the owner rejects the order.

## 🏗️ Workflow Architecture

```text
          Customer Message
                 |
                 v
           SALES NODE
        (Extract Order)
                 |
                 v
        OWNER APPROVAL
          /         \
        YES          NO
         |            |
         v            v
    OPERATIONS      DECLINE
    (Save Order)  (Reject Order)
         |            |
         v            v
        END          END
```

## 🛠️ Technologies Used

- Python 3.12
- LangChain
- LangGraph
- Groq API
- OpenAI GPT-OSS-20B (through Groq)
- Pydantic
- Python-dotenv
- CSV for order storage

## 📂 Project Structure

```text
ai-first-class/
│
├── tools.py
├── graph.py
├── app.py
├── requirements.txt
├── .gitignore
├── .env
│
└── data/
    └── orders.csv
```

**File descriptions:**

- `tools.py` – Initializes the Groq LLM, defines the menu and saves approved orders.
- `graph.py` – Defines the Pydantic order model, workflow state, nodes and approval logic.
- `app.py` – Runs the application through the terminal.
- `requirements.txt` – Contains the required Python dependencies.
- `.env` – Stores the Groq API key.
- `data/orders.csv` – Stores approved customer orders.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd ai-first-class
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your API key to GitHub.

## 🚀 Run the Application

Execute:

```bash
python app.py
```

Enter a customer order when prompted.

## 🧪 Testing the Workflow

### Test 1: Approved Order

**Customer input:**

```text
I'm Ravi, 2 eggless plum cakes for 24 Dec
```

**Owner decision:**

```text
yes
```

**Expected result:**

The application confirms the order and saves it to `data/orders.csv`.

### Test 2: Rejected Order

**Customer input:**

```text
I'm Rahul, 3 cupcakes for 25 Dec
```

**Owner decision:**

```text
no
```

**Expected result:**

The application declines the order without saving it.

### Test 3: Invalid Menu Item

**Customer input:**

```text
3 donuts for Friday
```

**Expected result:**

The Pydantic validation should reject unsupported menu items before owner approval.

## 🧠 Key Concepts Learned

| Concept | Purpose |
|---|---|
| StateGraph | Creates the workflow |
| TypedDict | Defines workflow state |
| Pydantic | Validates structured order data |
| LLM | Extracts order details |
| Nodes | Separate workflow responsibilities |
| Conditional Edges | Routes based on approval |
| interrupt() | Pauses for human approval |
| Command(resume=...) | Resumes the workflow |
| InMemorySaver | Stores workflow checkpoints |
| CSV | Stores approved orders |

## 🔐 Security

- API keys are stored in `.env`.
- `.env` is excluded using `.gitignore`.
- Virtual environment files are excluded from GitHub.
- Only approved orders should be saved.

## 🔮 Future Improvements

- Convert the sales extraction step into a conversational AI agent.
- Add a marketing agent.
- Add an operations agent.
- Introduce a supervisor agent.
- Integrate Google Sheets for order storage.
- Add customer follow-up and order tracking.

## 👨‍💻 Learning Progress

**Day 7 – AI Workforce Learning Project**

Built a human-in-the-loop approval workflow using LangGraph, with structured data extraction, conditional routing and human-controlled order saving.

---

*Learning by building real
