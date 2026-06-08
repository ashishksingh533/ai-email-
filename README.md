# 📧 AI Email Reply Generator

A full-stack AI-powered web application that generates context-aware, tone-specific email replies by integrating the **Google Gemini API**, secured with **JWT authentication**.

---

## 🚀 Features

- **5 Tone Modes**: Formal, Casual, Apologetic, Follow-Up, Promotional
- **JWT Auth**: Secure login with 15-min access tokens + refresh token support
- **Email History**: Save, retrieve, and delete past generated replies
- **8+ REST APIs**: Clean endpoints following standard REST conventions
- **Sub-300ms Response**: Optimized API response time tested via Postman

---

## 🛠️ Tech Stack

| Layer        | Technology                              |
|--------------|-----------------------------------------|
| Backend      | Spring Boot 3.2, Spring Security        |
| ORM          | Spring Data JPA, Hibernate              |
| Database     | MySQL                                   |
| Auth         | JWT (JJWT 0.11.5)                       |
| AI API       | Google Gemini API                       |
| Frontend     | React.js                                |
| API Testing  | Postman                                 |
| Build Tool   | Maven                                   |

---

## 📁 Project Structure

```
src/
├── main/java/com/ashish/emailgenerator/
│   ├── controller/       # AuthController, EmailController
│   ├── service/          # EmailService, GeminiApiService
│   ├── repository/       # UserRepository, EmailHistoryRepository
│   ├── model/            # User, EmailHistory, RefreshToken, ToneMode
│   ├── security/         # JwtUtils, JwtAuthenticationFilter
│   ├── dto/              # Request/Response DTOs
│   └── config/           # SecurityConfig
└── resources/
    └── application.properties
```

---

## ⚙️ Setup & Run

### Prerequisites
- Java 17+
- MySQL 8.0+
- Maven 3.8+
- Google Gemini API Key ([Get one here](https://makersuite.google.com/app/apikey))

### 1. Clone the repo
```bash
git clone https://github.com/ashishsingh1853/ai-email-reply-generator.git
cd ai-email-reply-generator
```

### 2. Create the database
```sql
CREATE DATABASE email_generator_db;
```

### 3. Configure application.properties
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/email_generator_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password

app.jwt.secret=your_256_bit_secret_key
gemini.api.key=your_gemini_api_key
```

### 4. Run the application
```bash
mvn spring-boot:run
```

The server starts at `http://localhost:8080`

---

## 📌 API Endpoints

### Auth APIs
| Method | Endpoint             | Description         | Auth Required |
|--------|----------------------|---------------------|---------------|
| POST   | /api/auth/register   | Register new user   | No            |
| POST   | /api/auth/login      | Login & get tokens  | No            |
| POST   | /api/auth/logout     | Logout user         | Yes           |

### Email APIs
| Method | Endpoint                        | Description                  | Auth Required |
|--------|---------------------------------|------------------------------|---------------|
| POST   | /api/email/generate             | Generate AI email reply      | Yes           |
| GET    | /api/email/history              | Get all email history        | Yes           |
| GET    | /api/email/history/{id}         | Get specific history entry   | Yes           |
| GET    | /api/email/history/tone/{tone}  | Filter history by tone       | Yes           |
| DELETE | /api/email/history/{id}         | Delete history entry         | Yes           |
| GET    | /api/email/tones                | List supported tones         | No            |

---

## 🔐 Authentication Flow

```
Register → Login → Receive Access Token (15 min) + Refresh Token (7 days)
         → Include "Authorization: Bearer <token>" in all protected requests
```

---

## 📬 Sample API Request

**POST /api/email/generate**
```json
{
  "emailContent": "Hi, I wanted to follow up on the meeting we had last Tuesday regarding the project timeline.",
  "tone": "FORMAL"
}
```

**Response:**
```json
{
  "id": 1,
  "generatedReply": "Dear [Name],\n\nThank you for reaching out...",
  "tone": "FORMAL",
  "createdAt": "2024-10-15T10:30:00"
}
```

---

## 🧪 Testing

All APIs tested via Postman with 30+ scenarios covering edge cases across all 5 tone modes.

---

## 👨‍💻 Author

**Ashish Kumar Singh**  
[LinkedIn](https://linkedin.com/in/ashishsingh1853) | [GitHub](https://github.com/ashishsingh1853)
