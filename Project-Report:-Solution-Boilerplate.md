<img src="https://i.imgur.com/B5NqVu4.png" />


Set up parts of the stack such as:

# API-First REST via ASP.NET Core (Web API/MVC)
Used to provide a presentation layer with an MVC-style layout that enables you to easily create new endpoints, accept request data in a variety of ways, and a dependency injection container for loading up all your services.

## Challenges

### Exception Middleware for Exceptional Statuses
Having to handle various types of responses. Instead created middleware and threw exceptions it'll handle with a mapping.


# Swagger via Swashbuckle.NET
Provide a generated set of documentation for all the available endpoint; allowing you to authorize through the provided UI and send your own requests. With enough tinkering, you can use summary XML comments to appear, add various examples for the many responses, and even remove customise the documentation programmatically.

## Challenges

### Schemas Having Namespace in Title
Swagger would show a list of schemes at the bottom.

# Authentication via JWT
Needing description.

## Challenges

### Response Serialization in Exception Middleware
Having to create another set of settings for ExceptionHandlingMiddleware.

### Resource-specific JWT Validation
Finding a way to validate if the JWT is valid for a particular resource.

## JSON Serialization/Deserialization via Newtonsoft
Though I would've preferred to use Microsoft's own `System.Text.Json` library, it does not fully support serializing dictionary keys deep enough to handle model state and it will [will require investigation in the near future](https://github.com/Diagnosea/Submarine.Api/issues/113). 

## Challenges

### Newtonsoft over STJ
Having to use Newtonsoft because System.Text.Json isn't up to date.

### Field Names Being Serialized in PascalCase
Initially your field names are serialized in PascalCase. You need to add the `CamelCaseNamingStrategy` to your setup.

### ModelStateDictionary Keys Not Being Serialized
# Dependency Injection via Microsoft Extension
Needing description.

# Domain Abstractions via MediatR
Needing description.

## Challenges

### Calling Handlers in Handlers
Subquerying concept when you have complex operations you don't want to keep repeating queries for. Added Instructor concept.

### Queries/Commands in API Layer
Don't want to use Queries/Commands in API layer so instead use DTOs and keep MediatR concentrated in those instructors.

### Initialising Queries/Commands From Separate Assemblies
Finding a common way to initialise the queries/commands in the individual domain libraries.

# Data Access by MongoDB Driver
Needing description.

## Challenges

### Serializing Enums as Strings, Not Integers
By default, MongoDB treats enumerations as their integer value, rather than a string.

# Testing via NUnit
Used to capture testing units for integration and unit tests. It often involves setting up some form of the test fixture, so its place in this milestone is mostly finding a middle ground when you've got various types of tests running asynchronously.

## Challenges
Currently none.

# Mocking via Moq
Needing description.

## Challenges

### Mocking IMediator Sending/Publishing
Mocking IMediator was repetitive. Added extensions.

# Testing MongoDB via Mongo2Go
Needing description.

## Challenges
Currently none.