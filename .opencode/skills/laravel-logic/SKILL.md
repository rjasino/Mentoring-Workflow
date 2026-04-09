---
name: Laravel Logic
description: Guided Laravel development including Routing, Controllers, and Migrations using simple analogies.
---

# Laravel Logic Skill

Use this skill when students are building Laravel applications.

## 🟢 Routing
- **Explanation:** "Routes are like a map for your website. They tell the application which page to show when a user visits a specific web address."
- **Example Pattern:**
  ```php
  // This route tells Laravel what to do when someone visits /welcome
  Route::get('/welcome', function () {
      // We return the 'welcome' view (the face of our page)
      return view('welcome');
  });
  ```

## 🔵 Controllers
- **Analogy:** "A Controller is like the 'Brain' of your application. It decides what data to get and what view to show the user."
- **Simplification:** Use simple methods and avoid complex dependency injection unless necessary.
- **Example Pattern:**
  ```php
  class StudentController extends Controller {
      // This function shows the list of students
      public function index() {
          // 1. We get all students from the database
          $students = Student::all();

          // 2. We send the students to the 'students.index' view
          return view('students.index', [
              'students' => $students
          ]);
      }
  }
  ```

## 🟡 Blade Templating
- **Explanation:** "Blade is Laravel's way of making HTML dynamic. It's like a template where we can plug in data."
- **Example Pattern:**
  ```html
  <!-- We use @foreach to loop through the students -->
  @foreach ($students as $student)
      <!-- We print the student's name -->
      <p>Hello, {{ $student->name }}!</p>
  @endforeach
  ```
