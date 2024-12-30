# Design Justifications

## 1. Separation of Concerns
The app is divided into layers: Application (business logic), Domain (core entities), Infrastructure (external implementations), and Presentation (controllers). This promotes maintainability and clear responsibilities.

## 2. Modular Design
Components like MedianCalculator and RegionAnalyzer are modular, allowing easy extensibility and maintenance without affecting other parts of the application.

## 3. Domain-Driven Design (DDD)
The app models core business logic through entities like Order and OrdersSummary, making the code aligned with business requirements and easier to understand.

## 4. Interface Segregation & Dependency Injection
Interfaces such as ICsvOrdersParser and IOrdersProcessingService decouple components, promoting flexibility and easier testing through dependency injection.

## 5. Error Handling and Middleware
Global error handling via GobalExceptionMiddleware ensures consistent and user-friendly error responses throughout the app.

## 6. Scalability and Performance
The app is designed to handle large CSV files efficiently and is modular for easy scaling. Performance is optimized by using libraries like CsvHelper.

## 7. API Documentation
Swagger is used to auto-generate API documentation, ensuring clear communication of endpoints and usage for developers and users.

## 8. Dockerization
The app is Dockerized, enabling consistent deployment across environments and facilitating CI/CD pipelines.

## 9. Configuration Management
Environment-specific settings are managed through appsettings.json, making the app easy to configure and deploy in different environments.

## 10. Testing and Maintainability
The design promotes testability with clear separation of concerns and dependency injection, making unit testing easier and enhancing maintainability.

This structure ensures the application is scalable, maintainable, and aligned with industry best practices, making it easy to extend and manage over time.