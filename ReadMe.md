# Expense Claim AI Agent

An AI agent built with Python, Microsoft Agent Framework and Microsoft Foundry.
It reads expense data, writes an itemized claim with a total, and calls a
custom tool to submit it. The email is simulated and printed to the console.

## What it demonstrates

- Creating an AI agent with instructions
- Letting the model call a Python function (tool calling)
- Signing in with Azure CLI instead of storing API keys
- Asynchronous Python

## Run it

1. Install the packages: `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and fill in your values
3. Sign in: `az login`
4. Start the agent: `python agent-framework.py`

## Credits

Based on a [Microsoft Learn lab](https://github.com/MicrosoftLearning/mslearn-ai-agents), MIT licensed.
