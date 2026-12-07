# SigmaChatGPT 🤖

An AI-powered chatbot application inspired by ChatGPT, built using React, Node.js, Express, MongoDB and OpenAI API.

## 🌐 Live Demo

[Visit SigmaChatGPT](https://sigma-chat-gpt.vercel.app/)

## ✨ Features

- AI-powered conversations using OpenAI API
- Create new chat threads
- View previous conversations
- Persistent chat history using MongoDB
- Responsive chat interface
- Markdown rendering for AI responses

## 🛠️ Tech Stack

**Frontend**
- React.js
- Vite
- JavaScript
- CSS

**Backend**
- Node.js
- Express.js
- OpenAI API

**Database**
- MongoDB Atlas
- Mongoose

**Deployment**
- Vercel (Frontend)
- Render (Backend)

## 📂 Project Structure

```text
SigmaChatGPT/
├── Backend/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── server.js
│
├── Frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/md-tarik-izhar/SigmaChatGPT.git
cd SigmaChatGPT
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the Backend folder:

```env
OPENAI_API_KEY=your_openai_api_key
MONGODB_URI=your_mongodb_connection_string
```

Start the backend using the start command configured in Backend/package.json.

### 3. Frontend Setup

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

## 🚀 Deployment

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas

## 👨‍💻 Developer

**Md Tarik Izhar**

- GitHub: [md-tarik-izhar](https://github.com/md-tarik-izhar)
- LinkedIn: [md-tarik-izhar](https://www.linkedin.com/in/md-tarik-izhar/)

---

⭐ If you like this project, consider giving it a star!
