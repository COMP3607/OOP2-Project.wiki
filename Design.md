# Design Patterns:


## 2. Design Patterns Used

### 🟦 Command Pattern
Used for player actions like answering questions.  
Benefits:
-Easy to extend with new commands  
-Allows for extension whilst keeping the Open/Closed principle in mind

### 🟩 Template Method (Importers)
`FileImporter` defines the shared logic.  
`CSVImporter` `JSONImporter` `XMLImporter` override parsing logic as necessary


### Builder Pattern (Questions)
`QuestionBuilder` allows complex questions to be built, allowing for questions to be easily created

