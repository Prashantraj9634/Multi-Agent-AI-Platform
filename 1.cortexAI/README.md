# CortexAI — Multi-Agent AI Platform

CortexAI is a full-stack AI workspace that brings multiple task-focused AI capabilities into one chat interface. A LangGraph workflow routes requests to specialist agents for chat, web search, coding, PDF generation, PowerPoint generation, image generation, PDF question-answering (RAG), and image analysis.

The application uses a React frontend and a Node.js/Express backend split into gateway, authentication, chat, agent, and billing services. MongoDB stores application records; Redis supports sessions, conversation context, and rate limiting; Qdrant provides vector search for uploaded PDFs; and Amazon S3 stores generated files for temporary download.

> The application is located in the 1.cortexAI/ folder inside this repository. Run commands from the folder specified below.

## Features

### AI agents

| Capability | What it does |
|---|---|
| Chat | Answers general questions using an LLM and recent conversation history. |
| Web search | Uses Tavily Search (up to five results, with image results enabled); the chat agent uses the results to formulate an answer. |
| Coding | Classifies requests as generation, review, explanation, debugging, optimization, conversion, or documentation. Generation returns project files; other tasks return Markdown. |
| PDF generation | Generates structured content, renders a PDF with PDFKit, uploads it to S3, and returns a signed download link. |
| PowerPoint generation | Creates a PPTX presentation with PptxGenJS, uploads it to S3, and returns a signed download link. |
| Image generation | Creates a detailed image prompt, requests an image from the Pollinations image endpoint, stores it in S3, and returns a signed link. |
| PDF Q&A (RAG) | Parses an uploaded PDF, chunks and embeds its text, retrieves relevant passages from Qdrant, and answers from that context. |
| Image analysis | Sends an uploaded image and the user's question to Gemini for visual analysis, text extraction, and chart/table explanation. |

### Workspace and platform

- Google sign-in using Firebase Authentication and Firebase Admin token verification.
- HTTP-only session cookie backed by Redis.
- Persistent conversations and messages using MongoDB.
- Redis-backed conversation memory (the memory helper trims appended history to the latest 20 messages).
- Automatic agent routing or manual selection in the chat UI.
- PDF and image uploads (Multer accepts PDF/image MIME types, up to 20 MB).
- Code artifact panel using Monaco Editor, with copy support and an HTML preview when an index.html artifact is generated.
- Credit-based usage limits and Razorpay checkout.
- Dockerfiles for backend services and Docker Compose for Redis.
- A GitHub Actions workflow intended for AWS ECR, ECS, S3, and CloudFront deployment. See Deployment before using it.

## How it works

1. The user signs in with Google. The frontend obtains a Firebase ID token and sends it to the auth service.
2. The auth service verifies the token, finds or creates the MongoDB user, creates a Redis session, and sets an HTTP-only cookie.
3. The frontend sends requests to the Express API gateway. Protected routes validate the session in Redis; the gateway forwards the user ID to downstream services in the x-user-id header.
4. The agent service invokes the LangGraph workflow. In automatic mode, uploaded PDFs route to PDF RAG and uploaded images route to image analysis. Other prompts are classified by an LLM. A manually selected agent bypasses automatic routing.
5. The selected agent processes the request. The search path runs Search first and then Chat, which uses the search results.
6. Messages are persisted by the chat service. Generated documents and images are stored in S3 and returned as signed URLs. The agent service requests credit deduction from the auth service.

## Architecture

| Service | Responsibility | Port exposed by Dockerfile |
|---|---|---:|
| Gateway | CORS, logging, cookie parsing, session protection, and API proxying | 8000 |
| Auth | Firebase token verification, users, sessions, and credit updates | 8001 |
| Chat | Conversation and message CRUD | 8002 |
| Agent | LangGraph, specialist agents, uploads, RAG, and artifact generation | 8003 |
| Billing | Razorpay orders, signature verification, and plan updates | 8004 |
| Redis | Shared session, cache, memory, and rate-limit store | 6379 |
| Frontend | React application served by Vite in development | 5173 by default |

The application flow is:

    React frontend
        |
    Express API Gateway ---- Redis (session validation)
        |
        +---- Auth Service ---- MongoDB
        +---- Chat Service ---- MongoDB
        +---- Agent Service --- LangGraph Router
        |                         +-- Chat
        |                         +-- Search -> Chat
        |                         +-- Coding
        |                         +-- PDF / PPT generation
        |                         +-- Image generation
        |                         +-- PDF RAG -> Qdrant
        |                         +-- Image analysis
        |                         +-- S3 for generated files
        +---- Billing Service - Razorpay / MongoDB

## Technology stack

**Frontend:** React 19, Vite, Redux Toolkit, Tailwind CSS 4, Axios, Firebase Authentication, Monaco Editor, React Markdown, Motion, Lucide React.

**Backend:** Node.js (ES modules), Express 5, Mongoose/MongoDB, Redis/ioredis, Multer, PDF Parse, PDFKit, PptxGenJS, Firebase Admin.

**AI and retrieval:** LangChain JS, LangGraph, Groq, OpenRouter, Google Gemini, Google Generative AI embeddings, Qdrant, Tavily Search.

