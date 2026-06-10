# IELTS Writing Practice App

An AI-powered learning platform designed to help students improve their IELTS Writing skills through real-time assessment, detailed feedback, and interactive practice.

## Features

### For Teachers (Admin)
- 🎓 Create and manage classes
- 📝 Assign writing tasks (Task 1 & Task 2)
- 👁️ Monitor student progress with detailed analytics
- 📚 Manage vocabulary topics and spelling exercises
- 🛡️ Fraud detection monitoring (tab switching, copy-paste)
- 📊 View error history and student improvements

### For Students
- ✍️ Two-phase writing practice:
  - **Phase 1**: Sentence-by-sentence practice with AI feedback
  - **Phase 2**: Full essay composition using corrected sentences
- 🤖 Real-time AI assessment with:
  - Grammar error detection
  - Spelling mistakes identification
  - Detailed explanations
  - Suggested corrections
- 📖 Spelling practice module with:
  - Vocabulary learning (10-20 words per topic)
  - Spelling quizzes
  - Example sentences
  - Progress tracking
- 📚 Error history review and revision
- 🔐 Secure login with Google OAuth

### Security Features
- 🛡️ Tab switching detection and logging
- 🚫 Copy-paste prevention
- ⚠️ Fraud alerts and history tracking
- 🔐 JWT authentication
- 🔒 Rate limiting

## Technology Stack

### Frontend
- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS + shadcn/ui
- **State Management**: Zustand / React Query
- **Real-time**: WebSocket

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **Authentication**: Google OAuth 2.0 + JWT
- **AI Integration**: OpenAI API (GPT-4o mini)
- **Validation**: Joi / Zod

### DevOps
- **Containerization**: Docker
- **Development**: Docker Compose
- **CI/CD**: GitHub Actions

## Project Structure

```
ielts-writing-practice/
├── frontend/                    # Next.js application
│   ├── app/                    # App router pages
│   ├── components/             # React components
│   ├── lib/                    # Utilities and helpers
│   ├── public/                 # Static assets
│   ├── hooks/                  # Custom React hooks
│   └── package.json
├── backend/                    # Express.js API
│   ├── routes/                # API routes
│   ├── controllers/           # Route controllers
│   ├── models/                # MongoDB schemas
│   ├── middleware/            # Custom middleware
│   ├── services/              # Business logic
│   ├── utils/                 # Helper functions
│   └── package.json
├── docs/                      # Documentation
├── .github/                   # GitHub Actions workflows
├── docker-compose.yml         # Local development setup
└── .gitignore
```

## Installation

### Prerequisites
- Node.js 18+
- MongoDB 5.0+
- Docker & Docker Compose (optional)

### Development Setup

1. Clone the repository
```bash
git clone https://github.com/datdt1611-dev/ielts-writing-practice.git
cd ielts-writing-practice
```

2. Using Docker (Recommended)
```bash
docker-compose up
```

3. Manual Setup

**Frontend**:
```bash
cd frontend
npm install
npm run dev
```

**Backend**:
```bash
cd backend
npm install
npm run dev
```

## Environment Variables

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your_google_client_id
```

### Backend (.env)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ielts-writing
JWT_SECRET=your_jwt_secret
OPENAI_API_KEY=your_openai_api_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

## API Documentation

See [API Docs](./docs/API.md) for complete API specifications.

## Database Schema

See [Database Schema](./docs/DATABASE.md) for MongoDB collections structure.

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

MIT License

## Contact & Support

For issues or questions, please create an issue on GitHub.
