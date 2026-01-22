# Farm Connect – Full-Stack Agriculture Marketplace

A modern full-stack web application connecting farmers directly with buyers. Built with **React**, **Node.js**, **Express**, **MySQL**, and **Tailwind CSS**.

Farmers can list crops, manage inventory, receive orders, and interact with the community. Buyers can browse fresh produce, place orders, and stay updated with market prices and alerts.

Live Demo (Frontend): https://farmconnect-123.vercel.app  
Backend API: (replace with your deployed backend URL once live)

## Features

### 🌾 Core Marketplace
- Farmers add crops with photos, descriptions, category, price & quantity
- Buyers browse, search, filter by category, and place orders
- Real-time stock reduction after purchase
- Permanent profile photos & bio

### 📈 Market Intelligence
- Live weather widget (OpenWeatherMap API)
- Daily mandi prices (AgMarkNet-inspired data)

### 🔔 Alerts & Community
- Real-time alerts (weather, market, pest) with image upload & priority
- Community forum with threads, nested replies, likes & real-time comments

### 👤 User Roles & Admin
- Role-based access: Buyer, Farmer, Admin
- Admin dashboard: stats, top crops chart, recent orders, user list
- Secure JWT authentication

### Other Highlights
- Beautiful village background + glassmorphism cards
- Responsive & mobile-friendly design
- Email notifications for orders
- Free deployment (Vercel + Cyclic / Railway / Render / Fly.io)

## Tech Stack

- **Frontend**: React, Tailwind CSS, React Hot Toast, Axios
- **Backend**: Node.js, Express, MySQL, JWT, Multer (file upload)
- **Database**: MySQL
- **Deployment**: Vercel (frontend), Cyclic/Railway/Render (backend), PlanetScale/ElephantSQL (DB)
- **Real-time**: Socket.io (for alerts & comments)
- **External APIs**: OpenWeatherMap (weather)


