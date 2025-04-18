GiftTrackerApp is a CLI based application built with .NET for tracking gift ideas. The application supports users creation and gift idea management (add, edit, delete, search), viewing all ideas, and summary of spending.

## Getting Started

Follow the instructions at [Deployment](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/Deployment).

## Main Menu Navigation

After login, the Main Menu displays options numbered 1 through 7. Each option corresponds to a specific feature in the application.

## Using the Features

**1. Add Gift Idea**  
Prompts for title, description, notes, recipient, and price, then saves a new entry with a unique ID and timestamp.

**2. Edit Gift Idea**  
Prompts for the idea ID, shows current details, allows updates to any field, and saves changes.

**3. Delete Gift Idea**  
Prompts for the idea ID, asks for confirmation, and removes the entry if confirmed.

**4. Search Gift Ideas**  
Prompts for a keyword and lists all matching entries.

**5. View All Gift Ideas**  
Displays every gift idea stored for the current user.

**6. View Summary**  
Calculates and displays the total number of ideas and the sum of their prices.

**7. Quit**  
Exits the application safely.
