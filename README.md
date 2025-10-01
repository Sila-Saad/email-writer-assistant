# Email Writer Assistant

An **AI-powered email assistant** that generates smart email replies using the **Google Gemini API**.  

The project is divided into three components:  

- **Spring Boot Backend (`email-writer-sb`)** → Handles prompt building and communicates with the Gemini API.  
- **React Frontend (`email-writer-react`)** → A testing UI for generating replies with tone selection.  
- **Chrome Extension (`email-writer-ext`)** → Integrates directly into Gmail for AI-assisted replies (without tone selection).  

---

## Features  

- AI-generated email replies.  
- Tone selection (via React frontend).  
- Gmail integration through a Chrome extension.  
- Secure API configuration using `.env`.  

---

## Tech Stack  

- **Backend:** Java 17+, Spring Boot, Maven  
- **Frontend:** React + Vite, Node.js 18+  
- **Extension:** Chrome (Manifest v3, Content Scripts)  
- **AI API:** Google Gemini  

---

# Setup Instructions

## 1. Clone the Repository

```bash
git clone hhttps://github.com/Sila-Saad/email-writer-assistant.git
cd email-writer-assistant
````

---

## 2. Backend Setup (Spring Boot)

### a. Create `.env` file

Inside `email-writer-sb/` create a file named `.env`:

```env
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_URL=https://your-gemini-endpoint.example.com
```

### b. Get Gemini API Key and URL

* Sign in to **[Google AI Studio](https://aistudio.google.com/)**
* Create a new API key from the **Gemini API** section
* Copy the **API key** and paste it in `.env`
* Use the Gemini endpoint URL provided (example:
  `https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent`)

### c. Run Backend

```bash
cd email-writer-sb
mvn spring-boot:run
```
---

## 3. Frontend Setup (React + Vite)

```bash
cd email-writer-react
npm install
npm run dev
```
---

## 4. Chrome Extension Setup

1. Open Chrome and go to **chrome://extensions/**
2. Enable **Developer Mode** (toggle in top-right)
3. Click **Load unpacked**
4. Select the `email-writer-ext` folder
5. Open Gmail → compose or reply → you will see the AI reply button


