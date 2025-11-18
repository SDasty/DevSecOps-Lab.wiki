## Arquitectura del proyecto

GitHub Repository

       ↓
   Docker Host (Ubuntu/Linux)

       ↓

   ┌─────────────────────┐

   │  Docker Compose     │

   └─────────────────────┘

       ↓           ↓

   Container 1   I   Container 2

   SonarQube     I   Jenkins

   (Seguridad)   I   (Calidad)

   Puerto 9000   I   Puerto 8080

