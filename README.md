# Google SSO Authentication using Spring Boot

## Overview

This project demonstrates how to implement **Google Single Sign-On (SSO)** authentication using **Spring Boot** and **Spring Security OAuth2**. Users can securely authenticate with their Google account without creating a separate username and password for the application.

---

## Features

* Google OAuth 2.0 Login
* Spring Security OAuth2 Integration
* Secure User Authentication
* User Profile Display
* Session-Based Authentication
* Secure Logout
* Simple and Clean Project Structure

---

## Technologies Used

* Java 21
* Spring Boot
* Spring Security
* OAuth 2.0 Client
* Thymeleaf
* Maven

---

## Project Structure

```text
src
 ├── main
 │   ├── java
 │   │    ├── config
 │   │    │     └── SecurityConfig.java
 │   │    ├── controller
 │   │    │     ├── HomeController.java
 │   │    │     └── LoginController.java
 │   │    └── ...
 │   │
 │   ├── resources
 │   │    ├── templates
 │   │    │     ├── login.html
 │   │    │     └── profile.html
 │   │    └── application.yml
 │   └── ...
 └── test
```

---

## Prerequisites

* Java 21 or later
* Maven
* Google Cloud Console Account

---

## Google OAuth Configuration

Create an OAuth 2.0 Client in **Google Cloud Console** and configure the following environment variables:

```text
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

Configure your `application.yml` as shown below:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - profile
              - email
```

### Authorized Redirect URI

```text
http://localhost:8081/login/oauth2/code/google
```

> **Note:** Never commit your Client ID or Client Secret to a public repository.

---

## Authentication Flow

1. User opens the application.
2. User clicks **Login with Google**.
3. Spring Security redirects the user to the Google Login page.
4. User authenticates using a Google account.
5. Google returns an Authorization Code.
6. Spring Security exchanges the Authorization Code for an Access Token.
7. Spring Security retrieves the authenticated user's profile information.
8. An Authentication object is created and stored in the Security Context.
9. The user is redirected to the Profile page.
10. The authenticated user's Name and Email are displayed.

---

## Running the Project

Clone the repository:

```bash
git clone git@github.com:Baladev01/Google_SSO.git
```

Navigate to the project:

```bash
cd Google_SSO
```

Run the application:

```bash
mvn spring-boot:run
```

or

```bash
./mvnw spring-boot:run
```

---

## Application URL

```text
http://localhost:8081
```

---

## Learning Objectives

This project demonstrates:

* Spring Security OAuth2
* Google Single Sign-On (SSO)
* OAuth 2.0 Authorization Code Flow
* Access Token
* OAuth2User
* Authentication Object
* SecurityContextHolder
* Session Management
* Secure Logout

---

## Author

**C. Balamurugan**

---

## License

This project is created for learning and educational purposes.
