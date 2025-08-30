# Smart Farming Assistant

A comprehensive farming assistant application with AI-powered crop recommendations, weather integration, and multilingual support.

## Project Structure

```
Lang/
├── frontend/          # React Native mobile app
│   ├── app/          # Main application screens
│   ├── components/   # Reusable UI components
│   ├── lib/          # Utility libraries
│   └── assets/       # Images, fonts, etc.
└── Backend/          # Python FastAPI server
    ├── ChatBot_fixed.py  # Main API server
    ├── Weather.py        # Weather data integration
    ├── prompt.py         # AI prompt templates
    ├── index.py          # Crop recommendation logic
    └── crop_data.json    # Crop database
```

## Features

### Frontend (React Native)
- 🤖 **AI Chat Interface** - Interactive farming assistant
- 🌍 **Multilingual Support** - Punjabi and English
- 🔊 **Text-to-Speech** - Audio responses for accessibility
- 📱 **Cross-platform** - iOS and Android support
- 🎨 **Modern UI** - Clean, intuitive design

### Backend (FastAPI)
- 🧠 **AI Integration** - Google Gemini for intelligent responses
- 🌤️ **Weather API** - Real-time weather data
- 🌾 **Crop Recommendations** - Data-driven farming advice
- 🗄️ **MongoDB Storage** - Chat history and data persistence
- 🔊 **TTS Service** - Text-to-speech conversion

## Setup Instructions

### Backend Setup

1. **Navigate to Backend folder:**
   ```bash
   cd Backend
   ```

2. **Install dependencies:**
   ```bash
   pip install fastapi uvicorn motor python-dotenv google-generativeai gtts requests pandas
   ```

3. **Create .env file:**
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   MONGO_URI=mongodb://localhost:27017/
   ```

4. **Start the server:**
   ```bash
   python ChatBot_fixed.py
   ```

### Frontend Setup

1. **Navigate to Frontend folder:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

## API Endpoints

- `GET /` - Health check
- `POST /api/ask` - Chat with AI assistant
- `POST /api/tts` - Text-to-speech conversion
- `GET /api/crop` - Get crop recommendations

## Technologies Used

### Frontend
- React Native
- Expo
- TypeScript
- Expo Audio (for TTS playback)

### Backend
- FastAPI
- Google Generative AI (Gemini)
- MongoDB with Motor
- OpenWeatherMap API
- gTTS (Google Text-to-Speech)

## Environment Variables

Create a `.env` file in the Backend folder:

```env
GEMINI_API_KEY=your_google_gemini_api_key
MONGO_URI=mongodb://localhost:27017/
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.
