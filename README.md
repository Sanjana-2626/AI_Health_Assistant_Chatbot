# 🩺 Health Assistant Chatbot

## 📌 Project Overview

The **Health Assistant Chatbot** is an AI-powered chatbot developed using Python and Streamlit that provides users with general health-related information and guidance.

Users can ask health-related questions and receive responses generated using the Groq API. The chatbot is designed to answer only health-related queries and politely reject unrelated questions.

The application provides a simple and interactive interface where users can communicate with the chatbot and maintain conversation history during a session.

## ✨ Features

- **AI-Powered Responses:** Generates answers using the Groq API.
- **Health-Related Queries Only:** Restricts chatbot responses to health-related topics.
- **Interactive Interface:** Simple and user-friendly interface built with Streamlit.
- **Conversation History:** Maintains previous messages during the session.
- **Clear Chat Option:** Allows users to clear the conversation.
- **Medical Disclaimer:** Provides general health information without claiming to diagnose or replace professional medical advice.
- **Error Handling:** Displays appropriate error messages when the API request fails.

## 🛠️ Technologies Used

- Python
- Streamlit
- Groq API
- python-dotenv

## 📂 Project Structure

```text
Health-Assistant-Chatbot/
│
├── Health_assistant.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Navigate to the Project Directory

```bash
cd your-repository-name
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the API Key

Create a `.env` file in the project directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from the [Groq Console](https://console.groq.com/).

**Note:** Never upload your `.env` file or API key to GitHub.

### 5. Run the Application

```bash
streamlit run Health_assistant.py
```

The application will open in your default web browser.

## 📦 Requirements

Add the following dependencies to your `requirements.txt` file:

```text
streamlit
python-dotenv
groq
```

## 💡 How It Works

1. The user enters a health-related question in the chatbot interface.
2. The application receives the user's input through Streamlit.
3. The system prompt ensures that the chatbot follows health-related response guidelines.
4. The conversation is sent to the Groq API.
5. The AI model generates a response.
6. The response is displayed in the Streamlit interface.
7. Previous conversations are maintained using Streamlit session state.

## ⚠️ Disclaimer

This chatbot is designed for informational and educational purposes only. It does not provide medical diagnoses, prescriptions, or professional medical advice. Users should consult qualified healthcare professionals for medical concerns.

In case of a medical emergency, seek immediate medical assistance.

## 🚀 Future Enhancements

- Integration of voice-based interaction.
- Support for multiple languages.
- Improved health information retrieval.
- User authentication and personalized chat history.
- Integration with trusted medical information sources.

## 👩‍💻 Author

**Sanjana Mooram**

GitHub: [Your GitHub Profile](https://github.com/Sanjana-2626)

---

⭐ If you find this project useful, consider giving this repository a star!
