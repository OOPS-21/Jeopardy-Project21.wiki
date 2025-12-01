# Jeopardy-Project21 wiki
## Intro
### Team:
😎Jivan Kheerai - 816042645

😇Liann Maicoo - 816038970

🤩Kendell Ferguson - 816026665

### Project Scope: 
* The Multi-Player Jeopardy Game application aims to model a simplified version of the Jeopardy game using Java. The system facilitates local, turn-based gameplay for up to four players on a single device. It focuses on core Jeopardy mechanics such as category selection, question answering and scoring.


* In-Scope Features:
> 1. Loading game data from external files (CSV, JSON or XML).
> 2. Supporting 1-4 players playing on the same device.
> 3. Turn-based gameplay where each player chooses a category and question value.
> 4. Presenting a question, accepting player responses, validating correctness and updating scores.
> 5. Preventing reuse of answered questions by marking used questions as unavailable.
> 6. Game termination when all questions have been answered or the user chooses to quit.
> 7. Generating a summary report in TXT format, showing final scores and a full turn-by-turn log
> 8. Generating a game event log in CSV format, including when game starts and files are loaded in.

* Out-of-Scope Features:
> 1. Online or networked multiplayer gameplay (only local same-device play is supported).
> 2. AI opponents or automated computer players (all players are human).
> 3. Saving and loading in-progress games (no persistent game state).
> 4. Exporting summary reports to formats other than TXT.

* Constraints:
> 1. The system runs as a console-based Java application (no GUI).
> 2. The application depends on the structure and correctness of the input files (CSV/JSON/XML) provided.
> 3. Players must share a single keyboard/input device.
> 4. Gameplay is strictly sequential (only one active turn at a time).
> 5. The game uses a round-robin turn order, unlike real Jeopardy where the first to buzz in gets to answer and control the board.
> 6. All questions must be multiple-choice, which simplifies evaluation and input handling.
> 7. File loading and report generation rely on the local file system.

* Assumptions: 
> 1. Users understand the basic rules of Jeopardy before playing.
> 2. The device running the game has sufficient resources to load all game data.
> 3. All participating players are physically present and able to take turns entering input.
> 4. Input files are properly formatted and accessible at runtime.

## Design (SOLID + patterns)
### SOLID Application:

**Single Responsibility Principle**
> Each class in the system is designed to have a clear and single responsibility.
> For example, the Logger class as it is only responsible for storing and writing game events to a CSV file. It does not handle gameplay, input or reporting.
> Similarly, the InputHandler class handles all user input, such as selecting files, categories, questions, and answers, but does not interact with scoring or game logic.

**Open/Closed Principle** 
> The system is designed to allow new functionality to be added without modifying existing code.
> This principle can be observed in the system by the use of the GameLoaderFactory and GameLoader interfaces. New factories and loaders for different formats can be added without modifying the main code.

**Liskov Substitution Principle**
> Subclasses and implementations can be used interchangeably with their parent interface.
> For instance, any GameLoader implementation (CSV, JSON or XML) can be used wherever a GameLoader is expected by the client code.
> The same applies to the GameLoaderFactory implementations. This allows the Client to simply call factory.createLoader().load(filename) without special handling for each file format.

**Interface Segregation Principle**
> Interfaces are kept minimal so classes only implement methods relevant to their role.
> An example of this principle being achieved is in the Subscriber interface. It only contains a single update() method so subclasses, such as Logger, can implement it to receive game events without being forced to implement additional unrelated methods.
 
**Dependency Inversion Principle**
> High-level modules rely on abstractions, not concrete implementations, to reduce coupling.
> This can be observed in the Game-GameLoaderFactory relationship. Client depends on the GameLoaderFactory interface rather than specific factory implementations such as CSVLoaderFactory or JSONLoaderFactory.
> In loadGame(), Game calls loaderFactory.createLoader() to obtain a GameLoader, which it then uses to load data. This allows new loader types or file formats to be introduced without modifying the Game class itself.


### Design Pattern Justification:
**Observer**
> The Observer pattern is used to notify all subscribers when game events occur. Game acts as the concrete subject, and Subscriber is the abstract observer. Logger is a concrete observer that receives updates via update(Event event) whenever Game changes state. This implementation decouples event handling from the core game logic, improving maintainability and allowing additional subscribers (such as user displays) to be added without modifying Game.

**Strategy**
> The Strategy pattern abstracts the game-loading behavior. The GameLoader interface defines the strategy, while the concrete implementations CSVLoader, JSONLoader and XMLLoader provide specific loading behaviors. The GameLoaderFactory selects the appropriate loader at runtime. This supports the Open/Closed Principle by allowing new file formats to be added without changing existing code, and it improves flexibility and maintainability.

