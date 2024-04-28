A Practical Example

Let's illustrate the concepts discussed earlier with a concrete example using C# and ASP.NET Core:

**Scenario:**

We'll develop a simple library for managing tasks, with an ASP.NET Core API to interact with the tasks and DocFX for generating documentation.

**Project Structure:**

*   **TaskManager.Domain (Class Library):** Contains core entities and interfaces.
*   **TaskManager.Application (Class Library):** Implements use cases and interacts with the domain layer.
*   **TaskManager.Infrastructure (Class Library):** Implements infrastructure concerns, including DocFX integration.
*   **TaskManager.Api (ASP.NET Core Web API):** Exposes API endpoints for managing tasks and triggering documentation generation.

**Domain Layer (`TaskManager.Domain`):**
```C#
// Task entity
public class TaskItem
{
    public int Id { get; set; }
    public string Title { get; set; }
    public bool IsCompleted { get; set; }
}

// Interface for task repository
public interface ITaskRepository
{
    Task<List<TaskItem>> GetTasksAsync();
    Task<TaskItem> AddTaskAsync(TaskItem task);
    // ... other methods for managing tasks ...
}
```

**Application Layer (`TaskManager.Application`):**
```C#
// Use case for getting all tasks
public class GetTasksUseCase
{
    private readonly ITaskRepository _taskRepository;

    public GetTasksUseCase(ITaskRepository taskRepository)
    {
        _taskRepository = taskRepository;
    }

    public async Task<List<TaskItem>> Execute()
    {
        return await _taskRepository.GetTasksAsync();
    }
}
```

**Infrastructure Layer (`TaskManager.Infrastructure`):**
```C#
// DocFX implementation
public class DocFXDocumentationGenerator : IDocumentationGenerator
{
    public void GenerateDocumentation()
    {
        // Configure and run DocFX (using sanitized paths and appropriate security measures)
        // ... DocFX generation logic ...
    }
}

// Example of a task repository implementation (could use a database, in-memory store, etc.)
public class InMemoryTaskRepository : ITaskRepository
{
    // ... Implementation for managing tasks in memory ... 
}
```

**Presentation Layer (`TaskManager.Api`):**
```C#
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class TasksController : ControllerBase
{
    private readonly GetTasksUseCase _getTasksUseCase;

    public TasksController(GetTasksUseCase getTasksUseCase)
    {
        _getTasksUseCase = getTasksUseCase;
    }

    [HttpGet]
    public async Task<IActionResult> GetTasks()
    {
        var tasks = await _getTasksUseCase.Execute();
        return Ok(tasks);
    }
}

// Example of a controller for triggering documentation generation (with authorization)
[Authorize(Roles = "DocumentationAdmin")]
[ApiController]
[Route("api/[controller]")]
public class DocumentationController : ControllerBase
{
    private readonly IDocumentationGenerator _documentationGenerator;

    public DocumentationController(IDocumentationGenerator documentationGenerator)
    {
        _documentationGenerator = documentationGenerator;
    }

    [HttpPost]
    public IActionResult GenerateDocumentation()
    {
        _documentationGenerator.GenerateDocumentation();
        return Ok("Documentation generation initiated.");
    }
}
```

**Integration and Configuration:**

*   Use dependency injection to wire up dependencies between layers (e.g., inject `ITaskRepository` into `GetTasksUseCase`).
*   Configure DocFX in `docfx.json`, specifying paths to input files (including XML documentation) and desired output.
*   Implement authorization and security measures as needed. 

**Running the Example:**

1.  Build the solution.
2.  Run the ASP.NET Core API project.
3.  Use tools like Postman or curl to interact with the API endpoints.
4.  Trigger documentation generation through the `DocumentationController` endpoint (if authorized).
5.  View the generated documentation in the specified output directory.

**Remember:** This is a simplified example. A real-world application would likely involve more complex domain logic, additional use cases, and a more robust infrastructure implementation. 
﻿