# Code Tutor Agent

An AI-powered technical tutoring tool that provides detailed explanations for programming concepts, code snippets, and technical questions. Built with multiple LLM backends including NVIDIA Qwen and Ollama Llama models, featuring real-time streaming responses.

## 📋 Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Examples](#examples)
- [Architecture](#architecture)
- [Technical Details](#technical-details)

## ✨ Features

- **Multi-Model Support**: Uses both NVIDIA Qwen3 Next 80B and Ollama Llama 3.2 models
- **Streaming Responses**: Real-time streaming of explanations for better user experience
- **Comprehensive Technical Expertise**: Covers AI/ML, LLMs, programming languages (Python, JavaScript, Java, etc.), and advanced technical subjects
- **Interactive Notebook**: Easy-to-use Jupyter notebook interface
- **Markdown Formatting**: Beautifully formatted responses with proper code highlighting

## 🚀 Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd Code_Tutor_agent
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

3. Install and set up Ollama:
```bash
# Install Ollama from https://ollama.ai
# Then pull the required model:
ollama pull llama3.2
```

4. Set up your environment variables (see [Configuration](#configuration))

## 📖 Usage

1. Open the `Code_Tutor_agent.ipynb` notebook in Jupyter or JupyterLab

2. Set up your API keys in a `.env` file (see Configuration section)

3. Modify the `question` variable in the notebook:
```python
question = """
Please explain what this code does and why:
yield from {book.get("author") for book in books if book.get("author")}
"""
```

4. Run the cells to get explanations from both models:
   - **NVIDIA Qwen**: Provides streaming response (updates in real-time)
   - **Ollama Llama**: Provides complete response after processing

## 📦 Requirements

The project requires the following Python packages:

- `openai` - For OpenAI API integration (used for NVIDIA API and OpenAI)
- `python-dotenv` - For environment variable management
- `ollama` - For local LLM support
- `IPython` - For notebook display features

Install all dependencies:
```bash
pip install -r requirements.txt
```

## ⚙️ Configuration

Create a `.env` file in the project root with the following variables:

```env
# NVIDIA API Key (for Qwen3 model)
NVIDIA_API_KEY=your-nvidia-api-key-here

# OpenAI API Key (optional, if using OpenAI models)
OPENAI_API_KEY=sk-proj-your-key-here
```

### Ollama Setup

1. **Install Ollama**: Download and install from [ollama.ai](https://ollama.ai)

2. **Pull the Model**: 
```bash
ollama pull llama3.2
```

3. **Verify Ollama is Running**: Ensure Ollama is running on `http://localhost:11434`

   You can verify by running:
```bash
ollama list
```

## 💡 Examples

### Example 1: Explaining Code Snippets

```python
question = """
Please explain what this code does and why:
yield from {book.get("author") for book in books if book.get("author")}
"""
```

### Example 2: Asking Conceptual Questions

```python
question = """
Explain how attention mechanisms work in transformer models.
Include details about query, key, and value vectors.
"""
```

### Example 3: Debugging Help

```python
question = """
Why does this code raise a TypeError?
def process_data(data):
    return sum(data) / len(data)

process_data(None)
"""
```

## 🏗️ Architecture

### Code Tutor Flow

1. **Question Input**: User provides a technical question or code snippet
2. **Multi-Model Processing**: 
   - **NVIDIA Qwen**: Processes with streaming enabled for real-time updates
   - **Ollama Llama**: Processes locally and returns complete response
3. **Response Display**: Both responses displayed in formatted Markdown

### System Prompt

The agent uses a specialized system prompt that positions it as a knowledgeable technical instructor with expertise in:
- Artificial Intelligence
- Machine Learning
- Large Language Models (LLMs)
- Programming languages (Python, JavaScript, Java, etc.)
- AI Engineering
- Advanced technical subjects

## 🔧 Technical Details

### Models Used

- **NVIDIA Qwen3 Next 80B** (`qwen/qwen3-next-80b-a3b-instruct`)
  - Accessed via NVIDIA API
  - Supports streaming responses
  - Excellent for detailed technical explanations

- **Ollama Llama 3.2** (`llama3.2`)
  - Runs locally via Ollama
  - No API costs
  - Good for quick explanations and offline use

### API Endpoints

- **NVIDIA API**: `https://integrate.api.nvidia.com/v1`
- **Ollama API**: `http://localhost:11434/v1`

### Response Format

- Responses are displayed in Markdown format
- Code blocks are properly formatted
- Streaming updates provide real-time feedback

## 📝 Notes

- The NVIDIA Qwen model supports streaming, which provides a better user experience for longer responses
- Ollama requires local installation and the model must be downloaded before use
- Both models can be used independently or together for comparison
- The notebook is designed for interactive use in Jupyter environments

## 🐛 Troubleshooting

### Ollama Connection Issues

If you encounter connection errors with Ollama:

1. Verify Ollama is running:
```bash
ollama list
```

2. Check if the service is accessible:
```bash
curl http://localhost:11434/api/tags
```

3. Restart Ollama service if needed

### API Key Issues

- Ensure your `.env` file is in the project root
- Verify API keys are correctly formatted
- Check that `python-dotenv` is installed

### Model Not Found

If Ollama model is not found:
```bash
ollama pull llama3.2
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is part of the LLM Engineering course materials.

## 🙏 Acknowledgments

- **NVIDIA** for the Qwen3 model API
- **Ollama** for local LLM support and Llama 3.2 model
- **OpenAI** for the OpenAI Python SDK
- **Jupyter** for the notebook environment
