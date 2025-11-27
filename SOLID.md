# SOLID Principles in the Project

## S — Single Responsibility Principle
Each class has one clear responsibility:
- `Player` → player data and score  
- `JeopardyGame` → game rules  
- Importers → parsing question files  

## O — Open/Closed Principle
- New file formats can be added by extending `FileImporter`  
- New commands can be added without modifying the controller  

## L — Liskov Substitution Principle
- All importers behave like `FileImporter`  
- Commands can be used interchangeably through the `Command` interface  

## I — Interface Segregation Principle
- `Command` interface contains only `execute()`  
- No class is forced to implement unnecessary methods  

## D — Dependency Inversion Principle
- Controller depends on abstractions (`Command`, `FileImporter`), not concrete classes  