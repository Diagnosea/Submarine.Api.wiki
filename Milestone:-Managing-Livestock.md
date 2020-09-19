Submarine's initial goal is to provide a way for people to manage their livestock such as fish, coral, plants, and more. This stage also involves much of the time-consuming boilerplate to begin with a working application that we can create users and associate information with their credentials.

# Projects Involved
We currently expect to have several projects covered by this particular milestone because there is a lot of concepts I wish to lay the ground work that will be important later.

## Solution Boilerplate
Set up parts of the stack such as:

### API-First REST via ASP.NET Core (Web API/MVC)
Used to provide a presentation layer with an MVC-style layout that enables you to easily create new endpoints, accept request data in a variety of ways, and a dependency injection container for loading up all your services.

### Swagger via Swashbuckle.NET
Provide a generated set of documentation for all the available endpoint; allowing you to authorize through the provided UI and send your own requests. With enough tinkering, you can use summary XML comments to appear, add various examples for the many responses, and even remove customise the documentation programmatically.

 - **Swagger** is used to 
 - **Newtonsoft** is used to serialize and deserialize JSON. Though I would've preferred to use Microsoft's own `System.Text.Json` library, it does not fully support serializing dictionary keys deep enough to handle model state and it will [will require investigation in the near future](https://github.com/Diagnosea/Submarine.Api/issues/113). 
- **NUnit** is used to capture testing units for integration and unit tests. It often involves setting up some form of the test fixture, so its place in this milestone is mostly finding a middle ground when you've got various types of tests running asynchronously.
- **Moq** is used specifically in a unit test to mock injectable services and verify they're called as expected. It's easily abstracted, such as for MediatR which typically consists of the same method signature. 



as Swagger, Newtonsoft, NUnit & Moq, MongoDB and its conventions, the API Client and other exposable abstractions, et cetera.

See the project board [here](https://github.com/Diagnosea/Submarine.Api/projects/10).