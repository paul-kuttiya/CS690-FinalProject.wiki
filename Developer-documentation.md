## Requirements

- GiftTrackerApp is a CLI-based application built with .NET that manages gift ideas and transactions.
- Requires .NET 6.0 SDK (or later), a command-line environment, and Git (if deploying from a repository).

## Project Guidelines
The application contains `GiftTrackerApp`, which contains the core application logic, and `GiftTrackerApp.Tests`, which houses comprehensive unit tests to verify each component’s functionality.

### GiftTrackerApp

**Program.cs**

Functions as the application’s entry point. It validates the existence of the designated data directory, loads any preexisting user records, and initiates the console-based interface, directing user interactions through a structured menu system.

**Data Directory**

Stores all runtime user data. A `DataPlaceholder` subdirectory provides initial template files. As users engage with the command-line interface, individualized files (e.g., `Data/<username>.txt`) are generated and updated within this directory.

**Helpers**

The `GiftTrackerApp/Helpers` centralizes methods for console interactions, facilitating consistent input reading, output formatting, and menu rendering throughout the application.

**Models**

`GiftTrackerApp/Models` defines the `GiftIdea` model with properties for an identifier, title, description, notes, recipient, price, and timestamp, ensuring that each gift suggestion is represented with complete and accurate metadata.

**Repositories**

`GiftTrackerApp/Repositories` implements the `GiftIdeaRepository` class to abstract file based persistence. Responsibilities include loading existing gift records, persisting new or modified entries, and deleting records as required, thereby decoupling data storage concerns from business logic.

**Services**

`GiftTrackerApp/Services` encapsulates the business rules within the `GiftIdeaService` class. This service orchestrates the creation, modification, deletion, retrieval, and summary reporting of gift ideas, leveraging the repository layer to maintain data integrity and enforce operational constraints.

---

### GiftTrackerApp.Tests

Mirrors the structure of the main project to provide targeted validation of each module:

- **Helper Tests** verify the reliability of console interaction utilities.
- **Model Tests** confirm the correct instantiation and behavior of the `GiftIdea` entity.
- **Program Tests** simulate end-to-end execution of the console menu to ensure accurate control flow.
- **Repository Tests** validate the integrity of data-loading, saving, and deletion operations.
- **Service Tests** encompass all business scenarios, including adding, editing, deleting, querying, and summarizing gift ideas.

## Getting Started

1. Clone the repository and navigate into the project root directory (where `GiftTrackerSolution.sln` resides).
2. From the solution root, execute:
   ```bash
   dotnet restore GiftTrackerSolution.sln
   ```
   This restores all required dependencies.
3. Build the solution to verify that compilation succeeds:
   ```bash
   dotnet build GiftTrackerSolution.sln
   ```
4. Launch the application from the solution root:
   ```bash
   dotnet run --project GiftTrackerApp/GiftTrackerApp.csproj
   ```
5. Run the full suite of unit tests:
   ```bash
   dotnet test GiftTrackerApp.Tests/GiftTrackerApp.Tests.csproj
   ```

## Development Workflow

To contribute:

1. Review the project guidelines, file organization, testing conventions from the above and [User Documentation](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/User-Documentation)
2. Visit [deployment documentation](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/Deployment-documentation) to find the latest release and review the deployment guidelines.
3. Create a new feature branch from `main`:
   ```bash
   git checkout -b feature/your-feature
   ```
4. Implement your changes in the appropriate project folders (e.g., Models, Repositories, Services) and add or update corresponding unit tests.
5. Open your preferred IDE (Visual Studio or VS Code) and verify functionality locally.
6. Commit your changes with clear, descriptive messages:
   ```bash
   git add .
   git commit -m "Add feature: your description"
   ```
7. Push the feature branch to the remote repository:
   ```bash
   git push origin feature/your-feature
   ```
8. Open a pull request against `main` and request review. Once all CI checks pass and reviews are complete, merge into `main`.
9. Upon merge, CI/CD workflows will automatically package and release the updated version of the application.

## Configuration

- A `Data` folder is created automatically by the application to store user data files.
- If create manually, review and modify file paths or configuration settings (if needed).
- Make sure that it has proper read/write permissions for the `Data` folder.

## Troubleshooting and Rollback
- Confirm that the correct .NET SDK version is installed.  
- Verify that file and folder permissions allow write access.  
- Review console logs for nullability warnings and runtime errors.  
- If issues persist, open a new pull request to address them or revert the changes by creating a PR against a stable release.  
- Update the documentation, if applicable.

## Open Issues and Bug Reporting

To monitor and report issues, please refer to the repository’s GitHub Issues page:

1. Navigate to the **Issues** tab at [issues](https://github.com/paul-kuttiya/CS690-FinalProject/issues).
2. Review existing open issues filtered by labels such as **bug**, **enhancement**, or **proposal**.
3. To report a new bug or request a feature:
   - Click **New Issue**.
   - Select the appropriate **issue template** (e.g., Bug report or Feature request).
   - Provide a clear title and detailed description, including:
     - Steps to reproduce (for bugs).
     - Expected versus actual behavior.
     - Environment details (OS, .NET SDK version).
     - Screenshots or logs, if applicable.
4. Assign labels and link the issue to any relevant milestones or projects.
5. Optionally, tag or mention reviewers for expedited triage.
