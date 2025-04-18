- **GiftTrackerApp** is a .NET CLI application for tracking gift ideas per user. It begins by letting you select an existing profile or create a new one (stored in `Data/<username>.txt`), then presents a simple menu for managing your ideas.

## Getting Started

Follow the instructions at [Deployment](https://github.com/paul-kuttiya/CS690-FinalProject/wiki/Deployment).

## User Profiles

- On launch, you’ll see any existing users listed.  
- Enter a number to pick one, or press Enter to create a new user by name.  
- All gift ideas are saved in a file named after your profile.

## Main Menu

After signing in, you’ll see:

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

Simply enter the number of the action you want to perform.

## Features

1. **Add**  
   Prompt for Title, Description, Notes, Recipient, and Price; assigns a unique ID and timestamp.

2. **Edit**  
   Enter an idea’s ID to view its details, then update any field.

3. **Delete**  
   Enter an idea’s ID to remove it immediately.

4. **Search**  
   Enter a keyword to list all matching ideas.

5. **View All**  
   Lists every idea in your profile.

6. **Summary**  
   Shows total count of ideas and the sum of their prices.

7. **Quit**  
   Exit the application.