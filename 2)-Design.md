# Design Patterns
This project utilizes three major design patterns:
1. Template Method
2. Command
3. Strategy

Each pattern solves a specific design problem that the group encountered while designing the system, and contributes to modularity, maintainability, and extensibility.

## 1. Template Method Design Pattern (Used in File parsing).
### Justification
The application must load Jeopardy questions from CSV, JSON, or XML files.
All file formats require the same general workflow:
1. Read the file
2. Validate its structure
3. Convert data into internal objects
4. Return a structured collection of objects representing all categories, question values, questions and answers

However, the details of parsing differ by file type. The Template Method pattern allowed the system to define this shared algorithm once while letting each subclass provide its own format-specific behavior.
### Usage:
* `AbstractQuestionParser` defines the template:
> * `determineFileType()`
> * `readFile()`
> * `parseFile()`
* Subclasses that override only the parts that differ:
> * `CSVParser`
> * `JSONParser`
> * `XMLParser`

## 2. Command Pattern (Game Actions)
### Justification
The application requires handling several different player actions, such as selecting a question, submitting an answer, updating the score, and advancing to the next turn. Each action follows the same high level idea; receive a request and execute it. However, the internal logic for each action varies significantly.

Without a structured approach, these actions would accumulate inside a central controller class, making the system harder to maintain, extend, or modify. The Command pattern proved to be a suitable solution through encapsulating every player action as its own command object. This keeps responsibilities separated, reduces conditional logic, and allows new actions to be added without changing existing code.
### Usage:
* A `Command` abstract class fully executes through a single method: `execute()`
* Each gameplay interaction is represented as a separate command class, such as:
> * `StartGameCommand`
> * `LoadFileCommand`
> * `SelectPlayerCountCommand`
> * `EnterPlayerNameCommand`
> * `SelectCategoryCommand`
> * `SelectQuestionCommand`
> * `AnswerQuestionCommand`
> * `GenerateReportCommand`
> * `GenerateEventLogCommand`
> * `ExitGameCommand`

* A `CommandCreator` class instantiates concrete commands, which the `Game` class calls upon and passes the concrete commands to a `CommandInvoker` who executes them, storing the execution history.

## 3. Strategy Pattern (Report Generation)
### Justification
The summary report must be generated in PDF, TXT, or DOCX format
Each format requires a different implementation strategy, but the intent is always:
> "Generate a report given the final game state"

Strategy lets the system swap report-generation algorithms at runtime.
### Usage:
* `ReportGenerator` interface defines `generateReport()`
* Concrete strategies include
> * `PDFReportGenerator`
> * `TXTReportGenerator`
> * `DOCXReportGenerator`
* A `ReportGeneratorCreator` selects the correct strategy based on the requested format, which the `Game` classes passes to the `GenerateReportCommand` to generate a report.

# Solid Principles
This project was designed specifically to demonstrate clear adherence to all five SOLID principles.

## 1. Single Responsibility Principle (SRP)
Each class has exactly one reason to change
### Examples include:
* `AbstractQuestionParser` and its subclasses (`CSVParser`, `JSONParser`, `XMLParser`), handle parsing of specific file types. Each parser focuses only on reading and converting its specific format into objects.
* `Command` and subclasses, encapsulate a single player action (e.g., selecting a category, answering a question, exiting the game) so that each command has one responsibility.
* `ReportGenerator` and its concrete implementations (`DOCXReportGenerator`, `PDFReportGenerator`, `TXTReportGenerator`), generate game reports in different formats. Each generator is responsible solely for formatting output.
* `Game` is solely responsible for coordinating game flow. It does not contain game logic, handle UI or validation.
* `CLIController` is solely responsible for interfacing with UI
* Several `Creator` classes are solely responsible for the proper instantiation of concrete objects such as Commands, File Parsers and Report Generators.

## 2. Open/Closed Principle (OCP)
Software entities should be open for extension but closed for modification
### Examples include:
* Adding a new parser format (e.g. YAML) only requires a new subclass of `AbstractQuestionParser`
* Adding a new report format (e.g. HTML) only needs a new Strategy implementation, i.e. a new subclass of `ReportGenerator`
* Adding a new game action only requires a new Command implementation, i.e. a new subclass of `Command`

## 3. Liskov Substitution Principle (LSP)
Subclasses must be replaceable for their parent classes without issues
### Examples include:
* Any parser subclass (`CSVParser`, `JSONParser` or `XMLParser`) can be used wherever an AbstractQuestionParser is expected
* Any report strategy can replace another because they all follow the same interface
* Any `Command` subclass can be passed to `CommandInvoker` and executed.

## 4. Interface Segregation Principle (ISP)
Classes should not be forced to depend on methods they do not use
### Examples include:
* Command exposes only 2 methods, `execute()` and `storeTimestamp()`, both of which are always used
* ReportStrategy contains only report-related behavior
* Each parser subclass implements only the methods it actually needs from the abstract parser, avoiding unnecessary dependency on unrelated functionality

## 5. Dependency Inversion Principle (DIP)
High-level modules should not depend on low-level modules; both should depend on abstractions (like interfaces or abstract classes)
### Examples include:
* High-level module: `GenerateReportCommand` relies on...
* Abstraction: `ReportGenerator` interface
* Low-level modules: `DOCXReportGenerator`, `PDFReportGenerator`, `TXTReportGenerator`
---
* High-level module: `LoadFileCommand` relies on...
* Abstraction: `AbstractQuestionParser` interface
* Low-level modules: `CSVParser`, `JSONParser`, `XMLParser`
---
* `CSVEventLogWriter` relies on the `EventLogEntry` abstraction rather than concrete `Command`s for event logging


