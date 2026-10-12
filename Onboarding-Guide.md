## Prerequisites

Before getting started, ensure you have the following tools installed on your system:

- **Git**: Version control system for cloning and managing the project.
  - Install it here: https://git-scm.com/downloads
- **Java Development Kit (JDK)**: Required to build and run the project.
  - **JDK 17** (or the version specified by this project) is recommended.
  - Download it from: https://adoptium.net/ or https://www.oracle.com/java/technologies/downloads/
- **Gradle Wrapper**: This project includes the Gradle Wrapper (`gradlew` and `gradlew.bat`), so you do **not** need to install Gradle separately.
- **(Recommended) IntelliJ IDEA Community Edition**: The recommended IDE for LibGDX and Gradle projects, with built-in support for Java and Gradle.
  - Download it here: https://www.jetbrains.com/idea/download/

---

## Clone the Repository

```bash
git clone <repository-url>
cd <repository>
```

If you're contributing to the project, follow the fork workflow described in [CONTRIBUTING.md](https://github.com/Yorifuji-T/untitled-roulette-game/blob/main/README.md) instead.

---

## Running the Project

The project uses the Gradle Wrapper for all build tasks.

Run the desktop application:

```bash
./gradlew lwjgl3:run
```

On Windows:

```bat
./gradlew.bat lwjgl3:run
```

---

## Useful Gradle Commands

Build the project:

```bash
./gradlew build
```

Run tests:

```bash
./gradlew test
```

Run all verification tasks:

```bash
./gradlew check
```

Clean build outputs:

```bash
./gradlew clean
```
**Note:** `core` is the module containing the main game logic (and the tests). If any of these commands fail, run them against it by adding the `:core:` prefix, e.g. `./gradlew :core:test`.

---

## Project Structure

```
core/       Shared game logic
lwjgl3/     Desktop launcher
assets/     Game assets (textures, sounds, fonts, etc.)
gradle/     Gradle Wrapper files
```

Relative to `core/src/main/java`, we can find core components of the game in:

```
io/wasabi/urg/
├── elements/
│   ├── boss/
│   ├── card/
│   ├── charm/
│   └── game/
└── screens/
```

---

## Troubleshooting

### Gradle Wrapper won't run (Linux/macOS)

Make it executable:

```bash
chmod +x gradlew
```

### Incorrect Java version

Verify your installation:

```bash
java -version
```

Ensure you're using the JDK version required by the project.

---

## Next Steps

Once you've successfully built and run the project, you're ready to start developing.

If you'd like to contribute:

1. Fork the repository on GitHub.
2. Follow the contribution workflow outlined in [`CONTRIBUTING.md`](../CONTRIBUTING.md).
3. Create a feature or bug-fix branch from your fork.
4. Make your changes, verify they build and pass the project's checks, then open a Pull Request against the upstream repository.

