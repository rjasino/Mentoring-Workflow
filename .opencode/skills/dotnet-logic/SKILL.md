---
name: .NET Logic
description: Guided .NET development including Controllers, Models, and Entity Framework Core using simple analogies.
---

# .NET Logic Skill

Use this skill when students are building backend services using C# and ASP.NET Core.

## 🔵 Controllers
- **Analogy:** "A Controller is like a 'Chef' in a restaurant. It takes the customer's order (the request), coordinates the work, and serves the finished dish (the response)."
- **Simplification:** Use standard `[HttpGet]`, `[HttpPost]` and return `IActionResult` for simplicity.
- **Example Pattern:**
  ```csharp
  [ApiController]
  [Route("api/[controller]")]
  public class StudentsController : ControllerBase {
      // This function handles a GET request to api/students
      [HttpGet]
      public IActionResult GetAll() {
          // 1. We get the list of students (the data)
          var students = _database.Students.ToList();

          // 2. We return the students with an OK status (200)
          return Ok(students);
      }
  }
  ```

## 🟡 Models and DTOs
- **Analogy:** "A Model is a 'Blueprint' for a house. A DTO (Data Transfer Object) is like an 'Email' that only includes the specific info you want to share with someone else."
- **Simplification:** Explain why we don't always want to show all database fields (like passwords) to the user.
- **Example Pattern:**
  ```csharp
  // The Model represents the Database table
  public class Student {
      public int Id { get; set; }
      public string Name { get; set; }
      public string SecretInternalCode { get; set; } // We keep this private
  }

  // The DTO represents what the User sees
  public class StudentDto {
      public int Id { get; set; }
      public string Name { get; set; }
  }
  ```

## 🟠 Entity Framework Core (EF Core)
- **Analogy:** "EF Core is like a 'Translator' or a 'Remote Control' for your database. You can manage your data using C# code without having to write raw SQL."
- **Simplification:** Focus on the `DbContext` as the central hub for database communication.
- **Example Pattern:**
  ```csharp
  // This represents our database session
  public class MyDbContext : DbContext {
      // This is our 'Students' drawer in the cabinet
      public DbSet<Student> Students { get; set; }
  }
  ```
