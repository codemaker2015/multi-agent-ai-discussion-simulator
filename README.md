# 🤖 Multi-Agent AI Discussion Simulator

A beautiful, interactive Streamlit web application that brings AI characters to life for dynamic multi-agent discussions and collaborative storytelling experiences.

![demo](demos/demo.gif)

## ✨ Features

- **Dynamic Character Generation**: AI characters with unique personalities and descriptions generated using LLMs
- **Interactive Dialogue System**: Round-robin conversation management with a moderator orchestrating interactions
- **Customizable Sessions**: Choose from pre-defined characters or create custom character sets
- **Beautiful UI**: Pastel-themed interface with smooth animations and intuitive controls
- **Real-time Interactions**: Watch AI agents collaborate and respond to objectives in real-time
- **Session Management**: Track conversation progress with metrics and detailed session logs
- **Flexible Configuration**: Adjust character count, response length, session duration, and objectives

## 🎯 How It Works

1. **Character Setup**: Select 2-5 AI characters for your session
2. **Objective Definition**: Define a topic or objective for the discussion
3. **Character Generation**: The system generates unique descriptions for each character using AI
4. **Interactive Discussion**: Characters take turns responding to the moderator and each other
5. **Manual Control**: Advance the conversation turn-by-turn using the "Next Turn" button

The system uses LangChain and OpenAI's APIs to create dynamic conversations between AI agents that maintain consistent personalities and collaborate toward the session objective.

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key
- pip (Python package manager)

## 🚀 Installation

1. **Clone or download the project**:
   ```bash
   cd multi-agent-ai-discussion-simulator
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   uv venv
   .venv\Scripts\activate
   uv sync
   # or
   python -m venv .venv
   .venv\Scripts\activate  # On Windows
   # or
   source .venv/bin/activate  # On macOS/Linux
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   # or
   uv add -r requirements.txt
   ```

## 🔑 Setup

### Option 1: Streamlit Secrets (Recommended)

Create a `.streamlit/secrets.toml` file in your project directory:

```toml
OPENAI_API_KEY = "sk-your-api-key-here"
```

### Option 2: Manual Input

Simply run the application and enter your OpenAI API key in the sidebar when prompted.

## ▶️ Running the Application

```bash
streamlit run main.py
```

The application will open in your default browser at `http://localhost:8501`

## 🎮 Usage

### Sidebar Configuration

1. **API Key Setup**: Enter your OpenAI API key (or use secrets)
2. **Character Selection**: Choose 2-5 characters from the available options:
   - Harry
   - Ron
   - Hermione
   - Argus
   - Draco
   - Luna
   - Neville

3. **Objective Setup**:
   - **Objective**: Define the topic or task for discussion
   - **Moderator Name**: Customize the moderator's name
   - **Response Word Limit**: Set maximum words per response (30-100)
   - **Session Length**: Define number of conversation turns (5-50)

### Starting a Session

1. Click **"🎮 Start Session"** to generate character descriptions and begin
2. View the objective and character profiles
3. Click **"⏭️ Next Turn"** to advance the conversation
4. Watch the dialogue unfold in the Session Log

### Session Management

- **Reset Session**: Click **"🔄 Reset Session"** to start over with new settings
- **Progress Tracking**: View current turn, character count, and session progress
- **Character Profiles**: Expand the character profiles section to see AI-generated descriptions

## 📁 Project Structure

```
Multi-Agent-Dungeon-Dragons/
├── main.py                 # Main Streamlit application
├── requirements.txt        # Python dependencies
├── pyproject.toml         # Project configuration
├── README.md              # This file
└── demos/                 # Demo files and examples
```

## 🔧 Key Components

### DialogueAgent
Represents an AI character in the conversation. Each agent:
- Maintains conversation history
- Receives and sends messages
- Uses LLM with customizable system messages

### DialogueSimulator
Orchestrates the multi-agent conversation:
- Manages speaker selection
- Distributes messages between agents
- Tracks conversation progress

### Helper Functions
- `generate_character_description()`: Creates AI character descriptions
- `generate_character_system_message()`: Sets up character system prompts
- `select_next_speaker()`: Implements round-robin speaker selection logic

## ⚙️ Configuration Options

All configuration is available through the sidebar:

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Characters | 2-5 | Harry, Ron, Hermione, Argus | AI agents participating in discussion |
| Response Word Limit | 30-100 | 50 | Maximum words per response |
| Session Length | 5-50 | 20 | Number of conversation turns |
| Moderator Name | Text | Moderator | Name of conversation moderator |
| Objective | Text | AI in Modern Society | Discussion topic |

## 📦 Dependencies

- `streamlit`: Web application framework
- `langchain`: LLM orchestration framework
- `langchain-openai`: OpenAI integration
- `openai`: OpenAI API client
- `python-dotenv`: Environment variable management

See `requirements.txt` for specific versions.

## 🎨 Customization

### Adding Custom Characters

Edit the `character_names` multiselect in the sidebar section to add new character options:

```python
character_names = st.multiselect(
    "Select Characters",
    options=["Harry", "Ron", "Hermione", "Argus", "Draco", "Luna", "Neville", "YourCharacter"],
    default=["Harry", "Ron", "Hermione", "Argus"],
)
```

### Modifying the UI Theme

The pastel color scheme is defined in the custom CSS section. Adjust the color variables to customize the appearance:

```css
:root {
    --pastel-pink: #FFD6E8;
    --pastel-blue: #C1E7FF;
    /* ... more colors ... */
}
```

## 🐛 Troubleshooting

### "API Key not found" error
- Ensure your OpenAI API key is valid and active
- Check that the key is properly set in `.streamlit/secrets.toml` or entered in the sidebar

### Slow character generation
- Character description generation uses LLM calls, which may take 10-30 seconds
- This is normal behavior on first load

### Out of memory errors
- Reduce the session length
- Use fewer characters
- Close other applications to free up memory

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs and issues
- Suggest new features
- Submit pull requests with improvements

## 📧 Support

For issues, questions, or suggestions, please open an issue in the project repository.

---

**Happy storytelling with your AI agents!** 🎭✨
