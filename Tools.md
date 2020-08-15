The following software tools are what we use for analysing our code.

# Code style

The code style tools we're using are to ensure that our code style adheres to our style guide.

## Checkstyle

We're using Checkstyle to check for any code style violations. You can run this using the command `./mvnw validate`.

# Code analysis

The code analysis tools we're using are to help us write better code by discovering potential future bottlenecks early.

## Codecov

For tracking test coverage, we're using [Codecov](https://codecov.io/gh/knjk04/book-project).

## Codacy

[Codacy](https://app.codacy.com/manual/knjk04/book-project/dashboard) is used to spot possible errors as well as code style violations.

## CodeScene

To assess code health, we're using [CodeScene](https://codescene.io).

## Better Code Hub

[Better Code Hub](https://bettercodehub.com/) is used to analyse our code to identify areas for improvement.

# Testing

## Mockito

We're using [Mockito](https://site.mockito.org/) to mock code when testing. Where possible, we advise use mocking over requiring any Spring services to decrease the time it takes for the test class to run alone (since the Spring context does not have to be loaded).