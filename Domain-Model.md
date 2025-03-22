```mermaid
classDiagram
    class GiftTracker {
      +createGiftIdea(title: string, description: string)
      +updateGiftIdea(id: string, title: string, description: string)
      +deleteGiftIdea(id: string)
      +searchGiftIdea(keyword: string): GiftIdea[]
      +simulatePurchase(giftCardType: string): Transaction
      +getTransactionHistory(): Transaction[]
      +analyzeSpending(): BudgetAlert
    }
    
    class GiftIdea {
      +id: string
      +title: string
      +description: string
      +createdAt: Date
      +modifiedAt: Date
    }
    
    class Transaction {
      +transactionId: string
      +giftCardType: string
      +amount: number
      +timestamp: Date
    }
    
    class BudgetAlert {
      +threshold: number
      +alertMessage: string
      +alertDate: Date
    }
    
    class User {
      +userId: string
      +name: string
      +email: string
      +login(): boolean
      +logout(): void
    }
    
    GiftTracker --> "0..*" GiftIdea : manages
    GiftTracker --> "0..*" Transaction : records
    GiftTracker --> "0..1" BudgetAlert : generates
    User --> GiftTracker : uses

```