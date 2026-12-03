<div align="center">

<sub>Zarate Kurt Russel Prelim_Lab 02 · Prelim Activity 02</sub>

# BioSafe Vaccine Monitor

A medical storage monitoring system built for **Advanced Object-Oriented Programming and Robustness**.

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-1F2937?style=for-the-badge)

**Kurt Russel B. Zarate** · BSIT 3.2

[Overview](#overview) · [Objectives](#objectives) · [OOP](#object-oriented-programming) · [Exception Handling](#exception-handling) · [Logic Flow](#system-logic-flow) · [Structure](#project-structure) · [How to Run](#how-to-run)

</div>

## Overview

This project bridges the gap between conceptual OOP design and practical system implementation by simulating a real-world **medical storage monitoring system**.

It takes the application from simple console input handling to full systems design, using the four pillars of Object-Oriented Programming together with structured exception handling:

**Inheritance** · **Encapsulation** · **Polymorphism** · **Abstraction** · **Exception Handling**

## Objectives

- **Build** an OOP-based architecture for medical storage monitoring
- **Create** a class hierarchy using inheritance (`MedicalStorage` → `UltraColdFreezer` / `StandardFridge`)
- **Enforce** encapsulation using private fields and validated public properties
- **Apply** polymorphism for unique temperature thresholds and alarm behavior
- **Use** an interface (`IAlertable`) for mandatory alarm functionality
- **Handle** exceptions such as invalid operations, including open-door events exceeding 30 seconds
- **Produce** real-time diagnostic output indicating system health and alarm status

## Object-Oriented Programming

### Class Hierarchy

```mermaid
classDiagram
    class IAlertable {
        <<interface>>
        +TriggerAlarm()
    }
    class MedicalStorage {
        +StorageID
        +CurrentTemp
        +CheckTemperature()
    }
    class UltraColdFreezer {
        +CheckTemperature()
    }
    class StandardFridge {
        +CheckTemperature()
    }
    MedicalStorage <|-- UltraColdFreezer
    MedicalStorage <|-- StandardFridge
    IAlertable <|.. UltraColdFreezer
    IAlertable <|.. StandardFridge
```

### Four Pillars in Practice

| Pillar | Implementation |
| :-- | :-- |
| **Encapsulation** | • All class fields are `private`<br>• Public properties validate temperature input<br>• `StorageID` protects against `null` or empty identifiers |
| **Inheritance** | • `MedicalStorage` serves as the base class<br>• `UltraColdFreezer` and `StandardFridge` inherit and extend its behavior<br>• Constructors use the `base()` syntax to pass shared data |
| **Polymorphism** | • The base class provides a `virtual CheckTemperature()` method<br>• Each subclass overrides it with its own temperature threshold logic |
| **Abstraction** | • The `IAlertable` interface defines the required `TriggerAlarm()` method<br>• Any alert-capable storage unit must implement this behavior |

## Exception Handling

The system uses C# exception tools to ensure robustness.

| Exception | Raised when |
| :-- | :-- |
| `InvalidOperationException` | The door remains open longer than 30 seconds |
| `ArgumentException` | A temperature or ID input is invalid |

**Try / Catch / Finally**

- The main execution flow is wrapped in a full error-protection block
- The `finally` section prints `"System Shutdown"` to ensure consistent termination

## System Logic Flow

1. User or automated input sets the `StorageID` and `CurrentTemp`
2. The system identifies the storage type (`UltraColdFreezer` or `StandardFridge`)
3. The overridden `CheckTemperature()` method validates the temperature
4. If the temperature exceeds safe limits, `TriggerAlarm()` executes
5. If the door remains open for too long, an exception is raised and logged
6. The system logs all operations and safely concludes execution

```mermaid
flowchart TD
    A([Start]) --> B[/"Set StorageID and CurrentTemp"/]
    B --> C{"Valid ID and temperature?"}
    C -- No --> X["Raise ArgumentException"]
    C -- Yes --> D{"Storage type"}
    D -- "UltraColdFreezer" --> E["Overridden CheckTemperature()<br/>ultra-low threshold"]
    D -- "StandardFridge" --> F["Overridden CheckTemperature()<br/>standard threshold"]
    E --> G{"Temperature exceeds<br/>safe limits?"}
    F --> G
    G -- Yes --> H["TriggerAlarm()"]
    G -- No --> I{"Door open longer<br/>than 30 seconds?"}
    H --> I
    I -- Yes --> Y["Raise InvalidOperationException"]
    I -- No --> J["Log operations"]
    X --> R["catch: log the exception"]
    Y --> R
    R --> K["finally: print 'System Shutdown'"]
    J --> K
    K --> L([End])

    classDef err fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef warn fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef done fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class X,Y,R err
    class H warn
    class K done
```

## Project Structure

```text
Zarate_BioSafeVaccineMonitor
├── Program.cs                # Main execution and global error handling
├── Models
│   ├── MedicalStorage.cs     # Base class with shared logic
│   ├── UltraColdFreezer.cs   # Subclass with unique low-temp threshold
│   └── StandardFridge.cs     # Subclass with standard-temp threshold
└── Interfaces
    └── IAlertable.cs         # Defines mandatory TriggerAlarm() method
```

## How to Run

1. Open `Zarate_BioSafeVaccineMonitor.slnx` in **Visual Studio**.
2. Build the solution with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd>.
3. Run the program with <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

> [!TIP]
> <kbd>Ctrl</kbd> + <kbd>F5</kbd> runs without debugging, which keeps the console window open so you can read the diagnostic output and the final `System Shutdown` message.

## Learning Outcomes

- Practical application of **Encapsulation**, **Inheritance**, **Polymorphism**, and **Abstraction**
- Real-world modeling of medical safety systems
- Robust exception handling using structured `try`-`catch`-`finally`
- Clean architecture emphasizing modular design
- Effective use of interfaces to enforce system behavior contracts