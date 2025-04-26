**GiftTrackerApp** is a .NET 8.0 CLI application for tracking gift ideas per user. On startup it creates a `Data` folder (if needed), then lets you select an existing profile or create a new one (stored as `Data/<username>.txt`). Once user is selected, you’re presented with a simple numbered menu for managing your ideas.

## Getting Started

Follow the instructions at [Deployment](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/Deployment-documentation).
After navigate to the root folder; ie `GiftTrackerApp` and run the program with `dotnet GiftTrackerApp.dll`, user can use the listed feature below.

## User Profiles
- At launch, if no users are available, the program will prompt you to create a new user.
- New profiles are saved to Data/<username>.txt (where <username> is stored in lowercase).
![1](https://github.com/user-attachments/assets/2f66ff27-27bb-4e4f-9bc0-61193cde0455)
- If there are existing users, they will be listed by number at launch, or you can press `Enter` to create a new one.
![3](https://github.com/user-attachments/assets/dc040238-882d-48cc-9ea3-f8059f248e0d)

## Main Menu

After select or enter the user, you’ll see:

```
--- Gift Tracker for <username> ---
1. Add
2. Edit
3. Delete
4. Search
5. View All
6. Summary
7. Quit
```
![4](https://github.com/user-attachments/assets/3e2b6d8c-928a-4e62-82f4-585a7473cbd4)

Enter the number of the action you want to perform.

> _Actions are paused after completion—press any key to continue—then the console is cleared and the main menu is shown again._

## Features
1. **Add**  
   - Prompts for **Title**, **Description**, **Notes**, **Gift For**, and **Price**.  
   - Assigns an ID and timestamps, then saves to your profile file.  
   - Press **Enter** on any prompt to retry or leave blank (for notes).
![5](https://github.com/user-attachments/assets/2374ca2c-7c57-47ba-b0cb-fe6328c2fc1a)


2. **Edit**  
   - Prompts for an existing idea’s **ID**.  
   - If found, displays current values and prompts for each field:  
     - Press **Enter** to keep the existing value.  
   - Saves updates back to your profile file.
![6](https://github.com/user-attachments/assets/ba4af90a-2a98-4eb8-876c-546bafff1575)
![7](https://github.com/user-attachments/assets/96a518ff-afd7-4840-8bd7-8301edc1b772)


3. **Delete**  
   - Prompts for an idea’s **ID**.  
   - Immediately removes that entry (no further confirmation) and updates the file.
![14](https://github.com/user-attachments/assets/dc7ab1c8-d8b1-44bb-8699-c5763e36d864)
![15](https://github.com/user-attachments/assets/1dc45387-490a-4a44-bf03-da7ff2a84727)


4. **Search**  
   - Prompts for a **keyword**.  
   - Displays all ideas whose title, description, notes, or “Gift For” contain the keyword (case-insensitive).
![17](https://github.com/user-attachments/assets/0430fda7-c025-4353-a303-58ff7640fafa)
![18](https://github.com/user-attachments/assets/a0b93576-a405-40fe-b7e6-09ff67dcc654)

5. **View All**  
   - Lists every saved gift idea for your profile.
![10](https://github.com/user-attachments/assets/7940262a-41b8-4944-af0e-58d096669dda)
![11](https://github.com/user-attachments/assets/a1474aa8-90d3-437e-9927-7df5950c1447)

6. **Summary**  
   - Calculates and displays:  
     - **Overall Count** of ideas  
     - **Overall Total Price** of all ideas
![12](https://github.com/user-attachments/assets/394369b5-07b6-4f28-8514-e663fe8c7870)
![13](https://github.com/user-attachments/assets/a3a38164-f26f-407f-b0f3-d3081dab2155)

7. **Quit**  
   - Exits the application.
![16](https://github.com/user-attachments/assets/4ce6f622-271d-4ff3-8120-70d9ebc668a9)
---
