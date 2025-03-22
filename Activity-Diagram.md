## UC1: Log and Manage Gift Ideas
```mermaid
flowchart TD
    A[Start] --> B[Display Gift Idea Management Menu]
    B --> C[Show Options: Create, Edit/Delete, Search/Filter]
    C --> D{User selects option}
    D -- Create Gift Idea --> E[Prompt for gift idea details]
    E --> F[Store new gift idea in text file]
    D -- Edit/Delete Gift Idea --> G[Retrieve gift ideas from text file]
    G --> H[User selects an entry]
    H --> I[Prompt for edit or delete]
    I --> J{User chooses delete?}
    J -- Yes --> K[Ask for confirmation]
    K --> L[Delete the selected entry from text file]
    J -- No --> M[Prompt for new details]
    M --> N[Update the entry in text file]
    D -- Search/Filter Gift Ideas --> O[Prompt for search keyword]
    O --> P[Display matching gift ideas]
    F --> Q[End]
    L --> Q
    N --> Q
    P --> Q
```

## UC2: Simulate Gift Card Purchase
```mermaid
flowchart TD
    A[Start] --> B[Display Gift Card Purchase Menu]
    B --> C[User initiates purchase simulation]
    C --> D[Prompt for simulated payment details]
    D --> E[Simulate processing of gift card purchase]
    E --> F[Generate simulated transaction details]
    F --> G[Display purchase confirmation message]
    G --> H[End]
```

## UC3: Track Gift Budget and Spending History
```mermaid
flowchart TD
    A[Start] --> B[Display Spending History Menu]
    B --> C[Show Options: View Transaction History, Analyze Spending Trends]
    C --> D{User selects option}
    D -- View Transaction History --> E[Retrieve transaction history from text file]
    E --> F[Display transaction details]
    D -- Analyze Spending Trends --> G[Process text file data to identify trends]
    G --> H[Generate basic budget alerts]
    H --> I[Display analysis results and alerts]
    F --> J[End]
    I --> J[End]
```


