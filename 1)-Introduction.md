# Multi-Player Jeopardy Game Wiki
### Group/Team Members:
1. Aamir Yatali (816039113)
2. Dominic Warrick (816039190)
3. Nishant Rogers (816039538)

### Project Scope:

In this project, a multi-player Jeopardy game was developed in Java following a number of object-oriented design principles and patterns. The system supports 1-4 players, turn based gameplay and can load external files in either CSV, JSON, or XML formats for question data. The application employs the Template design pattern for file parsing to allow an extensible architecture, ensuring that all parsers follow a common workflow while allowing each file type to customize how raw data is read and interpreted.

Game actions like the the selection of categories, the selection of questions, the entering of player names, and the answering of questions are all encapsulated with the Command pattern with a CommandInvoker managing the execution and history. The game also allows the generation of reports in different formats (TXT, PDF or DOCX) with the Strategy pattern, allowing interchangeable report-generation algorithms. Together, these design patterns help keep the system modular, scalable, easy to maintain, and adaptable for future extensions.
