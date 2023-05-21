# Structural Overview of ScanHub

## Docker-Compose

### Dependencies

To get all services running, a specific startup order is required:

1. Databases: Postgres and sequence database
2. Services: Device and Workflow service
3. Exam service
