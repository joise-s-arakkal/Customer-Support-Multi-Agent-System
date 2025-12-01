### **Why Agents? — Why multi-agent AI is the right approach**

A **specialized team of agents** mirrors a real customer support team:

* One agent knows policies well
* One knows everything about orders
* One handles relationship and small talk

Using **AgentTool** and **FunctionTool**, the Coordinator can decide **which sub-agent** should respond. This improves accuracy, correctness, and trust — while enabling integrations with real shipping/order systems.

---

### **What You Created — Architecture Overview**

A Multi-Agent Customer Support System using:

| Agent                   | Role                                                   | Tools                   |
| ----------------------- | ------------------------------------------------------ | ----------------------- |
| **FAQ Agent**           | Answers questions on refunds, returns, shipping policy | `retrieve_faq`          |
| **Order Support Agent** | Look up shipping status + delivery                     | `lookup_order`          |
| **Small Talk Agent**    | Greetings, thanks, positive sentiment                  | *(No tool)*             |
| **Coordinator Agent**   | Selects best agent and gives final response            | `AgentTool(sub-agents)` |

➡ Built using **Google’s Agent Development Kit (ADK)** and **Gemini 2.5 Flash Lite**
➡ Tool-driven execution, with full **observability** using `run_debug`
➡ Evaluation suite with selected customer service scenarios

![Architecture Diagram](customer_agent_architecture_thumbnail.png)


---

### **Demo — Result examples**

| User Message                    | Routed To         | Example Output                         |
| ------------------------------- | ----------------- | -------------------------------------- |
| *"Where is my order ORD-1001?"* | OrderSupportAgent | “Order shipped 🎉 Arriving in 3 days.” |
| *"What is your return policy?"* | FaqAgent          | “30-day hassle-free returns.”          |
| *"Thanks team!"*                | SmallTalkAgent    | “So happy we could help! 😊”           |

The ADK debug display shows each agent and tool call clearly.

---

### **The Build — Tools and technologies used**

* **Gemini API** → LLM reasoning + responses
* **Google ADK** → Multi-agent framework
* **AgentTool** → Sub-agent orchestration
* **FunctionTool** → Python tool integrations
* **InMemoryRunner** → Local execution and observability
* **Mock shipping database** → Demo tool functionality
* **Eval Harness** → Lightweight behavior regression checks

Notebook includes:

* Clear architecture explanation
* Tool docstrings and comments
* ADK-style evaluation
* Debug traces supporting correctness

---

### **If I had more time, I would…**

* Deploy this to **Agent Engine or Cloud Run**
* Add real API integrations (Shipment tracking, CRM systems)
* Add multi-turn user memory and personalization
* Expand evaluation with LLM-based Bench agents
* Add a customer feedback model for continuous improvement

---
