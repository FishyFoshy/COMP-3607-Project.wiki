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

***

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

***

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

***

## testInvalidFileType
This test checks to ensure an Exception is thrown when a file not of type csv, json or xml is entered
### Expected Result
* ErrorMsg = Unsupported file format

***

## testNonExistentFile
This test checks to ensure an Exception is thrown when a valid file format is entered but cannot be found
### Expected Result
* Exception instanceof FileNotFoundException
