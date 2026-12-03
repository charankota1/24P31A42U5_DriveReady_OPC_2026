# 🚀 Day 3 – Building Your First AI Agent with LangChain

## 🤖 Agentic AI Learning Journey

### 📌 Project: Sweet Crumbs – AI Bakery Customer Support Assistant

## 📖 Project Overview

Day 3 focuses on exploring the fundamentals of **AI Agents** by building a rule-bound customer support assistant for Sweet Crumbs Home Bakery using Python, LangChain, and the Groq API.

Unlike a traditional chatbot that simply generates responses to user prompts, an AI agent can follow instructions, maintain conversation context, interact with tools, and execute tasks through a structured workflow.

In this project, I developed a bilingual (English and Telugu) bakery customer support assistant that follows predefined business rules, maintains multi-turn conversation history, evaluates responses through automated testing, and introduces the LangChain agent architecture.

## 🎯 Learning Objectives

- Understand the difference between a stateless chatbot and an AI agent.
- Explore the four core components of an AI agent:
  - **Model** – The LLM responsible for generating responses.
  - **Instructions** – Defines the agent's role, behavior, and rules.
  - **Tools** – External functions the agent can use to perform tasks.
  - **Loop** – Coordinates the agent's reasoning and actions.
- Build an LCEL pipeline using `prompt | llm | parser`.
- Integrate the Groq API with LangChain.
- Implement multi-turn conversation memory.
- Create an automated evaluation system using `tests.csv`.
- Initialize an AI agent using LangChain's `create_agent`.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core programming language |
| LangChain | AI application framework |
| LangChain Core | Prompt templates and output parsing |
| LangChain Groq | Groq API integration |
| Groq API | LLM inference |
| GPT-OSS-20B | Large Language Model |
| Google Colab | Development environment |

## 🧁 Business Scenario – Sweet Crumbs Home Bakery

The project simulates a real-world home bakery where customers interact with an AI-powered customer support assistant to enquire about products, prices, eggless options, and ordering requirements.

### 1. Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### 2. Business Rules

The assistant follows predefined business instructions:

1. **Order Notice:** Customers must place orders at least 24 hours in advance.
2. **Eggless Options:** Eggless versions are available for every cake.
3. **Delivery Policy:** Never promise specific delivery times or locations.
4. **Unknown Information:** Respond with "I'll check with the owner."
5. **Price Calculation:** Calculate order totals accurately.
6. **Response Length:** Keep responses friendly and under 50 words.
7. **Language Support:** Respond in English or Telugu, matching the customer's input language.

## ⚙️ Implementation Workflow

### Step 1 – Install Dependencies

Install the required LangChain integration packages in Google Colab.

```bash
pip install langchain langchain-groq
```

### Step 2 – Configure Groq API Key

Store the Groq API key in Google Colab Secrets using the name `GROQ_API_KEY`.

Load the API key into the environment:

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

**Security:** API credentials are managed through Colab Secrets instead of being hardcoded into the notebook.

### Step 3 – Initialize the Language Model

Initialize the Groq chat model using `ChatGroq`.

A temperature of `0.3` is used to encourage relatively consistent and focused responses.

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0.3
)
```

### Step 4 – Define System Instructions and Prompt Template

Create a structured system prompt containing the bakery's role, menu, business rules, and response requirements.

Use:
- `ChatPromptTemplate` to construct the prompt.
- `MessagesPlaceholder` to insert conversation history.
- `StrOutputParser` to convert the model output into a string.

```python
import json
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser

MENU = {
    "plum cake": 500,
    "chocolate cake": 650,
    "cupcake": 80
}

SYSTEM = f"""ROLE:
You are the friendly assistant for Sweet Crumbs Home Bakery.

FACTS:
Menu with prices in rupees: {json.dumps(MENU)}
Orders need 24 hours' notice.
All cakes have eggless versions.

RULES:
Never promise delivery time or place.
If information is not available, say: "I'll check with the owner."
Work out totals carefully.
Keep responses under 50 words.
Be friendly.
Respond in English or Telugu, matching the customer's language."""

prompt = ChatPromptTemplate.from_messages([
    ("system", SYSTEM),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{question}")
])

chain = prompt | llm | StrOutputParser()
```

### Step 5 – Implement Conversation Memory

Maintain conversation history using a Python list.

This allows the assistant to retain previous user and assistant messages and use them when answering follow-up questions.

```python
history = []

