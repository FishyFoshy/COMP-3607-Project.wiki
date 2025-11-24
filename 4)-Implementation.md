
***
# Instructions
## Environment setup
* Ensure JDK 17 or higher is installed  
Verify installation with:  
```
java -version
```

* Ensure Apache Maven is installed and available on your PATH  
Verify installation with:  
```
mvn -version
```

* Clone the repository
```
git clone https://github.com/FishyFoshy/COMP-3607-Project
cd COMP-3607-Project
```

### Build and Dependencies
All required dependencies are declared in `pom.xml`. To download and install required dependencies, run:  
```
mvn clean install
```

## Running the game
You can run the game with Maven using the Exec plugin, or by manually running `Main.java` in the `group20` package.  
```
mvn clean compile exec:java
```

### Game Instructions
1. At startup, you will be prompted to enter the file path for the question bank  

2. Next, you will choose the number of players (1–4) and provide each player’s name  

3. On each turn:
   * The current player selects a category
   * Then selects a question
   * Then enters their answer

   _Scoring rules:_
   * Correct answer: gain the point value of the question
   * Incorrect answer: lose the same amount
   * Each question can be attempted only once and only by one player.  

4. The game ends when:
   * All questions have been attempted, or
   * A player chooses to exit the game  

5. Before the game ends, a turn-by-turn report is generated in the project root directory. You may select the output format.  
6. Afterward, a process mining event log of all system interactions is generated as: `game_event_log.csv` in the root directory.  

## File formats
### Question Bank Input
* .csv
* .json
* .xml

### Report Generation Output
* .txt
* .docx
* .pdf


***

***
