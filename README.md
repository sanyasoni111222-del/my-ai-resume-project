# AI Resume Analyzer & Interview Coach

A full-stack web app that compares your resume with a job description and builds a personalised interview preparation report using Google Gemini. It can also generate a job-tailored resume as a PDF.

**Live demo:** https://my-ai-resume-project-1.onrender.com

## Features

- **User accounts:** register, log in and log out with JWT authentication. Passwords are hashed with bcrypt, and logged-out tokens are blacklisted.
- **Resume upload:** upload a PDF resume (up to 3 MB), add a self-description, or both.
- **Match score:** see how well your profile fits the job, from 0 to 100.
- **Interview questions:** technical and behavioural questions, each with the interviewer's intention and a suggested answer.
- **Skill gap analysis:** missing skills, rated low, medium or high.
- **Road map:** a day-by-day preparation plan.
- **Tailored resume:** download an AI-written, ATS-friendly resume as a PDF.
- **Report history:** your earlier reports are saved to your account.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, React Router, Axios, SCSS |
| Backend | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| AI | Google Gemini (`@google/genai`) |
| Authentication | JSON Web Tokens, bcryptjs, cookies |
| File handling | Multer, pdf-parse, Puppeteer |

## How It Works

1. The user signs in and pastes a job description.
2. The user uploads a resume PDF or writes a self-description.
3. The backend extracts the resume text and sends it to Gemini with a fixed JSON schema.
4. The report is checked, saved in MongoDB and shown in the app.
5. For the resume download, Gemini writes the resume in HTML and Puppeteer converts it to PDF.

## Project Structure

```
├── backend/
│   ├── server.js                 # Starts the server and connects to MongoDB
│   ├── .puppeteerrc.cjs          # Chrome cache location for deployment
│   └── src/
│       ├── app.js                # Express app, CORS and routes
│       ├── config/               # Database connection and cookie settings
│       ├── controllers/          # Auth and interview logic
│       ├── middlewares/          # JWT check and file upload
│       ├── models/               # User, InterviewReport, token blacklist
│       ├── routes/               # API routes
│       └── services/
│           └── ai.service.js     # Gemini prompts and PDF generation
│
└── frontend/
    ├── index.html
    ├── vite.config.js            # Dev server and /api proxy
    └── src/
        ├── App.jsx
        ├── app.routes.jsx        # Page routes
        ├── lib/api.js            # Shared Axios instance
        ├── features/
        │   ├── auth/             # Login, register, protected routes
        │   └── interview/        # Home and report pages, hooks, API calls
        └── style/                # Shared styles
```

## Getting Started

### Prerequisites

- Node.js (a current LTS version) and npm
- A MongoDB database (local or MongoDB Atlas)
- A Google Gemini API key

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
FRONTEND_URL=http://localhost:5173
```

Start the server:

```bash
node server.js
```

The API runs at `http://localhost:3000`.

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. During development, `/api` requests are forwarded to the backend automatically.

## API Endpoints

| Method | Endpoint | Description | Login needed |
|---|---|---|---|
| POST | `/api/auth/register` | Create an account | No |
| POST | `/api/auth/login` | Log in | No |
| GET | `/api/auth/logout` | Log out and blacklist the token | No |
| GET | `/api/auth/get-me` | Get the current user | Yes |
| POST | `/api/interview/` | Generate a report (`multipart/form-data`) | Yes |
| GET | `/api/interview/` | List your reports | Yes |
| GET | `/api/interview/report/:interviewId` | Get one report | Yes |
| POST | `/api/interview/resume/pdf/:interviewReportId` | Download a tailored resume PDF | Yes |

Fields for generating a report: `jobDescription` (required), plus `resume` (PDF file) or `selfDescription`.

## Deployment

| Where | Variable | Value |
|---|---|---|
| Backend | `MONGO_URI`, `JWT_SECRET`, `GOOGLE_GENAI_API_KEY` | Your own secrets |
| Backend | `FRONTEND_URL` | Your deployed frontend address |
| Backend | `NODE_ENV` | `production` |
| Frontend | `VITE_API_URL` | Your deployed backend address, without a trailing slash |

## Author

**Sanya Soni**
[LinkedIn](https://linkedin.com/in/sanyasoni112)
