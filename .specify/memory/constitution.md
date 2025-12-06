<!-- Sync Impact Report:
Version change: 0.2.0 → 0.2.1
Modified principles:
  - Added 'VI. Object-Oriented Design' under Code Quality and Standards.
Added sections:
  - None (new principle added to existing section)
Removed sections:
  - None
Templates requiring updates:
  - .specify/templates/plan-template.md ⚠ pending
  - .specify/templates/spec-template.md ⚠ pending
  - .specify/templates/tasks-template.md ⚠ pending
  - .specify/commands/sp.adr.toml ⚠ pending
  - .specify/commands/sp.analyze.toml ⚠ pending
  - .specify/commands/sp.checklist.toml ⚠ pending
  - .specify/commands/sp.clarify.toml ⚠ pending
  - .specify/commands/sp.constitution.toml ⚠ pending
  - .specify/commands/sp.git.commit_pr.toml ⚠ pending
  - .specify/commands/sp.implement.toml ⚠ pending
  - .specify/commands/sp.phr.toml ⚠ pending
  - .specify/commands/sp.plan.toml ⚠ pending
  - .specify/commands/sp.specify.toml ⚠ pending
  - .specify/commands/sp.tasks.toml ⚠ pending
Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Original adoption date unknown.
-->
# Calculator Constitution

## Core Principles

### I. Python Environment
Language: Python 3.x is mandatory. Library: The built-in math module must be imported to access efficient mathematical functions like square roots.

### II. Core Data Structure
The calculator must maintain state using Python variables to hold the calculation's progress.
Variable         Purpose                                       Example Value
current_value    The result of the last operation or the first number entered. 10.0
pending_operator The arithmetic operation waiting to be executed. '+'
new_entry        The number the user is currently typing.      '5'

### III. Fundamental Operations
Functions must handle the four basic arithmetic operations.
Function Name Description  Python Logic
add(a, b)     a + b        a + b
subtract(a, b) a - b        a - b
multiply(a, b) a × b        a * b
divide(a, b)   a ÷ b        a / b

### IV. Extended Functions
Functions must handle the exponent operations. These functions execute immediately upon button press.
Function Name Description Python Logic
square(x)     x^2         x ** 2 or x * x
square_root(x) √x          math.sqrt(x)

### V. Interface Mandate
The calculator can be implemented as a basic Command Line Interface (CLI) or a Graphical User Interface (GUI) using Python libraries (like Tkinter, PyQt, or a simple input loop).

### VI. Button-to-Function Mapping
The input keys must trigger the defined ALU functions and follow the state management rules:
User Input       Python Action
Digits (0-9, .)  Concatenate to the new_entry string.
AC               Reset all state variables (current_value, pending_operator, new_entry) to initial values.
+ , -, *, /      Trigger Rule 3.1 (Execute pending operation, update state).
x^2              Trigger Rule 3.2 (Immediate execution of square).
√x               Trigger Rule 3.2 (Immediate execution of square_root).
=                Trigger Rule 3.1 (Execute pending operation, but do not store a new pending_operator).

## Execution and Error Handling Rules

### Rule 3.1: Sequential Calculation
When a user presses an arithmetic operator (+, -, ×, /), the following sequence must occur:
1. Execute the stored pending_operator using current_value and new_entry.
2. Store the result back into current_value.
3. Update pending_operator with the newly pressed operator.
4. Clear new_entry.

### Rule 3.2: Immediate Function Execution
When the x^2 or √x button is pressed, the operation must apply immediately to the new_entry (or current_value if no new entry is present) and update the displayed value.

### Rule 3.3: Error Conditions
The code must check for and handle these specific mathematical errors, returning a standard error message (e.g., "ERROR"):
- Division by Zero: If the divide function is called and the denominator (b) is 0.
- Square Root of Negative: If the square_root function is called and the input (x) is less than 0.

## Code Quality and Standards

### I. PEP 8 Compliance
All Python code MUST adhere to PEP 8 style guide. Linting tools (e.g., `flake8`, `ruff`) MUST be used to enforce this.

### II. Type Hinting
All function signatures, class attributes, and complex variable assignments MUST include type hints for clarity, maintainability, and static analysis.

### III. Docstrings
All modules, classes, and functions MUST include comprehensive docstrings following the NumPy or Google style for documentation generation and clarity.

### IV. Error Handling
Errors MUST be handled gracefully. Specific error conditions should raise custom exceptions where appropriate to provide clear and actionable feedback. Generic `except Exception:` blocks are forbidden unless re-raising or logging with specific intent.

### V. Readability and Maintainability
Code MUST be written for maximum readability. This includes:
- Using descriptive variable and function names.
- Avoiding "magic numbers" by using constants.
- Breaking down complex logic into smaller, focused functions.
- Minimizing code duplication (DRY principle).

### VI. Object-Oriented Design
Where applicable, the project MUST leverage Object-Oriented Programming (OOP) principles. This includes:
- Encapsulation: Grouping related data and behavior into classes.
- Clear Interfaces: Defining well-structured public interfaces for classes.
- Appropriate Use: Employing inheritance and polymorphism judiciously to manage complexity and promote reusability.

## Governance
Constitution supersedes all other practices; Amendments require documentation, approval, migration plan. All PRs/reviews must verify compliance; Complexity must be justified; Use this constitution for runtime development guidance.

**Version**: 0.2.1 | **Ratified**: TODO(RATIFICATION_DATE): Original adoption date unknown. | **Last Amended**: 2025-12-06