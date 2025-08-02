# Banking Portal Application

A comprehensive Spring Boot banking application that provides secure banking operations including user management, account operations, and transaction processing.

## 📋 Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Endpoints](#api-endpoints)
- [Docker Setup](#docker-setup)
- [Testing](#testing)
- [Security Features](#security-features)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

## ✨ Features

### User Management
- User registration and authentication
- Email OTP verification
- Password reset functionality
- JWT-based authentication
- User profile updates

### Account Operations
- Account creation and management
- PIN creation and updates
- Account balance inquiry
- Account security features

### Transaction Services
- Cash deposits
- Cash withdrawals
- Fund transfers between accounts
- Transaction history tracking
- Transaction validation and security

### Security & Additional Features
- JWT token-based authentication
- Email notifications for transactions
- Caching for improved performance
- Comprehensive error handling
- Swagger API documentation
- Geolocation integration
- Phone number validation

## 🛠 Technology Stack

- **Backend Framework**: Spring Boot 3.3.1
- **Java Version**: Java 21
- **Database**: MySQL
- **Security**: Spring Security with JWT
- **Caching**: Spring Cache with Caffeine
- **Documentation**: SpringDoc OpenAPI (Swagger)
- **Email**: Spring Mail
- **Build Tool**: Maven
- **Testing**: JUnit 5, Spring Boot Test
- **Additional Libraries**:
  - Lombok for boilerplate code reduction
  - MapStruct for object mapping
  - libphonenumber for phone validation
  - JavaFaker for test data generation

## 📋 Prerequisites

- Java 21 or higher
- Maven 3.6+
- MySQL 8.0+
- Docker (optional)

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd BankingApplication-main
```

### 2. Database Setup
Create a MySQL database:
```sql
CREATE DATABASE bankingapp;
```

### 3. Configuration
Copy the sample configuration file:
```bash
cp src/main/resources/application.properties.sample src/main/resources/application.properties
```

Update the `application.properties` file with your configuration:
```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/bankingapp
spring.datasource.username=your_username
spring.datasource.password=your_password

# JWT Configuration
jwt.secret=your-secret-key
jwt.expiration=86400000

# Email Configuration (Gmail)
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password
```

### 4. Build and Run
```bash
# Build the application
./mvnw clean install

# Run the application
./mvnw spring-boot:run
```

The application will start on `http://localhost:8180`

## ⚙️ Configuration

### Required Configuration Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `spring.datasource.url` | MySQL database URL | `jdbc:mysql://localhost:3306/bankingapp` |
| `spring.datasource.username` | Database username | `root` |
| `spring.datasource.password` | Database password | `password` |
| `jwt.secret` | JWT signing secret | `your-secret-key` |
| `spring.mail.username` | Email service username | `your-email@gmail.com` |
| `spring.mail.password` | Email service password/app password | `your-app-password` |

## 📚 API Endpoints

### Authentication Endpoints
- `POST /api/auth/password-reset/send-otp` - Send OTP for password reset
- `POST /api/auth/password-reset/verify-otp` - Verify OTP and issue reset token
- `POST /api/auth/password-reset` - Reset password with token

### User Management
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `POST /api/users/generate-otp` - Generate OTP for verification
- `POST /api/users/verify-otp` - Verify OTP
- `POST /api/users/update` - Update user profile
- `GET /api/users/logout` - User logout

### Account Operations
- `GET /api/account/pin/check` - Check if PIN is created
- `POST /api/account/pin/create` - Create account PIN
- `POST /api/account/pin/update` - Update account PIN
- `POST /api/account/deposit` - Deposit money
- `POST /api/account/withdraw` - Withdraw money
- `POST /api/account/fund-transfer` - Transfer funds

### Dashboard
- `GET /api/dashboard/user` - Get user dashboard data
- `GET /api/dashboard/account` - Get account dashboard data

### API Documentation
Access Swagger UI at: `http://localhost:8180/swagger-ui.html`

## 🐳 Docker Setup

### Build Docker Image
```bash
docker build -t banking-portal .
```

### Run with Docker Compose
Create a `docker-compose.yml` file:
```yaml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: bankingapp
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "3306:3306"
  
  banking-app:
    image: banking-portal
    ports:
      - "8180:8180"
    depends_on:
      - mysql
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/bankingapp
```

Run with:
```bash
docker-compose up
```

## 🧪 Testing

### Run All Tests
```bash
./mvnw test
```

### Test Coverage
The project includes comprehensive tests for:
- Controller layer tests
- Service layer tests
- Integration tests
- Email service tests

### Test Classes
- `AccountControllerTests`
- `AccountServiceTests`
- `DashboardControllerTests`
- `DashboardServiceTests`
- `TokenServiceTests`
- `UserControllerTests`

## 🔒 Security Features

### Authentication & Authorization
- JWT-based stateless authentication
- Secure password hashing
- Role-based access control
- CORS configuration for cross-origin requests

### Transaction Security
- PIN-based transaction authorization
- OTP verification for sensitive operations
- Transaction amount validation
- Account balance verification

### Additional Security Measures
- Input validation using Bean Validation
- SQL injection prevention through JPA
- XSS protection
- Secure headers configuration

## 📁 Project Structure

```
src/
├── main/
│   ├── java/com/webapp/bankingportal/
│   │   ├── config/          # Configuration classes
│   │   ├── controller/      # REST controllers
│   │   ├── dto/            # Data Transfer Objects
│   │   ├── entity/         # JPA entities
│   │   ├── exception/      # Custom exceptions
│   │   ├── mapper/         # MapStruct mappers
│   │   ├── repository/     # JPA repositories
│   │   ├── security/       # Security configurations
│   │   ├── service/        # Business logic services
│   │   └── util/           # Utility classes
│   └── resources/
│       ├── application.properties.sample
│       └── logback-spring.xml
└── test/                   # Test classes
```

## 🔧 Development

### Code Quality
The project includes:
- PMD static code analysis
- Lombok for reducing boilerplate
- MapStruct for type-safe mapping
- Comprehensive logging with Logback

### Caching
- Caffeine cache implementation
- Configurable cache settings
- Performance optimizations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Create a Pull Request



