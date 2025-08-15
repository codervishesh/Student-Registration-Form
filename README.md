# Student-Registration-Form
This project is a simple and clean student registration form created with HTML5. It’s designed for situations like college admissions, course enrollments, or event registrations. The form is easy to edit, mobile-friendly, and includes basic validation to make sure users fill in the right details.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Student Registration Form</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 30px;
    }

    h1 {
      font-weight: bold;
    }

    label {
      display: block;
      margin-top: 15px;
      font-weight: bold;
    }

    input[type="text"],
    input[type="email"],
    input[type="number"] {
      padding: 8px;
      width: 250px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }

    input[type="submit"] {
      margin-top: 20px;
      padding: 8px 16px;
      border: none;
      border-radius: 4px;
      background-color: #eee;
      cursor: pointer;
    }

    input[type="submit"]:hover {
      background-color: #ddd;
    }
  </style>
</head>
<body>

  <h1>Student Registration Form</h1>

  <form>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" placeholder="Enter your full name" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" placeholder="Enter your email" required>

    <label for="age">Age:</label>
    <input type="number" id="age" name="age" placeholder="Enter" min="0" required>

    <br>
    <input type="submit" value="Register">
  </form>

</body>
</html>