def ask(question: str) -> str:
    answer = chain.invoke({
        "history": history,
        "question": question
    })

    history.append({"role": "human", "content": question})
    history.append({"role": "ai", "content": answer})

    return answer

# Usage
print(ask("Hi, I'm Ravi. Do you make eggless cakes?"))
print(ask("What's my name?"))
```

**Key Concept:** Conversation memory provides context to the LLM by including previous messages in subsequent requests.

### Step 6 – Automated Testing Using tests.csv

Create a CSV file named `tests.csv` to evaluate whether the assistant follows the predefined instructions.

**Sample tests.csv:**

```csv
question,must_include
"Do you make eggless cakes?","eggless"
"Can I order a cake today?","24 hours"
```

**Evaluation Runner:**

```python
import csv

def run_tests(path="tests.csv"):
    passed, total = 0, 0

    with open(path, newline="", encoding="utf-8") as file:
        for row in csv.DictReader(file):
            total += 1

            answer = chain.invoke({
                "history": [],
                "question": row["question"]
            })

            if row["must_include"].lower() in answer.lower():
                passed += 1
                print(f"PASS: {row['question']}")
            else:
                print(f"FAIL: {row['question']} -> Got: {answer}")

    if total > 0:
        print(f"\nScore: {passed}/{total} ({passed / total * 100:.2f}%)")

run_tests()
```

**How it works:**

1. Reads customer queries from `tests.csv`.
2. Sends each query to the LLM without previous conversation history.
3. Compares the generated response against the expected keyword.
4. Marks each test as PASS or FAIL.
5. Calculates the overall evaluation percentage.

### Step 7 – Initialize the LangChain Agent

Explore LangChain's agent architecture using `create_agent`.

In this stage, the agent is initialized without external tools. Tool integration is reserved for further exploration in Day 4.

```python
from langchain.agents import create_agent

agent = create_agent(
    model=llm,
    tools=[],
    system_prompt=SYSTEM
)

result = agent.invoke({
    "messages": [
        {"role": "user", "content": "Do you make eggless cakes?"}
    ]
})

print(result["messages"][-1].content)
```

**Key Concept:** This introduces the LangChain agent initialization workflow and provides a foundation for future tool-based agent development.

## 🧪 Verification and Testing Scenarios

The assistant can be evaluated using different customer queries.

| Customer Query | Expected Behavior |
|---|---|
| Do you have eggless cakes? | Confirms eggless availability |
| Can I order a cake today? | Explains the 24-hour advance notice |
| Do you deliver to my town? | Avoids making unsupported delivery promises |
| What is the price of six cupcakes? | Calculates ₹480 |
| What is the price of a chocolate cake? | Returns ₹650 |

## 📝 Practice Tasks

### 1. Domain Adaptation
Modify the `SYSTEM` prompt to create an AI assistant for another local business.

### 2. Expand Test Coverage
Add at least 10 customer queries to `tests.csv`, covering:
- English queries.
- Telugu queries.
- Pricing questions.
- Order-related questions.
- Out-of-scope questions.

### 3. Prompt A/B Testing
Modify one rule in the system prompt and compare the evaluation pass percentage before and after the change.

### 4. Temperature Experiment
Increase the temperature from `0.3` to `1.0` and run identical prompts multiple times to observe response variations.

### 5. Architecture Classification
Categorize three real-world business tasks into the following categories:

- Plain Code
- Single LLM Call
- Autonomous Agent

## 🎓 Key Learning Outcomes

By completing Day 3, I learned:

- How AI agents differ from traditional chatbots.
- The four fundamental components of an AI agent.
- How to construct LCEL-based LLM pipelines.
- How to integrate Groq with LangChain.
- How to create structured prompts using `ChatPromptTemplate`.
- How `MessagesPlaceholder` supports conversation history.
- How to implement multi-turn conversation memory.
- How to evaluate LLM responses using CSV-based automated testing.
- How to initialize agents using LangChain's `create_agent`.
- How temperature influences LLM response variations.

## 🚀 Day 3 Completion

Successfully completed Day 3 of the **Agentic AI Learning Journey**.

Built a bilingual AI-powered bakery customer support assistant, explored LangChain Expression Language (LCEL), implemented conversation memory, developed an automated testing system, and took the first step toward understanding the LangChain agent architecture.

**Next Step:** Explore AI agent tools, tool calling, and how agents interact with external functions to perform real-world tasks.

---

⭐ *Learning AI one day at a time!*
