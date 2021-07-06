# UI

- [Material UI](https://material-ui.com/) for material design components

# Code style

The code style tools we're using are to ensure that our code style adheres to our style guide.

## Checkstyle

We're using Checkstyle to check for any code style violations. You can run this using the command `./mvnw validate`.

# Code analysis

The code analysis tools we're using are to help us write better code by discovering potential future bottlenecks early.

- [SonarCloud](https://sonarcloud.io/dashboard?id=com.karankumar%3Abook-project). We also recommend the [SonarLint IDE plugin](https://www.sonarlint.org/)

# Testing

## Mockito

We're using [Mockito](https://site.mockito.org/) to mock code when testing. Where possible, we advise use mocking over requiring any Spring services to decrease the time it takes for the test class to run alone (since the Spring context does not have to be loaded).