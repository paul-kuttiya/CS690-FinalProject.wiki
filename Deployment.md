## Requirements

- GiftTrackerApp is a CLI-based application built with .NET that manages gift ideas and transactions.
- Requires .NET 6.0 SDK (or later), a command-line environment, and Git (if deploying from a repository).

## Deployment Steps

- Clone the repository from the designated Git server.
- Open a terminal and navigate to the repository folder.
- If a solution was used, navigate to the solution folder.
- Run `dotnet restore` to restore dependencies.
- Run `dotnet build` to build the project.
- Change directory to the project folder (e.g., `cd GiftTrackerApp`).
- Run `dotnet run` to start the application.
- Verify that the application shows the initial prompt: "Enter User Name or type \"Quit\" to exit:".
- Create a branch for updated code.
- Push and make a PR.
- Once the PR is reviewed and approved, merged in to main.
- Release a new Semver version from the main branch.

## Configuration

- A `Data` folder is created automatically by the application to store user data files.
- Review and modify file paths or configuration settings (if needed) before deployment.
- Make sure that the deployment environment has proper read/write permissions for the `Data` folder.

## Troubleshooting and Rollback

- Confirm that the correct .NET SDK version is installed.
- Ensure that file and folder permissions allow write access.
- Review console logs for nullability warnings or runtime errors.
- If issues occur, roll back to a previous stable version using version control.
- Update internal documentation and changelog for any fixes applied.

## Notes
- Future automation, such as CI/CD scripts, may be introduced to streamline deployment.