**Infrastructure:** AWS SDK for JavaScript v3, S3, Docker, Docker Compose, GitHub Actions, Amazon ECR, ECS, and CloudFront.

### Models configured in source

| Purpose | Provider / model |
|---|---|
| Chat and search answer generation | Groq — openai/gpt-oss-120b |
| Coding | OpenRouter — deepseek/deepseek-chat |
| Uploaded-image analysis | Gemini — gemini-2.5-flash |
| Other agent tasks and router classification | Default Groq model — openai/gpt-oss-120b |
| PDF embeddings | Google — gemini-embedding-001 |

Image generation uses the Pollinations image endpoint after the LLM prepares the image prompt.

## Project structure

    Multi-Agent-AI-Platform/
    └── 1.cortexAI/
        ├── .github/workflows/deploy.yml
        ├── .gitignore
        ├── backend/
        │   ├── docker-compose.yml
        │   ├── package.json
        │   ├── gateway/              # API gateway, auth middleware, proxy
        │   ├── services/
        │   │   ├── auth/             # Firebase verification, users, sessions
        │   │   ├── chat/             # Conversations and messages
        │   │   ├── agent/            # LangGraph, agents, RAG, file generation
        │   │   └── billing/          # Razorpay and plans
        │   └── shared/redis/         # Shared Redis client
        └── frontend/
            ├── src/components/       # Chat UI, sidebar, billing, artifacts
            ├── src/features/         # API calls and async operations
            ├── src/pages/
            ├── src/redux/            # User, conversation, message state
            ├── utils/                # Axios and Firebase setup
            └── package.json

## Prerequisites

- Node.js and npm.
- MongoDB (local or hosted).
- Redis (the included Compose file can start Redis locally).
- A Qdrant instance and URL for PDF retrieval.
- A Firebase project: frontend web-app configuration and an Admin service-account JSON file.
- API keys for Groq, OpenRouter, Google Generative AI, and Tavily.
- AWS region, credentials, and an S3 bucket for generated files.
- Razorpay API keys for paid plans.

The included Docker Compose file starts Redis only. MongoDB and Qdrant must be provisioned separately.

## Environment configuration

Each Node service calls dotenv from its working directory. Create the relevant .env file in each service directory. Do not commit .env files, API keys, Firebase service-account JSON, or AWS credentials.

| File location | Required variables |
|---|---|
| backend/gateway/.env | PORT=8000, FRONTEND_URL, AUTH_SERVICE, CHAT_SERVICE, AGENT_SERVICE, BILLING_SERVICE, REDIS_URL |
| backend/services/auth/.env | PORT=8001, MONGODB_URI, REDIS_URL |
| backend/services/chat/.env | PORT=8002, MONGODB_URI |
| backend/services/agent/.env | PORT=8003, MONGODB_URI, REDIS_URL, AUTH_SERVICE, CHAT_SERVICE, GROQ_API_KEY, OPENROUTER_API_KEY, GOOGLE_API_KEY, TAVILY_API_KEY, QDRANT_URL, AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_KEY, AWS_BUCKET_NAME |
| backend/services/billing/.env | PORT=8004, MONGODB_URI, AUTH_SERVICE, RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET |
| frontend/.env | VITE_SERVER_URL, VITE_FIREBASE_API_KEY, VITE_RAZORPAY_KEY_ID |

Typical local service URLs:

    FRONTEND_URL=http://localhost:5173
    AUTH_SERVICE=http://localhost:8001
    CHAT_SERVICE=http://localhost:8002
    AGENT_SERVICE=http://localhost:8003
    BILLING_SERVICE=http://localhost:8004
    REDIS_URL=redis://localhost:6379
    VITE_SERVER_URL=http://localhost:8000

Use your own MongoDB connection string, Qdrant URL, and provider credentials.

The auth service imports the Firebase Admin file from backend/services/auth/serviceAccountKey.json. Place the private service-account file there locally; never commit it. The frontend Firebase configuration is in frontend/utils/firebase.js. The agent S3 client reads AWS_SECRET_KEY, while the deployment workflow separately references the GitHub secret AWS_SECRET_ACCESS_KEY.

## Local setup

### 1. Clone the repository

    git clone https://github.com/Prashantraj9634/Multi-Agent-AI-Platform.git
    cd Multi-Agent-AI-Platform/1.cortexAI

### 2. Start Redis

From 1.cortexAI/backend:

    docker compose up -d redis

### 3. Install backend dependencies

From 1.cortexAI/backend:

    npm install
    cd gateway && npm install && cd ../..
    cd services/auth && npm install && cd ../..
    cd services/chat && npm install && cd ../..
    cd services/agent && npm install && cd ../..
    cd services/billing && npm install

Create the service .env files and add the Firebase Admin service-account file before starting the services.

### 4. Start backend services

Run each command in a separate terminal, from the directory shown:

    # 1.cortexAI/backend/gateway
    npm run dev

    # 1.cortexAI/backend/services/auth
    npm run dev

    # 1.cortexAI/backend/services/chat
    npm run dev

    # 1.cortexAI/backend/services/agent
    npm run dev

    # 1.cortexAI/backend/services/billing
    npm run dev

