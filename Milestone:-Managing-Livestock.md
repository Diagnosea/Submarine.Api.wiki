Submarine's initial goal is to provide a way for people to manage their livestock such as fish, coral, plants, and more. This stage also involves much of the time-consuming boilerplate to begin with a working application that we can create users and associate information with their credentials.

# Projects Involved
We currently expect to have several projects covered by this particular milestone because there is a lot of concepts I wish to lay the ground work that will be important later.

## Solution Boilerplate
Set up parts of the stack such as:

### API-First REST via ASP.NET Core (Web API/MVC)

<img src="https://upload.wikimedia.org/wikipedia/commons/e/ee/.NET_Core_Logo.svg" height="100" alt=".NET Core Logo" />

Used to provide a presentation layer with an MVC-style layout that enables you to easily create new endpoints, accept request data in a variety of ways, and a dependency injection container for loading up all your services.

```
namespace Diagnosea.Submarine.Api.Controllers
{
    [ApiController]
    [SubmarineAuthorize]
    [Route("v{version:apiVersion}/" + RouteConstants.User.Base)]
    public class UserController : ControllerBase
    {
        private readonly IUserInstructor _userInstructor;

        public UserController(IUserInstructor userInstructor)
        {
            _userInstructor = userInstructor;
        }
        
        /// <summary>
        /// Get a user by their ID.
        /// </summary>
        [ActionName(nameof(GetUserAsync))]
        [HttpGet("{userId}")]
        [SubmarineAuthorize(UserRole.Administrator)]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        [SwaggerResponse(StatusCodes.Status200OK, Type = typeof(UserResponse))]
        [SwaggerResponse(StatusCodes.Status400BadRequest, Type = typeof(ExceptionResponse))]
        [SwaggerResponse(StatusCodes.Status404NotFound, Type = typeof(ExceptionResponse))]
        public async Task<IActionResult> GetUserAsync([FromRoute] GetUserRequest request, CancellationToken token)
        {
            var user = await _userInstructor.GetAsync(request.UserId, token);
            return Ok(user.ToResponse());
        }
    }
}
```

**Challenges**
List challenges you faced here.

### Swagger via Swashbuckle.NET

<img src="https://static1.smartbear.co/swagger/media/assets/images/swagger_logo.svg" height="100" alt=".NET Core Logo" />


Provide a generated set of documentation for all the available endpoint; allowing you to authorize through the provided UI and send your own requests. With enough tinkering, you can use summary XML comments to appear, add various examples for the many responses, and even remove customise the documentation programmatically.

``

**Challenges**
List challenges you faced here.

### Authentication via JWT
Needing description.

**Challenges**
List challenges you faced here.

### JSON Serialization/Deserialization via JSON.NET (Newtonsoft)
Though I would've preferred to use Microsoft's own `System.Text.Json` library, it does not fully support serializing dictionary keys deep enough to handle model state and it will [will require investigation in the near future](https://github.com/Diagnosea/Submarine.Api/issues/113). 

**Challenges**
List challenges you faced here.

### Dependency Injection via Microsoft Extension
Needing description.

**Challenges**
List challenges you faced here.

### Domain Abstractions via MediatR
Needing description.

**Challenges**
List challenges you faced here.

### Data Access by MongoDB Driver
Needing description.

**Challenges**
List challenges you faced here.

### Testing via NUnit
Used to capture testing units for integration and unit tests. It often involves setting up some form of the test fixture, so its place in this milestone is mostly finding a middle ground when you've got various types of tests running asynchronously.

**Challenges**
List challenges you faced here.

### Mocking via Moq
Needing description.

**Challenges**
List challenges you faced here.

### Testing MongoDB via Mongo2Go
Needing description.

**Challenges**
List challenges you faced here.