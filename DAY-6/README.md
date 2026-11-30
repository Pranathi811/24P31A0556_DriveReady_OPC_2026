This is the task-6
# Sweet Crumbs – Agentic AI Workflow using LangGraph

---

## Project Overview

This project extends the Day 5 Sweet Crumbs AI assistant by introducing a workflow-based architecture using LangGraph.

The system analyzes customer messages and routes them to specialized agents based on the type of request. This helps organize customer interactions and handle different bakery operations more efficiently.

## Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM
- Google Colab
- Google Sheets
- Pydantic

## Workflow

Customer Message → Intent Classification → Conditional Routing

The system consists of three routes:

1. **FAQ Agent:** Handles bakery menu questions, product prices, availability, and business-hour enquiries.
2. **Order Agent:** Collects customer details, validates order information, and processes orders after confirmation.
3. **Other:** Handles greetings, general conversations, and unrelated messages.

## Main Concepts Implemented

- TypedDict State Management
- Structured Output Classification
- LangGraph Nodes and Edges
- Conditional Edges
- Workflow Compilation
- Graph Visualization
- Streaming and Testing

## Business Application

The system is designed to help Sweet Crumbs manage customer enquiries and bakery orders through an organized AI workflow.

By separating frequently asked questions from order-processing tasks, the system provides a structured approach to handling customer requests and reducing manual effort.

## Testing

Tested different customer messages involving:

- Bakery product price enquiries.
- Product availability questions.
- Business-hour enquiries.
- Customer order requests.
- Greetings and general conversations.
- Invalid or incomplete order details.

Test outputs are saved in `sweet_crumbs_day6_tests.csv`.

## Future Improvements

- Conversation memory using LangGraph checkpointers.
- Human approval before confirming important customer orders.
- Better handling of incomplete and ambiguous customer requests.
- Order status tracking and automated confirmations.
- Deployment as a dedicated assistant for Sweet Crumbs.

## Learning Outcome

Through this project, I learned how to build a workflow-based AI agent using LangGraph, classify customer intents, route messages to specialized agents, and manage execution through conditional edges.

This project helped me understand how multiple specialized agents can work together within a structured workflow to handle real-world bakery operations.
