# Student Management API

## Description

This project is a full-stack Student Management application. It provides a complete backend API for **CRUD** (Create, Read, Update, Delete) operations to manage student records, along with a simple frontend interface to interact with the API.

The backend is a **.NET 9 Web API** built with ASP.NET Core. It uses **Entity Framework Core 9** to connect to a **SQLite** database (`students.db`) for data persistence. The API is documented using **Swagger (Swashbuckle)**, which is available in the development environment.

The frontend is a single `index.html` file using vanilla **JavaScript** and the `fetch` API. It allows users to view all students, add a new student (Name, Email, Phone, Address), and delete existing students.

---

## Tech Stack

### Backend
* **.NET 9**
* **ASP.NET Core Web API**
* **Entity Framework Core 9**
* **SQLite** (for data storage)
* **Swashbuckle (Swagger)** (for API documentation)

### Frontend
* **HTML5**
* **Vanilla JavaScript** (ES6+ async/await)

---

## Project Details

### Data Model
The `Student` model consists of the following properties:
* `Id` (int) - Primary Key
* `Name` (string)
* `Email` (string)
* `Phone` (string)
* `Address` (string)

### API Endpoints
The backend API is managed by the `StudentsController` and provides the following RESTful endpoints:

* `[HttpGet] /api/students`
    * **Description:** Retrieves a list of all students.
    * **Response:** `200 OK` with a JSON array of student objects.

* `[HttpGet] /api/students/{id}`
    * **Description:** Retrieves a single student by their unique ID.
    * **Response:** `200 OK` with the student object, or `404 NotFound` if not found.

* `[HttpPost] /api/students`
    * **Description:** Adds a new student to the database.
    * **Request Body:** A JSON object representing the student.
    * **Response:** `201 Created` with the newly created student object.

* `[HttpPut] /api/students/{id}`
    * **Description:** Updates an existing student's information by ID.
    * **Request Body:** A JSON object with the updated student data.
    * **Response:** `204 NoContent` if successful, `400 BadRequest` if the ID doesn't match the body, or `404 NotFound`.

* `[HttpDelete] /api/students/{id}`
    * **Description:** Deletes a specific student by ID.
    * **Response:** `204 NoContent` if successful, or `404 NotFound`.

---

## Installation

1.  **Clone the repository** (or ensure you have all the project files).
2.  **Install .NET 9 SDK** (if not already installed).
3.  Open a terminal or command prompt and navigate to the project's root directory (where `StudentManagementAPI.csproj` is located).
4.  Run the following command to restore the necessary NuGet packages:
    ```bash
    dotnet restore
    ```
5.  The project is configured to use Entity Framework Core. The database (`students.db`) will be created automatically in the root folder when the application is first run.

---

## How to Run the Project

The project consists of a backend API and a frontend HTML file. Both must be running to use the application.

### 1. Run the Backend (API)

1.  In your terminal, navigate to the project's root directory (e.g., `.../StudentManagementAPI-202303103510003-Project-a4bc3490e1fe76dd47af121ea50a488a8b2b3dd9/`).
2.  Run the project using the following command:
    ```bash
    dotnet run
    ```
3.  The API server will start. Based on the project configuration, it will listen on **`http://localhost:5001`**.
4.  You can open **`http://localhost:5001/swagger`** in your browser to view and test the API endpoints directly.

### 2. Run the Frontend

1.  Navigate to the `frontend` sub-directory.
2.  Open the **`index.html`** file directly in any modern web browser (e.g., Chrome, Firefox, Edge).
3.  The webpage will load, and you can now add, view, and delete students. The form will send requests to the backend API you started in the previous step.
4.  
