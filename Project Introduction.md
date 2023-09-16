## Introduction & Overview

<p align="center">
  <img src="Assets/Overview_Arch.png" alt="Tourify Architecture" width=85% height=85%/>
</p>
The backend spring boot service is enhanced with Spring Security and MongoDB. Sseveral design patterns were used including Spring Model-View-Controller (MVC) pattern, Global Unified Exception Handling, Uniform Response Wrapper Result. Tools such as Maven were utilized for package management, Docker for containerization, Postman for API testing, and Swagger for API documentation.

## Project Structure
<p align="center">
    <img src="Assets/Project_Structure.png" alt="Project Structure" width=30% height=30%/>
</p>
The backend architecture of Tourify adheres to the conventional Spring Boot Maven file structure.

- **src directory**: The primary directory containing the source code.
    - **auth**: Contains the configuration files for user authentication and authorization processes, implemented using Spring Security.
    - **bean**: Houses data entities crafted with Spring MVC. It also includes other classes such as enumerations and response codes. further categorized into:
        - **DTO**: Data Transfer Objects used for transferring data between different application layers.
        - **model**: Represents the core business objects and entities.
        - **util**: Houses utility classes, including Enums and response codes, facilitating standardized responses.
        - **VO**: View Objects used for defining how the data is presented to the end user.
    - **config**: Contains the configuration for various Spring Boot components, including:
        - Global exception handling, ensuring consistent error responses.
        - OpenAPI integration, providing API testing and documentation.
        - Unified result wrapping, standardizing the structure of API responses.
    - **controller**: The heart of the Spring MVC pattern, where HTTP requests are mapped to specific handler methods. Controllers define the application's endpoints and coordinate the flow of data between the view and the model.
    - **repository**: Manages the basic MongoDB operations, abstracting the interaction with the database and providing a clear separation of concerns.
    - **service**: This layer contains the business logic code for the APIs. It's responsible for processing data, enforcing business rules, and interacting with the repository layer.
- **resources directory**: This directory holds the configuration files for the Spring Boot application. The YAML file within provides details like the server's running port, MongoDB connections, JWT token secrets, and more.
- **test directory**: Contains JUnit test files.
- **target directory**: This is where Maven-generated files are stored, including the JAR file essential for deployment.
- **pom.xml file**: Defines the project's dependencies and their respective versions managed by Maven.

## System Component Flow
<p align="center">
    <img src="Assets/System_Flow.png" alt="Project Structure" width=75% height=75%/>
</p>
During our development process, the frontend, backend, and data teams work independently and interfacing through HTTPS/HTTP requests. By decoupling the components, we ensure distinct modularity for each segment, enhancing flexibility, scalability, and better error handling.

## Running the Application
This is a standard Spring Boot project utilizing Maven.

1. Ensure Java and Maven are correctly installed.
2. Open the backend project as a Maven project and allow dependencies to download.
3. Execute `SystemApplication.class`. In the terminal, you should see:

```
INFO 35017 --- [           main] org.example.SystemApplication : Started SystemApplication in 1.604 seconds (process running for 1.996)
```
4. The project have include the Swagger for developer to debug. you can open [http://localhost:8001/api/swagger-ui/index.html](http://localhost:8001/api/swagger-ui/index.html) to open the Swagger UI.
