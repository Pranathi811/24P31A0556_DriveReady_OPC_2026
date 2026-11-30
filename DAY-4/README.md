This is the task-4.
# Day 4 – Building an AI Agent with LangChain

## Part 1 – Sweet Crumbs Home Bakery

As part of Day 4 of the workshop, I worked on building an AI-powered ordering agent for Sweet Crumbs Home Bakery.

I started by connecting the Groq LLM and setting up Google Sheets to maintain customer order records. I defined the bakery's menu, prices, and business hours and created a Pydantic model to collect structured order information, including customer name, item, quantity, pickup date, and eggless preference.

Next, I implemented Python functions as LangChain tools using the `@tool` decorator. These tools enabled the agent to retrieve product prices, verify bakery operating hours, and store customer orders in Google Sheets.

I tested the agent with multiple scenarios, including invalid products, missing information, and incorrect quantities. I also explored the execution traces to understand how the agent selected and executed tools.

Finally, I placed a sample order under the name Ravi and confirmed that the order details were successfully recorded in Google Sheets.

## Part 2 – Cafe Napoli AI Agent (Independent Use Case)

For the independent implementation, I applied the concepts from the workshop to build an AI-powered assistant for Cafe Napoli, my brother's cafe.

I first prepared a sample menu with product names and prices. I then developed tools for checking item prices and verifying menu availability. To handle customer orders in a structured format, I created a Pydantic model named `CafeOrder`.

I tested the structured output with five different customer queries to check whether the model could correctly identify customer details, order items, quantities, pickup dates, and eggless preferences.

After validating the output, I integrated Google Sheets and developed an order-logging tool that records customer information, ordered items, quantities, and total prices.

I then created the agent using LangChain's `create_agent` and tested its ability to respond to menu inquiries and process customer orders.

As a successful test, I placed a chocolate cake order for Priya and verified its entry in Google Sheets. I also tested an unavailable item, chicken burger, to ensure that the agent did not generate false prices or accept products outside the defined menu.

## Tool Renaming Experiment

I also performed a small experiment to understand how LangChain identifies and executes tools.

I temporarily renamed the price-checking tool to `tool1` and tested the agent with a latte price query. The agent successfully identified and executed the renamed tool and returned the expected price.

To understand the execution process, I inspected the agent trace using `pretty_print()`. This helped me observe the tool invocation, its returned result, and the generation of the final response.

After completing the experiment, I restored the original tool name and agent configuration.

## Day 4 – Key Learnings and Outcome

By completing this workshop, I gained practical experience in:

- Creating custom tools using LangChain's `@tool` decorator.
- Using Pydantic models for structured data extraction.
- Connecting Google Sheets to store customer orders.
- Building AI agents using LangChain's `create_agent`.
- Testing agent responses with valid, invalid, and incomplete inputs.
- Understanding tool execution through agent traces.
- Applying agentic AI concepts to a real-world business use case.

**Final Outcome:**

I successfully developed and tested a basic ordering assistant for Cafe Napoli that can answer menu-related questions, retrieve item prices, validate orders, and record customer orders in Google Sheets.

Additionally, I created a file named `cafe_napoli_facts.txt` containing Cafe Napoli's business information and operational challenges. This information will serve as the foundation for the upcoming workshop, where I will extend the agent's capabilities to address real business requirements.
