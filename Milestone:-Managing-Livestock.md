Submarine's initial goal is to provide a way for people to manage their livestock such as fish, coral, plants, and more. This stage also involves much of the time-consuming boilerplate to begin with a working application that we can create users and associate information with their credentials.

# Projects Involved
We currently expect to have several projects covered by this particular milestone because there is a lot of concepts I wish to lay the ground work that will be important later.

## Solution Boilerplate
Set up parts of the stack such as:

### API-First REST via ASP.NET Core (Web API/MVC)

<img src="https://upload.wikimedia.org/wikipedia/commons/e/ee/.NET_Core_Logo.svg" height="100" alt=".NET Core Logo" />

Used to provide a presentation layer with an MVC-style layout that enables you to easily create new endpoints, accept request data in a variety of ways, and a dependency injection container for loading up all your services.

**Challenges**
- Having to handle various types of responses. Instead created middleware and threw exceptions it'll handle with a mapping.


### Swagger via Swashbuckle.NET

<img src="https://static1.smartbear.co/swagger/media/assets/images/swagger_logo.svg" height="100" alt=".NET Core Logo" />


Provide a generated set of documentation for all the available endpoint; allowing you to authorize through the provided UI and send your own requests. With enough tinkering, you can use summary XML comments to appear, add various examples for the many responses, and even remove customise the documentation programmatically.

``

### Authentication via JWT

<img src="https://logodix.com/logo/1989600.png" height="100" alt=".NET Core Logo" />

Needing description.

**Challenges**

- Having to create another set of settings for ExceptionHandlingMiddleware.
- Finding a way to validate if the JWT is valid for a particular resource.

### JSON Serialization/Deserialization via Newtonsoft

<img src="https://github.com/JamesNK/Newtonsoft.Json/raw/master/Doc/icons/logo.jpg" height="100" alt=".NET Core Logo" />

Though I would've preferred to use Microsoft's own `System.Text.Json` library, it does not fully support serializing dictionary keys deep enough to handle model state and it will [will require investigation in the near future](https://github.com/Diagnosea/Submarine.Api/issues/113). 

**Challenges**

- Having to use Newtonsoft because System.Text.Json isn't up to date.
- Initially your field names are serialized in PascalCase. You need to add the `CamelCaseNamingStrategy` to your setup.

### Dependency Injection via Microsoft Extension
Needing description.

### Domain Abstractions via MediatR
Needing description.

**Challenges**
- Subquerying concept when you have complex operations you don't want to keep repeating queries for. Added Instructor concept.
- Don't want to use Queries/Commands in API layer so instead use DTOs and keep MediatR concentrated in those instructors.
- Finding a common way to initialise the queries/commands in the individual domain libraries.

### Data Access by MongoDB Driver
Needing description.

**Challenges**
- Enum strings.

### Testing via NUnit
Used to capture testing units for integration and unit tests. It often involves setting up some form of the test fixture, so its place in this milestone is mostly finding a middle ground when you've got various types of tests running asynchronously.

### Mocking via Moq
Needing description.

**Challenges**
- Mocking IMediator was repetitive. Added extensions.

### Testing MongoDB via Mongo2Go
Needing description.
