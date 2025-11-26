# AI Usage Table

|#   | Date          | Group Member          | AI Prompt          | What was Generated                      |
|----|---------------|-----------------------|--------------------|-----------------------------------------|
| 1  | November 24th | Nishant Rogers        | What csv parsing libraries are good for importing in Java? Give me the dependencies to use them as well. | Gave me a list of CSV parsing libraries in Java, along with Maven dependencies |
| 2  | November 24th | Nishant Rogers        | What json parsing libraries are good for importing in Java? Give me the dependencies to use them as well. | Gave me a list of JSON parsing libraries in Java, along with Maven dependencies |
| 3  | November 24th | Nishant Rogers        | I need a Java library to help me generate PDF files. Which dependencies should I add to my pom.xml? | Gave me a Java library that complied with my request, along with its Maven dependencies |
| 4  | November 24th | Nishant Rogers        | I need a Java library to help me generate DOCX files. Which dependencies should I add to my pom.xml? | Gave me a Java library that complied with my request, along with its Maven dependencies |
| 5 | November 24th | Dominic Warrick | I want to read from a List without removing any elements and have the list wrap around from end to beginning | Gave an example of modulo indexing for a List in a loop |
| 6  | November 24th | Aamir Yatali          | Give me getters and setters for this class(shown in section below), 1 line each, getters first then setters | Getters and setters for the EventLogEntry class |
| 7  | November 25th | Aamir Yatali          | How do I convert an Instant timestamp to this format? "2024-11-10T10:01:30" | Code to convert timestamp to the specified format |
| 8 | November 24th | Dominic Warrick | scanner sometimes doesnt wait for user input | When Scanner sometimes doesn’t wait for user input, it is almost always caused by leftover newline characters (\n) or mixing different scanner methods (nextInt(), next(), nextLine(), etc.). |
| 9  | November 25th | Aamir Yatali          | My javadoc isn't showing private fields in classes | Edited pom.xml to show private fields in javadoc |
| 10 | November 25th | Dominic Warrick | why error: The import org.junit cannot be resolved | Gave dependency and plugin for JUnit and Maven |
| 11 | November 25th | Dominic Warrick | how to do tests for file parsing | Gave a test for successful file read |

## Usage of AI support:  
1. Generated  
> <temp>
    <dependency>
        <groupId>com.opencsv</groupId>
        <artifactId>opencsv</artifactId>
        <version>5.7.1</version>
    </dependency>

    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.13.0</version>
    </dependency>
</temp>

2. Generated
> <temp>
    <dependency>
        <groupId>org.json</groupId>
        <artifactId>json</artifactId>
        <version>20250517</version>
    </dependency>
</temp>

3. Generated
> <temp>
    <!-- Apache PDFBox for PDF report generation -->
    <dependency>
        <groupId>org.apache.pdfbox</groupId>
        <artifactId>pdfbox</artifactId>
        <version>2.0.35</version>
    </dependency>
    <dependency>
        <groupId>org.apache.pdfbox</groupId>
        <artifactId>fontbox</artifactId>
        <version>2.0.35</version>
    </dependency>
    <dependency>
        <groupId>commons-logging</groupId>
        <artifactId>commons-logging</artifactId>
        <version>1.3.5</version>
    </dependency>
</temp>

4. Generated
> <temp>
    <!-- Apache POI for DOCX report generation -->
    <dependency>
    <groupId>org.apache.poi</groupId>
        <artifactId>poi</artifactId>
        <version>4.1.2</version>
    </dependency>

    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi-ooxml</artifactId>
        <version>4.1.2</version>
    </dependency>

    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi-ooxml-schemas</artifactId>
        <version>4.1.2</version>
    </dependency>

    <dependency>
        <groupId>org.apache.xmlbeans</groupId>
        <artifactId>xmlbeans</artifactId>
        <version>3.1.0</version>
    </dependency>

    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-compress</artifactId>
        <version>1.19</version>
    </dependency>

    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-collections4</artifactId>
        <version>4.4</version>
    </dependency>
