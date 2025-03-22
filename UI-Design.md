# UI Design for CLI-based Gift Tracker

## 1. Application Launch

**Prompt:**  
Display the following prompt when the application starts:
```
$ Enter User Name or type "Quit" to exit: _
```

**Action:**  
- If the user types "Quit" (case insensitive), terminate the application.
- Otherwise, check if a data file for the user exists:
  - **If not:** Create a new text file for persistent storage.
  - **If yes:** Load user data (gift ideas and transactions) from the text file.

**Next Step:**  
Proceed to the Main Menu.

---

## 2. Main Menu

**Display:**  
Show a summary view that lists the current Gift Ideas along with a brief summary of recent transactions or spending analysis.

**Action Options:**  
Provide the following menu options:
- **Add Gift Idea** (go to section 3.1)
- **Edit Gift Idea** (go to section 3.2)
- **Delete Gift Idea** (go to section 3.3)
- **Search Gift Ideas** (go to section 3.4)
- **Simulate Gift Card Purchase** (go to section 3.5)
- **View Transaction History** (go to section 3.6)
- **Analyze Spending Trends** (go to section 3.7)
- **Log Out** (return to Application Launch)
- **Quit** (terminate the application)

---

## 3. User Actions

### 3.1 Add Gift Idea

**Prompt Sequence:**
```
$ Enter Gift Idea Title: _
$ Enter Gift Description: _
$ Enter Additional Notes (optional): _
```

**Action:**  
- Create a new gift idea entry with the current timestamp.
- Set its status to "New."
- Save the new entry to the text file.

**Next Step:**  
Return to the Main Menu.

---

### 3.2 Edit Gift Idea

**Prompt Sequence:**
```
$ Enter Gift Idea ID: _
```

**Action:**  
- Display the full details of the selected gift idea.
- Provide options to update the following:
  - Title
  - Description
  - Additional Notes
- After the user selects an option, prompt for the new value and update the record in the text file.

**Next Step:**  
Return to the Main Menu.

---

### 3.3 Delete Gift Idea

**Prompt Sequence:**
```
$ Enter Gift Idea ID: _
$ Are you sure you want to delete Gift Idea {ID}: {Title}? [Y/N]: _
```

**Action:**  
- If the user confirms with "Y," delete the gift idea entry from the text file.
- If the user types "N," cancel the deletion.

**Next Step:**  
Return to the Main Menu.

---

### 3.4 Search Gift Ideas

**Prompt:**
```
$ Enter search keyword: _
```

**Action:**  
- Search the gift ideas stored in the text file for matching entries.
- Display the matching entries in a table format.

**Next Step:**  
Return to the Main Menu.

---

### 3.5 Simulate Gift Card Purchase

**Prompt Sequence:**
```
$ Enter gift card type (e.g., Birthday, Wedding, etc.): _
```

**Action:**  
- Simulate the gift card purchase process.
- Generate simulated transaction details (e.g., transaction ID, amount, timestamp).
- Display a confirmation message with the simulated transaction details.
- Save the transaction record to the text file.

**Next Step:**  
Return to the Main Menu.

---

### 3.6 View Transaction History

**Display:**  
- Retrieve all transaction records from the text file.
- Display the transaction history in a table format.

**Next Step:**  
Return to the Main Menu.

---

### 3.7 Analyze Spending Trends

**Action:**  
- Process the transaction data from the text file to calculate total spending, recent activity, and trends.
- Generate budget alerts if spending exceeds predefined thresholds.
- Display the spending summary and any alerts.

**Next Step:**  
Return to the Main Menu.

---

### 3.8 Log Out

**Action:**  
- Save any unsaved data to the text file.
- Return the user to the Application Launch screen.

---

### 3.9 Quit

**Action:**  
- Terminate the application.