**Abstract Factory**
> The Factory pattern centralises the creation of loader objects. Each loader factory (CSVLoaderFactory, JSONLoaderFactory, XMLLoaderFactory) implements GameLoaderFactory to produce the corresponding GameLoader. This hides complex instantiation logic from the client and allows easy extension for new file types, promoting clean separation between object creation and usage.

**Builder**
> The Builder pattern is used in the Event class to construct event objects step by step. Using Event.Builder, optional fields can be set without requiring multiple overloaded constructors. This simplifies object creation, avoids bloated constructors and makes event construction more readable and maintainable.

**Singleton**
> The Singleton pattern ensures that Logger and Game have only one instance throughout the program. Each class provides a static getInstance() method and a private constructor. This centralises access to these objects, prevents inconsistent state and simplifies global coordination (such as logging events or managing the game board).

## Class Diagram
<img width="1041" height="1680" alt="image" src="https://github.com/user-attachments/assets/e4a024d0-0b43-4006-b0e0-11560eb76284" />

## Implementation
### Setup Instructions:
**1. Clone the repository in VS Code:**

```bash
git clone https://github.com/OOPS-21/Jeopardy-Project21.git
cd Jeopardy-Project21
code .
```

**2. Run this project:**

*Option 1 - Using VS Code Run Button:*

1. Open any class in `Jeopardy-Project21\game_system\src\main\java\jeopardy_game`
2. Click the Run button in the top-right corner of the editor tab to start the program.

*Option 2 - Using Maven in the terminal:*
```bash
cd game_system
mvn compile exec:java "-Dexec.mainClass=jeopardy_game.Client"
```

### File Format Details:

The program requires a CSV file named `sample_game_CSV.csv` with the following columns:
- `Category` (string): Categories available 
- `Value` (integer): Points awarded
- `Question` (string): Question content
- `OptionA` (string): First Option
- `OptionB` (string): Second Option
- `OptionC` (string): Third Option
- `OptionD` (string): Fourth Option
- `CorrectAnswer` (string): Correct Choice

The program requires a JSON file named `sample_game_JSON.json` with the following fields:
- `Category` (string): Categories available 
- `Value` (integer): Points awarded
- `Question` (string): Question content
- `Options` (object): Multiple-choice options, with keys `A`, `B`, `C`, and `D` representing each choice
- `CorrectAnswer` (string): The key of the correct option (`A`, `B`, `C`, or `D`)

The program requires a XML file named `sample_game_XML.xml` that contains multiple `QuestionItem` elements and the following fields:
- `Category` (string): The topic or category of the question
- `Value` (integer): The point value of the question
- `QuestionText` (string): The text of the question 
- `Options` (object): The multiple-choice options, with four child elements:
     - `OptionA` (string): First Option
     - `OptionB` (string): Second Option
     - `OptionC` (string): Third Option
     - `OptionD` (string): Fourth Option
- `CorrectAnswer` (string): The key of the correct option (`A`, `B`, `C`, or `D`)

## Test Summary
The test suite validates the core functionality of the Jeopardy game. It includes:
- ParsingTest: Confirms that game data (questions, categories) is correctly loaded from each file format.
- GamePlayTest: Ensures singleton behavior, player management, current player tracking and that questions cannot be reused once answered.
- ScoringTest: Checks that players’ scores are updated correctly for correct and incorrect answers.
- ReportingTest: Verifies that the game report is generated correctly, includes player scores and reflects gameplay events.
- LoggingTest: Confirms that the Logger class is a singleton and records events accurately during gameplay.
- Additional Tests (CategoryTest, QuestionTest, GameBoardTest): Validate basic data structures and methods for handling categories, questions and the game board.

> To run tests in the terminal, enter:
```bash
cd game_system
mvn test
```

> All tests were run using JUnit5 and verified expected behavior.
<img width="772" height="240" alt="image" src="https://github.com/user-attachments/assets/1e272086-03cd-4a4e-baa6-e84ac606864a" />

## Demo Link
https://drive.google.com/file/d/1XrgGp7W8Tqdqdu2PUvd_B5RbKDz-f8d6/view?usp=sharing

## Reflection Video
https://github.com/user-attachments/assets/c4e54be8-afd0-4fe1-8069-4d9e19e9b3a4

## AI Usage
https://docs.google.com/document/d/1LT90m5wNtIQdSCSxNHXfAP-F_9PVCP6JsLSMGLwckjI/edit?usp=sharing