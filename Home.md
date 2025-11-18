## Arquitectura del proyecto
GitHub Repository

       ↓

   Docker Host (Ubuntu/Linux)

       ↓

   ┌─────────────────────┐

   │  Docker Compose     │

   └─────────────────────┘

       ↓           ↓

   Container 1   Container 2

   SonarQube     Jenkins

   (Seguridad)   (Calidad)

   Puerto 9000   Puerto 8080
