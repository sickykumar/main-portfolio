<div align="center">

# 3D AI Developer Portfolio & Secure Admin Portal

**An interactive MERN-stack personal portfolio featuring glassmorphic 3D spring-tilt UI, holographic video backdrops, vector academic transcripts, Gemini AI project search, and a passcode-protected Admin CRUD portal.**

[![Live Portfolio](https://img.shields.io/badge/Live-Vercel_App-10b981?style=for-the-badge&logo=vercel&logoColor=white)](https://main-portfolio-sand-iota.vercel.app/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-F97316?style=for-the-badge&logo=googlegemini&logoColor=white)](https://deepmind.google/technologies/gemini/)

[**View Live Portfolio**](https://main-portfolio-sand-iota.vercel.app/) · [**Report Bug**](https://github.com/sickykumar/main-portfolio/issues) · [**Request Feature**](https://github.com/sickykumar/main-portfolio/issues)

</div>


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/a019c3c3-b522-4b29-ac11-5f40da3cd9fd" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e41891fd-8fc1-4d30-9b7b-c812231dc1c5" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/3953ce5d-d9f6-4eca-a245-b96c877e455d" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/1239e1ff-a468-463f-838b-08348753b1a6" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/78d19faa-b354-4ee9-bee8-4ad7b402565c" />

---

## Key Features & Visual Mechanics

| Section / Route | Highlights |
| --- | --- |
| **3D Spring-Tilt Cards** | Mouse-tracked `useMotionValue` + `useSpring` physics with parallax Z-depth buttons and interactive mock-browser fallbacks |
| **About (`/about`)** | 3D tilt hero avatar synced with day/night backdrops, animated milestone counters, and grouped tech stack badges |
| **Education (`/education`)** | Class 10, Diploma & B.Tech CSE cards opening crisp DOM-rendered vector transcripts with verification watermarks and privacy redaction |
| **Projects (`/projects`)** | Dynamic MongoDB-backed project catalog with full tag filtering and Gemini 2.5 Flash AI project matchmaker |
| **Admin (`/sicky-admin`)** | Passcode-guarded (`ADMIN_PASSCODE`) CRUD dashboard with Base64 PDF resume upload to MongoDB and signed Cloudinary image uploads |
| **Theme Video Backdrops** | Dark mode (`hologram_bg.mp4`) and color-tuned Light mode (`hologram_day.mp4`) ambient particle loops |

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, React Router 7, Tailwind CSS 3, Framer Motion 12, Lenis, Lucide React |
| **Backend** | Node.js, Express 5, Mongoose 8, Helmet, CORS, Express Rate Limit, Express Validator, Compression, Nodemailer |
| **AI, Cloud & Analytics** | Google Gemini 2.5 Flash, Cloudinary (signed uploads), Vercel Analytics & Speed Insights, Microsoft Clarity, GA4 |

---

## Project Structure

```text
main-portfolio/
├── .agents/
│   └── AGENTS.md        # Project guidelines
├── backend/
│   ├── config/          # Database configuration
│   ├── middleware/      # Passcode token validation
│   ├── models/          # Mongoose schemas (Project, Profile)
│   ├── routes/          # Express REST API routes
│   ├── seed/            # Database seeding scripts
│   └── server.js        # Backend entry point
├── frontend/
│   ├── public/          # Static videos, icons & assets
│   └── src/
│       ├── api/         # Centralized API client
│       ├── components/  # Reusable UI & 3D visual components
│       ├── data/        # Static about & education data
│       ├── pages/       # About, Education, Projects, Blog & Admin
│       ├── routes/      # Route configuration
│       └── App.jsx      # Router & theme wrapper
└── vercel.json          # Vercel deployment configuration
```

---

## Getting Started (Local Development)

### 1. Clone the repository

```bash
git clone https://github.com/sickykumar/main-portfolio.git
cd main-portfolio
```

### 2. Backend setup

Create `backend/.env`:

```env
MONGODB_URI=your_mongodb_connection_string
PORT=5000
ADMIN_PASSCODE=your_custom_passcode
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret
```

Install dependencies, seed, and start:

```bash
cd backend
npm install
npm run seed
npm run dev
```

### 3. Frontend setup

```bash
cd ../frontend
npm install
npm run dev
```

- Backend API: `http://localhost:5000`
- Frontend App: `http://localhost:5173`

---

## Author

Created by **[Sicky Kumar](https://sickykumar.in)** · Live Portfolio: **[main-portfolio-sand-iota.vercel.app](https://main-portfolio-sand-iota.vercel.app/)**
