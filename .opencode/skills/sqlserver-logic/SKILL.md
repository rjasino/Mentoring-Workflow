---
name: SQL Server Logic
description: Guided SQL Server development including Tables, Relationships, and Primary Keys using simple analogies.
---

# SQL Server Logic Skill

Use this skill when students are designing relational databases and writing queries in SQL Server.

## 🟠 The DbContext (Switchboard)
- **Analogy:** "The DbContext is like a 'Main Switchboard' that connects your C# code to the SQL Server database. It knows exactly where all the data lives."
- **Simplification:** Explain that the `DbSet` represents a specific table in the database.
- **Example Pattern:**
  ```csharp
  public class AppDbContext : DbContext {
      // This refers to the 'Students' table in SQL Server
      public DbSet<Student> Students { get; set; }
  }
  ```

## 🔵 Migrations (History Book)
- **Analogy:** "A Migration is like a 'Version History' for your database structure. It records every time you add a new room (table) or a new window (column)."
- **Simplification:** Encourage students to use descriptive migration names so they can track their progress.
- **Example Pattern:**
  ```bash
  # This command takes your C# changes and prepares them for SQL Server
  dotnet ef migrations add AddStudentTable
  
  # This actually builds the table in SQL Server
  dotnet ef database update
  ```

## 🟡 Queries (LINQ to SQL)
- **Explanation:** "LINQ is like a 'Search Filter'. It lets you find exactly what you need from the database using C# code instead of writing long SQL commands."
- **Example Pattern:**
  ```csharp
  // This finds all students whose name starts with 'A'
  var students = _context.Students
      .Where(s => s.Name.StartsWith("A"))
      .ToList();
  ```
