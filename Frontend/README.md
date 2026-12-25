# SigmaChatGPT 🤖

An AI-powered chatbot built using React, Node.js, Express, MongoDB, and the OpenAI API.

## 🚀 Live Demo

- **Frontend:** https://sigma-chat-gpt.vercel.app/
- **Backend:** https://sigmachatgpt-backend.onrender.com

## 📌 About the Project

SigmaChatGPT is a full-stack AI chatbot application that allows users to interact with an AI assistant and receive intelligent responses. It uses the OpenAI API to generate responses and MongoDB Atlas to store conversation history.

## ✨ Features

- AI-powered real-time chat responses
- Chat history management
- MongoDB database integration
- OpenAI API integration
- Responsive user interface
- Full-stack application architecture

## 🛠️ Technologies Used

**Frontend**
- React.js
- Vite
- JavaScript
- CSS

**Backend**
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- OpenAI API

**Deployment**
- Vercel (Frontend)
- Render (Backend)

## ⚙️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/md-tarik-izhar/SigmaChatGPT.git
```

### 2. Open the project folder

```bash
cd SigmaChatGPT
```

### 3. Setup Backend

```bash
cd Backend
npm install
```

Create a `.env` file inside the Backend folder:

```env
MONGODB_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_api_key
```

Start the backend:

```bash
node server.js
```

### 4. Setup Frontend

Open another terminal:

```bash
cd Frontend
npm install
```

Create a `.env` file inside the Frontend folder:

```env
VITE_API_URL=http://localhost:8080
```

Start the frontend:

```bash
npm run dev
```

## 👨‍💻 Author

**Md Tarik Izhar**

- GitHub: [md-tarik-izhar](https://github.com/md-tarik-izhar)

---

⭐ If you like this project, consider giving it a star!