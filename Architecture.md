```mermaid
flowchart TD
    U[User] --> CI[Console Interface]
    CI --> AC[Application Controller]
    AC --> GIM[Gift Ideas Manager]
    AC --> GCPS[Gift Card Purchase Simulator]
    AC --> BST[Budget & Spending Tracker]
    GIM --> DAL[Data Access Layer]
    BST --> DAL
    DAL --> TFD[Text File Data Store]
```