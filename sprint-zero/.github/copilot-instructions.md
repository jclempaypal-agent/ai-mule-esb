# Project Instructions

- Do not execute Maven or MUnit tests from the coding agent.
- Tests are run manually in Anypoint Studio by the developer.
- The coding agent may validate XML/POM syntax or build/package with tests skipped when needed, but must not run `mvn test`, `mvn clean test`, or another command that executes MUnit tests.
