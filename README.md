# Lab 1: Software Project Management and Comprehension Tool (Apache Maven)

In this lab you build a small Java program called **BinaryCalculator** with Apache Maven. You will create the project, build and run it, generate its documentation, add a library, and write and run unit tests.

The `Binary` class you finish here is used again in Lab 2 and Lab 3, so keep your project.

## Table of Contents
- [Objectives](#objectives)
- [What you need](#what-you-need)
- [What is Maven?](#what-is-maven)
- [Step 1: Install Java and Maven](#step-1-install-java-and-maven)
- [Step 2: Create the project](#step-2-create-the-project)
- [Step 3: Build and run the project](#step-3-build-and-run-the-project)
- [Step 4: Add source files](#step-4-add-source-files)
- [Step 5: Generate documentation](#step-5-generate-documentation)
- [Step 6: Add a dependency](#step-6-add-a-dependency)
- [Step 7: Add test cases](#step-7-add-test-cases)
- [Step 8: Design task](#step-8-design-task)
- [Deliverables](#deliverables)
- [Troubleshooting](#troubleshooting)

## Objectives
1. Install Maven on Windows, macOS or Linux.
2. Get familiar with Maven as a software project management tool.
3. Understand how to create, configure and build Maven projects.
4. Automatically generate documentation for a project.
5. Configure a project so its dependencies are included in the jar file.
6. Write and run tests for a project.

## What you need

| Tool | Version used in this manual |
| --- | --- |
| Java Development Kit (JDK) | 25 (long-term support release) |
| Apache Maven | 3.9.16 (any 3.9.x works) |
| JUnit | 6.1.3 (Maven downloads it for you) |
| A text editor | Any, for example VS Code or Notepad++ |
| Git | Any recent version |

Every command in this manual is typed in a terminal: **PowerShell** or **Command Prompt** on Windows, **Terminal** on macOS and Linux. The commands are the same in all of them unless the manual says otherwise.

Each step ends with a **Checkpoint**. Your TA looks at these during the lab session to follow your progress, so make sure you can show each one. The marking is described in [RUBRIC.md](RUBRIC.md).

### Start your report now
Create your report document (Word or Google Docs) **before Step 1** and keep it open while you work. Under most checkpoints you will see a box that begins with **Add to your report before you continue**. It lists the screenshots you must take and anything you must write at that point.

Do what the box says **before moving to the next step**. Later steps change what your program prints, and one screenshot is of a build that fails on purpose, so you cannot easily go back for them afterwards.

Rules for every screenshot:
* It must be your own screen, not a copy from this manual or from another student.
* Terminal screenshots must show the command you typed and the line before it with your folder path.
* Put each screenshot under a heading with its number, for example "Screenshot 3".

**These are where your marks come from.** Each of the 10 required screenshots is worth 0.5 points and each of the 2 written answers is worth 0.5 points. The rest of the 10 points come from your video (2), your AI-use statement (1) and your answer to your TA's question (1). The details are in [RUBRIC.md](RUBRIC.md).

The full list is repeated under [Deliverables](#deliverables) so you can check that nothing is missing.

## What is Maven?
Maven is a tool for building and managing Java projects. You describe your project in one file, `pom.xml`, and Maven does the routine work for you:

* compiles the code and packages it into a jar file,
* downloads the libraries (dependencies) your code needs,
* runs your tests every time you build,
* generates reports and documentation.

## Step 1: Install Java and Maven

Follow the section for your operating system, then do the check at the end.

### Windows
1. **Install JDK 25.** Download the Windows x64 `.msi` installer for JDK 25 from [adoptium.net](https://adoptium.net/temurin/releases/?version=25) and run it. On the "Custom Setup" screen, turn on **Set or override JAVA_HOME variable** so the installer does that part for you.
2. **Download Maven.** From the [Maven download page](https://maven.apache.org/download.cgi), download the **Binary zip archive** (`apache-maven-3.9.16-bin.zip`) and unzip it somewhere simple, for example `C:\Tools\apache-maven-3.9.16`.
3. **Add Maven to your Path.**
    1. Press the Windows key, type **environment variables**, and open **Edit the system environment variables**.
    2. Click **Environment Variables...**.
    3. Under **User variables**, select **Path** and click **Edit**.
    4. Click **New** and add the path of Maven's `bin` folder, for example `C:\Tools\apache-maven-3.9.16\bin`.
    5. Click **OK** on every window.
4. If you did not tick the JAVA_HOME option in step 1, add it by hand in the same window: click **New** under **User variables**, set the name to `JAVA_HOME` and the value to your JDK folder (the folder that contains `bin`, for example `C:\Program Files\Eclipse Adoptium\jdk-25...`).
5. **Close and reopen your terminal.** Changes to environment variables only apply to terminals opened afterwards.

### macOS
1. **Install JDK 25.** Download the macOS `.pkg` installer for JDK 25 from [adoptium.net](https://adoptium.net/temurin/releases/?version=25) (choose **aarch64** for Apple Silicon Macs, **x64** for Intel Macs) and run it.
2. **Install Maven.** Download the **Binary tar.gz archive** from the [Maven download page](https://maven.apache.org/download.cgi) and unpack it:
    ```sh
    mkdir -p ~/tools
    tar -xzf ~/Downloads/apache-maven-3.9.16-bin.tar.gz -C ~/tools
    ```
3. **Set the environment variables.** Add these two lines to the end of the file `~/.zshrc`, then close and reopen Terminal:
    ```sh
    export JAVA_HOME=$(/usr/libexec/java_home -v 25)
    export PATH="$HOME/tools/apache-maven-3.9.16/bin:$PATH"
    ```

### Linux (Ubuntu or Debian)
1. **Install JDK 25.**
    ```sh
    sudo apt update
    sudo apt install openjdk-25-jdk
    ```
    If your distribution does not have this package, download the Linux `.tar.gz` from [adoptium.net](https://adoptium.net/temurin/releases/?version=25) instead.
2. **Install Maven.** The Maven that `apt` installs is older than the one used here, so download the **Binary tar.gz archive** from the [Maven download page](https://maven.apache.org/download.cgi) and unpack it:
    ```sh
    mkdir -p ~/tools
    tar -xzf ~/Downloads/apache-maven-3.9.16-bin.tar.gz -C ~/tools
    ```
3. **Set the environment variables.** Add these two lines to the end of the file `~/.bashrc`, then close and reopen the terminal:
    ```sh
    export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
    export PATH="$HOME/tools/apache-maven-3.9.16/bin:$PATH"
    ```

### Check the installation (all systems)
Open a **new** terminal and run:
```sh
mvn -v
```
Expected output (your paths and operating system line will differ):
```text
Apache Maven 3.9.16 (...)
Maven home: ...
Java version: 25.0.x, vendor: ..., runtime: ...
```

> **Checkpoint 1:** `mvn -v` shows Maven 3.9.x **and** Java version 25.
>
> **Add to your report before you continue (Checkpoint 1):**
> - **Screenshot 1:** the terminal showing `mvn -v` and its output.


If `mvn` is "not recognized" or the Java version is not 25, see [Troubleshooting](#troubleshooting).

## Step 2: Create the project
1. In your terminal, go to the folder where you keep your course work (replace `<projects_root>` with a real path):
    ```sh
    cd <projects_root>
    ```
2. Create a new project. This is **one single line**; copy all of it, including the quotation marks. It works as written in PowerShell, Command Prompt, and the macOS and Linux terminals.
    ```sh
    mvn archetype:generate "-DgroupId=com.ontariotechu.sofe3290U" "-DartifactId=BinaryCalculator" "-Dversion=1.0.0" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DarchetypeVersion=1.5" "-DjavaCompilerVersion=25" "-DinteractiveMode=false"
    ```
    The first run takes a minute because Maven downloads what it needs. It ends with `BUILD SUCCESS`.

What the parts of the command mean:

| Part | Meaning |
| --- | --- |
| `archetype:generate` | Create a new project from a template |
| `groupId` | A unique name for your organization's projects |
| `artifactId` | The project name; also the name of the folder that is created |
| `version` | The version of your project |
| `archetypeArtifactId`, `archetypeVersion` | Which template to use, and which version of it |
| `javaCompilerVersion` | The Java version the project is compiled for |
| `interactiveMode=false` | Do not ask questions; use the values given |

The command creates a folder called **BinaryCalculator** with this structure:
```text
BinaryCalculator
├── pom.xml
└── src
    ├── main
    │   └── java
    │       └── com
    │           └── ontariotechu
    │               └── sofe3290U
    │                   └── App.java
    └── test
        └── java
            └── com
                └── ontariotechu
                    └── sofe3290U
                        └── AppTest.java
```
* **pom.xml** is the Project Object Model file. It is the configuration file that controls how the project is built.
* **src/main** holds the source code. **src/test** holds the test code. The sub-folders follow the `groupId`.
* **App.java** is a default "Hello World" program and **AppTest.java** is a default test. (There is also a hidden `.mvn` folder that you can ignore.)

`App.java` looks like this:
```java
package com.ontariotechu.sofe3290U;

/**
 * Hello world!
 */
public class App {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

## Step 3: Build and run the project
1. Go into the project folder (the folder that contains `pom.xml`). **All remaining commands in this manual are run from this folder.**
    ```sh
    cd BinaryCalculator
    ```
2. Build the project:
    ```sh
    mvn clean package
    ```
    `clean` removes the output of any earlier build. `package` compiles the code, runs the tests, and produces a jar file. If a test fails, no jar file is produced.

    Maven prints a lot of text. The first time, most of it is lines starting with `Downloading from central` and `Downloaded from central`, because Maven is fetching what it needs. Those lines, the folder paths and the times will be different on your computer, and that is fine. **What matters is `BUILD SUCCESS` near the end:**
    ```text
    [INFO] Building jar: ...\BinaryCalculator\target\BinaryCalculator-1.0.0.jar
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  7.961 s
    ```
    If you scroll up a little, you will also find the test result: `Tests run: 1, Failures: 0, Errors: 0, Skipped: 0`.

    From now on, "expected output" in this manual shows only the important lines. Your terminal will always show more around them.

    All output goes into the **target** folder. The jar file is named `artifactId-version.jar`, so here it is `target/BinaryCalculator-1.0.0.jar`.
3. Run the program from the jar file, giving the name of the main class:
    ```sh
    java -cp target/BinaryCalculator-1.0.0.jar com.ontariotechu.sofe3290U.App
    ```
    Expected output:
    ```text
    Hello World!
    ```

### Your first two edits to pom.xml
Open **pom.xml** in your text editor.

4. **Update JUnit.** Near the top, find the `junit-bom` entry and change its version from `5.11.0` to `6.1.3`:
    ```xml
    <artifactId>junit-bom</artifactId>
    <version>6.1.3</version>
    ```
5. **Name the main class**, so the jar can be run without typing the class name. Find the plugin called `maven-jar-plugin` and add the `<configuration>` block shown below, right after its `<version>` line:
    ```xml
    <plugin>
      <artifactId>maven-jar-plugin</artifactId>
      <version>3.4.2</version>
      <configuration>
        <archive>
          <manifest>
            <addClasspath>true</addClasspath>
            <mainClass>com.ontariotechu.sofe3290U.App</mainClass>
          </manifest>
        </archive>
      </configuration>
    </plugin>
    ```
6. Save the file, rebuild, and run the jar directly:
    ```sh
    mvn clean package
    java -jar target/BinaryCalculator-1.0.0.jar
    ```
    Expected output:
    ```text
    Hello World!
    ```

> **Checkpoint 2:** `java -jar target/BinaryCalculator-1.0.0.jar` prints `Hello World!`.
>
> **Add to your report before you continue (Checkpoint 2):**
> - **Screenshot 2:** the terminal showing `java -jar target/BinaryCalculator-1.0.0.jar` and `Hello World!`.


**Note:** the finished `pom.xml`, with every edit from this manual, is in [reference/pom.xml](reference/pom.xml). If your build breaks after an edit, compare your file with it.

## Step 4: Add source files
1. Get the lab files. Either clone this repository with `git clone <this repository's URL>` (outside your BinaryCalculator folder), or use the green **Code** button on GitHub and choose **Download ZIP**.
2. In the files you just downloaded, open the folder [starter/step4-source](starter/step4-source). It contains two Java files, **Binary.java** and **App.java**. Copy both into this folder of your own project:
    ```text
    BinaryCalculator/src/main/java/com/ontariotechu/sofe3290U/
    ```
    That folder already has an `App.java` from Step 2. Let the new one replace it. Afterwards the folder holds exactly two files, `App.java` and `Binary.java`.
    * **Binary.java** is the main piece of code for this lab. It is a Java file, provided by the course, that defines a class called `Binary`. A `Binary` stores one binary number (such as `1011`) as a string. You will use this file in every remaining step and extend it in Step 8. It has:
        1. a **constructor** that takes the binary value as a string,
        2. a **getValue()** function that returns the binary value,
        3. a static **add()** function that adds two binary numbers and returns the result as a `Binary`.
    * **App.java** now creates two binary numbers, adds them, and prints the result.
3. Files placed in `src` are picked up automatically. Rebuild and run:
    ```sh
    mvn clean package
    java -jar target/BinaryCalculator-1.0.0.jar
    ```
    Expected output:
    ```text
    First binary number is 10001000
    Second binary number is 111000
    Their summation is 11000000
    ```

> **Checkpoint 3:** the program prints the two binary numbers and their sum.
>
> **Add to your report before you continue (Checkpoint 3):**
> - **Screenshot 3:** the terminal showing the two binary numbers and their sum.


## Step 5: Generate documentation
1. Generate a website that describes the project:
    ```sh
    mvn site
    ```
    Open the file `target/site/index.html` in a web browser. You should see a page titled **BinaryCalculator** with a **Project Information** menu on the left.
2. Next, add documentation generated from the comments in your code, using the [Javadoc tool](https://docs.oracle.com/en/java/javase/25/javadoc/javadoc.html). In **pom.xml**, add the following block after the closing `</build>` tag and before the closing `</project>` tag:
    ```xml
    <reporting>
      <plugins>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-javadoc-plugin</artifactId>
          <version>3.12.0</version>
        </plugin>
      </plugins>
    </reporting>
    ```
3. Generate the site again:
    ```sh
    mvn site
    ```
    Refresh `target/site/index.html`. A new menu item, **Project Reports**, appears.
4. In the browser, click **Project Reports**, then **Javadoc**. You get a page that lists the classes in your project. Click **Binary**. This page is the documentation for the `Binary.java` file you copied in Step 4, and Maven wrote it for you.
5. See where that documentation came from. Open your `Binary.java` (in `src/main/java/com/ontariotechu/sofe3290U/`) in your text editor and find the `add` function. Just above it is a special comment that starts with `/**`:
    ```java
    /**
    * Adding two binary variables. ...
    *
    * @param num1 The first addend object
    * @param num2 The second addend object
    * @return A binary variable with a value of <i>num1+num2</i>.
    */
    public static Binary add(Binary num1,Binary num2)
    ```
    Now look at the **add** entry on the web page. It shows the same sentences: the description, the two parameters, and what is returned. Javadoc simply turns these `/** ... */` comments into web pages. If you change the comment and run `mvn site` again, the page changes too.

> **Checkpoint 4:** in your browser, show the Javadoc page for the `Binary` class (Project Reports, then Javadoc, then Binary), and point to the description of the `add` function on it.
>
> **Add to your report before you continue (Checkpoint 4):**
> - **Screenshot 4:** the browser showing the Javadoc page for the `Binary` class, with the `add` function visible.


## Step 6: Add a dependency
A dependency is a library written by someone else that your code uses. Here you will use **Joda-Time**, a library for working with dates and times.

1. Copy `App.java` from [starter/step6-dependency](starter/step6-dependency) into `src/main/java/com/ontariotechu/sofe3290U/`, replacing the existing file. This version prints the current local time before doing the addition.
2. Build:
    ```sh
    mvn clean package
    ```
    **This build is expected to fail**, because the project does not know about the library yet:
    ```text
    [ERROR] .../App.java:[3,21] package org.joda.time does not exist
    [INFO] BUILD FAILURE
    ```
3. Tell Maven about the library. In **pom.xml**, add this block inside the `<dependencies>` section (the one that is **not** inside `<dependencyManagement>`), just before the closing `</dependencies>` tag:
    ```xml
    <dependency>
      <groupId>joda-time</groupId>
      <artifactId>joda-time</artifactId>
      <version>2.15.2</version>
    </dependency>
    ```
4. Build and run again:
    ```sh
    mvn clean package
    java -jar target/BinaryCalculator-1.0.0.jar
    ```
    The build now succeeds, because Maven downloaded the library. But **running the jar is expected to fail**:
    ```text
    Exception in thread "main" java.lang.NoClassDefFoundError: org/joda/time/LocalTime
    ```
    Maven used the library to compile your code, but it did not put the library inside your jar file.
5. To build a second jar that includes all dependencies, add the **maven-assembly-plugin**. In **pom.xml**, add this block inside `<pluginManagement>`, just before its closing `</plugins>` tag:
    ```xml
    <!-- builds a second jar that also contains the dependencies -->
    <plugin>
      <artifactId>maven-assembly-plugin</artifactId>
      <version>3.8.0</version>
      <configuration>
        <archive>
          <manifest>
            <addClasspath>true</addClasspath>
            <mainClass>com.ontariotechu.sofe3290U.App</mainClass>
          </manifest>
        </archive>
        <descriptorRefs>
          <descriptorRef>jar-with-dependencies</descriptorRef>
        </descriptorRefs>
      </configuration>
    </plugin>
    ```
6. Build with the extra `assembly:single` goal, then run the new jar:
    ```sh
    mvn clean package assembly:single
    java -jar target/BinaryCalculator-1.0.0-jar-with-dependencies.jar
    ```
    Expected output (your time will differ):
    ```text
    The current local time is: 16:30:13.726
    First binary number is 10001000
    Second binary number is 111000
    Their summation is 11000000
    ```

> **Checkpoint 5:** `BinaryCalculator-1.0.0-jar-with-dependencies.jar` runs and prints the local time and the sum.
>
> **Add to your report before you continue (Checkpoint 5):**
> - **Screenshot 5:** the terminal showing the jar-with-dependencies running and printing the local time and the sum.


## Step 7: Add test cases
1. Maven already created one test for you. Open `src/test/java/com/ontariotechu/sofe3290U/AppTest.java`:
    ```java
    @Test
    public void shouldAnswerWithTrue() {
        assertTrue(true);
    }
    ```
    The `@Test` annotation marks a function as a test case. The assertion inside decides whether the test passes or fails. `assertTrue(true)` always passes. Other assertions, such as `assertEquals(expected, actual)`, are listed in the [JUnit Assertions documentation](https://docs.junit.org/current/api/org.junit.jupiter.api/org/junit/jupiter/api/Assertions.html).
2. Copy `BinaryTest.java` from [starter/step7-tests](starter/step7-tests) into `src/test/java/com/ontariotechu/sofe3290U/`. Maven runs every test it finds in this folder. The file has 11 tests for the `Binary` class. **Read them and make sure you understand what each one checks.**

    **About the `import` line for assertions.** A test file can only use an assertion that it has imported at the top of the file. `BinaryTest.java` starts with this line:
    ```java
    import static org.junit.jupiter.api.Assertions.*;
    ```
    The `*` means "all assertions", so `assertEquals`, `assertTrue`, `assertFalse` and the others all work in this file. If you ever see the error `cannot find symbol ... method assertTrue` (or the same with another assertion name) when you build, the file's import line names only one assertion. Change it to the line above.

    The tests in this lab use `assertEquals(expected, actual)`: the value you expect comes first, the value your code produced comes second. Prefer it over `assertTrue(a.equals(b))`, because when a test fails it tells you both values (`expected: <0> but was: <>`).
3. Build:
    ```sh
    mvn clean package
    ```
    **This build is expected to fail**, because two of the tests fail:
    ```text
    [ERROR]   BinaryTest.add5:119 expected: <0> but was: <>
    [ERROR]   BinaryTest.constructorEmptyString:64 expected: <0> but was: <>
    [ERROR] Tests run: 12, Failures: 2, Errors: 0, Skipped: 0
    [INFO] BUILD FAILURE
    ```
    Because a test failed, no jar file is created. This is how tests protect you from shipping broken code.

    > **Stop. Add to your report before you fix anything:**
    > - **Screenshot 6:** the terminal showing the two failing tests and `BUILD FAILURE`.
    >
    > Once you fix the bug in the next step, you cannot take this screenshot any more.
4. Find the bug. Read the two failing tests and the message `expected: <0> but was: <>`. What value did the test want, and what did `Binary` give instead? Then open `Binary.java` and look at the end of the constructor: a block marked **STEP 7** is commented out. Work out why the tests fail without it, then uncomment it (remove the `/*` and `*/` lines around it).

    > **Write in your report before you continue:**
    > - **Written answer 1 (2 to 4 sentences, in your own words):** Why did the two tests fail, and why does uncommenting the block fix them?
5. Add the test results to the project site. In **pom.xml**, inside the `<reporting>` section you added in Step 5, add a second plugin after the Javadoc plugin:
    ```xml
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-report-plugin</artifactId>
      <version>3.7.0</version>
    </plugin>
    ```
6. Rebuild everything: the jars, and the site.
    ```sh
    mvn clean package site assembly:single
    ```
    Expected output, near the end:
    ```text
    [INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
    [INFO] BUILD SUCCESS
    ```
7. Open `target/site/index.html`, click **Project Reports**, then **Surefire**. The report lists every test and whether it passed.

> **Checkpoint 6:** you can explain in your own words why the two tests failed, and the Surefire report shows 12 tests with 0 failures.
>
> **Add to your report before you continue (Checkpoint 6):**
> - **Screenshot 7:** the browser showing the Surefire report with 12 tests and 0 failures.
> - Check that **Screenshot 6** and **Written answer 1** from earlier in this step are already in your report.


## Step 8: Design task
Now extend the project yourself. You will edit three files that are already in your project:

| File | Where it is | What you add |
| --- | --- | --- |
| `Binary.java` | `src/main/java/com/ontariotechu/sofe3290U/` | Three new functions |
| `App.java` | `src/main/java/com/ontariotechu/sofe3290U/` | Lines that call the new functions and print the results |
| `BinaryTest.java` | `src/test/java/com/ontariotechu/sofe3290U/` | New test cases |

**Hint:** read the existing `add` function first. It walks through both numbers one digit at a time, starting from the right. `or` and `and` can work the same way, and are simpler because there is no carry. After each change, run `mvn clean package` to check that everything still builds and the tests pass.

1. Add three functions to the **Binary** class. Each takes two `Binary` values and returns a new `Binary` value, in the same style as `add`:
    * **or**: bitwise logical OR
    * **and**: bitwise logical AND
    * **multiply**: multiply two binary numbers (you may use the `add` function)

    When the two numbers have different lengths, treat the shorter one as if it had zeros in front. For example, `1010 OR 11 = 1011` and `1010 AND 11 = 10`. The result must follow the same rules as the rest of the class: no leading zeros, and zero is written as `0`.

    To check your results by hand: `1010 AND 1100 = 1000`, `1010 OR 1100 = 1110`, and `101 x 11 = 1111` (5 x 3 = 15).

    Do **not** rename or change the behaviour of the existing constructor, `getValue()` and `add()`. Later labs depend on them.
2. Write a Javadoc comment for each new function, like the one above `add`.
3. Update `App.java` so that it first prints **your full name and student ID** on one line, then calls the three new functions and prints the results. You may make it interactive if you wish. Your TA will give you two binary numbers to try at the checkpoint, so make sure you know how to change the two numbers in `App.java`, rebuild, and run.
4. Add **at least three test cases for each new function** to `BinaryTest.java`. Keep the 11 tests that are already there exactly as they are; do not delete, change or disable them. Write your new tests written in the same style as the existing ones (`@Test` above the function, `assertEquals(expected, actual)` inside). Choose cases that check different situations (for example different lengths, zero, results with carries), not three versions of the same case.

> **Checkpoint 7:** your TA gives you two binary numbers. You put them in `App.java`, rebuild and run, and `or`, `and` and `multiply` give correct results.
>
> **Checkpoint 8:** the Surefire report shows your new tests passing, and the Javadoc page shows your new functions.
>
> **Checkpoint 9:** you answer one short question from your TA, explaining one part of your own code or your `pom.xml`. This happens in person during the lab, **before you leave**. If time runs out, your TA will schedule a short online meeting with you. (Nothing to add to the report for this one.)
>
> **Add to your report before you finish (Checkpoints 7 and 8):**
> - **Screenshot 8:** the terminal showing your program printing your name and student ID, and the results of `or`, `and` and `multiply`.
> - **Screenshot 9:** the browser showing the Surefire report with your new tests passing.
> - **Screenshot 10:** the browser showing the Javadoc page for `Binary` with your three new functions.
> - **Written answer 2:** for each new function, a short explanation of how it works and what each of your test cases checks.

## Deliverables
You submit these four things:

1. **GitHub link** to your own repository with the whole project folder, without the `target` folder, containing the final `Binary.java`, `App.java` and `BinaryTest.java`. Keep the repository **private** and add your TA as a collaborator, so your TA can open it and other students cannot.
2. **Report** containing everything in the report checklist below.
3. **Video**, about 3 minutes and 5 minutes at most. See the video requirements below. **Hard requirement.**
4. **AI-use statement** at the end of your report (see below). **Hard requirement.**

Put the GitHub link and the video link in your report, and submit the report on Canvas.

### How it is marked (10 points)

| Part | Points |
| --- | --- |
| 10 required screenshots, 0.5 each | 5 |
| 2 written answers, 0.5 each | 1 |
| Video | 2 |
| AI-use statement | 1 |
| Answer to your TA's question (Checkpoint 9) | 1 |
| **Total** | **10** |

### Hard requirements: video and AI-use statement
The **video** and the **AI-use statement** are hard requirements. **If either one is missing, your submission is incomplete and none of it is marked** until the missing item arrives. The course late rules apply up to the date it arrives.

**Check before you submit.** Your TA may need 1 to 2 weeks to review submissions. That means you may only hear about a missing video or AI-use statement 1 to 2 weeks later, when the late penalty may already be at its maximum. Before you submit, go through the report checklist below, check that the AI-use statement is at the end of your report, and open your video link in a private browser window.

### Guide file in your GitHub repository
At the top level of your repository, create a file called `README.md` (or `directory.md`) with your name, the link to your report and the link to your video. This matters most when the report and the video are stored somewhere else, because it lets your TA find everything from one place.

The code that is marked is the last version you pushed to GitHub before the deadline. It must be the same code that appears in your report and your video.

### Video requirements
The video is a recording of you doing the work on your own computer.

* **Length:** about 3 minutes, 5 minutes at most. If your video is longer than 5 minutes, the minutes after that are not reviewed.
* **Camera on:** your camera must be on, in a corner of the recording, for the whole video. If you prefer not to show your face, you may cover it, but the camera must stay on.
* **Your own voice:** explain what is happening as you do it. Computer-generated voices are not accepted.
* **A real terminal, running live:** the video must show you running the commands in an actual terminal, with the output appearing. Screenshots, slides or pasted output do not count.
* **Readable:** the text on screen must be large enough to read.

It must show, in this order:

1. `mvn clean package site assembly:single` running and ending with `BUILD SUCCESS`.
2. The program running from the jar-with-dependencies and printing your name and student ID and the results of `add`, `or`, `and` and `multiply`.
3. The tests passing, including the ones you wrote (in the terminal output or in the Surefire report).
4. The Javadoc page for `Binary`, showing the three functions you added.

Upload the video somewhere your TA and instructor can open it without asking for access, for example an unlisted YouTube video or a OneDrive or Google Drive link set to "anyone with the link can view".

A video that breaks any of these rules, or a link that cannot be opened, counts as missing. Because the video is a hard requirement, that makes your whole submission incomplete.

### Report checklist
Your report must contain all of these. Each one was asked for at a checkpoint.

| Item | From | What it shows |
| --- | --- | --- |
| Screenshot 1 | Checkpoint 1 | `mvn -v` output |
| Screenshot 2 | Checkpoint 2 | `Hello World!` from the jar |
| Screenshot 3 | Checkpoint 3 | The two binary numbers and their sum |
| Screenshot 4 | Checkpoint 4 | Javadoc page for `Binary` |
| Screenshot 5 | Checkpoint 5 | The jar-with-dependencies printing the time and the sum |
| Screenshot 6 | Step 7 | The two failing tests and `BUILD FAILURE` |
| Written answer 1 | Step 7 | Why the two tests failed and why the fix works |
| Screenshot 7 | Checkpoint 6 | Surefire report, 12 tests, 0 failures |
| Screenshot 8 | Checkpoint 7 | Program output with your name and student ID, and the results of `or`, `and`, `multiply` |
| Screenshot 9 | Checkpoint 8 | Surefire report with your new tests |
| Screenshot 10 | Checkpoint 8 | Javadoc page with your new functions |
| Written answer 2 | Checkpoint 8 | How each new function works and what each test checks |
| GitHub link | Deliverables | Your project, without the `target` folder, with a `README.md` or `directory.md` that links your report and video |
| Video link | Deliverables | Video that meets every video requirement (camera on, your voice, live terminal, 5 minutes at most) |
| AI-use statement | Deliverables | At the end of the report |

### AI-use statement (hard requirement)
End your report with a short section titled **AI-use statement**. If you used no AI tools, write "No AI tools were used." Otherwise state:

1. **Which** AI tools you used (for example ChatGPT, Copilot or Gemini).
2. **What** you used them for (for example explaining an error message, writing a function, writing test cases, wording the report).
3. **What you checked or changed yourself** before submitting.

Being honest here does not cost marks. Leaving the statement out makes your whole submission incomplete. You are responsible for everything you submit, and your TA may ask you to explain any part of it (Checkpoint 9).

## Troubleshooting

| What you see | Likely cause and fix |
| --- | --- |
| `'mvn' is not recognized...` or `mvn: command not found` | Maven's `bin` folder is not on your Path, or you did not open a new terminal after changing it. Recheck Step 1. |
| `The JAVA_HOME environment variable is not defined correctly` | `JAVA_HOME` must point to the JDK folder itself (the one that contains `bin`), not to the `bin` folder. |
| `mvn -v` shows a Java version other than 25 | Another JDK is installed and `JAVA_HOME` points to it. Change `JAVA_HOME` to the JDK 25 folder and open a new terminal. |
| `error: release version 25 not supported` | Same cause as the row above: Maven is running on an older JDK. |
| `Source option 7 is no longer supported` | You created the project with an old template. Delete the BinaryCalculator folder and repeat Step 2 with the exact command shown. |
| `The goal you specified requires a project to execute but there is no POM in this directory` | You are not in the BinaryCalculator folder. Use `cd` to go to the folder that contains `pom.xml`. |
| `Unable to access jarfile target/...jar` | The last build failed, so there is no jar. Scroll up in the build output to find the first `[ERROR]` line. |
| Errors mentioning `Non-parseable POM` or `Malformed POM` | A tag in `pom.xml` is unclosed or a block was pasted in the wrong place. The message gives a line number. Compare with [reference/pom.xml](reference/pom.xml). |
| `cannot find symbol` ... `method assertTrue` (or another assertion name) in a test file | The test file imports only one assertion. Make its import line `import static org.junit.jupiter.api.Assertions.*;` |
| `package org.junit.jupiter.api does not exist` | The JUnit section of `pom.xml` was changed by accident. Compare the top of your file with [reference/pom.xml](reference/pom.xml). |
