# Analyzer GPT - Digital Data Analyzer

AI-powered data analysis tool using AutoGen agents and Streamlit.

## Features

- Upload CSV files for automated analysis
- AI agents for data analysis and code execution
- Secure Docker-based code execution
- Interactive chat interface with Streamlit
- Visualization generation

## Prerequisites

- Python 3.x
- Docker Desktop (must be running)
- OpenAI API key

## Installation

```bash
pip install -r requirements.txt
```

## Configuration

Create a `.env` file with your OpenAI API key (or configure in `config/openai_model_client.py`):

```
OPENAI_API_KEY=your_api_key_here
```

## Usage

1. Start Docker Desktop
2. Run the Streamlit app:
   ```bash
   streamlit run streamlit_app.py
   ```
3. Upload your CSV file
4. Enter your analysis task in the chat

## Architecture

- **Data Analyzer Agent**: Analyzes data and generates insights
- **Code Executor**: Runs Python code in isolated Docker containers
- **Streamlit UI**: Interactive web interface

## Project Structure

- `streamlit_app.py` - Main Streamlit application
- `agents/` - Agent implementations
- `config/` - Configuration and utilities
- `team/` - Team orchestration logic
- `temp/` - Temporary file storage
