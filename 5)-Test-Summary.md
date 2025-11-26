# File Parsing Tests

## testCVSParser
This test checks to ensure that the CVSParser returns all data from valid cvs files.
### Expected Result
> Category = Functions   
> QuestionPoints = 100   
> Question = Which keyword is used to define a function returning no value?   
> OptionA = return   
> OptionB = void   
> OptionC = int   
> OptionD = empty   
> QuestionAnswer = B 

## testCVSParserFail
This test checks to ensure that the CVSParser throws and Exception from invalid cvs files.
### Expected Result
> Exception instanceof InvalidFileFormatException   

## testJSONParser
This test checks to ensure that the JSONParser returns all data from valid json files.
### Expected Result
> Category = Functions   
> QuestionPoints = 100   
> Question = Which keyword is used to define a function returning no value?   
> OptionA = return   
> OptionB = void   
> OptionC = int   
> OptionD = empty   
> QuestionAnswer = B   

## testJSONParserFail
This test checks to ensure that the JSONParser throws and Exception from invalid json files.
### Expected Result
> Exception instanceof InvalidFileFormatException   

## testXMLParser
This test checks to ensure that the XMLParser returns all data from valid xml files.
### Expected Result
> Category = Functions   
> QuestionPoints = 100   
> Question = Which keyword is used to define a function returning no value?   
> OptionA = return   
> OptionB = void   
> OptionC = int   
> OptionD = empty   
> QuestionAnswer = B   

## testXMLParserFail
This test checks to ensure that the XMLParser throws and Exception from invalid xml files.
### Expected Result
> Exception instanceof InvalidFileFormatException   

## testInvalidFileType
This test checks to ensure an Exception is thrown when a file not of type csv, json or xml is entered
### Expected Result
> ErrorMsg = Unsupported file format   

## testNonExistentFile
This test checks to ensure an Exception is thrown when a valid file format is entered but cannot be found
### Expected Result
> Exception instanceof FileNotFoundException   

***

# Gameplay Tests
## testSelectingPlayerCount
This test ensures that the SelectPlayerCountCommand updates playerCount in the game state
### Expected Result
> PlayerCount = 2   

## testestSelectingInvalidPlayerCountt
This test ensures that the SelectPlayerCountCommand throws an Exception if player count is not within range
### Expected Result
> ErrorMsg = Player count must be between 1-4   

## testAddingPlayers
This test ensures that the EnterPlayerNameCommand creates and adds a player to the game state
### Expected Result
> PlayerName = Alice   

## testAddingDuplicatePlayerNames
This tests ensures that the EnterPlayerNameCommand throws an Exception if player name has already been entered
### Expected Result
> ErrorMsg = Player name already taken: alice   

## testSelectingCategory
This test ensures that the SelectCategoryCommand updates the currentTurn category to the selected qategory
### Expected Result
> TurnCategory = SelectedCategory   

## testAddingDuplicatePlayerNames
This test ensures that the SelectCategoryCommand throws an Exception if category selected doesn't exist
### Expected Result
> ErrorMsg = Invalid category:Arrays. Please try again.   

## testSelectingQuestion
This test ensures that the SelectQuestionCommand updates the currentTurn questions to the selected question
### Expected Result
> TurnQuestion = SelectedQuestion   

## testSelectingInvalidQuestion
This test ensures that the SelectQuestionCommandthrows an Exception if question selected doesn't exist
### Expected Result
> ErrorMsg = Invalid question:200. Please try again.   

## testAnsweringQuestionCorrectly
This test ensures that the AnswerQuestionCommand updates the currentTurn answer given to the selected answer and updates player score
### Expected Result
> TurnAnswerGiven = B   
> PlayerScore = 100   

## testSelectingInvalidQuestion
This test ensures that the AnswerQuestionCommand updates the currentTurn answer given to the selected answer and updates player score
### Expected Result
> TurnAnswerGiven = A   
> PlayerScore = -100   

## testSelectingInvalidQuestion
This test ensures that the AnswerQuestionCommand throws an Exception if answer selected isn't an option
### Expected Result
> ErrorMsg = Invalid answer option. Answer option must be between A and D. Please try again.   

