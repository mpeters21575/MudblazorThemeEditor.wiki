# Contributing

Guidelines for contributing to the project.

- How to submit issues and pull requests
- Branching model
- Code review process
- Coding standards

# Coding Standards

This document outlines the coding standards and conventions for this C# project to ensure consistency and maintainability.

## General Guidelines

- Follow Microsoft's C# Coding Conventions
- Use meaningful and descriptive names for variables, methods, and classes
- Write self-documenting code with clear comments where necessary
- Keep methods small and focused on a single responsibility

## Naming Conventions

### Classes and Interfaces
- Use PascalCase for class names: `UserService`, `DatabaseConnection`
- Prefix interfaces with 'I': `IUserRepository`, `ILogger`

### Methods and Properties
- Use PascalCase: `GetUserById()`, `IsActive`
- Use verbs for methods: `Calculate()`, `Process()`, `Validate()`

### Variables and Fields
- Use camelCase for local variables: `userName`, `isValid`
- Use camelCase with underscore prefix for private fields: `_connectionString`, `_logger`
- Use PascalCase for constants: `MaxRetryAttempts`, `DefaultTimeout`

## Code Structure

### File Organization
- One class per file
- File name should match the class name
- Organize using statements alphabetically

### Method Structure
- Keep methods under 20 lines when possible
- Use early returns to reduce nesting
- Parameters should not exceed 4-5 in count

## Documentation

### XML Documentation
- Use XML documentation comments for public APIs
- Include `<summary>`, `<param>`, and `<returns>` tags

```csharp
/// <summary>
/// Retrieves a user by their unique identifier.
/// </summary>
/// <param name="userId">The unique identifier of the user.</param>
/// <returns>The user object if found, otherwise null.</returns>
public User GetUserById(int userId)
{
    // Implementation
}