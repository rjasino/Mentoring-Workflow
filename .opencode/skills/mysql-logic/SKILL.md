---
name: MySQL Logic
description: Guided MySQL development including Migrations, Eloquent Models, and Relationships using simple analogies.
---

# MySQL Logic Skill

Use this skill when students are designing databases using MySQL and Eloquent.

## 🟠 Migrations
- **Analogy:** "A Migration is like a History Book of your database structure. It records every change you make to the table."
- **Simplification:** Use descriptive column names and simple data types.
- **Example Pattern:**
  ```php
  // This migration creates a new 'students' table
  Schema::create('students', function (Blueprint $table) {
      // 1. We add a unique ID for each student
      $table->id();
      // 2. We add a column for the student's name (text)
      $table->string('name');
      // 3. We add a column for the student's age (number)
      $table->integer('age');
      // 4. We record when the student was added
      $table->timestamps();
  });
  ```

## 🔵 Eloquent Models
- **Analogy:** "A Model is like a Blueprint for an object. It represents a single row in your database table."
- **Simplification:** Use simple attributes and manual logic before introducing complex relationships.
- **Example Pattern:**
  ```php
  class Student extends Model {
      // This refers to the 'students' table in our MySQL database
      protected $table = 'students';
      
      // These are the columns we can fill with data
      protected $fillable = ['name', 'age'];
  }
  ```

## 🟡 SQL Queries (Raw vs. Eloquent)
- **Explanation:** "Eloquent is a way to talk to MySQL without writing complex SQL commands. It's like a translator."
- **Example Pattern:**
  ```php
  // This finds a student with an ID of 1
  $student = Student::find(1);
  
  // This finds all students who are 20 years old
  $students = Student::where('age', 20)->get();
  ```
