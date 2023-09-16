# Spring Boot Configuration

## Dependencies
The spring boot application is managed by maven. The following package are used:
1. **Spring Boot Starter Web:** This module was used to build web applications, including RESTful applications using Spring MVC. It provided helpful dependencies and auto-configuration for Spring MVC.
2. **Project Lombok:** Used to automatically plug into the models to spare the need to write getter setter code.
3. **Springdoc OpenAPI Starter Webmvc UI:** Used to automatically generate API documentation for Spring Boot applications using the OpenAPI 3 specification and provides a Swagger UI for the APIs.
4. **ONNX Runtime:** This dependency was used for running AI models in multiple platforms and languages.
5. **Spring Boot Starter Data MongoDB:** Used to integrate MongoDB into the application. It provided the MongoDB driver and Spring Data MongoDB dependencies.
6. **Spring Boot Starter Security:** This module was used to add security features to the application. It provided dependencies for Spring Security and auto-configured security settings.
7. **JJWT:** This Java library was used for creating and decoding JSON Web Tokens (JWT) in Java.
9. **Google API Client:** This dependency was used for accessing Google APIs.
10. **Jackson Databind:** This dependency was used for converting JSON to/from POJO (Plain Old Java Object).

## SpringBoot Start Class
The @SpringBootApplication annotation is equivalent to enabling automatic configuration and component scanning. It encompasses the functionalities of the following annotations:
* `@Configuration`: Tags the class as a source of bean definitions for the application context.
* `@EnableAutoConfiguration`: Tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings. For example, if spring-webmvc is on the classpath, this annotation flags the application as a web application and activates key behaviors, such as setting up a DispatcherServlet.
* `@ComponentScan`: Tells Spring to look for other components, configurations, and services in the com/example package, letting it find the controllers.

The main method uses Spring.run() to start the process
```
@SpringBootApplication
public class SystemApplication {
	public static void main(String[] args) throws Exception {
		TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
		SpringApplication.run(SystemApplication.class, args);
	}
}
```



## Configuration
The spring boot application uses the `application.yml` file or `.properties` file as the default configuration file. This project uses yml file.

### Managing Multiple Configuration Files
In software development, it's common for local development environments to differ from production settings. Continuously modifying configurations scattered throughout the system for each deployment can be a hassle.

Leveraging multiple configuration files streamlines this process. Consider the `application.yml` file below. The profiles section explicitly sets `application-dev.yml` as the active environment configuration:
```
spring:
  application:
    name: system-tourify
  profiles:
    active: dev
```
By segregating configurations based on the environment (e.g., development, testing, production), developers can easily switch contexts without altering the core settings.

### Configuration Setup
The `application-dev.yml` file outlines the active environment settings for the project. This YAML file employs indentation for structured configuration.
* **server**: Defines the default tomcat server port for the Tomcat server and the API prefix.
* **spring-data**: Provides the MongoDB connection string.
* **spring-security**: Details the Google ID token secrets and JWT issuer for Spring Security.
* **jackson**: Configures serialization settings for converting beans to JSON.
* **custom**: Allows for personalized application configurations.
```
server:
  port: 8001
  servlet:
    context-path: /api

spring:
  data:
    mongodb:
      uri: mongodb+srv://ddrang**********************fy_DB

  security:
    oauth2:
      client:
        registration:
          google:
            # YJ:
            client-id: 577463*******tcn.apps.googleusercontent.com
            client-secret: GOCSPX-l*************************oSf0
      resourceserver:
        jwt:
          issuer-uri: https://accounts.google.com
          jwk-set-uri: https://www.googleapis.com/oauth2/v3/certs

  jackson:
    time-zone: Europe/Dublin
    date-format: yyyy-MM-dd HH:mm:ss

  custom:
    docker-flask-ip: "http://127.0.0.1:12345"
```

## BusinessException Handling 
Within the application,  I've implemented a unified result response structure using java spring's `GlobalControllerAdvice`. The `GlobalControllerAdvice` class manage various exceptions, 
including JavaBean binding errors, business-related exceptions, global exception. The `BusinessException` class defines the business exception structure. This ensures that any 
logical errors in the busyness code trigger the businessException, providing the developers with a transparent and predictable response message and simplifying error handling process.


## Unified Result Response
To ensure consistency and clarity in response, I've implemented a unified result response structure. Every controller's output is encapsulated within a predefined result class.

* **Result Structure Components**:
    - `message`: Descriptive feedback or status.
    - `code`: HTTP status or custom application code.
    - `data`: Contains the payload(usually from database) or relevant information.

The core part of Result class is below:

```
@Data
@Schema(description = "General response message")
public class Result<T> {

    @Schema(description = "Message")
    private String msg;

    @Schema(description = "Message code")
    private Integer code;

    @Schema(description = "data")
    private T data;

    private Result() {
    }
}
```

* **Scenarios**:
    - **Successful Request**: The `data` field holds the retrieved information, accompanied by a `message` indicating success and a `code` of 200.
    - **Failed Request**: Typically, the `data` remains empty. The `code` and `message` are derived from the `ResponseCode` enumeration, detailing the specific failure reason.

* **How to Return Result**:
    - **Success**: Utilize `result.success()` to wrap and return successful responses.
    - **Failure**: In case of errors, either trigger a business exception or employ `result.fail()` to send a standardized failure message.



## Swagger Testing and documentation

The system uses Swagger for developer debugging and documentation which meets the Open API standard. This tool provides an interactive interface for testing APIs and documentation. 
You can access the Swagger UI from the following address if you have successfully start the spring application:

[http://localhost:8001/api/swagger-ui/index.html](http://localhost:8001/api/swagger-ui/index.html)

Spring will automatically scan the code for configurations. In order to set up swagger needs to include the configuration annotation and create the swagger class. By default, Swagger runs on localhost 8001 port.
```
@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI initOpenAPI() {
        return new OpenAPI().info(
            new Info().title("Tourify Spring Boot Project API Doc").description("OpenAPI generated swagger doc").version("v1.0")
        );
    }
}
```