Start MongoDB and Redis first. The package scripts use Nodemon for development and npm start for normal startup.

### 5. Start the frontend

From 1.cortexAI/frontend:

    npm install
    npm run dev

Open the local URL printed by Vite (normally http://localhost:5173). Enable Google sign-in in Firebase, add the frontend host to Firebase authorized domains, and make sure VITE_SERVER_URL points to the gateway.

### 6. Build the frontend

From 1.cortexAI/frontend:

    npm run build

The static production build is written to frontend/dist.

## API overview

The frontend communicates with the gateway, which proxies requests to the relevant service.

| Gateway endpoint | Method | Purpose |
|---|---|---|
| /api/auth/login | POST | Verify Firebase ID token and create a session. |
| /api/auth/logout | GET | Clear the session. |
| /api/me | GET | Return the authenticated user. |
| /api/chat/create-conversation | GET | Create a conversation. |
| /api/chat/get-conversations | GET | List conversations. |
| /api/chat/update-conversation | POST | Update a conversation title. |
| /api/chat/save-message | POST | Persist a message (also used internally by the agent service). |
| /api/chat/get-messages/:conversationId | GET | Retrieve messages for a conversation. |
| /api/agent/chat | POST | Submit a prompt, conversation ID, agent selection, and optional file. |
| /api/billing/create | POST | Create a Razorpay order. |
| /api/billing/verify | POST | Verify payment signature and apply plan credits. |

The agent chat endpoint accepts multipart/form-data fields prompt, conversationId, and agent. The optional upload field is named file.

## Usage, limits, and plans

**Agent selection:** The UI offers Auto, Chat, Coding, PDF, PPT, Vision, and Search. In Auto mode, PDF and image uploads route directly to PDF RAG and image analysis; other prompts are classified by the router. Manual selection bypasses automatic routing.

**PDF RAG:** Extracted text is split into 1,000-character chunks with 200 characters of overlap. A timestamp-named Qdrant collection is created using Gemini embeddings, and the five most similar chunks are retrieved for each question. The model is instructed to answer only from retrieved PDF context.

**Rate limits:** 20 chat requests per minute and 5 requests per minute for coding, PDF, PPT, image, and search per user.

**Credit costs:**

| Operation | Credits |
|---|---:|
| Chat | 1 |
| Search | 5 |
| Coding | 10 |
| PDF generation / PDF Q&A | 10 |
| PowerPoint | 10 |
| Vision / image tasks | 10 |

**Plans in source:**

| Plan | Price | Credits | Configured validity |
|---|---:|---:|---:|
| Free | ₹0 | 100 | 30 days |
| Starter | ₹199 | 500 | 30 days |
| Pro | ₹499 | 1,000 | 30 days |

These are the values currently in the source code. Verify pricing, payment configuration, and credit deduction before enabling real payments.

## Deployment

The repository contains Dockerfiles for the gateway and four backend services. The GitHub Actions workflow is intended to build and push backend images to Amazon ECR, update ECS services, build the frontend, sync it to S3, and invalidate CloudFront.

The workflow references GitHub secrets including AWS_REGION, AWS_ACCOUNT_ID, AWS_ACCESS_KEY, AWS_SECRET_ACCESS_KEY, ECS_CLUSTER, GATEWAY_SERVICE, AUTH_SERVICE, CHAT_SERVICE, AGENT_SERVICE, BILLING_SERVICE, S3_BUCKET, and CLOUDFRONT_DISTRIBUTION_ID.

**The checked-in workflow needs path changes before deployment.** It is currently located at 1.cortexAI/.github/workflows/deploy.yml, but GitHub Actions discovers workflows from the repository-root .github/workflows/ directory. Its build steps also refer to backend/ and frontend/ at the repository root, while this application stores them under 1.cortexAI/. Move the workflow to the repository-root .github/workflows/ and update its build, Docker, and frontend paths before expecting it to run on pushes to main.

## Known implementation notes

- The Compose file starts Redis only. MongoDB and Qdrant are external dependencies.
- The auth service requires the private serviceAccountKey.json file at runtime.
- The PDF, PPT, and image agents return S3 pre-signed links. Their configured expiry values do not all match the “10 minutes” message shown to users; standardise the values and messages before production use.
- The model factory explicitly selects Groq for chat/search, OpenRouter for coding, and Gemini for image analysis. Other agent tasks use the factory's default Groq model.
- Redis rate limits are per user and agent, with a 60-second window.
- Backend services are started separately; there is no root script that launches all services together.
- This README documents the checked-in source; it does not imply that external credentials, infrastructure, or deployment have been provisioned or tested.

## Walkthrough reference

[Build a Production-Ready Multi-Agent AI Platform — VIRTUAL CODE](https://www.youtube.com/watch?v=HqXltXGn16E)

The video provides project context. Use this repository's source code as the authority for exact implementation details and configuration.

## Author

**Prashant Raj** · [GitHub](https://github.com/Prashantraj9634)

---

If you find a problem or have an improvement, feel free to open an issue or submit a pull request.
