# File Parsing Tests

## testCVSParser
This test checks to ensure that the CVSParser returns all data from valid cvs files.
### Expected Result
* Category = Functions
* QuestionPoints = 100
* Question = Which keyword is used to define a function returning no value?
* OptionA = return
* OptionB = void
* OptionC = int
* OptionD = empty
* QuestionAnswer = B

## testJSONParser
This test checks to ensure that the JSONParser returns all data from valid json files.
### Expected Result
* Category = Functions
* QuestionPoints = 100
* Question = Which keyword is used to define a function returning no value?
* OptionA = return
* OptionB = void
* OptionC = int
* OptionD = empty
* QuestionAnswer = B

## testXMLParser
This test checks to ensure that the XMLParser returns all data from valid xml files.
### Expected Result
* Category = Functions
* QuestionPoints = 100
* Question = Which keyword is used to define a function returning no value?
* OptionA = return
* OptionB = void
* OptionC = int
* OptionD = empty
* QuestionAnswer = B

## testInvalidFileType
This test checks to ensure an Exception is thrown when a file not of type csv, json or xml is entered
### Expected Result
* ErrorMsg = Unsupported file format

## testNonExistentFile
This test checks to ensure an Exception is thrown when a valid file format is entered but cannot be found
### Expected Result
* Exception instanceof FileNotFoundException

***

# Gameplay Tests
## testSelectingPlayerCount
This test ensures that the SelectPlayerCountCommand updates playerCount in the game state
### Expected Result
* PlayerCount = 2

## testestSelectingInvalidPlayerCountt
This test ensures that the SelectPlayerCountCommand throws an Exception if player count is not within range
### Expected Result
* ErrorMsg = Player count must be between 1-4

## testAddingPlayers
This tests ensures that the EnterPlayerNameCommand creates and adds a player to the game state
### Expected Result
* PlayerName = Alice

## testAddingDuplicatePlayerNames
This tests ensures that the EnterPlayerNameCommand throws an Exception if player name has already been entered
### Expected Result
* ErrorMsg = Player name already taken: alice

## testSelectingCategory
This tests ensures that the SelectCategoryCommand updates the currentTurn category to the selected qategory
### Expected Result
* TurnCategory = SelectedCategory

## testAddingDuplicatePlayerNames
This tests ensures that the SelectCategoryCommand throws an Exception if category selected doesn't exist
### Expected Result
* ErrorMsg = Invalid category:Arrays. Please try again.

## testSelectingQuestion
This tests ensures that the SelectQuestionCommand updates the currentTurn questions to the selected question
### Expected Result
* TurnQuestion = SelectedQuestion

## testSelectingInvalidQuestion
This tests ensures that the SelectQuestionCommandthrows an Exception if question selected doesn't exist
### Expected Result
* ErrorMsg = Invalid question:200. Please try again.

## testAnsweringQuestionCorrectly
This tests ensures that the AnswerQuestionCommand updates the currentTurn answer given to the selected answer and updates player score
### Expected Result
* TurnAnswerGiven = B
* PlayerScore = 100

## testSelectingInvalidQuestion
This tests ensures that the AnswerQuestionCommand updates the currentTurn answer given to the selected answer and updates player score
### Expected Result
* TurnAnswerGiven = A
* PlayerScore = -100

## testSelectingInvalidQuestion
This tests ensures that the AnswerQuestionCommand throws an Exception if answer selected isn't an option
### Expected Result
* ErrorMsg = Invalid answer option. Answer option must be between A and D. Please try again.