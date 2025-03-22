```mermaid
flowchart TD
    U[User] --> UI[Console UI]
    
    subgraph GiftTracker [Gift Tracker Application]
        direction TB
        AC[Application Controller]
        BL[Business Logic]
        DAL[Data Access Layer]
        TFD[Text File Database]
    end

    UI --> AC
    AC --> BL
    BL --> DAL
    DAL --> TFD
```