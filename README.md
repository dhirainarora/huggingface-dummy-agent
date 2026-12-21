# Hugging Face — Dummy Agent Library

A notebook following the **Dummy Agent Library** lesson from the [Hugging Face Agents Course](https://huggingface.co/learn/agents-course).

## What it demonstrates

This notebook walks through a simple tool-use cycle:

**Thought → Action → Observation → Final Answer**

It covers:
- Initializing Hugging Face's `InferenceClient`
- Preparing chat messages and a system prompt describing a tool
- Stopping generation before the model fabricates an Observation
- Defining a Python `get_weather(location)` dummy function
- Passing the function result back as an Observation
- Asking the model to produce a final answer

## Stack

- Python
- Hugging Face Hub (`InferenceClient`)
- `moonshotai/Kimi-K2.5`
- Google Colab

## Important notes

The `get_weather()` function returns fixed sample text. It does not fetch live weather data.

To run the notebook, add a Hugging Face Read token to Colab Secrets using the name `HF_TOKEN`. Keep the token in Secrets; never paste the token value into notebook code, outputs, or this repository.

**Execution status:** A complete live inference run has not been verified. The hosted inference request in the user's run returned HTTP 402 (Payment Required), indicating an inference-access/billing eligibility issue. The notebook is shared as a learning implementation, not as a successfully verified live agent run.

## Open the notebook

- [Open in Google Colab](https://colab.research.google.com/drive/125ir3Y02fRTYksXJeGASTI03qbU8kFkY?usp=sharing)
- [View notebook in this repository](./dummy_agent_library.ipynb)

## Source

[Hugging Face Agents Course](https://huggingface.co/learn/agents-course)
