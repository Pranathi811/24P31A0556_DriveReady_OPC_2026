This is the task-5 file.
# Sweet Crumbs – AI Agent

---

## About the Project

This project is developed as part of my Agentic AI workshop assignment. I chose Sweet Crumbs, a home bakery, as the application for building an AI-powered ordering assistant.

The main goal is to develop an AI assistant that helps customers with bakery menu inquiries, product prices, availability, and order placement. It collects customer order details, validates the information, and stores confirmed orders in Google Sheets.

## Problems Addressed

The AI assistant focuses on simplifying common bakery operations, such as:

- Handling customer inquiries about bakery products and prices.
- Checking whether requested items are available on the menu.
- Collecting complete and accurate customer order details.
- Managing pickup dates and eggless preferences.
- Maintaining customer order records systematically.

## Technologies Used

- Python
- LangChain
- Groq LLM
- Pydantic
- Google Colab
- Google Sheets

## Features

1. **Menu Price Checking:** Customers can ask for the prices of different bakery products.
2. **Item Availability:** Checks whether a requested product is included in the bakery menu.
3. **Business Hours Checking:** Provides information about bakery operating hours.
4. **Order Management:** Collects customer details, product names, quantities, pickup dates, and eggless preferences.
5. **Google Sheets Integration:** Saves customer orders and their details in Google Sheets.
6. **Order Validation:** Handles invalid menu items, missing pickup information, and incorrect quantities without accepting incomplete or invalid orders.

## How It Works

The customer interacts with the AI assistant through natural language messages. Based on the request, the agent identifies and uses the appropriate tool.

- Price-related questions are handled by the price-checking tool.
- Product availability questions are handled by the availability tool.
- Business-hour inquiries are handled by the business-hours tool.
- Customer order details are extracted using a Pydantic model.
- Confirmed orders are recorded in Google Sheets.

The agent uses LangChain tools to perform these operations and the Groq LLM to understand customer messages and generate responses.

## Testing

The agent was tested with different customer queries and scenarios, including:

- Checking bakery product prices.
- Asking about bakery operating hours.
- Placing a customer order.
- Testing invalid menu items.
- Testing missing pickup dates.
- Testing zero or invalid quantities.
- Verifying whether customer orders were successfully saved in Google Sheets.

**Test Results:** Successfully tested the agent with multiple valid and invalid customer inputs.

**Outcome:** The sample order for Ravi was successfully processed and verified in Google Sheets.

## How to Run

1. Open the Sweet Crumbs notebook in Google Colab.
2. Install the required Python libraries.
3. Add the Groq API key in Colab Secrets as `GROQ_API_KEY`.
4. Run the notebook cells in the correct order.
5. Connect Google Sheets when authentication is requested.
6. Start testing the Sweet Crumbs AI assistant with customer queries.

## Future Improvements

- Add customer order status tracking.
- Implement automated order confirmations.
- Add inventory and ingredient availability tracking.
- Generate daily and weekly sales reports.
- Develop a simple interface for customers to place orders.

## Conclusion

Through this project, I learned how to build an AI-powered ordering assistant using LangChain, create custom tools, extract structured information using Pydantic, and integrate Google Sheets for order management.

This project helped me understand how Agentic AI can be applied to a small business like a home bakery to simplify customer interactions, reduce manual work, and improve order management.
