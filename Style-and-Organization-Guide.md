This document outlines the coding style guidelines for the URG project. Following these guidelines ensures consistency across the codebase and makes it easier for team members to collaborate.

## Component Organization

Relative to `core/src/main/java`, you will find the following components for URG:

1. **Boss Elements**
   - Located in `io/wasabi/urg/elements/boss/`
   - Contains classes related to boss entities, behaviours, and mechanics.

2. **Card Elements**
   - Located in `io/wasabi/urg/elements/card/`
   - Contains card definitions, effects, and card-related logic.

3. **Charm Elements**
   - Located in `io/wasabi/urg/elements/charm/`
   - Contains charm definitions and their associated behaviour.

4. **Game Elements**
   - Located in `io/wasabi/urg/elements/game/`
   - Contains shared game logic, managers, and core gameplay systems.

5. **Screens**
   - Located in `io/wasabi/urg/screens/`
   - Contains LibGDX `Screen` implementations responsible for the different game states and user interfaces.

---

## Naming Conventions

This project follows standard Java naming conventions to improve readability and maintain consistency across the codebase.

1. **Classes**
   - Use **PascalCase** for all class names.
   - Class names should describe the purpose of the class using nouns or noun phrases.
   - Class names for components should be suffixed by the type of component
   - Examples:

```java
public class SnakeEyesCard {
}

public class BouncyCharm {
}

public class GoldenKnightBoss {
}
```

2. **Variables and Methods**
   - Use **camelCase** for variables, methods, and parameters.
   - Names should be descriptive and clearly communicate their purpose.
   - Example:

```java
int quota;
double chipsWon;
float ballSpeed;

void updateBallPosition() {
}
```

3. **Constants**
   - Use **UPPER_SNAKE_CASE** for constant values.
   - Constants should represent fixed values that do not change during runtime.
   - Example:

```java
public static final int MIN_CHIP_BET = 1;
```

4. **Packages**
   - Use lowercase names for packages.
   - Package names should describe the grouping or purpose of the contained classes.
   - Example:

```text
io.wasabi.urg.elements.card
```

### Our branch naming conventions

Start with the category prefix, then your GitHub username, then a short description separated by hyphens: `<prefix>/<username>/<short-description>`.

- `feat/`: new features or functionality
- `fix/`: bug fixes
- `refactor/`: improving code structure without changing behaviour
- `test/`: writing or improving automated tests
- `docs/`: documentation updates
- `chore/`: maintenance and tooling

Example: `feat/SimonB-Engineer/infinite-quota`

Commit messages should also include the relevant prefix with a short description (`prefix: short-description`).

Example: `feat: created the base layout for the tutorial menu`

---

## Comments and Documentation

- Write self-documenting code when possible
- Use Javadoc for public APIs and complex functions
- Keep comments focused and up-to-date
- Ensure all comments add distinct, actionable meaning to the source code.

```java
/**
 * Calculates the total chips won after applying a multiplier.
 *
 * @param baseChips the base amount of chips won before modifiers
 * @param multiplier the chip multiplier to apply
 * @return the final chips won after the multiplier has been applied
 * @throws IllegalArgumentException if {@code multiplier} is negative
 */
public int calculateChipsWon(int baseChips, float multiplier) {
    if (multiplier < 0) {
        throw new IllegalArgumentException("Multiplier cannot be negative.");
    }

    return Math.round(baseChips * multiplier);
}
```


