## UC1: Log and Manage Gift Ideas
```mermaid
flowchart TD
    A((Start))
    A --> B["ConsoleHelper: Show Main Menu (1 Add, 2 Edit, 3 Delete, 4 Search, 5 View All, 6 Summary, 7 Quit)"]
    B --> C{User selects option}

    C -- "1" --> D["ConsoleHelper: Prompt for Title, Description, Notes, Gift For, Price"]
    D --> E["GiftIdeaService.Add"]
    E --> F["GiftIdeaRepository.SaveAll"]
    F --> G["ConsoleHelper: Pause and Clear"]
    G --> B

    C -- "2" --> H["ConsoleHelper: Prompt for ID to edit"]
    H --> I["GiftIdeaService.GetAll and find by ID"]
    I --> J{Found?}
    J -- "Yes" --> K["ConsoleHelper: Prompt for new fields"]
    K --> L["GiftIdeaService.Update"]
    L --> M["GiftIdeaRepository.SaveAll"]
    M --> N["ConsoleHelper: Pause and Clear"]
    N --> B
    J -- "No"  --> O["ConsoleHelper: Display 'Not found'"]
    O --> P["ConsoleHelper: Pause and Clear"]
    P --> B

    C -- "3" --> Q["ConsoleHelper: Prompt for ID to delete"]
    Q --> R["GiftIdeaService.Delete"]
    R --> S["ConsoleHelper: Display success or failure"]
    S --> T["ConsoleHelper: Pause and Clear"]
    T --> B

    C -- "4" --> U["ConsoleHelper: Prompt for keyword"]
    U --> V["GiftIdeaService.Search"]
    V --> W["ConsoleHelper: Display matching ideas or 'No match'"]
    W --> X["ConsoleHelper: Pause and Clear"]
    X --> B

    C -- "5" --> Y["GiftIdeaService.GetAll"]
    Y --> Z["ConsoleHelper: Display all ideas or 'None found'"]
    Z --> AA["ConsoleHelper: Pause and Clear"]
    AA --> B

    C -- "6" --> AB["GiftIdeaService.GetSummary"]
    AB --> AC["ConsoleHelper: Display overall count and total price"]
    AC --> AD["ConsoleHelper: Pause and Clear"]
    AD --> B

    C -- "7" --> AE((End))
```

## UC2: View Gift Summary
```mermaid
flowchart TD
    A((Start))
    A --> B["ConsoleHelper: User selects '6 Summary'"]
    B --> C["GiftIdeaService.GetSummary"]
    C --> D["ConsoleHelper: Display overall count and total price"]
    D --> E((End))
```