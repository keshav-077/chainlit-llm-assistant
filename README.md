# Chainlit LLM Assistant

A conversational AI application built with Chainlit framework, providing an intuitive interface for LLM-powered interactions. Chainlit offers a Streamlit-like experience specifically designed for building LLM applications with minimal code.

## 🚀 Features

- **Chainlit Framework**: Modern UI framework for LLM applications
- **Conversational Interface**: Real-time chat experience
- **Message History**: Maintains conversation context
- **Custom LLM Integration**: Flexible integration with various LLM providers
- **Easy Deployment**: Simple setup and deployment process
- **Responsive Design**: Works seamlessly across devices

## 🛠️ Tech Stack

- **Framework**: Chainlit
- **Backend**: Python
- **LLM Integration**: Custom LLM module
- **Configuration**: TOML-based settings

## 📋 Prerequisites

- Python 3.8+
- pip package manager

## 🔧 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/keshav-077/chainlit-llm-assistant.git
cd chainlit-llm-assistant
```

### Step 2: Create Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Initialize Chainlit Configuration

```bash
chainlit init
```

This creates the `.chainlit` directory with default configuration.

### Step 5: Run the Application

```bash
chainlit run app.py
```

The application will be available at `http://localhost:8000`

## 📁 Project Structure

```
├── app.py                    # Main application file
├── chainlit.md              # Welcome message markdown
├── requirements.txt         # Python dependencies
├── setup.py                # Package setup configuration
├── .chainlit/              # Chainlit configuration
│   └── config.toml         # App settings
└── src/                    # Source code
    ├── llm.py             # LLM integration logic
    ├── prompt.py          # Prompt templates
    └── __init__.py
```

## ⚙️ Configuration

Edit `.chainlit/config.toml` to customize:

- UI theme and colors
- Chat settings
- Authentication (if needed)
- File upload settings
- Session management

## 🔍 How It Works

1. **User Input**: User sends a message through the Chainlit interface
2. **Message Processing**: The message is added to the conversation history
3. **LLM Query**: The `ask_order()` function processes the message with the LLM
4. **Response Generation**: LLM generates a contextual response
5. **Display**: Response is displayed in the chat interface

## 🎨 Customization

### Modify Welcome Message

Edit `chainlit.md` to customize the welcome message shown to users.

### Update LLM Logic

Modify `src/llm.py` to integrate different LLM providers or change the conversation logic.

### Adjust Prompts

Update `src/prompt.py` to customize system prompts and conversation templates.

## 📚 Learn More

- [Chainlit Documentation](https://docs.chainlit.io/overview)
- [Chainlit Examples](https://docs.chainlit.io/examples/community)

## 🚀 Deployment

### Local Deployment

```bash
chainlit run app.py --host 0.0.0.0 --port 8000
```

### Docker Deployment

Create a `Dockerfile`:

```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["chainlit", "run", "app.py", "--host", "0.0.0.0", "--port", "8000"]
```

Build and run:

```bash
docker build -t chainlit-app .
docker run -p 8000:8000 chainlit-app
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Keshav**
- GitHub: [@keshav-077](https://github.com/keshav-077)

## 🙏 Acknowledgments

- Chainlit team for the amazing framework
- LLM providers for powering the conversations

---

⭐ Star this repository if you find it helpful!
