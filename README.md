# CRUD-Book-Management-System
# Exercise: Django MVT – CRUD Operations

**Title:** Book Management System

**Aim:** To develop a simple Book Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage book details. The application should allow users to add, view, update, and delete book records.

**Model Details:**

Create a `Book` model with the following fields:

1. `title` – CharField
2. `author` – CharField
3. `price` – IntegerField

**Tasks to Perform:**

1. Create a Django project and an application.
2. Define the `Book` model and perform database migrations.
3. Implement the Create operation to add new book details.
4. Implement the Read operation to display all books.
5. Implement the Update operation to modify a book's price.
6. Implement the Delete operation to remove a book record.
7. Configure URL routing and create the required HTML templates.
8. Test all CRUD operations in the browser.
   
**Code:**
```html

<!DOCTYPE html>
<html>
<head>
    <title>Whispers of Yesterday</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <div class="book">
        <p class="top">A STORY OF LOVE & MEMORIES</p>

        <div class="moon">☾</div>

        <h1>Whispers<br>of Yesterday</h1>

        <p class="subtitle">
            Some memories never fade.
        </p>

        <div class="flowers">✿ ❀ ✿</div>

        <p class="author">A NOVEL BY ASVITHA R</p>
    </div>

    <button onclick="changeBook()">
        Turn a New Page ✨
    </button>

    <p id="message">Every book holds a little magic.</p>
</div>

<script src="script.js"></script>
</body>
</html>
```


**Expected Result:**
<img width="1920" height="1080" alt="Screenshot (16)" src="https://github.com/user-attachments/assets/ee9aa2e5-228f-402d-a3d6-cd14b418bc70" />

A working Django MVT application that performs Create, Read, Update, and Delete operations on book records using Django ORM.
