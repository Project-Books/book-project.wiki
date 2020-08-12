# Setup

## Troubleshooting

A look at common errors with running the app locally and how to fix them. If even are going through these steps you are unable to run the app, let us know over [Gitter](gitter.im/book-project-community/)

### FlywayException: Validate failed



```
Caused by: org.flywaydb.core.api.FlywayException: Validate failed: 
Migration checksum mismatch for migration version
```

If you see the error above, then you need to run flyway clean:

- In IntelliJ, go to Maven > Plugins > flyway > flyway:clean

![image](https://user-images.githubusercontent.com/11173328/90000852-96affb80-dc88-11ea-9b4f-a79cf02811f0.png)

- Alternatively (e.g. if using another IDE), run `./mvnw flyway:clean` at the root of the project