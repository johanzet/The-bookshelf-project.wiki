As I have been working mainly with architecture and requirements, I have not done any programming in a couple of years, and I have not kept up with all the developments on the technical side. The projects I've been involved in has not required me to do so. 

The idea of the bookshelf project is to create a functionally simple web app which I will use to acquaint myself with various frameworks/techniques/platforms. Which these are I guess will change over time. I hope I will be able to keep the documentation updated.

The system at the same time needs to be complex enough to expose the complexity of microservice design, with multiple options regarding service implementation and a need for inter-service communication and service orchestration.

# The bookshelf application
In the bookshelf app, users will be able to register books and add them to their virtual bookshelf. Books can be marked as read, and users can write reviews.

## Information model
The information model is not for a real-world application. It only needs to be sufficient for creating a couple of services whose data might be combined in a couple of ways. 

### Logical information model
![](https://github.com/johanzet/The-bookshelf-project/blob/master/documentation/images/Bookshelf%20logical%20data%20model.png)
### Physical data model (relational)
I don't know if it will be implemented this way, but an implementation in a relational database should look something like this.
![](https://github.com/johanzet/The-bookshelf-project/blob/master/documentation/images/Bookshelf%20physical%20relational%20data%20model.png)
## Web application
The web application will provide a reactive user interface. The following basic functionality will be implemented:
* [UC01: Create user](https://github.com/johanzet/The-bookshelf-project/wiki/UC01:-Create-user)
* [UC02: Login user](../wiki/UC02:-Login-user)
* [UC03: Edit user](../wiki/UC03:-Edit-user)
* [UC04: Logout user](../wiki/UC04:-Logout-user)
* [UC05: Add publisher](../wiki/UC05:-Add-publisher)
* [UC06: Add issue](../wiki/UC06:-Add-issue)
* [UC07: Add title](../wiki/UC07:-Add-title)
* [UC08: Add writer](../wiki/UC08:-Add-writer)
* [UC09: Add issue to bookshelf](../wiki/UC09:-Add-issue-to-bookshelf)

# The start list
This is an initial list of ideas of what might be involved. 
* Develop using IntelliJ
* Build with Gradle
* Github, doc on github wiki
* Spring boot
* Database? Cassandra? 
* Implement as microservices
* Deploy in a clod service
* Frontend framework? React?
* Reactive
* Oauth2, JWT
* Diagrams using draw.io
* GraphQL (but I will probably go for basic REST services)
* Distributed logging
* API Gateway. Netflix Zoo?
* Aggregating service using Apache Camel for inter-service communication.

# Service design
The system will be built using a microservice architecture. The design will take into consideration the following aspects:
-From a functional wiew, what services are needed?
-From a data view, how should the services be implemented? The data structure may affect what services are implemented.
-From a consumer view (web app), what services are needed? 

## The starting point
An obvious starting point is with a (micro)service for each object/table:
* UserService
* BookshelfService
* PublisherService
* WriterService
* TitleService
* IssueService

## Functional view
* createUser
* updateUser
* authenticate

# Applied technologies
Just an unsorted list of technologies currently used for the project
* Spring Boot 2.2.1
* WebFlux - to create a reactive system
* Spring Boot Actuator - "Enables a number of valuable endpoints for management and monitoring"
* Java 8
* Projects packaged as fat JARs