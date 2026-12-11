# Student Directory API

## Project Overview
A simple RESTful Web API built using ASP.NET Core to manage student records using an in-memory static list.

## Technologies Used
- C#
- ASP.NET Core Web API
- .NET 10
- REST API
- Swagger

## Features
- Retrieve all students.
- Retrieve a student by ID.
- Add a new student.
- Delete a student by ID.
- Handle missing student records using HTTP 404 responses.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/students | Get all students |
| GET | /api/students/{id} | Get student by ID |
| POST | /api/students | Add a student |
| DELETE | /api/students/{id} | Delete a student |

## How to Run

```bash
dotnet restore
dotnet build
dotnet run
```

Open Swagger to test the API endpoints.

## Learning Objective
To understand ASP.NET Core Web API fundamentals, HTTP methods, routing, controllers, IActionResult, and HTTP status codes.
