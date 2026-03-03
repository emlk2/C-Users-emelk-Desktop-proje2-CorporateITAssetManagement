# Corporate IT Asset Management System

Simple ASP.NET Core MVC application to track company hardware and assignments.

## Features
- User login (admin & standard) with BCrypt hashed passwords
- Admin dashboard showing counts and links
- Employee CRUD operations
- Equipment inventory, assign/unassign to employees
- Bootstrap 5 based UI
- SQLite database auto-created with seed data

## Getting Started
1. Ensure you have .NET 8.0 SDK installed.
2. Open terminal in project folder.
3. Run `dotnet restore` then `dotnet run`.
4. Navigate to `http://localhost:5025` and login with `admin` / `1234`.

## Deployment
- Any hosting that supports .NET 8 can run the app.
- For Azure App Service or Render, publish the project with `dotnet publish -c Release` and upload the `bin/Release/net8.0/publish` folder.
- Set environment variable `ASPNETCORE_ENVIRONMENT=Production`.

## Database
SQLite file `corporateit.db` is created in project root automatically.

## GitHub
Create a new repository on GitHub and run:
```bash
git remote add origin https://github.com/<yourusername>/CorporateITAssetManagement.git
git push -u origin main
```

## Notes
- Password hashing done with `BCrypt.Net-Next`.
- Forms protected with anti-forgery tokens.
- Input validated using DataAnnotations.


---
*This project was scaffolded using GitHub Copilot helper.*