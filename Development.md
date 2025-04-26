## Requirements

- GiftTrackerApp is a CLI-based application built with .NET that manages gift ideas and transactions.
- Requires .NET 6.0 SDK (or later), a command-line environment, and Git (if deploying from a repository).

## Development Steps

- Clone the repository from the designated Git server.
- Open a terminal and navigate to the repository folder.
- If a solution was used, navigate to the solution folder.
- Run `dotnet restore` to restore dependencies.
- Run `dotnet build` to build the project.
- Change directory to the project folder (e.g., `cd GiftTrackerApp`).
- Run `dotnet run` to start the application.
- Verify that the application has features in [User Documentation](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/User-Documentation)
- Create a branch for updated code.
- Push and make a PR.
- Once CI check passes from branch, the PR is reviewed and approved, merged in to main.
- CI/CD workflows from main branch will pick up the changes and auto release.

## Configuration

- A `Data` folder is created automatically by the application to store user data files.
- If create manually, review and modify file paths or configuration settings (if needed).
- Make sure that it has proper read/write permissions for the `Data` folder.

## Troubleshooting and Rollback

- Confirm that the correct .NET SDK version is installed.
- Ensure that file and folder permissions allow write access.
- Review console logs for nullability warnings or runtime errors.
- If issues occur, create a new PR to resolve issues or create a reverted PR from a stable release to apply the fix.
- Update internal documentation and changelog.