***

# Logging Tests
## testStartGameLogging
This test ensures that the StartCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Start Game   

## testLoadFileLoggingSuccess
This test ensures that the LoadFileCommand creates the appropriate Event Log Entry on successful file loading
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Load File   
> Result = Success   

## testLoadFileLoggingSuccess
This test ensures that the LoadFileCommand creates the appropriate Event Log Entry on failed file loading
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Load File   
> Result = Failed   

## testSelectPlayerCountLogging
This test ensures that the SelectPlayerCountCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Select Player Count   
> AnswerGiven = 2   
> Result = N/A   

## testEnterPlayerNameLogging
This test ensures that the EnterPlayerNameCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = Alice   
> Activity = Select Player Count   
> AnswerGiven = Alice   
> Result = N/A   

## testSelectCategoryLogging
This test ensures that the SelectCategoryCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = Alice   
> Activity = Select Category   
> Category = Functions   
> ScoreAfterPlay = 0   

## testSelectQuestionLogging
This test ensures that the SelectQuestionCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = Alice   
> Activity = Select Question   
> Category = Functions   
> QuestionValue = 100   
> ScoreAfterPlay = 0   

## testAnswerQuestionLoggingCorrect
This test ensures that the AnswerQuestionCommand creates the appropriate Event Log Entry on correct answer
### Expected Result
> Entry = not null   
> PlayerID = Alice   
> Activity = Answer Question   
> Category = Functions   
> QuestionValue = 100   
> AnswerGiven = void   
> Result = Correct   
> ScoreAfterPlay = 100   

## testAnswerQuestionLoggingCorrect
This test ensures that the AnswerQuestionCommand creates the appropriate Event Log Entry on incorrect answer
### Expected Result
> Entry = not null   
> PlayerID = Alice   
> Activity = Answer Question   
> Category = Functions   
> QuestionValue = 100   
> AnswerGiven = return   
> Result = Incorrect   
> ScoreAfterPlay = -100   

## testGenerateReportLogging
This test ensures that the GenerateReportCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Generate Report   
> Result = N/A   

## testGenerateEventLogLogging
This test ensures that the GenerateEventLogCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Generate Event Log   
> Result = N/A   

## testExitGameLogging
This test ensures that the ExitGameCommand creates the appropriate Event Log Entry
### Expected Result
> Entry = not null   
> PlayerID = System   
> Activity = Generate Report   

## testEventLogGenerated
This test ensures that the GenerateEventLogCommand creates the event log file
### Expected Result
> EventLogFile exists = true

***

# Report Tests
## testReportGeneratedDOCX
This test ensures that the report generated is formatted correctly
### Expected Result
> JEOPARDY PROGRAMMING GAME REPORT   
> \=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=   
> Case ID: GAME001   
> Players: Alice   
> Gameplay Summary:   
> \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-   
> Turn 1: Alice selected Functions for 100 pts   
> Question: Which keyword is used to define a function returning no value?   
> Answer: void - Correct (+100 pts)   
> Score after turn: Alice = 100
>
> Final Scores:   
> Alice: 100

## testReportGeneratedPDF
This test ensures that the report generated is formatted correctly
### Expected Result
> JEOPARDY PROGRAMMING GAME REPORT   
> \=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=   
> Case ID: GAME001   
> Players: Alice   
> Gameplay Summary:   
> \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-   
> Turn 1: Alice selected Functions for 100 pts   
> Question: Which keyword is used to define a function returning no value?   
> Answer: void - Correct (+100 pts)   
> Score after turn: Alice = 100
>
> Final Scores:   
> Alice: 100

## testReportGeneratedTXT
This test ensures that the report generated is formatted correctly
### Expected Result
> JEOPARDY PROGRAMMING GAME REPORT   
> \=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=\=   
> Case ID: GAME001   
> Players: Alice   
> Gameplay Summary:   
> \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-   
> Turn 1: Alice selected Functions for 100 pts   
> Question: Which keyword is used to define a function returning no value?   
> Answer: void - Correct (+100 pts)   
> Score after turn: Alice = 100
>
> Final Scores:   
> Alice: 100