# Digital Banking Application

A two-part banking application with a Java/Spring Boot backend and an Angular frontend. The backend contains controllers and persistence code for customers, accounts, credit cards, loans, and transactions, with Spring Security/JWT dependencies and MySQL connectivity. The frontend is an Angular 14 application.

## Run locally

Configure the backend database settings first, then start the services in separate terminals:

```bash
cd backend
mvn spring-boot:run
```

```bash
cd frontend
npm install
npm start
```

The frontend start script serves on port `3000`. Check the backend configuration and API settings in the source before using the application.
