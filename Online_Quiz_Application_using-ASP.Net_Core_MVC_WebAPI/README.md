Online Quiz API

A robust and scalable Online Quiz Web API built with ASP.NET Core 5.0 and Entity Framework Core, designed to manage quiz questions and categories with full CRUD operations.

🚀 Features:

Question Management: Create, read, update, and delete quiz questions
Category Management: Organize questions by categories (C#, MsSQL, ASP.NET Core)
RESTful API: Clean REST endpoints for all operations
Entity Framework Core: Code-first database approach with migrations
SQL Server Integration: Uses MSSQLLocalDB for development
Swagger Documentation: Interactive API documentation
Repository Pattern: Clean separation of concerns

🛠️ Technology Stack:

Backend: ASP.NET Core 5.0
Database: SQL Server (LocalDB for development)
ORM: Entity Framework Core 5.0
Architecture: Repository Pattern, MVC
Documentation: Swagger/OpenAPI

📋 Prerequisites
Before running this project, ensure you have the following installed:
.NET 5.0 SDK
Visual Studio 2019/2022 or VS Code
SQL Server Express LocalDB (usually comes with Visual Studio)

🏃‍♂️ Setup and Installation:

1. Clone the Repository

git clone <your-repository-url>
cd OnlineQuizApi

2. Database Setup
The project uses Entity Framework Core Code First approach with automatic migrations. The database will be created automatically when you run the application.

3. Configuration
Update the connection string in appsettings.json if needed:

json
"ConnectionStrings": {
  "DefaultConnections": "server=(localdb)\\MSSQLLocalDB;Database=OnlineQuizApiDB; Trusted_Connection=true"
}

4. Run Database Migrations
The project includes initial migrations with seeded data. Run the following command in Package Manager Console:

Update-Database
Or via CLI:

dotnet ef database update


5. Run the Application
You can run the application using:
Using Visual Studio:
Press F5 or click the Run button
The application will start on https://localhost:5001 and http://localhost:5000

Using .NET CLI:
dotnet run


6. Access the API
Once running, you can access:

Swagger UI: https://localhost:5001/swagger

API Base URL: https://localhost:5001/api

🎯 API Endpoints
Questions Controller
GET /api/Questions - Get all questions
GET /api/Questions/{id} - Get question by ID
POST /api/Questions - Create new question
PUT /api/Questions/{id} - Update existing question
DELETE /api/Questions/{id} - Delete question
GET /api/Questions/GetQuestionByCategory/{catId} - Get questions by category

Categories Controller
Similar CRUD operations for categories (implied from repository)

🧪 Testing the API
Using Swagger UI
Navigate to https://localhost:5001/swagger

You'll see all available API endpoints
Expand any endpoint and click "Try it out" to test
Use the provided JSON examples to create and update resources
Using Postman/curl

Get All Questions:
GET https://localhost:5001/api/Questions

Create a New Question:
POST https://localhost:5001/api/Questions

Content-Type: application/json

{
  "question": "What is ASP.NET Core?",
  "option1": "A web framework",
  "option2": "A database",
  "option3": "A programming language",
  "option4": "An operating system",
  "corrAns": "A web framework",
  "categoryId": 3
}

🗃️ Database Schema

Categories Table
CategoryId (Primary Key)
Title (Category name)
Questions Table
Id (Primary Key)

Question (The question text)
Option, Option2, Option3, Option4 (Multiple choices)
CorrAns (Correct answer)
CategoryId (Foreign Key to Categories)

🔧 Design Choices and Assumptions

Architecture Decisions
Repository Pattern: Implemented to abstract data access layer and promote testability
Entity Framework Core: Chosen for rapid development and LINQ support
Code-First Approach: Enables version control of database schema through migrations
Seeded Data: Initial migration includes sample questions and categories for demonstration

API Design
RESTful Conventions: Follows standard HTTP verbs and status codes
Async/Await: All operations are asynchronous for better scalability
Global Error Handling: Consistent error responses with appropriate HTTP status codes
DTOs: Using entity models directly for simplicity (consider using ViewModels for complex scenarios)

Security Considerations
Currently configured for development environment
For production, consider adding:
Authentication/Authorization
Input validation
CORS policies
HTTPS enforcement


📁 Project Structure
OnlineQuizApi/
├── Controllers/
│   ├── QuestionsController.cs
│   └── WeatherForecastController.cs
├── Models/
│   ├── Questions.cs
│   ├── Categories.cs
│   └── ApplicationDbContext.cs
├── Repositories/
│   ├── IQuestionsRepository.cs
│   ├── QuestionsRepository.cs
│   ├── ICategoryRepository.cs
│   └── CategoryRepository.cs
├── Migrations/
│   └── [EF Core migration files]
└── appsettings.json


🚀 Deployment Notes
For production deployment:
Update connection string to point to production SQL Server
Set environment to Production
Ensure all migrations are applied
Configure proper CORS policies
Set up authentication if required

🤝 Contributing

Fork the repository
Create a feature branch
Commit your changes
Push to the branch
Create a Pull Request