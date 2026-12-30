# Multi-Agents — Nested Chat

AutoGen nested / reflection chat for blog-post writing.

A writer agent drafts the post. Reviewer agents critique it in nested chats, and the writer revises from that feedback.

## Notebooks

| Notebook | Model |
|---|---|
| `1_OpenAI_Reflection_and_Blogpost_Writing.ipynb` | OpenAI (`gpt-3.5-turbo`) |
| `2_Gemini_Reflection_and_Blogpost_Writing.ipynb` | Google Gemini (`gemini-1.5-flash`) |
| `3_Ollama_Reflection_and_Blogpost_Writing.ipynb` | Local Ollama (`llama3.2:3b`) |

`utils.py` currently returns a dummy key string. Use `"put your api key"` in sample code, and load the real key from `.env` on your machine.

## Setup

```bash
pip install pyautogen python-dotenv
pip install "ag2[gemini]"
pip install "pyautogen[ollama]" ollama
```

Create a `.env` file:

```env
OPENAI_KEY=put your api key
GEMINI_KEY=put your api key
```

For the Ollama notebook:

```bash
ollama pull llama3.2:3b
```

## Run

1. Open the notebook for the model you want.
2. Put `"put your api key"` in `llm_config` until you load a real key locally.
3. Run the cells from top to bottom.

Do not print API keys in notebook cells.

## Related Week 17 repos

- [Code Executor](https://github.com/SheikGH/HopeAI_W17_AI_Agents_1.TwoAgents_CodeExecutor)
- [Retrieval Chat RAG](https://github.com/SheikGH/HopeAI_W17_AI_Agents_2.TwoAgents_RetrivalChat_RAG)
- [Sequential Chat](https://github.com/SheikGH/HopeAI_W17_AI_Agents_3.MultiAgents_SequentialChat)
