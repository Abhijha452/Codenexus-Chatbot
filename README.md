# ⚡ CodeNexus AI — Intelligent Chatbot

A production-grade GenAI chatbot built with **Spring Boot 3**, **Spring AI**, **AWS Bedrock (RAG)**, **Google OAuth2**, and **JWT authentication**.

---

## 🏗️ Architecture

```
User → Google OAuth2 → JWT (HTTP-only cookie) → ChatController
                                                      ↓
                                              ChatService
                                           ┌──────┴──────────┐
                                  PromptChatMemoryAdvisor   QuestionAnswerAdvisor (RAG)
                                           │                        ↓
                                    AWS Bedrock (LLM)       PGVector VectorStore
```

---

## 🚀 Quick Start

### Prerequisites
- Java 17+
- Maven 3.8+
- AWS account with Bedrock access (Claude/Titan models enabled)
- Google Cloud project with OAuth2 credentials
- PostgreSQL + pgvector extension (for prod) — H2 used for local dev
- Redis (optional for local dev — can be disabled)

---

### 1. Clone & configure

```bash
git clone https://github.com/yourusername/codenexus-chatbot.git
cd codenexus-chatbot
```

Create a `.env` or set these environment variables:

```env
# Google OAuth2
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# AWS Bedrock
AWS_REGION=us-east-1
AWS_ACCESS_KEY=your-aws-access-key
AWS_SECRET_KEY=your-aws-secret-key

# JWT
JWT_SECRET=YourSuperLongSecretKeyAtLeast256BitsForHMACSHA

# Database (optional — defaults to H2 in-memory)
# DB_URL=jdbc:postgresql://localhost:5432/codenexusdb
# DB_USERNAME=postgres
# DB_PASSWORD=yourpassword
# DB_DRIVER=org.postgresql.Driver
# DB_DIALECT=org.hibernate.dialect.PostgreSQLDialect

# Redis (optional — disable session store if not using Redis)
# REDIS_HOST=localhost
# REDIS_PORT=6379
```

---

### 2. Run locally

```bash
mvn spring-boot:run
```

Open: http://localhost:8080

---

### 3. Google OAuth2 Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project → APIs & Services → Credentials → OAuth 2.0 Client ID
3. Set Authorized redirect URI: `http://localhost:8080/login/oauth2/code/google`
4. Copy Client ID and Client Secret to your env vars

---

### 4. AWS Bedrock Setup

1. Enable model access in AWS Console → Bedrock → Model Access
2. Enable: **Amazon Titan Text Express** (or Claude models)
3. Create IAM user with `AmazonBedrockFullAccess` policy
4. Copy Access Key + Secret Key to env vars

---

## 📡 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | — | Redirects to chat |
| GET | `/login` | — | Login page |
| POST | `/api/chat/message` | ✅ | Send a message |
| GET | `/api/chat/history?sessionId=xxx` | ✅ | Get chat history |
| DELETE | `/api/chat/session/{id}` | ✅ | Clear session |
| GET | `/api/auth/me` | ✅ | Current user info |
| POST | `/api/auth/logout` | ✅ | Logout (clears cookie) |
| GET | `/api/admin/users` | 🔒 Admin | List users |
| PUT | `/api/admin/users/{id}/role` | 🔒 Admin | Change user role |
| POST | `/api/admin/knowledge/upload` | 🔒 Admin | Upload PDF to knowledge base |
| POST | `/api/admin/knowledge/text` | 🔒 Admin | Add text to knowledge base |

---

## 🧠 Key Features

- **RAG (Retrieval-Augmented Generation)** — Upload PDFs/text to the vector knowledge base; the AI retrieves relevant context before every response
- **PromptChatMemoryAdvisor** — Maintains conversation context per session
- **Google OAuth2** — Secure login; no passwords stored
- **JWT HTTP-only cookies** — Stateless, XSS-resistant auth
- **RBAC** — `ROLE_ADMIN` / `ROLE_GUEST` roles
- **Admin panel** — Manage users and upload knowledge base documents

---

## 🗂️ Project Structure

```
src/main/java/com/codenexus/chatbot/
├── CodeNexusChatbotApplication.java
├── config/
│   ├── AiConfig.java          # Spring AI / RAG setup
│   └── SecurityConfig.java    # OAuth2 + JWT security chain
├── controller/
│   ├── AuthController.java
│   ├── AdminController.java
│   ├── ChatController.java
│   └── PageController.java
├── dto/
│   └── Dtos.java
├── model/
│   ├── User.java
│   └── ChatMessage.java
├── repository/
│   ├── UserRepository.java
│   └── ChatMessageRepository.java
├── security/
│   ├── JwtTokenProvider.java
│   ├── JwtAuthenticationFilter.java
│   ├── CustomUserDetailsService.java
│   └── OAuth2AuthenticationSuccessHandler.java
└── service/
    ├── ChatService.java
    └── KnowledgeBaseService.java
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17, Spring Boot 3.3 |
| AI / RAG | Spring AI 1.0, AWS Bedrock (Titan), PGVector |
| Auth | Spring Security, Google OAuth2, JWT (JJWT) |
| Database | PostgreSQL + pgvector (prod), H2 (dev) |
| Session | Redis + Spring Session |
| Build | Maven |
| UI | Thymeleaf + Vanilla JS |

---

## 📄 License

MIT
