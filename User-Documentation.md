- GiftTrackerApp is a CLI-based application built with .NET for tracking gift ideas and managing simulated gift card transactions.
- The application supports user login, gift idea management (add, edit, delete, search), transaction processing, and basic spending trends analysis.

## Getting Started

- Follow the instruction at [Deployment](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/Deployment)

## Main Menu Navigation

- After login, the Main Menu is displayed with options numbered 1 through 9.
- Each option corresponds to a specific feature in the application.

## Using the Features

- **1. Add Gift Idea:**  
  - Prompts for the gift idea title, description, and additional notes.
  - Creates a new gift idea entry with a unique ID, current timestamp, and default status ("New").
  - The gift idea is saved in the user’s data file.

- **2. Edit Gift Idea:**  
  - Prompts for the unique ID of the gift idea to be edited.
  - Displays current details and allows updating the title, description, and additional notes.
  - Saves changes by updating the corresponding record in the data file.

- **3. Delete Gift Idea:**  
  - Prompts for the unique ID of the gift idea to be deleted.
  - Asks for confirmation before deletion.
  - Removes the gift idea record from the data file if confirmed.

- **4. Search Gift Ideas:**  
  - Prompts for a search keyword.
  - Searches the title, description, and additional notes fields in all gift ideas.
  - Displays matching gift ideas in a table format with columns such as ID, Timestamp, Title, Description, Additional Notes, and Status.

- **5. Simulate Gift Card Purchase:**  
  - Prompts for the gift card type (e.g., Birthday, Wedding).
  - Simulates a purchase by generating a unique transaction ID and a fixed amount.
  - Records the transaction in the data file and displays confirmation details.

- **6. View Transaction History:**  
  - Reads the data file for all transaction records.
  - Displays each transaction including details like Transaction ID, Timestamp, Gift Card Type, and Amount.

- **7. Analyze Spending Trends:**  
  - Processes the transaction records from the data file.
  - Calculates total spending and displays the number of transactions along with cumulative spend.
  - Alerts the user if spending exceeds predefined thresholds.

- **8. Log Out:**  
  - Saves any unsaved changes.
  - Returns the user to the login screen so a different user can log in without closing the application.

- **9. Quit:**  
  - Terminates the application safely and exits.
