# Project Conventions - Kotlin & Jetpack Compose

This document outlines the conventions to follow in order to maintain clean, readable, and consistent code for the Kotlin project using Jetpack Compose.

## 1. Naming Convention

### Classes & Interfaces
- **Classes**: Use PascalCase notation. Names should be descriptive, e.g., `MainActivity`, `UserRepository`.
- **Interfaces**: Prefix interfaces with "I" if necessary to differentiate from classes (optional based on project), but generally interfaces are named like classes without a prefix, e.g., `ToDosRepository`.

### Variables & Properties
- **Local Variables**: Use camelCase, e.g., `isLoading`, `userName`.
- **Object Properties**: Use camelCase, and make the names descriptive, e.g., `currentUser`, `isVisible`.

### Constants
- Constants should be in uppercase letters with underscores, e.g., `MAX_CONNECTIONS`, `TIMEOUT_DURATION`.

### Functions
- Use camelCase for function names, starting with a verb, e.g., `fetchData()`, `onCreateView()`.

## 2. Code Convention

### Indentation
- Use 4 spaces for indentation. Do not use tabs.

### Line Length
- Limit the length of a line to 100 characters.

### Imports
- Avoid wildcard imports (`import *`). Import only what is necessary.

### Parentheses and Braces
- Always use braces, even for single-line blocks:
  ```kotlin
  if (condition) {
      doSomething()
  }
  ```

### Conditional Expressions
- Use `when` expressions instead of multiple `if-else` conditions when appropriate.

## 3. Style Convention

### Declaration Order
- Follow this order of declaration in a Kotlin class or file:
  1. Constant properties
  2. Instance properties
  3. Lifecycle methods (in activities or fragments)
  4. Public methods
  5. Private methods

### Explicit Types
- Always declare return types for public functions.
- For local variables, let the compiler infer types if the type is obvious from the context.

### Lambdas
- If a lambda function is the last parameter of a function, place it outside of the parentheses.
  ```kotlin
  button.setOnClickListener {
      doSomething()
  }
  ```

## 4. Commenting & Documentation

### KDoc
- Use KDoc to document classes, methods, and public properties. Comments should be clear and concise:
  ```kotlin
  /**
   * Fetches a list of ToDos from the API.
   *
   * @return A list of ToDo items.
   */
  fun fetchToDos(): List<ToDo> {
      // ...
  }
  ```

### Inline Comments
- Add inline comments only when necessary to explain complex or non-trivial logic.

### TODOs
- Use `// TODO:` to indicate incomplete features or areas for improvement.

## 5. Kotlin Best Practices

### Null Safety
- Use Kotlin's null safety system wisely. Avoid nullable types when possible.

### Data Classes
- Use `data class` to represent objects that contain only data, such as models or DTOs.

### Collections
- Prefer functional methods like `map`, `filter`, `fold` over explicit loops, unless performance considerations require otherwise.

### Asynchronous Execution
- Use `suspend` and coroutines for asynchronous operations instead of callbacks.

## 6. Jetpack Compose Best Practices

### Composability
- Break complex UIs into small, reusable composable components.
  ```kotlin
  @Composable
  fun Greeting(name: String) {
      Text("Hello, $name!")
  }
  ```

### Stable References
- Use immutable data models to avoid issues related to recomposition.

### State Management
- Use `remember` and `mutableStateOf` to manage state within components, while adhering to the MVVM architecture for larger-scale state management.
  ```kotlin
  val isChecked = remember { mutableStateOf(false) }
  ```

### Performance
- Minimize recomposition by using `remember` whenever possible to store computed values.

### Preview
- Use `@Preview` annotations to quickly test UI components without running the entire app.
  ```kotlin
  @Preview
  @Composable
  fun PreviewGreeting() {
      Greeting(name = "Compose")
  }
  ```

## Conclusion
These conventions are established to ensure high-quality, maintainable, and understandable code for the entire team. Following these rules will also facilitate code review and make it easier for new developers to join the project.