# Building an AI Agent from Scratch

A hands-on Python practice project exploring how a simple AI agent can decide to use a tool, receive the tool's result, and then produce a final response.

This project was **inspired by the Dummy Agent Library lesson from the [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)**. After studying that lesson, I rebuilt the core idea in a simplified notebook to practise the concepts and understand the flow step by step.

## What I built

A basic weather-assistant example that demonstrates this agent cycle:

**Thought → Action → Observation → Final Answer**

The notebook walks through:
- Connecting to a language model with Hugging Face's `InferenceClient`
- Writing a system prompt that explains the available tool and the expected action format
- Asking the model to decide whether to call the weather tool
- Defining a Python `get_weather(location)` function
- Passing the function's result back to the model as an observation
- Asking the model to generate a final response using that result

## Technology used

- Python
- Hugging Face Hub — `InferenceClient`
- `moonshotai/Kimi-K2.5`
- Google Colab

## Important notes

- The `get_weather()` function returns **fixed sample text**. It does not connect to a live weather service.
- To run the notebook, add a Hugging Face access token to Google Colab Secrets with the name `HF_TOKEN`. Keep the token private; never commit it to this repository.
- A successful live inference run has not yet been verified. A previous hosted inference request returned **HTTP 402 (Payment Required)**, which indicates an access or billing eligibility issue with the inference service. The notebook is shared as a learning/practice implementation; this does not claim that live inference was successfully completed.

## Open the project

- [Open the notebook in Google Colab](https://colab.research.google.com/drive/125ir3Y02fRTYksXJeGASTI03qbU8kFkY?usp=sharing)
- [View the notebook on GitHub](./building-an-ai-agent-from-scratch.ipynb)

## Learning reference

[Hugging Face Agents Course — Dummy Agent Library](https://huggingface.co/learn/agents-course)
