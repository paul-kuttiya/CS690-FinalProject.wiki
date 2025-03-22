# Welcome to the Gift Tracker Wiki!

## Project Scenario: A Day in the Life of Oliver

**Morning**  
Oliver is scrolling through social media while sipping his coffee. A notification pops up: “It’s Emma’s birthday today!” Panic sets in—he forgot to buy her a gift. He quickly checks a shopping app and orders a gift card. “Not the most thoughtful gift,” he mutters, “but at least it’ll arrive on time.”

**Late Morning**  
At work, Oliver mentions the last-minute gift to his coworker Lisa. “I keep a running list of gift ideas for people,” Lisa explains. Oliver nods, realizing that his phone notes are cluttered and sticky notes rarely last.

**Lunch**  
While having lunch, Oliver recalls that he still hasn’t bought a wedding gift for his cousin. He scribbles “wedding gift” on a receipt but soon wonders what his cousin would like. “If only I had a central place to track gift ideas throughout the year,” he thinks.

**Afternoon**  
Oliver receives a family group message about holiday gift planning. His sister suggests drawing names, but budget concerns arise. Oliver, trying to recall his previous gift spending, becomes frustrated by the jumble of transactions.

**Evening**  
At home, Oliver rifters through an old notebook, hoping to find organized gift ideas. Instead, he finds grocery lists and random notes. Frustrated, he tosses the notebook aside and thinks, “There has to be a better way to stay on top of this.”

## Business Requirements

Oliver needs a solution that:
- **Centralizes Gift Ideas:** Provides a single, easy-to-access location to record, edit, and review gift ideas.
- **Facilitates Last-Minute Purchases:** Integrates with shopping apps to allow quick gift card purchases.
- **Tracks Spending:** Helps Oliver track past gift spending and analyze trends to prevent overspending.
- **Enhances Organization:** Improves upon traditional methods (e.g., sticky notes, scattered phone notes) with a secure, intuitive interface.
- **Ensures Reliability:** Offers robust data security, regular backups, and responsive performance for a seamless user experience.

## Use Cases

### UC1: Log and Manage Gift Ideas
**Description:**  
Allow users to create, update, delete, and search for gift ideas.

**Functional Requirements:**
- [FR1: Create Gift Idea Entry (Priority: P1)](../issues/1)
- [FR2: Edit/Delete Gift Idea Entry (Priority: P1)](../issues/2)
- [FR3: Search/Filter Gift Ideas (Priority: P2)](../issues/3)

**Non-functional Requirements:**
- [NFR1: Intuitive and Accessible User Interface (Priority: P2)](../issues/4)
- [NFR2: Secure Data Storage & Regular Backups (Priority: P1)](../issues/5)
- [NFR3: Fast and Responsive Performance (Priority: P2)](../issues/6)

---

### UC2: Purchase Gift Cards
**Description:**  
Integrate with a shopping app to facilitate quick and efficient gift card purchases.

**Functional Requirements:**
- [FR4: Integrate with Shopping App for Gift Card Purchase (Priority: P1)](../issues/7)
- [FR5: Order Tracking and Notification System (Priority: P2)](../issues/8)

**Non-functional Requirements:**
- [NFR4: High Availability and Reliability (Priority: P1)](../issues/9)
- [NFR5: Seamless Integration with External APIs (Priority: P1)](../issues/10)

---

### UC3: Track Gift Budget and Spending History
**Description:**  
Provide tools for users to import, analyze, and review past gift spending.

**Functional Requirements:**
- [FR6: Import and Display Transaction History (Priority: P2)](../issues/11)
- [FR7: Analyze Spending Trends and Provide Budget Alerts (Priority: P2)](../issues/12)

**Non-functional Requirements:**
- [NFR6: Data Accuracy and Consistency (Priority: P1)](../issues/13)
- [NFR7: Scalability to Support Multiple Users (Priority: P2)](../issues/14)

---

## Constraints

- **Coding Language:** The application is developed using **.NET version 8**.
- **Interface:** The project is implemented as a **console-based application**.
- **Usability:** The solution should be easy to install and run from the command line, targeting a setup time of under 20 minutes for experienced users.

