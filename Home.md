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
pp

## Implementation


## Testing


## Demo Link

