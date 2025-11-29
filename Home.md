# Jeopardy-Project21 wiki
## Intro
### Team:
Jivan Kheerai - 816042645

Liann Maicoo - 816038970

Kendell Ferguson - 816026665

### Project Scope: 
* This project aims to achieve the design, development, testing, and documentation of a Multi-Player Jeopardy Game application in Java.
  This project also aims to practically develop the team's Object-Oriented Programming abilities.

* This project will produce a Jeopardy game with up to four players competing in turn-based gameplay. 

* Features that will be implemented are:
> 1. Loading game data from CSV, JSON, or XML file.
> 2. Supporting 1–4 players playing on one device.
> 3. Players taking turns choosing a category and question value.
> 4. Presenting a question, accept answer, evaluate correctness, and update score.
> 5. Preventing reuse of answered questions and end when all are answered or the game is quit.
> 6. Generating a summary report (PDF, TXT, or DOCX) showing final scores and a full turn-by-turn rundown

* Features that will NOT be implemented are:
> 1. Online or networked multiplayer gameplay (only local same-device play is supported).
> 2. AI opponents or automated computer players (all players must be human).
> 3. Saving and loading in-progress games (no persistent game state).

* Some constrains include:
> 1. Limited time due to deadline and other projects.
> 2. No budget/expendature was allocated/spent.
> 3. Technology limited to the team's personal computers.

* Some assumptions include: 
> 1. Users understand basic Jeopardy-style rules before playing.
> 2. The device running the game has sufficient resources to load all game data.
> 3. All players are physically present and sharing the same device.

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
> First, open any class in Jeopardy-Project21\game_system\src\main\java\jeopardy_game
> Then, click the Run button in the top-right corner of the editor tab to start the program.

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

## Testing

## Class Diagram
<img width="1101" height="1244" alt="image" src="https://github.com/user-attachments/assets/b0360969-edc4-4afd-b1cd-195de6d18792" />


## AI Usage
https://docs.google.com/document/d/1LT90m5wNtIQdSCSxNHXfAP-F_9PVCP6JsLSMGLwckjI/edit?usp=sharing

## Demo Link
https://drive.google.com/file/d/1XrgGp7W8Tqdqdu2PUvd_B5RbKDz-f8d6/view?usp=sharing

## Reflection Video
https://github.com/user-attachments/assets/c4e54be8-afd0-4fe1-8069-4d9e19e9b3a4