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

**Single Responsibility Principle - a class should have one reason to change**
> This principle is reflected in the GameBoard class and its methods. The only responsibility of this class is to manage the display of questions and categories.

**Open/Closed Principle - Classes should be open for extension but closed for modification** 
> This principle can be observed in the design by the use of an interface; GameLoader. We can add XMLLoader, JSONLoader, and CSVLoader without modifying the main code.

**Liskov Substitution Principle - Subclasses should be usable wherever their parent class is expected**
> There are no inheritance relationships, but this principle is not violated.

**Interface Segregation Principle - Do not force a class to implement methods it does not need**
> This principle is achieved by having two seperate interfaces; Loader and Factory Loader. Classes implement only the methods they need from these interfaces, respectfully.
 
**Dependency Inversion Principle - High-level modules should depend on abstractions, not concrete implementations**
> This can be observed in the Logger-Subscriber relationship. The concrete class Logger depends on the abstract interface Subscriber for its abstract method. Furthermore, Subscriber does not depend on any other classes. 

### Design Pattern Justification:
**Observer**
> The observer design pattern was used to provide automatic updates to all Subscribers(abstract observer) via Logs(concrete observer). The concrete subject (Game) is providing these updates if any change in state arises. This promotes loose coupling and increased cohesion. 

**Strategy**
> The strategy design pattern supports OCP, improves maintainability, and makes behavior easy to swap at runtime. This interchanges how input is performed, depending on which file is chosen without altering the main code. This can be seen in the GameLoader, CSVLoader, JSONLoader, and XMLLoader classes. GameLoader is the interface that the other loaders implement. 

**Factory**
> The factory design pattern hides complex creational logic, supports easy extension, and lets the class decide which loader to create and use at runtime. It was used to create several concrete objects (XMLLoader, JSONLoader, CSVLoader) from their respective LoaderFactories. It lets a class defer instantiation to its subclasses.

**Builder**
> The builder pattern was used to handle event creation in order to avoid bloated constructors with null values. These event objects are created in a controlled, flexible, and step by step manner that avoids numerous constructors with long parameter fields. This greatly simplifies object creation.

**Singleton**
> The singleton design pattern can be seen in the Game and Logger classes. This is done to ensure that only one static instance of the Game or Logger exists in the entire program and provides a global point of access to that instance. The instance is also only created when needed. This prevents accidental creation, conflicting copies, and inconsistent state.


## Implementation
### Setup Instructions:
**Clone this repository:**

`git clone https://github.com/OOPS-21/Jeopardy-Project21.git`

`cd Jeopardy-Project21`

`code .`

**Run this project:**

First, click on any class in Jeopardy-Project21\game_system\src\main\java\jeopardy_game

Then, click on the run button on the top right of the tab 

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