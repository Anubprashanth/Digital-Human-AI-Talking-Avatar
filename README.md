🤖 Digital Human – AI Talking Avatar
📌 Overview

Digital Human is an AI-powered interactive avatar capable of both listening and speaking in real time. The system combines large language models, speech technologies, and lip-sync animation to create a realistic conversational experience.

The avatar generates intelligent responses, converts them to natural speech, and synchronizes facial animations to match the audio output — creating a lifelike digital character.

🧠 Core Intelligence

The project uses a structured AI pipeline where the avatar personality and response format are controlled through a prompt-driven architecture.

The main configuration:

Loads environment variables using dotenv

Defines a structured prompt template

Configures the chat model via LangChain

Parses AI output into animation-ready JSON

🔹 Key Responsibilities of the Code

The provided code performs four major functions:

Environment Setup
Uses the dotenv library to securely load API keys and configuration values required for OpenAI services.

Prompt Engineering
Builds a structured conversation template using ChatPromptTemplate.
This ensures the avatar responds in a controlled JSON format including:

spoken text

facial expression

animation type

Model Configuration
Initializes the chat model using ChatOpenAI.
If no model is specified, it defaults to the Davinci model with controlled temperature for stable responses.

Structured Output Parsing
Uses StructuredOutputParser with Zod schema validation to guarantee the AI response matches the expected animation format — which is essential for realistic avatar behavior.

🎭 Response Format

The system generates a sequence of messages containing:

🗣️ text to speak

🙂 facial expression

🎬 animation

🔊 generated audio

👄 lip-sync metadata

This structured approach allows the avatar to appear expressive and natural during conversations.

⚙️ System Workflows

The platform supports two interaction modes depending on user input.

📝 Text Input Workflow

User enters text

Text is processed by the GPT model

Response is converted to speech via ElevenLabs

Audio is analyzed by Rhubarb Lip-Sync

Viseme data synchronizes avatar lip movement

✅ Best for chat-based interaction

🎤 Audio Input Workflow

User submits voice input

Whisper converts speech → text

GPT processes the text

ElevenLabs generates speech

Rhubarb produces viseme metadata

Avatar lip movements are synchronized

✅ Best for voice conversations

🏗️ Tech Stack

LangChain

OpenAI GPT

OpenAI Whisper

ElevenLabs TTS

Rhubarb Lip-Sync

React / Three.js frontend

Tailwind CSS

🚀 Getting Started
✅ Prerequisites

Before running the project, ensure you have:

OpenAI API key

ElevenLabs API key

Rhubarb Lip-Sync installed

FFmpeg installed

Node.js and Yarn

🔧 Installation Steps

1️⃣ Clone the repository

git clone https://github.com/asanchezyali/talking-avatar-with-ai.git

2️⃣ Navigate to project

cd digital-human

3️⃣ Install dependencies

yarn

4️⃣ Configure environment variables

Create:

/apps/backend/.env

Add:

# OPENAI
OPENAI_MODEL=<YOUR_GPT_MODEL>
OPENAI_API_KEY=<YOUR_OPENAI_API_KEY>

# ElevenLabs
ELEVEN_LABS_API_KEY=<YOUR_ELEVEN_LABS_API_KEY>
ELVEN_LABS_VOICE_ID=<YOUR_ELEVEN_LABS_VOICE_ID>
ELEVEN_LABS_MODEL_ID=<YOUR_ELEVEN_LABS_MODEL_ID>

5️⃣ Run development server

yarn dev

Open:

👉 http://localhost:5173/

✨ Key Features

🧠 AI-generated intelligent responses

🎤 Speech-to-text via Whisper

🔊 Natural voice synthesis

👄 Real-time lip synchronization

🎭 Emotion-aware facial expressions

⚡ Interactive conversational avatar

📈 Future Improvements

🔄 Real-time streaming responses

🌐 Multi-language support

📱 Mobile optimization

🎨 More expressive animations