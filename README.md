# MentAura – AI Teacher

An intelligent and interactive educational platform powered by AI to provide personalized learning experiences.

## 🌟 Overview

MentAura is an AI-powered teacher system designed to provide personalized, adaptive learning experiences through natural conversation. The system uses advanced AI models, speech recognition, and dynamic content generation to create an engaging educational environment for users of all learning styles.

## ✨ Features

- **Multimodal Interaction**: Communicate via text, voice, and images
- **AI-Powered Learning**: Uses Google Gemini, with OpenAI as a fallback
- **Voice Technology**: Natural speech recognition and synthesis
- **Personalized Content**: Adapts to your learning style and preferences
- **Practice & Assessment**: Generate and evaluate practice questions
- **Learning Games**: Educational games to reinforce learning
- **Progress Tracking**: Monitor your learning journey
- **Responsive Interface**: Beautiful, modern UI with great UX

## 🏗️ Architecture

The project consists of two main components:

### Frontend
- HTML/CSS/JavaScript web interface
- Responsive design with modern UI
- Dynamic content rendering
- Real-time communication with backend

### Backend
- Flask-based RESTful API
- Firebase integration for authentication and data storage
- AI service integration (Gemini, OpenAI)
- Speech processing services
- Educational content generation

## 🛠️ Tech Stack

### Frontend
- HTML5, CSS3, JavaScript
- Modern UI with responsive design
- Font Awesome for icons
- Google Fonts

### Backend
- Python 3.10+
- Flask framework
- Firebase (Authentication & Firestore)
- Google AI (Gemini)
- OpenAI (fallback model and image generation)
- Speech processing (Google Cloud Speech, Edge TTS)
- OpenCV and Tesseract for reading text from images

## 📁 Project Structure

```
MentAura_Learning/
├── index.html                 # Landing page, login and sign-up
├── dashboard.html             # Main application
├── privacy.html, terms.html   # Legal pages
├── app.js, modal.js           # Landing page and login scripts
├── dashboard.js               # Dashboard logic
├── action-cards.js, customize-ai.js, popup.js, profile.js,
│   greeting-functionality.js, profile-dropdown-fix.js, tab-fix.js
│                              # Other dashboard scripts
├── styles.css, dash.css, css/ # Styles
├── images/                    # Logo
├── discord/                   # Community page opened from the dashboard
│
├── app.py                     # Main Flask server used by the web pages
├── config.py                  # Settings, reads .env
├── requirements.txt           # Python dependencies for app.py
├── run.bat, run.ps1           # Windows start scripts
├── firebase.json, firestore.* # Firestore rules and indexes
│
├── backend/                   # Modular API server (auth, learning, games)
│   ├── run.py, app.py         # Start script and Flask application
│   ├── routes/, services/     # API routes and business logic
│   ├── config/, utils/        # Configuration and helpers
│   ├── requirements.txt       # Python dependencies for this server
│   └── api_client.js, integration.js   # Scripts loaded by the web pages
│
├── Mentaura_forum-main/       # Separate forum page prototype
├── static/, templates/, frontend/, routes/, services/
│                              # Earlier versions, not used by the current pages
└── prototype screen shots/    # Screenshots of the prototype
```

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10+
- A Firebase project
- A Google Gemini API key (an OpenAI key is optional)
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract), only for image input

### 1. Start the server

From the project folder:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project folder:

```
GOOGLE_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key
```

Then run:

```bash
python app.py
```

The server runs at `http://localhost:5000`. Open `http://localhost:5000/health` to see which services are connected. For Firestore and Google speech, `app.py` looks for the Firebase service account JSON file in the project folder. Never commit that file or `.env`.

### 2. Start the web pages

In a second terminal, from the project folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. Use port 8000, because the server only accepts requests from that address.

### Optional: the modular backend

`backend/` is a separate server with the `/api/auth`, `/api/ai`, `/api/learning` and `/api/games` routes. It uses port 5000 too, so run only one server at a time. See `backend/README.md`.

## 🔧 Usage

1. Open `http://localhost:8000` to view the landing page
2. Navigate to the dashboard by clicking "START YOUR JOURNEY"
3. Log in or register to access personalized features
4. Interact with the AI through text, voice, or image inputs
5. Explore different learning modes, games, and customization options

## 📚 API Documentation

Main endpoints of `app.py`:

- `POST /api/process_text`: answer a text question
- `POST /api/process_voice`: answer a voice question
- `POST /process_input`: text, image or voice input
- `POST /practice_questions`: generate practice questions for a topic
- `POST /new_topic`: suggest a related topic
- `POST /generate_image`: generate an image
- `POST /learning_history` and `POST /save_progress`: read and save progress
- `GET /health` and `GET /api/services`: server and service status

For the endpoints of the modular server, see `backend/README.md`.
