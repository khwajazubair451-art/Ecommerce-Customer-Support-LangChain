# Intelligent E-commerce Customer Support System

### Powered by LangChain and Groq

## 1. Project Overview

The Intelligent E-commerce Customer Support System is an AI-powered
application developed using LangChain and Groq. It helps online shopping
businesses analyze customer complaints, identify customer sentiment,
determine issue urgency, and generate appropriate customer support
responses.

The system uses Large Language Models (LLMs), structured output, dynamic
routing, tools, and LangGraph to provide an intelligent customer support
experience.

## 2. Project Objectives

-   Automate the analysis of customer complaints.
-   Classify customer issues into appropriate categories.
-   Identify customer sentiment and urgency.
-   Generate professional and helpful customer responses.
-   Process multiple customer complaints.
-   Retrieve order information using tools.
-   Check refund eligibility.
-   Provide an interactive customer support interface.

## 3. Technologies Used

-   Python
-   LangChain
-   LangGraph
-   Groq API
-   OpenAI GPT-OSS 20B model through Groq
-   Pydantic
-   Gradio
-   Google Colab

## 4. Main Features

### Customer Complaint Classification

Classifies customer complaints into: - Delivery - Refund - Payment -
Product Issue - Cancellation - Other

### Sentiment Analysis

Identifies customer sentiment as: - Positive - Neutral - Negative

### Urgency Detection

Assigns an urgency level: - Low - Medium - High

It also generates an urgency score between 1 and 10.

### Structured Output

Uses Pydantic to produce organized customer complaint analysis
containing classification, sentiment, urgency, summary, and suggested
response.

### Batch Processing

Processes multiple customer complaints using LangChain's batch
functionality.

### Parallel Processing

Uses RunnableParallel to execute multiple operations on customer
complaint inputs.

### Dynamic Routing

Uses RunnableBranch to route delivery, payment, and refund complaints to
specialized response chains.

### Customer Support Tools

Includes two tools: - **Order Lookup:** Retrieves order details and
delivery status. - **Refund Eligibility:** Checks whether an order is
eligible for a refund and calculates the maximum eligible refund amount.

### LangGraph Agent

Uses LangGraph to create an AI agent that can decide when to use the
available customer support tools. In-memory checkpointing supports
conversation state during the running session.

### Gradio Interface

Provides a simple interactive interface where users can enter customer
complaints and optional order IDs to receive AI-generated analysis and
support responses.

## 5. Sample Order Database

The project uses a sample order database for demonstration:

  Order ID   Product                    Price Status
  ---------- --------------------- ---------- ------------
  ORD1001    Wireless Headphones      \$99.99 Delivered
  ORD1002    Mechanical Keyboard     \$149.50 In Transit
  ORD1003    Smart Watch              \$79.99 Delivered

This is demonstration data and does not connect to a real e-commerce
database.

## 6. Installation

Install the required packages:

``` bash
pip install -U langchain langchain-core langchain-groq langgraph gradio pydantic
```

## 7. API Configuration

The application uses the Groq API.

In Google Colab, store your API key in Secrets under the name:

`GROQ_API_KEY`

Load it securely using:

``` python
from google.colab import userdata

GROQ_API_KEY = userdata.get("GROQ_API_KEY")
```

The project uses the model:

`openai/gpt-oss-20b`

Never upload your API key to GitHub or share it publicly.

## 8. How to Run

1.  Open the project notebook in Google Colab.
2.  Install the required packages.
3.  Configure your Groq API key in Colab Secrets.
4.  Run the notebook cells in order.
5.  Test complaint classification, sentiment analysis, and urgency
    detection.
6.  Test the order lookup and refund tools.
7.  Launch the Gradio interface.
8.  Enter a customer complaint and optionally provide an order ID.

## 9. Testing

The application was tested with multiple customer complaints, including:

1.  Delayed parcel delivery.
2.  Duplicate payment.
3.  Damaged product.
4.  Pending refund.
5.  Order cancellation.

Additional tests include: - Structured complaint analysis. - Batch
complaint processing. - Parallel processing. - Dynamic complaint
routing. - Order lookup. - Refund eligibility checking. - LangGraph
agent tool usage.

## 10. Project Limitations

-   The order database contains sample data only.
-   Refund calculations check eligibility but do not process actual
    refunds.
-   The system requires an internet connection and a valid Groq API key.
-   API usage is subject to Groq's model availability and usage limits.
-   The Gradio public sharing link is temporary when launched through a
    temporary Colab session.

## 11. Future Improvements

-   Integration with a real e-commerce database.
-   Real-time order tracking.
-   Secure customer authentication.
-   Actual refund processing through payment services.
-   Persistent conversation history.
-   Multilingual customer support.
-   Deployment on a permanent hosting platform.

## 12. Conclusion

This project demonstrates how LangChain and Groq can be used to develop
an intelligent customer support system. It combines prompt engineering,
structured output, batch processing, parallel execution, dynamic
routing, tools, and LangGraph to automate important customer service
tasks.

The application provides a practical demonstration of how AI can improve
the efficiency and quality of e-commerce customer support.

------------------------------------------------------------------------

**Project Type:** AI / Generative AI / LangChain\
**Model Provider:** Groq\
**Model:** `openai/gpt-oss-20b`\
**Interface:** Gradio\
**Development Environment:** Google Colab
