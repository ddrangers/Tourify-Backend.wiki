# CRUD Data Flow Using MVC & DAO

This section introduce the backend service crud operation using spring DAO design pattern.

## Model Layer
The model layer is the core layer represents data and business logic. It communicates to the database and updates the View whenever the data changes. Model layer is lcoated in the `bean`
folder. It's been separated into three category.

`Bean`: A Spring-managed object that is instantiated, assembled, and managed by the Spring IoC container.

| Folder Name                | Function                                                                                                                                                                                 |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DO (Data Object)  | Represents the database table structure and matches the structure of a table. It's used to interact with the database directly.                                                          |
| DTO (Data Transfer Object) | An object used to transfer data. Especially receiving the frontend request calls parameter.                                                                                              |
| VO (View Object)           | Represents data that is presented to the frontend.|

By separating would enhance the backend service security s the API only exposes essential data. This approach also leads to cleaner, more organized code.

## Controller Layer
Spring Boot uses Controller to manage all the http endpoint. We could separate the different api into groups and create controller for each group of request. After receiving the request the
controller will try to invoke the function located in the service layer.

The returned data from spring application is JSON format. Spring will automatically convert the Bean class into JSON using Jackson Converter.

Example controller from the project:
```
@Tag(name = "Attraction API", description = "Desc for Attraction API")
@RestController
@RequestMapping("/attraction")
public class AttractionController {    
    @Autowired AttractionService attractionService;    
    @PostMapping("/addAttraction")    
    @Operation(summary = "adding attractions", description = "adding attractions to the mongoDB database (connecting DB)")    
        public Result addAttraction(@RequestBody AttractionDO attraction) throws BusinessException {        
            attraction.setCreat_time(LocalDateTime.now());   				// set the creat time                       
            attractionRepository.saveAttraction(attraction);        // save the attraction 
        }
}
```
* `@Tag`: Description for the swagger doc.
* `@RestController`: The entire controller class is marked up with @RestController so that Spring MVC can autodetect the controller (by using its built-in scanning features) and automatically configure the necessary web routes.
* `@requestMapping`: the forehead http endpoint for every api in this class
* `@Autowired AttractionService attractionService;` inject an instance of a bean(AttractionService) when initializes the controller class using  spring automatic dependency injection.
* `@Operation` Define this api's swagger doc information
* The method take AttractionDO as the input parameter and invoke the service/data layer to save the bean into database

## Data Layer
The data layer is in control of interact with the database(MongoDB) and expose the interface or function to the business service code. It's located in `repository` folder in this project. Take the attraction collection for example:

`AttractionRepository` is an interface offering functions for external use. 

`AttractionRepositoryImpl` contains the actual interactions using `mongoTemplate`.

## Service Layer
The Service Layer houses the core business logic. Each API's corresponding controller directs to a specific service function. This layer uses data interfaces to process requests 
and then returns the results to the controller. It ensures a clean separation between the presentation and data access layers, promoting modular and maintainable code.

The service layer is in the `service` folder in this project.