</temp>

AI support within VSCode was utilized in writing to a DOCX and PDF, as well as being utilized to get the information from the different file formats for each specific parser class

5. Generated
```
for (int i = 0; i < 20; i++) { 
    System.out.println(list.get(i % list.size()));
}
```

6. Prompt code:
```
 public class EventLogEntry { 
    public String caseID; 
    public String playerID; 
    public String activity; 
    public LocalDateTime timestamp; 
    public String category; 
    public int questionValue; 
    public String answerGiven; 
    public String result; 
    public int scoreAfterPlay; 
    public EventLogEntry(){}; }
```
Generated code:
```
public class EventLogEntry {
    private String caseID;
    private String playerID;
    private String activity;
    private LocalDateTime timestamp;
    private String category;
    private int questionValue;
    private String answerGiven;
    private String result;
    private int scoreAfterPlay;

    public EventLogEntry() {}

    // Getters
    public String getCaseID() { return caseID; }
    public String getPlayerID() { return playerID; }
    public String getActivity() { return activity; }
    public LocalDateTime getTimestamp() { return timestamp; }
    public String getCategory() { return category; }
    public int getQuestionValue() { return questionValue; }
    public String getAnswerGiven() { return answerGiven; }
    public String getResult() { return result; }
    public int getScoreAfterPlay() { return scoreAfterPlay; }

    // Setters
    public void setCaseID(String caseID) { this.caseID = caseID; }
    public void setPlayerID(String playerID) { this.playerID = playerID; }
    public void setActivity(String activity) { this.activity = activity; }
    public void setTimestamp(LocalDateTime timestamp) { this.timestamp = timestamp; }
    public void setCategory(String category) { this.category = category; }
    public void setQuestionValue(int questionValue) { this.questionValue = questionValue; }
    public void setAnswerGiven(String answerGiven) { this.answerGiven = answerGiven; }
    public void setResult(String result) { this.result = result; }
    public void setScoreAfterPlay(int scoreAfterPlay) { this.scoreAfterPlay = scoreAfterPlay; }
}
```

7: Generated code:
```
import java.time.Instant;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

Instant timestamp = Instant.now();
ZonedDateTime zdt = timestamp.atZone(ZoneId.systemDefault());

DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd'T'HH:mm:ss");
String formatted = zdt.format(formatter);

System.out.println(formatted); // e.g., 2024-11-10T10:01:30
```

9: Generated code:
```
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-javadoc-plugin</artifactId>
  <version>3.4.0</version>
  <configuration>
     <source>17</source>
     <encoding>UTF-8</encoding>
     <doclint>none</doclint> 
     <show>private</show> 
  </configuration>
  <executions>
     <execution>
         <id>attach-javadocs</id>
         <goals>
           <goal>jar</goal> 
         </goals>
     </execution>
  </executions>
</plugin>
```

10. Generated
```
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
    </plugin>
</build>
```

11. Generated
```import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

import java.io.*;
import java.nio.file.*;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

class FileParserTest {

    @TempDir
    Path tempDir;

    @Test
    void testReadLinesSuccess() throws Exception {
        // Create a temp file
        Path file = tempDir.resolve("commands.txt");

        // Write test content
        Files.writeString(file,
                "loadFile game.txt\n" +
                "SelectPlayerCount 3\n" +
                "\n" +                     // blank line (should be ignored)
                "ExitGame\n");

        // Call parser
        List<String> lines = FileParser.readLines(file.toString());

        // Assertions
        assertEquals(3, lines.size());
        assertEquals("loadFile game.txt", lines.get(0));
        assertEquals("SelectPlayerCount 3", lines.get(1));
        assertEquals("ExitGame", lines.get(2));
    }
}
```
**Note:** AI inline suggestions was used to assist with creation of test cases.
***