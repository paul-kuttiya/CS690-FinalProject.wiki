# Welcome to the Gift Tracker Wiki!

## Project Scenario: A Day in the Life of Oliver

**Morning**  
Oliver is scrolling through social media while sipping his coffee. A notification pops up: “It’s Emma’s birthday today!” Panic sets in—he forgot to buy her gift. He quickly checks his phone and, through a simulated process, orders a gift card. “Not the most thoughtful gift,” he mutters, “but at least it’s done.”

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
- **Centralizes Gift Ideas:** Provides a single, easy-to-access location to record, edit, and review gift ideas through a command line interface.
- **Simulates Last-Minute Purchases:** Allows him to simulate a gift card purchase process.
- **Tracks Spending:** Enables him to view simulated past gift spending and basic trend analysis—all handled in-memory.
- **Enhances Organization:** Improves upon traditional methods (e.g., sticky notes, scattered phone notes) with a simple and intuitive interface.
- **Ensures Reliability:** Delivers responsive performance and reliable behavior within the constraints of a school project environment.

## Use Cases

### UC1: Log and Manage Gift Ideas
**Description:**  
Allow users to create, update, delete, and search for gift ideas using command line inputs and outputs.

**Functional Requirements:**
- [FR1: Create Gift Idea Entry (Priority: P1)](../issues/1)
- [FR2: Edit or Delete Gift Idea Entry (Priority: P1)](../issues/2)
- [FR3: Search/Filter Gift Ideas in Real-Time (Priority: P2)](../issues/3)

**Non-functional Requirements:**
- [NFR1: Intuitive and Accessible Interface (Priority: P2)](../issues/4)
- [NFR2: Ephemeral In-Memory Data Handling (No Persistence) (Priority: P1)](../issues/5)
- [NFR3: Fast and Responsive Operations (Priority: P2)](../issues/6)

---

### UC2: Simulate Gift Card Purchase
**Description:**  
Allow users to simulate the process of purchasing a gift card using console prompts, without actual integration to any external shopping app.

**Functional Requirements:**
- [FR4: Simulate Gift Card Purchase Process (Priority: P1)](../issues/7)
- [FR5: Display Purchase Confirmation Message (Priority: P2)](../issues/8)

**Non-functional Requirements:**
- [NFR4: Consistent and Reliable Output (Priority: P1)](../issues/9)
- [NFR5: Minimal Dependency on External Resources (Priority: P1)](../issues/10)

---

### UC3: Track Gift Budget and Spending History
**Description:**  
Provide tools for users to simulate the viewing and analysis of gift spending history, with all data handled in-memory during the session.

**Functional Requirements:**
- [FR6: Simulate Display of Transaction History (Priority: P2)](../issues/11)
- [FR7: Simulate Analysis of Spending Trends and Provide Basic Budget Alerts (Priority: P2)](../issues/12)

**Non-functional Requirements:**
- [NFR6: Accurate In-Memory Data Handling (Priority: P1)](../issues/13)
- [NFR7: Lightweight, Minimal Resource Consumption (Priority: P2)](../issues/14)

---

## Constraints

- **Coding Language:** The application is developed using **.NET version 8**.
- **Interface:** The project is implemented as a **console-based application**.
- **Storage:** All data is handled in-memory; no external database or file persistence is used.
- **Usability:** The solution should be easy to install and run from the command line, targeting a setup time of under 20 minutes for experienced users.

---

### Additional Information

Each functional and non-functional requirement is tracked as a GitHub issue with the corresponding priority. The links above (e.g., `../issues/1`) connect directly to these issues, ensuring traceability from the use cases to the specific development tasks.

*Clone this wiki locally if needed: [GiftTracker.wiki.git](https://github.com/yourusername/GiftTracker.wiki.git)*
