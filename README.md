# Calculator – Software Design Patterns Project

A desktop calculator in **Java (Swing)**, built for the Software Design Patterns course to show how classic design patterns work together in one small app.

## Design patterns used
| Pattern | Where | What it does |
|---|---|---|
| **Singleton** | `Calculator` | Only one calculator window exists |
| **Factory** | `CalculatorFactory` | Creates the right operation object from a symbol (`+ - × ÷`) |
| **Composite** | `Expression`, `Number`, `CompositeOperation` | Treats single numbers and whole expressions the same way |
| **Chain of Responsibility** | `OperationHandler`, `MulDivHandler`, `AddSubHandler` | Evaluates × and ÷ before + and −, so operator precedence is correct |
| **Memento** | `CalculatorMemento` | Saves the calculator state so the user can undo |
| **Facade** | `CalculatorFacade` | One simple entry point for saving state and undo |

## Tech stack
**Java** · **Swing** · NetBeans (Ant build)

## Run
Open the project in NetBeans and run `App.java`, or build with Ant:
```bash
ant run
```
