# Health and Fitness Smart Research and Task Agent

A LangGraph agent for the health and fitness domain. It searches news, explains concepts, does maths, tells the date, manages notes, and runs health calculations.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sumbal-09/health-fitness-langgraph-agent/blob/main/health_fitness_agent.ipynb)

## Tools
| # | Tool | Purpose |
|---|------|---------|
| 1 | `tavily_search` | Real-time news with source links |
| 2 | `wikipedia_lookup` | Background knowledge |
| 3 | `calculator` | Safe maths using Python `ast`. No `eval()` |
| 4 | `date_time` | Date, time and weekday for any time zone |
| 5 | `notes_manager` | Save, list, search and delete notes |
| 6 | `health_metrics` | Custom tool: BMI, calories, water, heart rate zones |

## How it works
START → agent → tools → agent → … → END

The agent node is an LLM (Groq `openai/gpt-oss-120b`) with all 6 tools bound. If the model asks for a tool, the graph runs it and returns the result to the model. Otherwise the graph ends. A retry wrapper handles rare Groq tool-call glitches. `MemorySaver` keeps chat history per thread.

## Setup (Google Colab)
1. Get a Tavily key at tavily.com.
2. Get a Groq key at console.groq.com.
3. Open the notebook in Colab with the badge above.
4. Click the key icon (Secrets) in the left sidebar.
5. Add a secret named `TAVILY_API_KEY`.
6. Add a secret named `GROQ_API_KEY`.
7. Turn on Notebook access for both.
8. Click **Runtime → Run all**.

## Usage
Run the challenge:
```python
ask("Search for the latest news in my field, explain the main concept using Wikipedia, "
    "calculate how many days are left until the end of this month, and save a summary "
    "to my notes. My field is health and fitness.")
```

Other examples:
```python
ask("List my notes.")
ask("What is my BMI at 68 kg and 170 cm?")
ask("What time is it in London?")
ask("Search my notes for fitness, then delete note 1.")
```

## Challenge result
The agent used `tavily_search`, `date_time`, `calculator`, `wikipedia_lookup` and `notes_manager` in one conversation. Outputs are saved in the notebook.

## Notes
- Notes are saved in `/content/notes.json`. Colab deletes this file when the runtime resets.
- API keys are stored in Colab Secrets. They are not in the code.
- This agent gives general information only. It is not medical advice.
