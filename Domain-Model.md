```mermaid
classDiagram
    %% Entry point and helpers
    class Program {
      +static void Main(string[] args)
    }
    class ConsoleHelper {
      +void WriteMenu()
      +string ReadInput(string prompt)
      +void WriteLine(string message)
    }

    %% Domain model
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

    %% Data access
    class GiftIdeaRepository {
      -string dataFolderPath
      +GiftIdeaRepository(string dataFolderPath)
      +List~GiftIdea~ GetAll()
      +void SaveAll(List~GiftIdea~ ideas)
    }

    %% Business logic
    class GiftIdeaService {
      -GiftIdeaRepository repository
      +GiftIdeaService(GiftIdeaRepository repository)
      +List~GiftIdea~ LoadAll()
      +GiftIdea Add(string title, string description, string notes, string recipient, decimal price)
      +GiftIdea Update(string id, string title, string description, string notes, string recipient, decimal price)
      +bool Delete(string id)
      +List~GiftIdea~ Search(string keyword)
    }

    %% Relationships
    Program            --> ConsoleHelper        : uses
    Program            --> GiftIdeaService      : uses
    GiftIdeaService    --> GiftIdeaRepository   : delegates to
    GiftIdeaRepository --> GiftIdea             : persists
    GiftIdeaService    --> GiftIdea             : manages
```