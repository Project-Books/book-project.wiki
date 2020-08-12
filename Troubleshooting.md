# Troubleshooting

A look at common errors with running the app locally and how to fix them. If even are going through these steps you are unable to run the app, let us know over [Gitter](gitter.im/book-project-community/)

## SQL communications link failure

```
    SQL State : 08S01
    Error Code : 0
    Message : Communications link failure

    The last packet sent successfully to the server was 0 milliseconds ago. The driver has not received any packets from the server.
```

If you see the SQL error above, please ensure that you have successfully ran the database before running the app (see ). For this, you will need to run Docker (better) or your own MySQL server locally (see the [instructions in the README](https://github.com/knjk04/book-project#setup)).

## FlywayException: Validate failed



```
Caused by: org.flywaydb.core.api.FlywayException: Validate failed: 
Migration checksum mismatch for migration version
```

If you see the error above, then you need to run flyway clean:

- In IntelliJ, go to Maven > Plugins > flyway > flyway:clean

![image](https://user-images.githubusercontent.com/11173328/90000852-96affb80-dc88-11ea-9b4f-a79cf02811f0.png)

- Alternatively (e.g. if using another IDE), run `./mvnw flyway:clean` at the root of the project