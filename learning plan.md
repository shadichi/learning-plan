# Learning Plan - Software Architecture Foundations

Shadi Moradian - 2/2026

## 1.Solid Principles

### 1.1 Single responsibility principle

This principle states that "A class should have only one reason to change" which means every class should have a single responsibility or single job or single purpose. In other words, a class should have only one job or purpose within the software system.

Wrong Flutter Example:

```dart
class LoginViewModel {
  void login() {}
  void saveToken() {}
  void showErrorDialog() {}
}
```

Better Flutter Example:

```dart
class AuthService {
  void login() {}
}

class TokenStorage {
  void saveToken() {}
}

class DialogService {
  void showError() {}
}
```

### 1.2 Open closed principle

This principle states that "Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification" which means you should be able to extend a class behavior, without modifying it.

Wrong Flutter Example:

```dart
if (type == 'google') {}
else if (type == 'email') {}
```

Better Flutter Example:

```dart
abstract class AuthProvider {
  Future<void> login();
}

class GoogleAuth implements AuthProvider {}
class EmailAuth implements AuthProvider {}

```

### 1.3 Liskuv substitution principle

This principle ensures that any class that is the child of a parent class should be usable in place of its parent without any unexpected behaviour.

Wrong Flutter Example:

```dart
class Bird {
  void fly() {}
}

class Penguin extends Bird {
  @override
  void fly() {
    throw Exception('Penguin can’t fly');
  }
}
```

Better Flutter Example:

```dart
abstract class Bird {}

abstract class Flyable {
  void fly();
}

class Sparrow extends Bird implements Flyable {}
class Penguin extends Bird {}

```

### 1.4 Interface segregation principle

This principle applies to Interfaces instead of classes in SOLID and it is similar to the single responsibility principle. It states that "do not force any client to implement an interface which is irrelevant to them".
give each class smaller promises.
Wrong Flutter Example:

```dart
abstract class UserService {
  void login();
  void logout();
  void uploadAvatar();
}
```

Better Flutter Example:

```dart

abstract class AuthService {
  void login();
  void logout();
}

abstract class ProfileService {
  void uploadAvatar();
}

```

### 1.5 Dependency inversion principle

The Dependency Inversion Principle is a principle in object-oriented design that states that "High-level modules should not depend on low-level modules. Both should depend on abstractions". Additionally, abstractions should not depend on details. Details should depend on abstractions.
Wrong Flutter Example:

```dart
class LoginViewModel {
  final ApiAuthService apiAuthService = ApiAuthService();

  void login() {
    apiAuthService.login();
  }
}

```

Better Flutter Example:

```dart
abstract class AuthService {
  void login();
}
class ApiAuthService implements AuthService {
  @override
  void login() {
    print("login with api");
  }
}
class LoginViewModel {
  final AuthService authService;

  LoginViewModel(this.authService);

  void login() {
    authService.login();
  }
}

```

---

## 2. Design Patterns

### 2.1 What is a Design pattern?

Design Pattern is a reusable, general solution to a common problem in software design.

It is not finished code, but a proven template or blueprint that helps developers structure their code in a clean, maintainable, and scalable way.

**Example:**

Singleton → Ensures only one instance of a class exists

Factory → Handles object creation

Observer → Notifies objects about state changes

### 2.2 Strategy Design Pattern

The key feature of the Strategy pattern is that:

It focuses on changing behavior at runtime.

---

## 3. Design Systems

### 3.1 What is Design Systems?

A Design System is a collection of principles, guidelines, and tools that help teams create a consistent and unified user experience across software products. The main goal of a design system is to ensure consistency and efficiency in user interfaces (UI) and user experiences (UX) across different platforms and products.

A typical Design System includes:

Design Tokens: These are the basic design elements such as colors, typography, spacing, shadows, etc., used consistently across the product.

Components: Reusable UI elements like buttons, input fields, cards, checkboxes, etc., that are used consistently throughout the app or website.

Design Guidelines: Instructions on how to use design elements, including UI/UX best practices and interaction guidelines.

Libraries: Pre-built collections of design components and patterns that can be reused across various projects.

Interaction Guidelines: These define how users should interact with elements, such as when buttons should change colors or when animations should trigger.

### 3.2 Material 3

Material Design 3, also known as Material You, is the next iteration of Material Design, introduced in 2021. It focuses on providing more customization and dynamic design options for developers and users.

Key Features of Material Design 3:

Dynamic Theming: Material 3 allows users to customize colors dynamically based on their wallpaper or preferences. This means designs can change based on the user’s environment, offering a personalized design experience.

New Components: Material 3 introduces more flexible and customizable components, making them easier to use and adapt for different design needs.

Fonts: Material 3 extends support for Google Fonts, giving developers a wider range of typography options for customization.

Improved Dark/Light Mode: Material 3 offers enhanced dark and light mode experiences with better lighting effects, shadows, and animations to make the UI more responsive and attractive in different lighting conditions.

New Animations and Interactions: Material 3 places a stronger emphasis on advanced animations and interactive elements, providing a smoother and more engaging user experience.

---
