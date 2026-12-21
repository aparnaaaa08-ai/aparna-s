# Practice Streak Tracker

An Android application project focused on tracking and building
consistent practice habits.

## About the Project

**Practice Streak Tracker** is an Android project intended to help users
stay consistent with their practice routines and build lasting habits.

> Note: This README describes the project based on the available
> repository configuration. Add screenshots, confirmed app features, and
> additional setup details as the application develops.

## Built With

-   **Kotlin** -- primary programming language
-   **Jetpack Compose** -- Android UI toolkit
-   **Gradle Kotlin DSL** -- build configuration
-   **AndroidX** -- Android support libraries

The project configuration also includes Gradle plugins for the Android
application, Compose compiler, and Kotlin serialization.

## Project Structure

``` text
Practice-Streak-Tracker/
├── app/                    # Android application module
├── gradle/                 # Gradle wrapper configuration
├── build.gradle.kts        # Root Gradle build configuration
├── settings.gradle.kts     # Project and module settings
├── gradle.properties       # Project-wide Gradle settings
├── gradlew                 # Gradle wrapper (macOS/Linux)
├── gradlew.bat             # Gradle wrapper (Windows)
├── .gitignore              # Files excluded from Git
└── README.md
```

## Getting Started

### Prerequisites

-   Android Studio
-   A compatible JDK for the project's Gradle version
-   Android SDK
-   Git

### Run the Project

1.  Clone this repository:

    ``` bash
    git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
    ```

2.  Open the project folder in Android Studio.

3.  Allow Android Studio to sync the Gradle project and download the
    required dependencies.

4.  Configure your Android SDK if prompted.

5.  Select an emulator or connect an Android device.

6.  Click **Run** in Android Studio.

### Build from the Terminal

On macOS/Linux:

``` bash
./gradlew assembleDebug
```

On Windows:

``` bat
gradlew.bat assembleDebug
```

## Uploading to GitHub

Before pushing your project, make sure:

-   `local.properties` is not committed. It contains a machine-specific
    Android SDK path.
-   Build output and IDE-specific files are excluded through
    `.gitignore`.
-   Your source code and required Gradle configuration files are
    included.

Example Git commands:

``` bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub details.

## Contributing

Contributions and suggestions are welcome. You can fork the repository,
make changes in a separate branch, and submit a pull request.

## License

No license has been specified yet. Add a license file if you want to
define how others may use, modify, and distribute this project.
