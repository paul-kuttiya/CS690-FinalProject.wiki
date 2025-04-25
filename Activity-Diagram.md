## UC1: Log and Manage Gift Ideas
```mermaid
flowchart TD
    A([Start])
    A --> B[Program/Main ➔ ConsoleHelper: Display Gift Idea Management Menu]
    B --> C["ConsoleHelper: Show options (Create, Edit or Delete, Search)"]
    C --> D{User selects option}

    D -- Create --> E[ConsoleHelper: Prompt for Title, Description, Notes, Recipient, Price]
    E --> F[GiftIdeaService.Add(...) ]
    F --> G[GiftIdeaRepository.SaveAll(allIdeas)]
    G --> Q([End])

    D -- Edit or Delete --> H[GiftIdeaService.LoadAll()]
    H --> I[ConsoleHelper: Display list & prompt selection]
    I --> J[ConsoleHelper: Ask \"Edit or Delete?\"]
    J --> K{Delete?}
    K -- Yes --> L[GiftIdeaService.Delete(id)]
    L --> M[GiftIdeaRepository.SaveAll(allIdeas)]
    M --> Q
    K -- No  --> N[ConsoleHelper: Prompt for updated fields]
    N --> O[GiftIdeaService.Update(...)]
    O --> P[GiftIdeaRepository.SaveAll(allIdeas)]
    P --> Q

    D -- Search --> R[ConsoleHelper: Prompt for keyword]
    R --> S[GiftIdeaService.Search(keyword)]
    S --> T[ConsoleHelper: Display matching ideas]
    T --> Q
```
## UC2: Track Gift and Spending History
```mermaid
flowchart TD
    A([Start])
    A --> B[Program/Main ➔ ConsoleHelper: Display Spending History Menu]
    B --> C["ConsoleHelper: Show options (View History, Analyze Trends)"]
    C --> D{User selects option}

    D -- View History --> E[GiftIdeaService.GetTransactionHistory()]
    E --> F[TransactionRepository.GetAll()]
    F --> G[ConsoleHelper: Display transaction list]
    G --> Q([End])

    D -- Analyze Trends --> H[GiftIdeaService.AnalyzeSpending()]
    H --> I[TransactionRepository.GetAll()]
    I --> J[GiftIdeaService: Compute trends & budget alerts]
    J --> K[ConsoleHelper: Display analysis & alerts]
    K --> Q
```