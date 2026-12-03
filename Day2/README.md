# 🚀 Day 2 – Prompts, Memory & Python Concepts

## 🤖 Agentic AI Learning Journey

### 📌 Overview

Day 2 focuses on understanding how to control Large Language Model (LLM) responses using prompt engineering, maintain conversational context using memory, and explore essential Python programming concepts required for developing AI-powered applications and agents.

This session combines LLM interaction techniques with practical Python concepts such as JSON handling, dictionaries, functions, decorators, and exception handling through a real-world chatbot implementation.

## 📚 Topics Covered

### 1. Messages and Roles
- Understanding System, User, and Assistant roles.
- Learning the structure of messages sent to an LLM.
- Understanding how message roles influence model responses.

### 2. System Prompts
- Defining the role and behavior of an AI assistant.
- Providing facts and relevant context.
- Setting rules and response formats.
- Understanding the importance of clear and structured instructions.

### 3. Few-Shot Prompting
- Guiding LLM responses using examples.
- Providing input-output examples.
- Maintaining consistent response patterns.
- Improving response quality through example-based instructions.

### 4. JSON Output and Handling
- Generating structured JSON responses using LLMs.
- Extracting information into predefined fields.
- Understanding JSON serialization and deserialization.
- Using `json.loads()` to convert JSON strings into Python objects.
- Using `json.dumps()` to convert Python objects into JSON strings.

### 5. Conversation Memory
- Maintaining conversation history using Python lists.
- Storing User and Assistant messages.
- Sending previous messages to the LLM as context.
- Managing conversation history using `MAX_TURNS`.
- Understanding context trimming and token usage.

### 6. Python Dictionaries
- Understanding key-value pair data structures.
- Creating and accessing dictionary values.
- Understanding `KeyError`.
- Using `.get()` for safe dictionary access.

### 7. Functions and Type Hints
- Creating reusable Python functions.
- Understanding function parameters and return values.
- Using type hints for better code readability.
- Writing function docstrings.

### 8. Python Decorators
- Understanding the concept of decorators.
- Learning the `@decorator` syntax.
- Understanding function wrapping.
- Implementing a custom logging decorator.

### 9. Exception Handling
- Understanding `try` and `except`.
- Handling API rate-limit errors.
- Handling API connection errors.
- Providing friendly fallback responses instead of allowing the application to crash.

## 🛠️ Practical Implementation

### Project: Sweet Crumbs – Home Bakery Chatbot

Developed a conversational AI chatbot for a fictional home bakery using Python and the Groq API.

The chatbot interacts with customers, answers bakery-related questions, provides pricing information, and maintains conversation context across multiple messages.

### ✨ Key Features

- 🍰 **Menu Information:** Provides details about available bakery products and their prices.
- 💰 **Price Enquiries:** Answers customer questions about cake prices.
- 🥚 **Eggless Availability:** Handles questions about eggless cake options.
- ⏰ **Advance Ordering:** Informs customers about the 24-hour advance order requirement.
- 🧠 **Conversation Memory:** Maintains previous conversation history to provide context-aware responses.
- 🌐 **Multilingual Support:** Supports customer interactions in English and Telugu.
- ⚙️ **System Prompting:** Uses structured instructions containing role, facts, rules, and response format.
- 📝 **Function Logging:** Uses a custom decorator to log function calls and results.
- 🛡️ **Error Handling:** Handles API rate limits and connection failures.
- ✂️ **Context Management:** Limits conversation history to the latest messages.

## 🍰 Bakery Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## 💻 Python Concepts Implemented

| Concept | Implementation | Purpose |
|---|---|---|
| JSON | `json` | Serialization and deserialization |
| Decorators | `functools` | Creating custom function decorators |
| Pricing Function | `get_price()` | Calculating order prices |
| Logging Decorator | `log_call()` | Logging function calls and results |
| Chat Function | `chat()` | Managing chatbot conversations |
| Conversation History | `history` | Maintaining conversational context |
| Exception Handling | `try-except` | Handling API errors gracefully |

## 🔌 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Groq API | Accessing the language model |
| OpenAI Python SDK | Connecting to the Groq API |
| GPT-OSS-20B | Large Language Model |

## 🔐 API Configuration

The chatbot uses the Groq API to communicate with the GPT-OSS-20B model through the OpenAI-compatible API interface.

Configuration steps:

1. Created a Groq API key using the Groq Console.
2. Stored the API key in Google Colab Secrets.
3. Configured notebook access using `GROQ_API_KEY`.
4. Initialized the OpenAI client with the Groq API endpoint.
5. Connected to the GPT-OSS-20B model.

**Security:** API credentials are stored securely in Google Colab Secrets instead of being hardcoded into the notebook.

## ▶️ How to Run the Project

1. Open the Day 2 notebook in Google Colab.
2. Install the required OpenAI Python library.
3. Configure your Groq API key in Google Colab Secrets using `GROQ_API_KEY`.
4. Initialize the API client.
5. Execute the notebook cells in sequence.
6. Run the Sweet Crumbs Bakery Chatbot.
7. Interact with the chatbot using different customer queries.
8. Type `bye`, `exit`, or `quit` to terminate the chatbot.

**Note:** A valid Groq API key and an active internet connection are required.

## 🎯 Learning Outcomes

By completing Day 2, I learned:

- How System, User, and Assistant messages work in LLM applications.
- How to control model behavior using system prompts.
- How Few-Shot Prompting guides LLM responses through examples.
- How to generate and process structured JSON data.
- How to maintain conversational memory using Python lists.
- How to manage conversation history and context limits.
- How Python dictionaries and functions support AI application development.
- How decorators can be used for logging and function wrapping.
- How to handle API errors using exception handling.
- How to integrate an LLM API into a practical conversational chatbot.

## 🚀 Day 2 Completion

Successfully completed Day 2 of the **Agentic AI Learning Journey**.

Built a memory-enabled bakery chatbot and explored how prompt engineering, conversation history, structured outputs, and Python programming concepts work together to create more interactive and context-aware AI applications.

**Next Step:** Explore advanced LLM concepts, agent workflows, tools, and more intelligent AI application development.

---

⭐ *Learning AI one day at a time!*  
