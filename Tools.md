# UI

- [Material UI](https://material-ui.com/) for material design components

# Code style

The code style tools we're using are to ensure that our code style adheres to our style guide.

## Checkstyle

We're using Checkstyle to check for any code style violations. You can run this using the command `./mvnw validate`.

## PMD

We have a custom PMD configuration that Codacy checks.

# Code analysis

The code analysis tools we're using are to help us write better code by discovering potential future bottlenecks early.

- [Codecov](https://codecov.io/gh/Project-Books/book-project) for tracking test coverage.

- [SonarCloud](https://sonarcloud.io/dashboard?id=com.karankumar%3Abook-project). We also recommend the [SonarLint IDE plugin](https://www.sonarlint.org/)

## Additional tools

While Codecov and SonarCloud are the main two we use, we also use 
[Codacy](https://app.codacy.com/manual/knjk04/book-project/dashboard), CodeScene and Better Code Hub to identify areas for improvement.

# Testing

## Mockito

We're using [Mockito](https://site.mockito.org/) to mock code when testing. Where possible, we advise use mocking over requiring any Spring services to decrease the time it takes for the test class to run alone (since the Spring context does not have to be loaded).