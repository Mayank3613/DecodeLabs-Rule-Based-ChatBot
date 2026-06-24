# DecodeLabs Rule-Based ChatBot 🤖

A sophisticated, production-quality rule-based AI chatbot built in pure Python. This project utilizes programmatic decision-making, regular expression intent matching, session context tracking, and a dynamic mathematical evaluation engine to simulate intelligent agent conversations.

---

## 🌟 Key Features

- **Regex Intent Matching**: Maps user queries to 20+ distinct intents using compiled regular expressions for maximum performance.
- **SymPy Mathematical Engine**: Parses, evaluates, simplifies, differentiates, integrates, and solves equations dynamically (e.g., `solve x+5=10`, `differentiate x^2`, `5 * 8`).
- **Context-Aware Tracking**: Logs conversation turns, tracks user state (including user's name), and monitors the session duration.
- **De-duplicated Analytics**: Generates real-time session statistics such as most frequent (dominant) intent and interaction metrics.
- **Rich Terminal CLI**: Featuring stylized ANSI colors, interactive input loops, and graceful interrupts (`Ctrl+C` / `Ctrl+D`).
- **Decoupled Responses**: All response templates are completely decoupled into `responses.py` supporting randomized variations to make responses feel organic.

---

## 📁 Repository Structure

```
DecodeLabs-Rule-Based-ChatBot/
│
├── main.py          ← Chatbot CLI entry point (handles loop, colors, banners, and stats CLI command)
├── chatbot.py       ← Core AI logic engine (intent parsing, math processing, and memory lookup)
├── context.py       ← Conversation state tracker (turn history, session length, and dominant intents)
├── responses.py     ← Knowledge base dictionary holding template response lists
├── test_chatbot.py  ← Test suite verifying intent matching, math, and context tracking
├── requirements.txt ← Project dependencies (pytest, sympy, distro)
└── .gitignore       ← Clean tracking layout (ignores virtual envs, __pycache__, and pytest data)
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or higher is recommended.

### 1. Setup Virtual Environment
Run the following commands to isolate dependencies and set up the project locally:

```bash
# Create virtual environment
python3 -m venv .venv

# Activate virtual environment (macOS/Linux)
source .venv/bin/activate

# Install required dependencies
pip install -r requirements.txt
```

### 2. Launch the Chatbot
Start the interactive command-line application:

```bash
python main.py
```

### 3. Run the Test Suite
Ensure all chatbot components, intent matches, and math evaluations are working correctly:

```bash
pytest test_chatbot.py -v
```

---

## ⚡ Session CLI Commands

While chatting with the bot, you can type special commands directly in the prompt:
- **`stats`**: Displays real-time session statistics (total turns, session duration, and intents seen).
- **`bye` / `quit`**: Gracefully exits the application.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.