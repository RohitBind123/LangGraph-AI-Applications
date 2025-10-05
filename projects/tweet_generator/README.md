# AI Tweet Generator & Optimizer

An intelligent tweet generation system that creates, evaluates, and iteratively improves social media content using LangGraph.

## Overview

This system automates the creation of engaging tweets by:
1. Generating initial tweet content based on topics
2. Evaluating tweets against virality and humor criteria
3. Iteratively optimizing content until approval or max iterations reached
4. Ensuring tweets meet platform standards and engagement potential

## Features

- **Smart Generation**: Creates original, humorous tweets avoiding cliché formats
- **Rigorous Evaluation**: Multi-criteria assessment including:
  - Originality and freshness
  - Humor and engagement potential
  - Format compliance (no Q&A, under 280 chars)
  - Virality potential
- **Iterative Optimization**: Automatically improves tweets based on feedback
- **Format Enforcement**: Prevents question-answer formats and generic endings
- **Interactive Interface**: Continuous tweet generation for multiple topics

## Architecture

### State Management
Uses `tweetstate` TypedDict with:
- `topic`: Input topic for tweet generation
- `tweet`: Generated/optimized tweet content
- `evaluate_feed`: Detailed evaluation feedback
- `feed_type`: "approved" or "needs_improvement"
- `iteration`: Current iteration count
- `max_iteration`: Maximum allowed iterations (prevents infinite loops)

### Workflow Nodes
1. **generate_tweet**: Creates initial tweet content
2. **evaluation**: Assesses tweet quality using structured criteria
3. **optimize**: Improves tweet based on evaluation feedback

### Conditional Logic
- **Approval Path**: Tweet approved → END
- **Optimization Path**: Tweet needs improvement → optimize → re-evaluate
- **Iteration Limit**: Prevents endless optimization cycles

## Usage

```python
# Generate and optimize a tweet
result = graph.invoke({
    "topic": "artificial intelligence",
    "iteration": 1,
    "max_iteration": 5
})

# Access results
final_tweet = result["tweet"]
iterations_used = result["iteration"]
approval_status = result["feed_type"]
```

## Evaluation Criteria

### Auto-Rejection Triggers
- Question-answer format (e.g., "Why did...", "What happens when...")
- Exceeds 280 characters
- Traditional setup-punchline structure
- Generic or deflating endings

### Quality Assessment
1. **Originality**: Fresh content vs. overused concepts
2. **Humor**: Genuine entertainment value
3. **Punchiness**: Concise, scroll-stopping impact
4. **Virality Potential**: Shareability and engagement likelihood
5. **Format Compliance**: Proper tweet structure

## Interactive Features

The system includes a chat interface for continuous tweet generation:
```
Type your topic to generate Tweet: [your topic]
Topic: your topic
Tweet: [generated optimized tweet]
Iteration: [number of optimization rounds]
```

## Technology Stack

- **LangGraph**: Workflow orchestration with conditional logic
- **LangChain Groq**: LLM integration (Gemma2-9b-It model)
- **Pydantic**: Structured evaluation output
- **Python Typing**: State management and type safety

## Example Output

**Topic**: "Indian Railways"
**Generated Tweet**: "Just booked a train ticket to Mumbai. My itinerary: 12 hours on the rails, 4 hours napping, 2 hours wondering if I packed my toothbrush, and 4 hours aggressively befriending the elderly lady next to me. #IndianRailways 🚂 👵 🪥 😂"
**Status**: Approved (Iteration 1)

## Dependencies

- langchain-groq
- langgraph
- langchain-core
- pydantic
- python-dotenv
- typing extensions
