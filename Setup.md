# Setup

## Troubleshooting

A look at common errors with running the app locally and how to fix them.

### FlywayException: Validate failed

```
Caused by: org.flywaydb.core.api.FlywayException: Validate failed: 
Migration checksum mismatch for migration version
```

If you see the error above, then you need to run flyway clean:

- In IntelliJ, go to Maven > Plugins > flyway > flyway:clean
- Alternatively (e.g. if using another IDE), run `./mvnw flyway:clean`