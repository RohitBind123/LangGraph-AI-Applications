# Essay Evaluation System

An AI-powered essay evaluation system that provides comprehensive feedback across multiple criteria using parallel processing with LangGraph.

## Overview

This system evaluates essays using three parallel assessment criteria:
1. **Clarity of Thought**: Logical structure and coherence
2. **Depth of Analysis**: Critical thinking and insight depth
3. **Language Quality**: Grammar, vocabulary, and expression

The system provides detailed feedback for each criterion and calculates an overall score.

## Features

- **Multi-Criteria Assessment**: Simultaneous evaluation across three dimensions
- **Parallel Processing**: Uses LangGraph's parallel execution for efficiency
- **Structured Feedback**: Pydantic models ensure consistent output format
- **Scoring System**: 0-10 scale for each criterion with overall average
- **Detailed Reports**: Comprehensive feedback with strengths and weaknesses

## Architecture

### State Management
Uses `upsc_state` TypedDict containing:
- `essay`: Input essay text
- `cot`: Clarity of thought feedback
- `doa`: Depth of analysis feedback  
- `language`: Language quality feedback
- `score`: List of scores (aggregated using operator.add)
- `final_eval`: Consolidated evaluation summary
- `average_score`: Calculated average across all criteria

### Evaluation Nodes
1. **clarity_of_thought**: Assesses logical flow and structure
2. **depth_of_analysis**: Evaluates critical thinking depth
3. **language**: Reviews grammar, vocabulary, and expression
4. **evaluation**: Synthesizes all feedback into final report

### Parallel Execution
All three evaluation criteria run simultaneously from the START node, improving processing efficiency.

## Usage

```python
# Evaluate an essay
query = {"essay": your_essay_text}
result = graph.invoke(query)

# Access results
individual_scores = result["score"]  # [score1, score2, score3]
average_score = result["average_score"]  # Overall average
final_feedback = result["final_eval"]  # Comprehensive summary
```

## Scoring Criteria

### Clarity of Thought (0-10)
- Logical structure and flow
- Clear argumentation
- Coherent presentation

### Depth of Analysis (0-10)
- Critical thinking demonstration
- Insight and original thought
- Evidence usage and reasoning

### Language Quality (0-10)
- Grammar and syntax
- Vocabulary richness
- Expression clarity

## Example Output

For a sample essay on "India in the Age of AI":
- **Individual Scores**: [8, 8, 8]
- **Average Score**: 8.0
- **Feedback**: Detailed analysis highlighting strengths in structure, critical thinking, and language use, with suggestions for improvement.

## Technology Stack

- **LangGraph**: Parallel workflow orchestration
- **LangChain Groq**: LLM integration with Llama 3.3 70B
- **Pydantic**: Structured output validation
- **Python Typing**: State management with TypedDict

## Dependencies

- langchain-groq
- langgraph  
- pydantic
- python-dotenv
- typing extensions
