# Coding and Naming Conventions

This section outlines the coding and naming conventions for our Kotlin project, following Google's official style guidelines. These conventions ensure readability, consistency, and maintainability of the codebase.

## 1. **File Naming**

- **Classes, Interfaces, and Objects**: 
  - Use **PascalCase** (also known as UpperCamelCase) for naming classes, interfaces, and objects.
  - Examples: `MainActivity.kt`, `UserRepository.kt`, `LoginViewModel.kt`

- **Functions and Methods**: 
  - Use **camelCase** for function names.
  - Examples: `getUserData()`, `onClickButton()`, `fetchUserProfile()`

- **Composables**: 
  - Composable function names should also use **PascalCase**, reflecting their component-like nature in Jetpack Compose.
  - Examples: `MyButton()`, `UserProfileCard()`

## 2. **Class and Interface Naming**

- **Classes and Interfaces**:
  - Names should be nouns and written in **PascalCase**.
  - Interface names typically should not include the `I` prefix (e.g., `Repository`, not `IRepository`).
  - Examples: `UserRepository`, `LoginViewModel`, `MainActivity`

- **ViewModel Classes**:
  - When naming `ViewModel` classes, append `ViewModel` to the logical part of the name.
  - Example: `LoginViewModel`, `UserProfileViewModel`

## 3. **Variable and Property Naming**

- **Variables and Properties**:
  - Use **camelCase** for variable names.
  - Variable names should be descriptive and concise.
  - Examples: `userName`, `isLoggedIn`, `userProfile`

- **Constants**:
  - Use **UPPER_SNAKE_CASE** for constant values.
  - Example: `MAX_USER_COUNT`, `API_URL`

## 4. **Function Naming**

- **General Functions**:
  - Functions should use **camelCase**.
  - Names should be descriptive, with the verb first (since functions perform actions).
  - Example: `fetchUserData()`, `saveUserProfile()`

- **Composable Functions**:
  - Use **PascalCase** for composable functions since they represent UI components.
  - Example: `MyButton()`, `UserCard()`

## 5. **Package Naming**

- **Packages**:
  - All package names should be written in **lowercase** without underscores.
  - Use meaningful names to describe the package content.
  - Example: `com.example.myapp.ui`, `com.example.myapp.data.repository`

## 6. **Indentation and Spacing**

- **Indentation**:
  - Use **4 spaces** per indentation level. Avoid using tabs.

- **Line Length**:
  - Limit lines to **100 characters** whenever possible. For longer lines, wrap and align them with appropriate indentation.

## 7. **Braces and Formatting**

- **Braces**:
  - Braces should open on the same line as the function declaration or control structure (K&R style).
  - Example:
    ```kotlin
    if (user != null) {
        println(user.name)
    } else {
        println("User is null")
    }
    ```

- **Function Declarations**:
  - Leave a single space between the function name and the opening parenthesis, and do not add unnecessary spaces inside the parentheses.
  - Example:
    ```kotlin
    fun getUserProfile(id: String): User {
        // ...
    }
    ```

## 8. **Annotations**

- **Annotations**:
  - Place annotations on the **same line** as the declaration if it fits, or place them on the line above if necessary.
  - Example:
    ```kotlin
    @Composable
    fun Greeting(name: String) {
        Text(text = "Hello $name")
    }
    ```

## 9. **Kotlin-Specific Conventions**

- **Nullability**:
  - Prefer non-nullable types (`String`, `Int`, etc.) whenever possible. Use nullable types (`String?`) only when absolutely necessary.

- **Elvis Operator**:
  - Use the `?:` operator to provide default values for nullable expressions.
  - Example:
    ```kotlin
    val name = user.name ?: "Unknown"
    ```

- **Smart Casts**:
  - Take advantage of Kotlin's smart casting to avoid unnecessary type checks.
  - Example:
    ```kotlin
    if (user is Admin) {
        // Smart cast automatically to Admin
        user.grantPermissions()
    }
    ```

## 10. **Jetpack Compose Best Practices**

- **State Management**:
  - Always strive to keep state hoisted, making composables stateless whenever possible.
  - Example:
    ```kotlin
    @Composable
    fun UserCard(user: User, onClick: () -> Unit) {
        // UI logic
    }
    ```

- **Recomposition**:
  - Ensure that composable functions are optimized for recomposition by avoiding unnecessary recompositions.
  - Use `remember` and `derivedStateOf` wisely to cache expensive computations.

---

By following these conventions, we maintain consistency and clarity throughout the codebase, making it easier for current and future developers to understand, collaborate, and maintain the project.
