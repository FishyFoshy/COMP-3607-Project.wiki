# AI Usage Table

|#   | Date          | Group Member          | AI Prompt          | What was Generated                      |
|----|---------------|-----------------------|--------------------|-----------------------------------------|
| 1  | November 24th | Nishant Rogers        | What csv parsing libraries are good for importing in Java? Give me the dependencies to use them as well. | Gave me a list of CSV parsing libraries in Java, along with Maven dependencies |
| 2  | November 24th | Nishant Rogers        | What json parsing libraries are good for importing in Java? Give me the dependencies to use them as well. | Gave me a list of JSON parsing libraries in Java, along with Maven dependencies |
| 3  | November 24th | Nishant Rogers        | I need a Java library to help me generate PDF files. Which dependencies should I add to my pom.xml? | Gave me a Java library that complied with my request, along with its Maven dependencies |
| 4  | November 24th | Nishant Rogers        | I need a Java library to help me generate DOCX files. Which dependencies should I add to my pom.xml? | Gave me a Java library that complied with my request, along with its Maven dependencies |
| 5 | November 24th | Dominic Warrick | I want to read from a List without removing any elements and have the list wrap around from end to beginning | Gave an example of modulo indexing for a List in a loop |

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

5. Generated   
`for (int i = 0; i < 20; i++) {`    
`    System.out.println(list.get(i % list.size()));`    
`}`

AI support within VSCode was utilized in writing to a DOCX and PDF, as well as being utilized to get the information from the different file formats for each specific parser class
***