# 📝 Text Summarization App

A modern web application built with Streamlit and LangChain that leverages OpenAI's GPT models to generate intelligent text summaries. This application uses the map-reduce chain approach to efficiently summarize long documents by breaking them into chunks and processing them in parallel.

![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.37.0-FF4B4B.svg)
![LangChain](https://img.shields.io/badge/LangChain-0.2.11-1C3C3C.svg)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT-412991.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🚀 Features

- **Intelligent Text Summarization**: Generate concise summaries of long documents using OpenAI's advanced language models
- **Map-Reduce Architecture**: Efficiently processes large texts by splitting them into manageable chunks
- **User-Friendly Interface**: Clean and intuitive Streamlit-based web interface
- **Secure API Key Handling**: Secure input handling for OpenAI API keys
- **Real-time Processing**: Instant summarization results

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface (Streamlit)              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Text Input Area (User enters text to summarize)     │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  API Key Input (Secure password field)                │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    LangChain Processing Layer                │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  CharacterTextSplitter                                │  │
│  │  - Splits input text into manageable chunks           │  │
│  └──────────────────────────────────────────────────────┘  │
│                        │                                     │
│                        ▼                                     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Document Creation                                    │  │
│  │  - Converts text chunks into Document objects         │  │
│  └──────────────────────────────────────────────────────┘  │
│                        │                                     │
│                        ▼                                     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Map-Reduce Chain                                     │  │
│  │  - Map: Summarize each chunk independently            │  │
│  │  - Reduce: Combine chunk summaries into final summary │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    OpenAI API Layer                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  OpenAI LLM (GPT Model)                               │  │
│  │  - Temperature: 0.7 (balanced creativity/consistency) │  │
│  │  - Processes text chunks and generates summaries      │  │
│  └──────────────────────────────────────────────────────┘  │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    Output Display                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Summary Result (Displayed to user)                   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Architecture Components

1. **Frontend Layer (Streamlit)**
   - Provides the web interface for user interaction
   - Handles text input and API key management
   - Displays summarization results

2. **Processing Layer (LangChain)**
   - **Text Splitter**: Divides long documents into smaller chunks for efficient processing
   - **Document Management**: Converts text chunks into structured Document objects
   - **Map-Reduce Chain**: Implements a two-stage summarization process
     - **Map Stage**: Each text chunk is summarized independently
     - **Reduce Stage**: Individual summaries are combined into a final coherent summary

3. **AI Layer (OpenAI)**
   - Leverages GPT models for natural language understanding and generation
   - Configurable temperature setting for controlling output creativity

## 📋 Prerequisites

- Python 3.11 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- Conda (recommended) or pip for package management

## 🛠️ Installation

### Using Conda (Recommended)

1. **Create a new conda environment:**
   ```bash
   conda create -n llmapp python=3.11 -y
   ```

2. **Activate the environment:**
   ```bash
   conda activate llmapp
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Using pip

1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```

2. **Activate the virtual environment:**
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Usage

1. **Start the Streamlit application:**
   ```bash
   streamlit run main.py
   ```

2. **Open your browser:**
   - The app will automatically open in your default browser
   - If not, navigate to `http://localhost:8501`

3. **Use the application:**
   - Enter or paste the text you want to summarize in the text area
   - Enter your OpenAI API key in the password field
   - Click the "Submit" button
   - Wait for the summarization to complete
   - View the generated summary below

## 📁 Project Structure

```
streamlit-text-summarization/
│
├── main.py                 # Main application file
├── requirements.txt        # Python dependencies
└── README.md              # Project documentation
```

## 📦 Dependencies

- **streamlit** (1.37.0): Web framework for building the user interface
- **langchain** (0.2.11): Framework for developing applications with LLMs
- **langchain-openai** (0.1.19): LangChain integration with OpenAI
- **tiktoken** (0.7.0): Fast BPE tokenizer for OpenAI models

## 🔧 Configuration

The application uses the following default settings:
- **Temperature**: 0.7 (balanced between creativity and consistency)
- **Chain Type**: Map-Reduce (optimal for long documents)
- **Text Splitter**: CharacterTextSplitter (default chunk size)

## 🔒 Security Notes

- API keys are handled securely and cleared from memory after use
- Never commit your OpenAI API key to version control
- Consider using environment variables for production deployments

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Streamlit](https://streamlit.io/) for the amazing web framework
- [LangChain](https://www.langchain.com/) for the LLM orchestration framework
- [OpenAI](https://openai.com/) for the powerful language models

## 📧 Support

For issues, questions, or contributions, please open an issue on the repository.

---

**Made with ❤️ using Streamlit and LangChain**
