```mermaid
classDiagram
    %% Entry point
    class Program {
      +static void Main(string[] args)
    }

    %% Core domain model
    class GiftIdea {
      +string Id
      +string Title
      +string Description
      +string Notes
      +string Recipient
      +decimal Price
      +DateTime CreatedAt
      +DateTime ModifiedAt
    }

    %% Business logic / data access
    class GiftIdeaService {
      -string dataFolderPath
      +GiftIdeaService(string dataFolderPath)
      +List~GiftIdea~ LoadAll()
      +GiftIdea Add(string title, string description, string notes, string recipient, decimal price)
      +GiftIdea Update(string id, string title, string description, string notes, string recipient, decimal price)
      +bool Delete(string id)
      +List~GiftIdea~ Search(string keyword)
      +void SaveAll(List~GiftIdea~ ideas)
    }

    %% Relationships
    Program       --> GiftIdeaService : uses
    GiftIdeaService --> GiftIdea        : manages
```

```