# Claude.md – Project Guidelines

This file defines the design patterns, naming conventions, and architectural standards for this TypeScript project.  
All generated or modified code must follow these rules.

---

## 1. Code Style

- Follow **ESLint** and **Prettier** configuration standards.
- Use **2 spaces** for indentation.
- Maximum line length: **100 characters**.
- Use **Prettier** for formatting and **ESLint** for linting.
- Use **TypeScript strict mode** with all strict checks enabled.
- Prefer `const` over `let`, avoid `var` entirely.
- Use semicolons consistently.

---

## 2. Naming Conventions

- **Files/Modules**: `kebab-case` (e.g., `data-loader.ts`)
- **Classes**: `PascalCase` (e.g., `UserManager`)
- **Interfaces**: `PascalCase` with `I` prefix (e.g., `IUserRepository`) or without prefix (e.g., `UserRepository`)
- **Types**: `PascalCase` (e.g., `OrderStatus`)
- **Functions/Methods**: `camelCase` (e.g., `processOrder`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `MAX_RETRIES`)
- **Variables**: `camelCase`
- **Private methods/properties**: prefix with `#` or `private` keyword (e.g., `#cache` or `private cache`)
- **Enums**: `PascalCase` with descriptive names (e.g., `OrderStatus`)

---

## 3. Error Handling

- Always use specific error types, not generic `Error`.
- Create **custom error classes** when appropriate:
  ```typescript
  class DataProcessingError extends Error {
    constructor(message: string, public readonly cause?: Error) {
      super(message);
      this.name = "DataProcessingError";
    }
  }
  ```
- Use proper logging instead of console.log in production code.
- Prefer Result<T, E> pattern or proper error boundaries for error handling.
- Use try-catch blocks judiciously; prefer functional error handling when possible.
- Provide meaningful error messages with context and error codes.

## 4. Design & Architectural Patterns

- Favor composition over inheritance.
- Use Dependency Injection with containers (e.g., inversify, tsyringe).
- Separate concerns: business logic, data access, and presentation layers.
- Apply Repository Pattern for data access with proper interfaces.
- Use Factory Pattern or Builder Pattern for complex object creation.
- For async operations, use async/await and proper Promise handling.
- Implement SOLID principles consistently.
- Use Domain-Driven Design patterns for complex business logic.

## 5. Type Safety

- Use strict TypeScript configuration (strict: true).
- Prefer unknown over any; avoid any unless absolutely necessary.
- Use union types and discriminated unions for type safety.
- Implement proper generic constraints with extends.
- Use utility types (Partial<T>, Pick<T>, Omit<T>) appropriately.
- Define branded types for domain-specific values:
  ```
  type UserId = string & { readonly __brand: unique symbol };
  ```

## 6. Testing

- Use Jest or Vitest for testing.
- Follow AAA (Arrange, Act, Assert) pattern in tests.
- Aim for ≥80% test coverage.
- Use mocks and stubs for external dependencies.
- Write unit tests, integration tests, and e2e tests as appropriate.
- Use descriptive test names: should return user when valid id is provided.

## 7. Documentation

- Each public class, method, and function must have TSDoc comments:
  ```
  /**
  * Processes an order and returns the result.
  * @param order - The order to process
  * @param options - Processing options
  * @returns Promise that resolves to processed order
  * @throws {DataProcessingError} When order data is invalid
  */
  ```
- Use comprehensive type definitions as documentation.
- Provide a README.md with setup, usage instructions, and examples.
- Maintain API documentation using TypeDoc or similar tools.
- Use JSDoc tags consistently (@param, @returns, @throws, @example).

## 8. Import/Export Standards

- Use ES6 imports/exports exclusively.
- Group imports: external libraries, internal modules, relative imports.
- Use named exports over default exports for better refactoring support.
- Organize imports with tools like eslint-plugin-import.
- Use path mapping in tsconfig.json for clean import paths:
  ```
  import { UserService } from '@/services/user-service';
  ```

## 9. Async Programming

- Use async/await over raw Promises.
- Handle Promise rejections explicitly.
- Use Promise.all() for concurrent operations.
- Implement proper cancellation with AbortController.
- Avoid blocking the event loop with synchronous operations.
- Use proper typing for async functions: Promise<T>.

## 10. Performance Considerations

- Use lazy loading for large modules and components.
- Implement proper memoization where appropriate.
- Use readonly for immutable data structures.
- Prefer tree-shakable imports: import { debounce } from 'lodash/debounce'.
- Use proper bundle analysis tools to monitor package size.
- Implement efficient algorithms and data structures.
