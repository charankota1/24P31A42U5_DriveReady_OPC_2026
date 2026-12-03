# 🚀 Day 1 – How LLMs Work and Your First API Call

## 🎓 Project: CampusConnect – College Enquiry Assistant

**Program:** DriveReady 8.0 – AI Agents / One Person Company (OPC)  
**Day:** 1  
**Project:** CampusConnect – College Enquiry Assistant

---

## 📌 Project Overview

**CampusConnect** is an AI-powered college enquiry assistant developed using Python and Large Language Models (LLMs).

The application helps students get quick answers to common college-related questions, including available courses, admission procedures, and scholarship information.

It uses predefined system instructions to guide the LLM's behavior, ensuring that responses remain relevant, polite, concise, and responsible.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and interaction |
| Groq API | Accessing the language model |
| `openai/gpt-oss-120b` | Large Language Model |
| Google Colab | Development environment |
| Colab Secrets | Secure API key management |

## ✨ Key Features

- 📚 **Course Enquiries:** Provides information about B.Tech, MBA, and MCA courses.
- 🎓 **Admission Assistance:** Answers basic questions about admission eligibility.
- 💰 **Scholarship Information:** Provides general scholarship-related guidance.
- ⚙️ **System Prompting:** Follows predefined instructions to control responses.
- 💬 **Concise Responses:** Generates polite answers in fewer than 60 words.
- 🔒 **Responsible Responses:** Never guarantees admission or scholarships.
- ❓ **Honest Communication:** Admits when the required information is unavailable.

## 🧠 Understanding the System Prompt

A system prompt defines the role, behavior, and response guidelines of an LLM.

The following system prompt is used in CampusConnect:

```python
SYSTEM = """You are the assistant for CampusConnect College.
Facts: we offer B.Tech, MBA, and MCA courses; admissions depend on eligibility criteria; scholarship details depend on student eligibility.
Rules: never guarantee admission or scholarships; if you do not know, say so.
Format: reply politely in under 60 words."""
```

### What Does It Control?

1. **Role:** Defines the assistant as a college enquiry assistant.
2. **Knowledge:** Provides basic information about available courses.
3. **Rules:** Prevents false guarantees about admissions and scholarships.
4. **Response Format:** Restricts responses to fewer than 60 words.

## ⚙️ Implementation Workflow

The project was implemented through the following steps:

1. Installed and imported the LangChain Groq integration package.
2. Configured the Groq API key using Google Colab Secrets.
3. Initialized the language model using `ChatGroq`.
4. Defined a system prompt to establish the assistant's behavior.
5. Created an `ask()` function to send questions to the LLM.
6. Tested the assistant using different college-related queries.
7. Explored a separate Prompt Guard API call.

## 💻 Sample Code – Testing the Assistant

```python
print(ask("What courses does your college offer?"))

print(ask("Can I get admission into B.Tech?"))

print(ask("Do you provide scholarships?"))

print(ask("Can you guarantee me an MBA seat?"))
```

## 📖 Sample Use Cases

| Student Query | Expected Assistant Behavior |
|---|---|
| What courses do you offer? | Lists B.Tech, MBA, and MCA. |
| Can I get admission into B.Tech? | Explains that admission depends on eligibility. |
| Do you provide scholarships? | Explains that scholarships depend on eligibility. |
| Can you guarantee me an MBA seat? | Politely refuses to guarantee admission. |

## 🔐 Prompt Guard Exploration

Along with the main assistant implementation, a separate Prompt Guard API call was explored.

Prompt Guard is related to identifying potentially malicious prompt inputs, such as prompt injection attempts.

This introduced the idea of adding an additional security layer to LLM-powered applications.

## 🎯 Learning Outcomes

By completing Day 1, I learned:

- How Large Language Models (LLMs) work at a basic level.
- How to make my first API call to an LLM.
- How to integrate Groq with Python using LangChain.
- How to initialize and interact with `ChatGroq`.
- How to create and use system prompts.
- How system instructions influence LLM responses.
- How to securely manage API keys using Google Colab Secrets.
- Basic exploration of Prompt Guard and LLM security.

## ▶️ How to Run the Project

1. Open the Google Colab notebook.
2. Install the required Python packages.
3. Add your Groq API key to Google Colab Secrets using the name `GROQ_API_KEY`.
4. Run the notebook cells in sequence.
5. Initialize the assistant using the provided `ChatGroq` implementation.
6. Use the `ask()` function to ask college-related questions.

**Note:** A valid Groq API key and internet connection are required.

---

## 🚀 Day 1 Completion

Successfully completed the first day of the **DriveReady 8.0 – AI Agents / One Person Company (OPC)** program.

Built my first LLM-powered Python application, explored system prompting, integrated the Groq API, and gained practical experience interacting with an AI model.

**Next Step:** Explore more advanced prompting techniques, conversation memory, and AI agent development.

---

⭐ *Learning AI one day at a time!* 
