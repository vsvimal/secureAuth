# 🔐 SecureAuth — Authentication & Authorization System

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=650&lines=Secure+Authentication+System;Spring+Boot+%7C+Spring+Security;JWT+Authentication+%7C+Email+OTP;Role-Based+Access+Control" alt="Typing SVG"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-4.0.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white"/>
</p>

---

## 📌 Project Overview

**SecureAuth** is a backend authentication and authorization
system developed using Java, Spring Boot, Spring Security,
JWT, and PostgreSQL.

The project focuses on secure user registration, authentication,
email-based OTP verification, password recovery, and role-based
access control.

It demonstrates practical implementation of backend security
principles and REST API development.

---

## 🎯 Problem Statement

Modern web applications require reliable authentication
mechanisms to protect user credentials and restricted resources.

Traditional authentication systems without proper security
mechanisms can lead to:

- 🔓 Unauthorized access to protected resources.
- ⚠️ Exposure of sensitive user credentials.
- 👤 Unverified user registrations.
- 🔑 Insecure password recovery mechanisms.
- 🛡️ Insufficient role-based access restrictions.

SecureAuth addresses these challenges through authentication,
authorization, password hashing, and email verification.

---

## 📊 Project Highlights

![APIs](https://img.shields.io/badge/REST_APIs-5%2B-brightgreen?style=flat-square)
![OTP](https://img.shields.io/badge/OTP_Workflows-2-blue?style=flat-square)
![Security](https://img.shields.io/badge/Security-Spring_Security-green?style=flat-square)
![Authentication](https://img.shields.io/badge/Authentication-JWT-orange?style=flat-square)

| Feature | Implementation |
|---------|----------------|
| REST API Development | 5+ endpoints |
| OTP Verification | 2 use cases |
| Authentication | JSON Web Token (JWT) |
| Authorization | Role-Based Access Control |
| Password Protection | BCrypt password hashing |
| Database | PostgreSQL |
| Email Integration | Spring Boot Mail |

---

## ✨ Key Features

### 👤 User Registration & Login

- User account registration.
- Credential-based login.
- Persistent user data storage using PostgreSQL.

### 🔑 JWT Authentication

- Token-based user authentication.
- JWT-based access to protected resources.
- Integration with Spring Security.

### 📧 Email OTP Verification

- Email-based OTP verification.
- Account activation through OTP validation.
- Password reset through email verification.

### 🛡️ Role-Based Access Control (RBAC)

- Authorization based on assigned user roles.
- Restricted access to protected endpoints.
- Separation of authentication and authorization.

### 🔒 Password Security

- BCrypt password hashing.
- Protection against plaintext password storage.
- Secure credential verification.

---

## 💻 Tech Stack

### Programming Language

![Java](https://skillicons.dev/icons?i=java)

### Backend Frameworks

![Backend](https://skillicons.dev/icons?i=spring,hibernate)

### Database

![Database](https://skillicons.dev/icons?i=postgres)

### Development Tools

![Tools](https://skillicons.dev/icons?i=idea,maven,git,github,postman)

### Security & Additional Technologies

![JWT](https://img.shields.io/badge/JWT-Authentication-black?style=for-the-badge&logo=jsonwebtokens)
![BCrypt](https://img.shields.io/badge/BCrypt-Password_Hashing-blue?style=for-the-badge)
![REST](https://img.shields.io/badge/REST-API-02569B?style=for-the-badge)
![SMTP](https://img.shields.io/badge/SMTP-Email_Service-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

| Technology | Purpose |
|------------|---------|
| Java 21 | Core application development |
| Spring Boot 4.0.1 | Backend application framework |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Persistence layer |
| PostgreSQL | User data storage |
| JWT / JJWT 0.13.0 | Token-based authentication |
| BCrypt | Password hashing |
| Spring Boot Mail | Email OTP delivery |
| Lombok | Boilerplate code reduction |
| Maven | Dependency management |

---

## 🏗️ Conceptual System Architecture

<img width="1440" height="1732" alt="Secure Auth 1" src="https://github.com/user-attachments/assets/ada0fdff-8707-4fab-bf1f-e87a0b6d4739" />


---

## 🔄 Authentication Workflow

<img width="2652" height="2042" alt="Secure Auth 2" src="https://github.com/user-attachments/assets/3f66d36c-39b6-4c9c-b94f-0b660b42eaf5" />

---

## 📧 Email OTP Verification Workflow

<img width="1180" height="2772" alt="Secure Auth 3" src="https://github.com/user-attachments/assets/335aa16e-7e44-4b09-8932-6333d15e98a7" />


---

## 📂 Repository Structure

```text
secureAuth/
├── .mvn/
│   └── wrapper/
├── src/
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
└── pom.xml
```

The project uses Maven for dependency management and
the standard Spring Boot application structure.

---

## 🚀 Getting Started

### 📋 Prerequisites

Before running the application, install:

- Java JDK 21
- PostgreSQL
- Git
- Maven or Maven Wrapper
- An SMTP-enabled email account
- Postman (optional, for API testing)

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/vsvimal/secureAuth.git
cd secureAuth
```

### 2️⃣ Configure PostgreSQL

Create a PostgreSQL database.

```sql
CREATE DATABASE secureauth;
```

### 3️⃣ Configure Application Properties

Configure your database and mail settings using an
application.properties file or environment variables.

Example configuration:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/secureauth
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}

spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

Configure the JWT signing secret according to the
application's JWT configuration.

> Never commit real database passwords, email credentials,
> JWT secrets, or other sensitive information to GitHub.

### 4️⃣ Run the Application

For macOS and Linux:

```bash
./mvnw spring-boot:run
```

For Windows:

```bash
mvnw.cmd spring-boot:run
```

---

## 📡 API Functionalities

| Functionality | Description |
|---------------|-------------|
| Registration | Create a new user account |
| Login | Authenticate user credentials |
| OTP Verification | Validate email verification code |
| Account Activation | Activate a verified account |
| Password Reset | Recover and update user credentials |
| Protected Resources | Access based on authentication and roles |

Authenticated requests typically include a JWT token
in the Authorization header:

```http
Authorization: Bearer <your-jwt-token>
```

---

## 🧪 API Testing

The following scenarios can be tested using Postman:

- [ ] Register a new user.
- [ ] Verify an account using a valid OTP.
- [ ] Attempt verification using an invalid OTP.
- [ ] Login using valid credentials.
- [ ] Attempt login using invalid credentials.
- [ ] Access protected resources with a valid JWT.
- [ ] Access protected resources without authentication.
- [ ] Verify role-based access restrictions.
- [ ] Complete the password reset workflow.
- [ ] Verify passwords are stored as BCrypt hashes.

---

## 🔐 Security Practices

- Password hashing using BCrypt.
- Token-based authentication using JWT.
- Role-based resource authorization.
- Email verification through OTP.
- Separation of authentication and authorization.
- Secure handling of application credentials.

---

## 🧠 Engineering Concepts

This project demonstrates practical knowledge of:

- Object-Oriented Programming (OOP)
- RESTful API Development
- Authentication and Authorization
- JSON Web Tokens (JWT)
- Role-Based Access Control (RBAC)
- Password Hashing
- Relational Database Management
- Dependency Injection
- Email Service Integration
- Backend Application Security

---

## 🔮 Future Enhancements

- [ ] Refresh token mechanism.
- [ ] Redis-based OTP storage and expiration.
- [ ] Login attempt rate limiting.
- [ ] OAuth 2.0 / Google Sign-In.
- [ ] Multi-factor authentication.
- [ ] Swagger / OpenAPI documentation.
- [ ] Docker and Docker Compose integration.
- [ ] Automated integration and security testing.
- [ ] CI/CD pipeline using GitHub Actions.

---

## 👨‍💻 Developer

### V S Vimal

**Java Backend Developer | Software Engineer**

Passionate about building scalable, secure, and
performance-oriented backend applications.

<p align="left">
  <a href="https://github.com/vsvimal">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/vsvimal/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://personal-portfolia.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
  </a>
  <a href="mailto:vsvimal999@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  ⭐ If you find this project useful, consider starring the repository!
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/vsvimal/secureAuth?style=social"/>
  <img src="https://img.shields.io/github/forks/vsvimal/secureAuth?style=social"/>
</p>

<h3 align="center">🔐 Build Secure. Code Better. 🚀</h3>
