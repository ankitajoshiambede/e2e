# e2e

## Configure Eureka Server

- Download from spring initializer project: add eureka server in dependencies
- Add annotation @EnableEurekaServer on main methods class
- Add in application.yaml/ application properties file
  - server.port
  - eureka.client.register-with-eureka=false and eureka.client.fetch-registry=false (so that eureka will act as server and not client)
- Run application and check on localhost

## Restaurant microservice

- REST APIs, Java 11, MySQL DB, Spring Boot, Lombok(for getters and setters), Eureka Client(to register to eureka server), mapstruct(map entities to DTOs and vice versa, entities are used onyl in repository layer, at controller and service layers DTOs are used instead of entities)
- Add dependencies for spring web, eureka client, lombok, mysql connector, data data jpa, MySQL Driver 
- App dependency for mapstruct separately since its not available in Spring initializer
- MVC architecture: controller, service, repo, entity, DTO
- controller will contain all REST endpoints, service contains buisness logic, repository to interact with database, dto to pass dto entities from controller and service layer, entity which represent entities in database

#### Entity
- Annotate entity with @Entity: Entities in JPA are nothing but POJOs representing data that can be persisted in the database. An entity represents a table stored in a database. Every instance of an entity represents a row in the table. (refer : https://www.baeldung.com/learn-jpa-hibernate) , import from jakarta.persistence.Entity
- the name of the table in the database and the name of the entity won’t be the same. In these cases, we can specify the table name using the @Table annotation
- Annotate with @Data: lombok dependency: The Lombok @Data annotation is a convenience annotation that bundles @ToString, @EqualsAndHashCode, @Getter, @Setter, and @RequiredArgsConstructor into one. @Data annotation does not automatically generate a no-args (no-arguments) constructor by default, The @RequiredArgsConstructor generates a constructor that only includes final fields and fields annotated with @NonNull that are not initialized where declared
- Add @AllArgsConstructor, if you write @AllArgsConstrcutor you need @NoArgsConstructor (havent explored further yet)
- Add @Id and @GeneratedType(strategy = GenerationType.AUTO) to Id field, two tables one for table and one for hibernate sequence will be created in database

#### DTO
- Annotate with @Data, @AllArgsConstructor, @NoArgsConstructor

#### Repo
- create interface RestaurantRepo (all operations we need are there in JPA, so we dont need impl as of now)
- extend JPARepository<EntityName, PrimaryKey data type> e.g. extends  JPARepository<Repository, Integer>
- Annotate with @Repository

#### Service
- Annotate with @Service: to create bean and spring container for us (Beans are the application objects (POJOs). The container is the framework machinery that manages them.)
- Add @Autowired repository Bean

#### Controller
- Annotate with @RestController which is combination of controller and responsebody which makes sure result is in json format and it does not return any JSP page or model
- Annotate with @RequestMapping
- Add @Autowired restaurant service
- Create endpoint as methods (explore further)
  - annotate method with @GetMapping, @PostMapping
  - Return maybe ResponseBody

## Other
- Spring Data JPA almost always uses Hibernate internally as the underlying ORM provider to manage database interactions, especially in
