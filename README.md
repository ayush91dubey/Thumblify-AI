# Thumblify — AI Thumbnail Generator

Thumblify is a full-stack web application that helps content creators generate professional, click-worthy YouTube thumbnails in seconds using AI. Simply describe your video, pick a style and color scheme, and let Gemini's image generation model create a stunning thumbnail tailored to maximize click-through rate.

 ✨ Features

-  AI-generated thumbnails powered by **Google Gemini**
-  Multiple style presets — Bold & Graphic, Tech/Futuristic, Minimalist, Photorealistic, Illustrated
-  Customizable color schemes (vibrant, sunset, neon, monochrome, and more)
-  Secure authentication with JWT-based sessions
-  Image hosting via **Cloudinary**
-  Real-time data storage with **Firebase Firestore**
-  Fully responsive, modern UI built with **React + Tailwind CSS**

 Tech Stack

**Frontend:** React, TypeScript, Vite, Tailwind CSS, Axios, React Router  
**Backend:** Node.js, Express, TypeScript  
**Database:** Firebase Firestore  
**Auth:** JWT (JSON Web Tokens) with HTTP-only cookies  
**AI:** Google Gemini (Image Generation)  
**Storage:** Cloudinary  

 Getting Started

1. Clone the repository
2. Install dependencies in both `client` and `server` folders
3. Set up your `.env` files with Firebase credentials, Gemini API key, and Cloudinary URL
4. Run the backend: `npm run server`
5. Run the frontend: `npm run dev`

 📌 Status

Actively in development 🚧
