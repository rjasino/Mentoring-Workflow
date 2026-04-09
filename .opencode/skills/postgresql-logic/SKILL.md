---
name: PostgreSQL Logic
description: Guided PostgreSQL development including Schemas, JSONB, and Indexing using simple analogies.
---

# PostgreSQL Logic Skill

Use this skill when students are using PostgreSQL, especially for the AFP Specialist track.

## 🟠 Eloquent Models for PostgreSQL
- **Analogy:** "An Eloquent Model is like a 'Magic Mirror' for your database table. Whatever you do to the model in Laravel happens in your PostgreSQL database automatically."
- **Simplification:** Explain that Eloquent handles the connection details so we can focus on our data.
- **Example Pattern:**
  ```php
  // This model represents the 'students' table in PostgreSQL
  class Student extends Model {
      // 1. We tell Laravel which table to look at
      protected $table = 'students';

      // 2. These are the fields we are allowed to save
      protected $fillable = ['name', 'email', 'bio'];
  }
  ```

## 🔵 Advanced Storage (Postgres JSONB)
- **Analogy:** "JSONB is like a 'Flexi-Box' where you can toss in different types of items. Eloquent translates this into a simple PHP array for you."
- **Simplification:** Use the `$casts` property in the model to automatically turn JSON data into a PHP array.
- **Example Pattern:**
  ```php
  class Student extends Model {
      // This tells Laravel: "Treat 'preferences' like an array, not just text"
      protected $casts = [
          'preferences' => 'array'
      ];
  }
  ```

## 🟡 Reliability (Eloquent Transactions)
- **Explanation:** "A Transaction is like a 'Contract'. Either every database change inside it happens perfectly, or none of them happen at all. This protects your data from errors."
- **Example Pattern:**
  ```php
  // We use the DB::transaction function to wrap our changes
  DB::transaction(function () {
      // If any of these fail, the database resets everything automatically
      User::create(['name' => 'John']);
      Account::create(['user_id' => 1, 'balance' => 100]);
  });
  ```
