## UC1: Log and Manage Gift Ideas
```mermaid
flowchart TD
    A[Start] --> B[Display Gift Idea Management Menu]
    B --> C[Show Options: Create, Edit/Delete, Search/Filter]
    C --> D{User selects option}
    D -- Create Gift Idea --> E[Prompt for gift idea details]
    E --> F[Store new gift idea in memory]
    D -- Edit/Delete Gift Idea --> G[Display existing gift ideas]
    G --> H[User selects an entry]
    H --> I[Prompt for edit or delete]
    I --> J{User chooses delete?}
    J -- Yes --> K[Ask for confirmation]
    K --> L[Delete the selected entry]
    J -- No --> M[Prompt for new details]
    M --> N[Update the entry]
    D -- Search/Filter Gift Ideas --> O[Prompt for search keyword]
    O --> P[Display matching gift ideas]
    F --> Q[End]
    L --> Q
    N --> Q
    P --> Q
```