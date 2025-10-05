# Sentiment Analysis & Response System

An intelligent customer service agent that analyzes customer sentiment and generates appropriate responses using LangGraph.

## Overview

This project creates an automated customer service system that:
1. Analyzes customer input sentiment (positive/negative)
2. For negative sentiment: Performs detailed diagnosis (issue type, tone, urgency)
3. Generates contextually appropriate responses
4. Maintains conversation memory using checkpointing

## Features

- **Sentiment Classification**: Uses structured LLM output to classify customer sentiment
- **Advanced Diagnosis**: For negative feedback, analyzes:
  - Issue type (technical, service, etc.)
  - Customer tone
  - Urgency level
- **Dynamic Response Generation**: Creates tailored responses based on analysis
- **Memory Persistence**: Maintains conversation context across interactions
- **Interactive Chat**: Continuous conversation capability

## Workflow Architecture

### State Management
Uses `senti_state` TypedDict with:
- `input`: Customer message (with message history)
- `response_type`: Sentiment classification
- `issue_type`: Type of problem identified
- `tone`: Customer's emotional tone
- `urgency`: Priority level
- `result_response`: Generated response

### Node Functions
1. **find_sentiment_type**: Classifies input as positive/negative
2. **positive_response**: Handles positive feedback
3. **run_diagnosis**: Analyzes negative feedback details
4. **negative_response**: Generates appropriate response for issues

## Technology Stack

- **LangGraph**: Workflow orchestration
- **LangChain Groq**: LLM integration
- **Pydantic**: Structured data validation
- **MemorySaver**: Conversation persistence

## Usage

```python
# Initialize with memory
config = {"configurable": {"thread_id": "user-session-123"}}

# Process customer input
result = graph.invoke({
    "input": "Your website is buggy and slow"
}, config=config)

# Get response
print(result["result_response"][-1])
```

## Example Interactions

**Positive Input**: "Great product, fast delivery!"
- Response: Appreciation and engagement

**Negative Input**: "Website is buggy and slow"
- Analysis: Technical issue, negative tone, high urgency
- Response: Acknowledgment, apology, and solution steps

## Dependencies

- langchain-groq
- langgraph
- pydantic
- python-dotenv
