# Building with Claude API

This project follows the Anthropic tutorial "Claude with the Anthropic API". It tracks my progress as I learn how to build applications using the Claude API.

## Tools & Environment

This project uses **[uv](https://github.com/astral-sh/uv)** for environment management.

### Setup

1. Install `uv` if you haven't already.
2. Clone this repository.
3. Create and sync the environment:
   ```bash
   uv sync
   ```
4. Create a `.env` file in the root directory and add your Anthropic API key:
   ```env
   ANTHROPIC_API_KEY=your_api_key_here
   ```

## Progress Tracker

| Chapter | Title | Status | Notes |
| :--- | :--- | :---: | :--- |
| 00 | [Making your first API call](00-api-call.ipynb) | ✅ | Basic setup and client initialization. |
| 01 | Next Chapter | ⏳ | To be started. |

## Dependencies

- `anthropic`: The official Anthropic Python SDK.
- `python-dotenv`: For managing environment variables.
- `jupyterlab`: For running the tutorial notebooks.
